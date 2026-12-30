# Bugs

Line numbers are for commit `dcb1927`. The table is sorted by how much they matter. Number 27 was found in a second review and is described at the end.

9 high, 12 medium, 6 low.

Bugs marked *tested* were reproduced: the server code was run on its own with the stored data and without internet, and the real dashboard was opened on a local page with the same data. On the live service only read requests were made.

| # | Severity | Bug |
|---|---|---|
| [1](#bug-1) | High | An invented customer complaint is shown as a live emergency |
| [2](#bug-2) | High | Some stored alerts and comments have no real source |
| [3](#bug-3) | High | Serious news is ignored when it mentions a manager, director or advocate |
| [4](#bug-4) | High | Harmless words count as negative, and can raise an emergency |
| [27](#bug-27) | High | Most real complaints count as neutral |
| [5](#bug-5) | High | Many numbers on the dashboard are fixed or made up |
| [6](#bug-6) | High | Dismissed alerts come back after 10 seconds |
| [7](#bug-7) | High | Everything collected is lost at each restart |
| [8](#bug-8) | High | Each pass sends all mentions to the AI again |
| [9](#bug-9) | Medium | News times are 5 h 30 min early |
| [10](#bug-10) | Medium | Old posts always look like today's |
| [11](#bug-11) | Medium | Only one review of each MouthShut page is kept |
| [12](#bug-12) | Medium | Emergency alerts have no effect on the risk level |
| [13](#bug-13) | Medium | The search shows unrelated records and never says "nothing found" |
| [14](#bug-14) | Medium | The CSV export stops in the middle |
| [15](#bug-15) | Medium | Several settings do nothing |
| [16](#bug-16) | Medium | The time limits for outside services don't work |
| [17](#bug-17) | Medium | Two requests at the same time can fail |
| [18](#bug-18) | Medium | News links lead to a Google page, not to the article |
| [19](#bug-19) | Medium | The issue list counts parts of words |
| [20](#bug-20) | Medium | The year filter ends with 2026 |
| [21](#bug-21) | Low | The sentiment trend shows totals, not a trend |
| [22](#bug-22) | Low | The dashboard says everything is fine when it isn't |
| [23](#bug-23) | Low | The LinkedIn result is thrown away |
| [24](#bug-24) | Low | The first click from Settings doesn't reach the section |
| [25](#bug-25) | Low | Records without a date are in every period |
| [26](#bug-26) | Low | "Show 10 most recent" isn't sorted by time |

<a id="bug-1"></a>
## 1. An invented customer complaint is shown as a live emergency

**Where:** `backend/collectors/bluesky.py:59-68`; `backend/collectors/social/linkedin.py:94-118`

When a source returns nothing, two collectors add made-up posts instead of an empty list:

| Source | What is added |
|---|---|
| Bluesky | A complaint about an "Unresponsive CRM & Refund Delay" from `buyerrights.bsky.social` |
| LinkedIn | Two positive posts, "Expands Sustainable Real Estate Footprint" and "Shares ESG & Sustainability Vision" |

*Tested* on 25 December 2026:

- Bluesky's public search answers 403 to requests without a login, so the complaint is added on **every** pass.
- The Bluesky account does not exist ("Profile not found"), and the LinkedIn link opens a 404 page.
- The live alert list contains the complaint as `CRITICAL_EMERGENCY`, under the name "Risk Signal". The dashboard tells the reader to send a progress update to all buyers because of it.

A person who makes decisions with this dashboard can't see that these posts are invented.

**Fix:** return an empty list when a source has no results. Remove the three records from `backend/data/reputation.json` and the alert from `backend/data/alerts.json`. For real Bluesky results, change the address to `https://api.bsky.app/xrpc/app.bsky.feed.searchPosts`. It answered 200 without a login in the same test.

<a id="bug-2"></a>
## 2. Some stored alerts and comments have no real source

**Where:** `backend/data/alerts.json`; `backend/data/reputation.json`; `backend/data/comments/comments.json`

Three stored records look typed in by hand. They are in the same files as the collected ones, and nothing marks them as examples.

| Record | Why it looks typed in |
|---|---|
| A news item that says the state regulator "has issued a formal notice" to the company | The link is only the regulator's home page. The author is "RERA Authority". Collected news items have the newspaper as author and HTML in the text |
| A comment about an 18 month handover delay | Round time (10:15:00), no video link. The two comments next to it are real ones and have exact seconds |
| A comment about water seepage in a basement | The same: 16:30:00 |

The first one is one of the four emergency alerts on the live site. Of the 5 stored records marked negative, only one, a YouTube video about a flat in Kerala, came from a normal search. The others are this one, the [invented complaint](#bug-1) and [two fixed Reddit threads](#bug-10).

**Fix:** find the source of the notice. If there is none, remove the record and its alert. Delete the two comments. Keep example data in a separate file that only runs on a developer's computer.

<a id="bug-3"></a>
## 3. Serious news is ignored when it mentions a manager, director or advocate

**Where:** `backend/ai/analyzer.py:15-34`, `:44-57`; `backend/alerts/engine.py:29-60`, `:70-72`; `frontend/src/App.jsx:150-175`, `:181-189`

To protect staff profiles, a text that contains a job title is treated as "a person's profile". A profile can never be negative and never raise an alert. The check looks for the words anywhere in the text: "managing director", "general manager", "advocate", "counsel", "head of" and so on. News articles use these words all the time.

*Tested* with the rules that run when the AI is not available:

| Headline | Sentiment | Alert |
|---|---|---|
| "… managing director booked for fraud, FIR filed - The Daily" | neutral | no |
| "Homebuyers file rera complaint against …, says advocate - News" | neutral | no |
| "… director arrested in cheating case - The Daily" | neutral | no |

The alert rule has no exception for the AI result: the first two never raise an alert, even if the AI marks them as negative. The dashboard repeats the same rule, so it also shows them as neutral or positive.

In the server's version the title pattern ("Name - Title") is checked for every source. Every Google News headline has that form ("Headline - Newspaper"). Five news articles in the stored data are treated as profiles today.

**Fix:** use the profile rule only for LinkedIn items whose address starts with `linkedin.com/in/`. Never use it to block an alert about news, Reddit or video items.

<a id="bug-4"></a>
## 4. Harmless words count as negative, and can raise an emergency

**Where:** `backend/ai/analyzer.py:60-79`, `:192-205`; `backend/main.py:64-80`; `backend/alerts/engine.py:102-108`; `frontend/src/App.jsx:193-208`

The word lists are searched as parts of words. "rant" is one of the strong negative words, and it is inside vib**rant**, war**rant**y, gua**rant**ees and restau**rant**. These words are normal in property news.

*Tested*:

| Text | Result |
|---|---|
| "… launches a vibrant community in Bengaluru" | negative, -0.85 |
| "… gives a 10 year warranty on waterproofing" | negative, -0.85 |
| "… guarantees on-time homes" | negative, -0.85 |
| "… vibrant new community: first homes handed over" | negative **and an emergency alert** |

The last one becomes an alert because "fir" (a police report) is found in "**fir**st". It is also in "con**fir**med" and "**fir**m".

The list also overrules the AI: a positive answer is changed to -0.85 when one of these words is found (`analyzer.py:203-205`).

**Fix:** match whole words: `re.search(r'\b' + re.escape(word) + r'\b', text)`. Remove "rant" and "fir", or write them as "a rant" and "FIR filed". Keep one list for the server and the page.

<a id="bug-5"></a>
## 5. Many numbers on the dashboard are fixed or made up

**Where:** `frontend/src/App.jsx:5394-5448`, `:1812-1824`, `:671-703`, `:762`, `:1440-1442`, `:5853-5856`, `:3997-4000`

| What the reader sees | Where it comes from |
|---|---|
| "▼ 6 pts", "▲ 12.5%", "▲ 10.5%", "▲ 18.3%", "▲ 5.4%" with "vs last 7 days" on the five cards | Fixed text. It never changes |
| The arrow and percent of each issue ("+18%") | A formula: (negative - positive) x 3 plus a fixed number for each issue. It is not a change over time |
| "News 12, Reddit 4, LinkedIn 7 mentions" in the detail window of **every** record | Fallback numbers. The window never gets the list of records |
| "vs prev" for customer satisfaction | Compared with a fixed 60 when the period is "All time" or the period before has fewer than 3 records |

It is worst when a filter finds nothing. *Tested*: with "24h" selected and 0 records in that period, the page shows

- "Total Mentions 0" above a curve that ends at 104,
- a sentiment chart with the dates "Apr 24" to "Aug 17",
- issues such as "Construction Quality, High, 28 mentions",
- a reputation score of 54.

All of these are example numbers in the code.

**Fix:** remove the example numbers and show "No data for this period". Calculate each change from two periods, or leave it out. Pass `allRecords={records}` to the detail window.

<a id="bug-6"></a>
## 6. Dismissed alerts come back after 10 seconds

**Where:** `backend/alerts/engine.py:142-218`, `:220-224`; `backend/main.py:235-245`

**Dismiss Alert Log** removes the alert from the file. The next request for alerts scans all records again, finds the same record and creates the alert again with a new number. The page asks every 10 seconds.

*Tested*: 4 alerts, 3 after dismissing one, 4 again after the next request.

An alert also never ends. When its 7 days are over, the code gives it 7 more days (`engine.py:208-211`). So the **Archived** list is always empty.

**Fix:** keep dismissed alerts in the file with `status: dismissed` and the address of the record, and skip these records in the scan. Let an alert become archived when `expires_at` has passed.

<a id="bug-7"></a>
## 7. Everything collected is lost at each restart

**Where:** `backend/exporter.py:6`; `backend/alerts/engine.py:7`; `deploy/Dockerfile`

Records and alerts are saved in files inside the container. The app stops when nobody uses it (0 to 1 copies) and starts again from the image. Then the files are back to the state in git, from **17 September 2026**.

*Tested*: after a cold start on 25 December 2026 the live site sent 553,334 bytes, exactly the file from the image. The dashboard called this "LIVE", with three months of news missing until the first pass is finished. That takes several minutes: it was still running 5 minutes after the start.

It also means that nothing is collected while nobody looks at the page. Alerts can't warn anybody then.

**Fix:** save the two files on an Azure Files share (one mount, no change in the logic), or in the database that the settings already mention. Run the collection as a scheduled job (every few hours) and not inside the web server.

<a id="bug-8"></a>
## 8. Each pass sends all mentions to the AI again

**Where:** `backend/collectors/pipeline.py:102-113`, `:17-32`; `backend/exporter.py:35-43`

The comment says that only new mentions are analysed. The condition is

```python
if identifier not in existing_keys or not getattr(mention, "sentiment", None):
```

A freshly collected mention never has a sentiment, so the second part is always true. *Tested*: five mentions that were all stored already were all analysed again.

- Each pass can send up to about 100 requests to Gemini, one after the other. A pass starts 30 seconds after the last one has ended.
- The new result replaces the stored one. When the AI is over its limit, the simple word rules answer instead, and a good result is replaced by a worse one.

The searches also run out. Each pass does two YouTube searches and two NewsAPI requests. The [default limit for YouTube](https://developers.google.com/youtube/v3/determine_quota_cost) allows about 100 searches a day, and the [free NewsAPI plan](https://newsapi.org/pricing) allows 100 requests a day. Both are used up after about 50 passes.

**Fix:** skip the analysis when the address is already stored, and copy the stored sentiment. Run a pass every few hours, not every 30 seconds.

<a id="bug-9"></a>
## 9. News times are 5 h 30 min early

**Where:** `backend/collectors/news.py:112-117`; `frontend/src/App.jsx:97-125`

Google News times are UTC, but they are saved without a time zone. The browser reads such a time as Indian time. 172 of the 188 stored Google News items are affected.

An article from 02:00 in the night shows as 20:30 of the day before. The "24h" filter also drops articles 5.5 hours too soon.

**Fix:** `datetime(*entry.published_parsed[:6], tzinfo=timezone.utc)`, as the LinkedIn collector already does. Add `+00:00` to the stored times.

<a id="bug-10"></a>
## 10. Old posts always look like today's

**Where:** `backend/collectors/social/reddit.py:71-91`; `backend/collectors/mouthshut.py:73-80`

The Reddit collector returns two fixed threads when the Reddit keys are not set, and both get the present time as date. Reviews from the MouthShut page also get the present time. Each pass writes the new time over the old one.

So the same two complaints are "from today" every day. They are in every period filter, and they pull the newest scores down.

**Fix:** save the real dates of the two threads, or remove them. Save "unknown" when a page gives no date, and never replace the date of a stored record.

<a id="bug-11"></a>
## 11. Only one review of each MouthShut page is kept

**Where:** `backend/collectors/pipeline.py:107-109`; `backend/collectors/mouthshut.py:77`; `backend/exporter.py:40`

Records with the same address are treated as copies. All reviews from the review page have the address of that page, so the first one is kept and the others are dropped. *Tested*: the collector found 5 reviews, 1 was kept.

**Fix:** use address plus a hash of the text as the key for this source.

<a id="bug-12"></a>
## 12. Emergency alerts have no effect on the risk level

**Where:** `backend/main.py:577`; `backend/alerts/engine.py:185`; `frontend/src/App.jsx:3477-3479`

Alerts are saved with the severity `CRITICAL_EMERGENCY`. The risk calculation counts only `critical` and `high`. So the number is always 0.

*Tested*: with four active emergencies the server answers `active_alerts: 0` and the risk level "MEDIUM". By its own rule one emergency should make it "CRITICAL".

**Fix:** use one spelling. Check the alerts of [bug 1](#bug-1), [2](#bug-2) and [4](#bug-4) first: after this fix each false alert turns the whole dashboard red.

<a id="bug-13"></a>
## 13. The search shows unrelated records and never says "nothing found"

**Where:** `frontend/src/App.jsx:5043-5078`

When nothing matches, the first 8 records are shown as if they were results. The message "No matching records" can't appear. Short words also switch on whole groups of related words.

| Search | Records shown (*tested*, 505 in total) |
|---|---|
| `zzzzqqq` | 8 |
| `parking` (in no record) | 8 |
| `in` | 472 |

One matching word is enough. A search for a project name of three words finds every record that has one of the three.

**Fix:** show an empty list when nothing matches. Require all words. Use the related words only for a full topic name of at least 4 letters.

<a id="bug-14"></a>
## 14. The CSV export stops in the middle

**Where:** `frontend/src/App.jsx:2296-2297`

The file is built as a web address (`data:text/csv,…`) with `encodeURI`. That function does not change the character `#`, and in an address everything after `#` is dropped. Many video titles have hashtags.

*Tested* with the stored data: the address is cut after half of its length. About 190 of the 505 records reach the file, and the message still says "Successfully exported 505 intelligence records".

**Fix:** build the file with `new Blob([csv], {type: 'text/csv'})` and `URL.createObjectURL`. Do the same for the JSON export, where a long address can also fail.

<a id="bug-15"></a>
## 15. Several settings do nothing

**Where:** `frontend/src/App.jsx:4590-4624`, `:2337-2364`, `:2811-2900`

| Setting | What happens |
|---|---|
| Alert Trigger Sensitivity | Saved in the browser. Nothing reads it |
| Crisis Audio Chime | Saved. The sound only plays with "Test Chime" and the simulated alert |
| Push Permission | Asks for permission and shows one test message. No alert ever sends one |
| Crisis Escalation Distribution, "teams notified when critical severity thresholds are breached" | A list of three addresses with the label ACTIVE. The app can't send email |
| Live Polling "Manual Only" | Works until the page is loaded again. Then it is 10 seconds again, because `Number("0") || 10` is 10 (*tested*) |
| Reset Client Preferences | Removes a theme key that is never written. The real key is `theme`. It also sets 15 seconds, while the normal start value is 10 |

**Fix:** remove what isn't built yet, first of all the escalation list: people may rely on it. For the polling, check for `null` instead of using `||`.

<a id="bug-16"></a>
## 16. The time limits for outside services don't work

**Where:** `backend/ai/analyzer.py:172-179`; `backend/collectors/news.py:28-32`; `backend/collectors/mouthshut.py:36-39`; `backend/collectors/social/linkedin.py:19-22`

The code starts a helper thread and waits at most 5, 2 or 1 seconds for it. But the `with` block around it waits until the thread is finished, however long that takes. *Tested*: with a limit of 5 seconds and an AI answer that takes 8 seconds, the call took 8 seconds.

**Fix:** set the limit in the client itself: `genai.Client(api_key=…, http_options={'timeout': 5000})`.

<a id="bug-17"></a>
## 17. Two requests at the same time can fail

**Where:** `backend/alerts/engine.py:19-24`, `:217`; `backend/main.py:576`

Reading alerts also writes the alert file, through one fixed temporary name (`alerts.tmp`). The page asks for alerts and for the scores at the same moment, and both write. When they overlap, one of them finds its temporary file gone and answers with an error.

*Tested*: 1 of 25 page updates failed. When two writes really start together, one of the two fails each time. The page hides the error and keeps the old numbers.

The manual **Refresh full feed** and the background loop can also run together. Then the one that ends last overwrites the records of the other (`backend/exporter.py:12-18`).

**Fix:** don't write while reading: create alerts only after a collection pass. Use one lock for all writes, also for `/api/refresh`.

<a id="bug-18"></a>
## 18. News links lead to a Google page, not to the article

**Where:** `requirements.txt`; `backend/collectors/news.py:12-38`

Google News gives redirect addresses. The code can turn them into the real ones with the package `googlenewsdecoder`, but this package is not in `requirements.txt`. The import error is caught, so nobody notices.

162 of the 188 stored Google News items have a `news.google.com` address behind the button "Open Exact Source". The same article found by NewsAPI has its real address, so it is counted twice.

**Fix:** add `googlenewsdecoder` to `requirements.txt`, and print a warning when the import fails.

<a id="bug-19"></a>
## 19. The issue list counts parts of words

**Where:** `frontend/src/App.jsx:1754-1815`

"Pricing Concerns" looks for `rs` (rupees) and `rate` anywhere. `rs` is in fi**rs**t, yea**rs**, ente**rs** and interio**rs**, and `rate` is in corpo**rate** and st**rate**gy.

*Tested*: 276 of 505 records are counted as pricing concerns. 91 of them only because of `rs`.

An issue also becomes "High" when it has 25 mentions or more, even if all of them are positive. That is why four of the five issues are "High" with only 5 negative records in total.

**Fix:** match whole words, and set the level from the negative mentions only.

<a id="bug-20"></a>
## 20. The year filter ends with 2026

**Where:** `frontend/src/App.jsx:1000-1009`

The list is built as `2026 - i`. From 1 January 2027 the present year can't be selected.

**Fix:** `new Date().getFullYear() - i`.

<a id="bug-21"></a>
## 21. The sentiment trend shows totals, not a trend

**Where:** `frontend/src/App.jsx:717-742`, `:1063`

Each point counts all records up to that date. The lines can only go up. The help text says "Daily sentiment distribution over time", so a reader sees a growing number of negative mentions even when there are no new ones.

In the "24h" view all five points can have the same date below them.

**Fix:** count the records of each period separately.

<a id="bug-22"></a>
## 22. The dashboard says everything is fine when it isn't

**Where:** `frontend/src/App.jsx:2738`, `:2770`, `:2664`, `:3085`, `:4698`, `:4724`, `:5831`

These texts are fixed:

- "7 / 7 ALL CHANNELS OPERATIONAL" and "LIVE" on each source, also when a source fails or has no key
- "Cadence: every 60 seconds" (it is 30 seconds after the end of each pass)
- "Gemini 1.5 Flash" (the code uses `gemini-3.6-flash`)
- "Backend: 127.0.0.1:8000" in the footer of the live site
- "Start the FastAPI server on port 8000" as the error message for visitors

"Updated" shows the present time also when all requests failed.

**Fix:** let `/api/autofetch/status` report the last result of each source, and show that.

<a id="bug-23"></a>
## 23. The LinkedIn result is thrown away

**Where:** `backend/collectors/social/linkedin.py:76-85`; `backend/collectors/pipeline.py:17-32`

The LinkedIn collector sets a sentiment for staff profiles. `to_mention` copies only six fields and drops it, so this block has no effect.

**Fix:** copy `sentiment`, `sentiment_score` and `relevance_score` in `to_mention`.

<a id="bug-24"></a>
## 24. The first click from Settings doesn't reach the section

**Where:** `frontend/src/App.jsx:5102-5115`

Settings and Alerts Saved replace the page. A click on "Issue Tracker" there looks for the section before the page is drawn, finds nothing and stays at the top. The second click works. *Tested*.

**Fix:** scroll in an effect after the page has changed.

<a id="bug-25"></a>
## 25. Records without a date are in every period

**Where:** `frontend/src/App.jsx:4866-4932`

A missing date counts as "now" in the period filters, as "every year" in the year filter, and as "never" in the filter with two dates. The three filters give different totals for the same period.

**Fix:** leave these records out of all period filters, and show how many there are.

<a id="bug-26"></a>
## 26. "Show 10 most recent" isn't sorted by time

**Where:** `frontend/src/App.jsx:575-586`, `:5802`

The feed is sorted by type of source first (news, then social media, website, YouTube) and by date only inside each type. YouTube, the second largest source, is always at the end.

**Fix:** sort by date, or change the text.

<a id="bug-27"></a>
## 27. Most real complaints count as neutral

**Where:** `backend/ai/analyzer.py:60-137`; `backend/main.py:56-157`; `frontend/src/App.jsx:177-280`

[Bug 4](#bug-4) shows good news that counts as bad. The opposite happens much more often. *Tested* with 13 typical complaints, the first five taken from the stored records: the word lists recognise 2 of them.

| Text | Result |
|---|---|
| "Purva Parkridge - After Sales - Really Bad" | neutral. "Sales" is a good word and cancels "bad" |
| "Purva Skywood not a good choice" | neutral |
| "Not upto the mark" | neutral |
| "I have requested for EOI refund back in 45 days. Still they are saying I will processed" | neutral |
| "Purva Riviera - A (un) complete project?" | neutral |
| "No water since 4 days in Provident Capella" | neutral |
| "Lift not working for 2 months" | neutral |
| "They took money and are not refunding" | neutral |
| "Builder is not giving possession" | neutral |
| "Cracks in walls of Purva Windermere" | neutral |
| "Don't buy from Puravankara" | neutral |
| "Possession delayed by 3 years, no response" | negative |
| "Water seepage in every room of my flat" | negative |

The AI should do better, but it hardly takes part: 482 of the 505 stored labels are exactly what the word lists give. The page doesn't say which method was used.

The effect on the numbers:

- Only 5 of 505 records are negative. None of the 18 customer reviews from MouthShut is.
- MouthShut is the only source with real customer reviews. It is left out of the reputation score **and** of "customer satisfaction" (`backend/main.py:551-573`).
- For 17 of the 18 reviews only the title of the page was saved, not the review itself.

So the dashboard looks calm while customers complain.

**Fix:** Let the AI decide and use the word lists only when it fails. Mark those records. Understand "not" before a good word, and don't let "sales" or "launch" cancel a complaint. Read the text and the stars of each review, and count reviews in the customer score.
