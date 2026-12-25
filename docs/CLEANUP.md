# Clean-up

Nothing here changes what the app does. Each point can be done on its own.

## Files that can go

| File | Why |
|---|---|
| `backend/backend/database.py`, `backend/backend/test_db.py` | A PostgreSQL connection that nothing uses |
| `backend/collectors/web.py` | An older version of `news.py`. Never imported |
| `backend/ai/youtube_pipeline.py` | An older version of `pipeline.py`. Never imported |
| `backend/collectors/comments_pipeline.py`, `youtube_comments.py`, `backend/ai/comment_analyzer.py` | Can only be started by hand, for one fixed video. Either connect them to the collection pass or remove them |
| `deploy/staticwebapp.config.json` | For the old website service |
| `frontend/README.md` | Text of the Vite template |
| `frontend/src/assets/hero.png`, `react.svg`, `vite.svg`, `frontend/public/icons.svg` | Not used |

## Packages

`requirements.txt` was made with `pip freeze` on a developer's computer. It is saved as UTF-16, which some tools can't read.

| Package | Action |
|---|---|
| `Flask`, `Werkzeug`, `Jinja2`, `itsdangerous`, `blinker`, `gunicorn` | Remove. The app uses FastAPI and uvicorn |
| `reportlab`, `pillow`, `zcatalyst_sdk`, `colorama` | Remove. Never imported |
| `psycopg`, `psycopg-binary` | Remove together with `backend/backend/` |
| `pytest`, `iniconfig`, `pluggy`, `Pygments`, `packaging` | Move to a separate file for development |
| `googlenewsdecoder` | Add. It is imported in four files ([bug 18](BUGS.md#bug-18)) |
| `recharts` (`frontend/package.json`) | Remove. All charts are drawn by hand |

## Unused code

| Where | What |
|---|---|
| `frontend/src/App.jsx:634` | `MiniSparkline` |
| `frontend/src/App.jsx:1324` | `generateExecutiveDescription` |
| `frontend/src/App.jsx:1640` | `IssueDetailModal`. No click opens it. It would crash, because `parseRecordDate` and `formatDateShort` don't exist |
| `frontend/src/App.jsx:3864` | `ExecutiveAnalysis` |
| `frontend/src/App.jsx:962-971` | Four properties of `TrendChart` (`month`, `source` and their handlers). The month filter has no control on the page |
| `frontend/src/App.jsx:4559`, `:4576` | `activeAlert`, `isSyncing`: set, never read |
| `frontend/src/App.jsx:5`, `:41` | Two icons |
| `frontend/src/App.css` | About 25 classes that no element has, for example `analysis-grid`, `issue-table-header`, `vault-card`, `kpi-card` |
| `backend/main.py:174` | Import of `load_alerts` |
| `backend/main.py:278-393` | `/api/analytics/sentiment`: 115 lines, no caller in the page |
| `.env.example` | The five `DB_` names. Reddit and Bluesky names are missing |

## Repeated code

| What | Copies |
|---|---|
| List of strong negative words | `main.py:64`, `analyzer.py:60`, `analyzer.py:192`, `engine.py:114`, `App.jsx:193`. All five are different |
| List of job titles | `analyzer.py:17`, `engine.py:39`, `App.jsx:156` |
| List of names and words to leave out | `relevance.py:120`, `App.jsx:273` |
| Rule for customer records | `main.py:500-537`, `App.jsx:381-425` |
| Decode a Google News address | `news.py:18`, `mouthshut.py:26`, `linkedin.py:12`, `web.py:15` |
| Risk level and scores | `main.py:541-618`, `App.jsx:3400-3515`, `App.jsx:4946-5020` |
| Period menu | `App.jsx:912` and `App.jsx:3868` |

The server should decide relevance, sentiment and scores once, save them in the record, and the page should only show them. Then the lists are needed in one place, and the page and the API can't disagree.

## Structure

- **`App.jsx`** has 5,868 lines. Split it into one file for each panel, one for the settings page, and one for the text rules. No logic has to change for that.
- **`App.css`** has 6,983 lines and 618 `!important`. Some selectors are written up to five times (`.stats-grid`, `.content`), and the last one wins. Join these first.
- `CorporateIntelligenceCard` (`App.jsx:4768`) is defined inside `App`, so React builds it new on each update. Move it out.
- `main.py` imports in the middle of the file (`:54`, `:174`), and `@app.on_event("startup")` is outdated. Use a `lifespan` function.
- `backend/backend/` is a confusing name. Another reason to remove it.
- The page title is still "frontend" (`frontend/index.html:7`).
