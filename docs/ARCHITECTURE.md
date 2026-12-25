# Architecture

REP.Tell! collects what people and newspapers write about the company, decides if each text is positive, neutral or negative, and shows the result on one dashboard.

## Overview

```mermaid
flowchart LR
  subgraph Browser
    UI["Dashboard<br/>React, one page"]
    LS[("Browser storage<br/>last 100 records, settings")]
  end
  subgraph Azure
    Blob["Static website<br/>Blob Storage"]
    subgraph Container["Container app rep-tell (0 to 1 copies)"]
      API["FastAPI<br/>backend/main.py"]
      Loop["Collection loop<br/>every 30 s after the last pass"]
      Files[("JSON files<br/>backend/data")]
    end
  end
  Sources["YouTube, NewsAPI, Google News,<br/>LinkedIn and MouthShut via Google News,<br/>Reddit, Bluesky, Hacker News"]
  AI["Gemini"]
  Blob -->|HTML, JS, CSS| UI
  UI -->|5 requests every 10 s| API
  UI <--> LS
  API <--> Files
  Loop --> Sources
  Loop --> AI
  Loop --> Files
```

- There is no database and no sign-in. The files `backend/data/*.json` are the store.
- The collection loop runs inside the web server. When the container stops, the collection stops too.
- The files are part of the image. A restart brings back the version from git ([bug 7](BUGS.md#bug-7)).

## Code map

| Path | What it does |
|---|---|
| `backend/main.py` | All addresses, the sentiment rules for the API, the scores, the collection loop |
| `backend/collectors/pipeline.py` | One collection pass over all sources |
| `backend/collectors/youtube.py`, `news.py`, `bluesky.py`, `hackernews.py`, `mouthshut.py`, `social/linkedin.py`, `social/reddit.py` | One file for each source |
| `backend/ai/analyzer.py` | Sentiment with Gemini, and word rules when Gemini is not available |
| `backend/utils/relevance.py` | Decides if a text is about the company. Lists of project names and of names to leave out |
| `backend/alerts/engine.py` | Creates, renews and deletes alerts |
| `backend/exporter.py` | Merges new records with the stored ones and writes the file |
| `backend/models/mention.py` | The record type |
| `backend/data/` | `reputation.json` (505 records), `alerts.json`, `comments/comments.json` |
| `frontend/src/App.jsx` | The whole dashboard: 5,868 lines, about 25 components |
| `frontend/src/App.css` | All styles: 6,983 lines |
| `deploy/`, `.github/workflows/` | Image, website and Azure settings |
| `backend/backend/`, `backend/collectors/web.py`, `comments_pipeline.py`, `youtube_comments.py`, `backend/ai/youtube_pipeline.py`, `comment_analyzer.py` | Not used by the app ([CLEANUP.md](CLEANUP.md)) |

## A collection pass

The loop starts 5 seconds after the server (`main.py:471-485`). Each pass uses two search texts: always the company name, and one of 11 others in turn (`pipeline.py:47-77`).

```mermaid
sequenceDiagram
  participant L as Loop (main.py)
  participant P as collect_all
  participant S as Sources
  participant R as relevance.py
  participant G as Gemini
  participant E as exporter.py
  participant A as alerts/engine.py
  L->>P: collect_all(limit 20)
  loop 7 sources, one after the other
    P->>S: search with 2 texts
    S-->>P: results
    loop each result
      P->>R: is it about the company?
      R-->>P: yes or no
      P->>G: sentiment, score, relevance
      alt answer
        G-->>P: JSON
      else error or no key
        P->>P: word rules (fallback_analysis)
      end
    end
  end
  P-->>L: list of mentions
  L->>E: merge and write reputation.json
  L->>A: check all records for alerts
  L->>L: wait 30 s
```

- An error in one source is printed and the pass goes on with the next source.
- Two records are the same if they have the same address, or the same title when there is no address.
- `POST /api/refresh` does the same work with a limit of 50, while the browser waits.

### Sources

| Source | How | Key |
|---|---|---|
| YouTube | Data API, newest videos | `YOUTUBE_API_KEY`. Without it this source is skipped |
| News | NewsAPI, then the Google News feed | `NEWS_API_KEY` (optional) |
| LinkedIn | Google News feed with `site:linkedin.com`, title only | none |
| Reddit | Reddit API, only the subreddit "bangalore". Without keys: two fixed threads | `REDDIT_CLIENT_ID`, `REDDIT_CLIENT_SECRET` |
| Bluesky | Public search | `BLUESKY_HANDLE`, `BLUESKY_APP_PASSWORD` (optional) |
| Hacker News | Algolia search | none |
| MouthShut | One review page read directly, plus the Google News feed | none |

## Is the text about the company?

```mermaid
flowchart TD
  A[Title, text, author, address] --> B{One of 87 patterns to leave out?<br/>dance, astrology, other people}
  B -- yes --> N[Leave out]
  B -- no --> C{Title is a stock market overview<br/>without the company name?}
  C -- yes --> N
  C -- no --> D{Company, group company<br/>or project name in the text?}
  D -- yes --> Y[Keep]
  D -- no --> F{Short brand name together with<br/>a property word?}
  F -- "yes, and not a LinkedIn profile" --> Y
  F -- no --> G{Source is MouthShut?}
  G -- yes --> Y
  G -- no --> N
```

This check runs when a record is collected, again when it is saved, and again on each request.

## Sentiment

The sentiment is decided in three places, with different lists:

```mermaid
flowchart LR
  T[Text] --> G["1. Gemini, or word rules<br/>ai/analyzer.py"]
  G -->|stored in the file| F[(reputation.json)]
  F --> M["2. classify_sentiment<br/>main.py: strong negative words win,<br/>then the stored value"]
  M --> S1[Scores of the API]
  F --> J["3. sentimentOf<br/>App.jsx: job titles win,<br/>then strong negative words,<br/>then the stored value"]
  J --> S2[Everything on the dashboard]
```

### Scores

| Number | Formula |
|---|---|
| Reputation score | (positive + half of the neutral) / all x 100, without MouthShut |
| Net sentiment | (positive - negative) / all x 100 |
| Customer satisfaction | The same formula as the reputation score, only for records with words such as buyer, flat, handover, complaint, and all Reddit records. It is not a survey |
| Risk score | negative % x 1.5 + 15 for each critical alert + (100 - reputation score) x 0.2, at most 100 |
| Risk level | CRITICAL with one critical alert, more than 15 % negative or a score below 50. MEDIUM with 3 negative records, more than 7 % negative or a score below 70. Otherwise LOW |

The dashboard calculates them itself from the records. The API value is used only for customer satisfaction, and only when there are no records.

## Alerts

```mermaid
stateDiagram-v2
  [*] --> Active: record passes is_major_critical_alert
  Active --> Active: after 7 days, 7 more days
  Active --> Deleted: Dismiss Alert Log
  Deleted --> Active: next request, the record is still there
```

A record becomes an alert when it is about the company, is not a "profile", is not positive, and has a serious phrase (`engine.py:114-124`), or has a score of -0.6 or lower together with a risk word. Alerts are only shown on the page. Nothing is sent by email or push.

## The dashboard

```mermaid
sequenceDiagram
  participant B as Browser
  participant A as API
  B->>B: show the last 100 records from browser storage
  loop every 10 s (can be changed in Settings)
    par
      B->>A: /api/reputation
      B->>A: /api/mentions
      B->>A: /api/comments
      B->>A: /api/alerts
      B->>A: /api/analytics/metrics
    end
    A-->>B: all records, twice, and the rest
    B->>B: filter, count, draw
  end
```

All filters (period, year, source, date range, sentiment, search) work in the browser on the full list. Settings are kept in the browser only.

## Data

```mermaid
erDiagram
  RECORD {
    string source "google_news, youtube, linkedin, ..."
    string title
    string text
    string url "also the key"
    string sourceUrl "same as url"
    string author
    string published_at
    string sentiment "positive, neutral, negative"
    float sentiment_score "-1 to 1"
    float relevance_score "0 to 1"
  }
  ALERT {
    string id
    string title
    string issue
    string source
    string severity "CRITICAL_EMERGENCY"
    string detected_at
    string expires_at
    int duration_seconds
    bool is_active
    string message
    string url
    json record "copy of the record"
  }
  COMMENT {
    string author
    string text
    string published_at
    int like_count
    string sentiment
    float sentiment_score
    float relevance_score
  }
  RECORD ||--o| ALERT : "is copied into"
```

Comments have no link to a video or record.

## Addresses

| Address | Answer | Used by the page |
|---|---|---|
| `GET /api/health` | Fixed "ok" | Settings, health check |
| `GET /api/reputation` | All records | yes |
| `GET /api/mentions` | All records again, and the comments | yes |
| `GET /api/comments` | Comments with sentiment | yes |
| `GET /api/alerts` | Alerts. Also scans all records and writes the file | yes |
| `DELETE /api/alerts/{id}` | Deletes one alert | yes |
| `GET /api/analytics/metrics` | The scores above. Also scans and writes alerts | yes |
| `GET /api/analytics/sentiment` | Counts and curve, with filters | no |
| `POST /api/refresh` | Runs a full pass and waits for it | "Refresh full feed" |
| `GET /api/autofetch/status` | State of the loop | Settings |

## Deployment

```mermaid
flowchart LR
  Push[Push to main] --> W1["azure.yml<br/>when backend/ changes"]
  Push --> W2["azure-frontend.yml<br/>when frontend/ changes"]
  W1 -->|image| Reg[(Container registry)]
  Reg -->|platform deploy script| App[Container app rep-tell]
  W2 -->|npm run build| Build[dist/]
  Build -->|replace the local address<br/>with the server address| Up[Upload to Blob Storage]
  Up --> Site[Static website]
```

- The page has the address `http://127.0.0.1:8000` in the code. The website workflow replaces it after the build. It does not read `VITE_API_URL`.
- The server runs with half a CPU, 1 GB of memory, one worker, and 0 to 1 copies. After a pause the first visit takes about 27 seconds.
- `deploy/AZURE.md` and `deploy/staticwebapp.config.json` still describe the old website service.

## Settings

| Name | Needed | What for |
|---|---|---|
| `GEMINI_API_KEY` | no | AI sentiment. Without it the word rules are used |
| `YOUTUBE_API_KEY` | for YouTube | Video search |
| `NEWS_API_KEY` | no | NewsAPI |
| `REDDIT_CLIENT_ID`, `REDDIT_CLIENT_SECRET` | for real Reddit data | Not in `.env.example` |
| `BLUESKY_HANDLE`, `BLUESKY_APP_PASSWORD` | no | Not in `.env.example` |
| `PORT` | no | 8080 in the container |
| `DB_HOST` and the other `DB_` names | no | Only for the unused database file |

## Run it locally

Server (Python 3.12):

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt googlenewsdecoder
cp .env.example .env
.venv/bin/uvicorn backend.main:app --port 8000
```

Page:

```bash
cd frontend
npm ci
npm run dev
```

The server starts to collect after 5 seconds and changes the files in `backend/data`. Don't commit these changes by accident.
