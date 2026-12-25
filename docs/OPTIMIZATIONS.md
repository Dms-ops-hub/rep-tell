# Optimizations

Measured with the 505 stored records on a fast laptop. The server has half a CPU, so it is several times slower.

| # | Change | Benefit | Effort |
|---|---|---|---|
| 1 | [Join the 87 patterns into one](#1-join-the-patterns) | Relevance check 240 ms → about 15 ms. Every request gets faster | 5 minutes |
| 2 | [Compress the answers](#2-compress-the-answers) | 553 KB → 126 KB for each list | 1 line |
| 3 | [Don't load the records twice](#3-dont-load-the-records-twice) | Half of the download, a sixth of the server work | 5 minutes |
| 4 | [Check for changes instead of loading everything](#4-check-for-changes) | Almost no load while nothing is new | 1 hour |
| 5 | [Analyse only new mentions](#5-analyse-only-new-mentions) | Minutes less for each pass, far fewer AI requests | 30 minutes |
| 6 | [Ask the sources at the same time](#6-ask-the-sources-at-the-same-time) | A pass takes as long as the slowest source | 1 hour |
| 7 | [Smaller website files](#7-smaller-website-files) | 429 KB → about 110 KB on the first visit | 30 minutes |

## 1. Join the patterns

The relevance check tests 87 patterns one after the other, for each record, on each request (`backend/utils/relevance.py:251-253`). The five requests of one page update call it more than 3,000 times.

| Request | Time now |
|---|---|
| `/api/reputation` | 251 ms |
| `/api/mentions` | 251 ms |
| `/api/alerts` | 520 ms |
| `/api/analytics/metrics` | 554 ms |
| Together, every 10 seconds, for each open page | 1.6 s |

On the live server `/api/reputation` alone took 1.1 s. A few open dashboards are enough to keep the server fully busy.

```python
IRRELEVANT = re.compile("|".join(IRRELEVANT_PATTERNS))   # once, at the start
if IRRELEVANT.search(combined_all): return False
```

*Measured*: 242 ms → 15 ms for all records, with the same result.

Better still: check a record once, when it is saved. The exporter does this already, so the check on each request can go.

## 2. Compress the answers

The API sends plain JSON: 553,334 bytes for one list.

```python
from fastapi.middleware.gzip import GZipMiddleware
app.add_middleware(GZipMiddleware, minimum_size=1000)
```

The list becomes 126 KB. It gets smaller again without the HTML in the news texts and without `sourceUrl`, which is the same as `url`: 540 KB → 331 KB before compression.

## 3. Don't load the records twice

`/api/mentions` returns the same records as `/api/reputation`. The page loads both and removes the copies (`App.jsx:4638-4685`). Remove `/api/mentions` from the list of addresses.

## 4. Check for changes

The page loads everything every 10 seconds: about 1.1 MB, or **400 MB in an hour** for each open page. New data comes at most once in a pass of several minutes.

Add a small address that returns the time of the last change, and load the lists only when it is new. Or send an `ETag` and answer 304. The header `no-store` (`main.py:33-39`) must go for that.

A normal period of 60 seconds would be enough. The page also starts a new round while the last one is still running, for example during a cold start. Start the timer after the answer.

## 5. Analyse only new mentions

See [bug 8](BUGS.md#bug-8). A pass takes more than 5 minutes on the live server, mostly because each mention waits for its own AI request. Skip the known ones, and send new ones in groups of 20 in one request.

## 6. Ask the sources at the same time

The seven sources are asked one after the other, with two searches each (`pipeline.py:117-185`). Each Google News address also waits for its own decoding, and the exporter does it a second time (`exporter.py:29-33`). Use a `ThreadPoolExecutor` with one task for each source.

## 7. Smaller website files

| File | Size now |
|---|---|
| JavaScript | 331 KB |
| CSS | 98 KB |

The storage sends them without compression, because it can't compress by itself. Compress the files in the workflow and upload them with `--content-encoding gzip`. Joining the repeated CSS rules saves more.
