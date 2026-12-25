# Issues

Risks and weak points that are not single bugs. For wrong behaviour see [BUGS.md](BUGS.md).

## Security

This repository is public and the app is live, so security findings are not listed here. They are kept separately by the maintainers.

## Privacy

| # | Issue | What to do |
|---|---|---|
| PRIV-1 | Collected posts, with the names of their authors, are saved in git (`backend/data/`). A later deletion does not remove them from the history | Keep the data outside of git, in storage that only the app can read |
| PRIV-2 | The filter lists the names of about 40 private people, to leave them out (`backend/utils/relevance.py:150-191`, `frontend/src/App.jsx:304-351`) | Replace the list by a rule: first name only counts together with a property word. The rule exists already (step 5) |
| PRIV-3 | The full text of each post is sent to Gemini | Write down that this is allowed, and use a paid key whose data is not used for training |
| PRIV-4 | There is no rule for how long posts are kept | Delete records after a fixed time, for example two years |

## Data and correctness

| # | Issue | What to do |
|---|---|---|
| DATA-1 | The scores describe the search, not the reputation. 390 of 505 records are neutral, mostly headlines, and each neutral record counts half. So the score is always near 50 to 60 | Say so on the page, or count only opinions |
| DATA-2 | "Customer satisfaction" comes from words in 72 public texts, not from customers. The page calls them "verified customer touchpoints" | Give it another name |
| DATA-3 | The same news in several newspapers counts several times. One land deal of August 2026 is there 26 times | Group similar titles within a few days |
| DATA-4 | LinkedIn items have only a title. The text is a copy of the title | Show that the text is missing |
| DATA-5 | Reddit is searched only in the subreddit "bangalore". The company also builds in Chennai, Mumbai, Pune and Kochi | Search all of Reddit |
| DATA-6 | The dashboard does not show if a sentiment comes from the AI or from the word rules | Save the method with each record |
| DATA-7 | The history can't be compared, because no daily totals are saved | Save one line per day: date, counts, score |
| DATA-8 | A comment gets a relevance by the AI, but it is never used. Two of the four stored comments are about something else | Leave out comments below a limit |

## Reliability and operations

| # | Issue | What to do |
|---|---|---|
| OPS-1 | There are no tests. The word rules change often, and each change can break others | Start with a table of 50 example texts and the expected result. It runs without a network |
| OPS-2 | Errors of a source are only printed (`pipeline.py:124`, `:134`, `:144`, `:154`, `:164`, `:174`, `:184`). Nobody sees that a source has stopped | Save the last success and the last error of each source and show them |
| OPS-3 | The health check always answers "ok", also when the collection has not worked for days | Add the age of the last successful pass |
| OPS-4 | `POST /api/refresh` runs the whole pass while the browser waits. The first automatic pass on the live server took more than 5 minutes with a smaller limit, and Azure ends a request after 4 minutes. So this button will often show an error although the work goes on | Start the pass in the background and answer at once |
| OPS-5 | `requirements.txt` has exact versions, but Gemini model names are fixed in the code (`analyzer.py:176`, `comment_analyzer.py:51`). When a model is switched off, the app silently uses the word rules | Read the name from a setting. Report when the rules are used |
| OPS-6 | The website works only because the workflow replaces an address in the built files | Read `import.meta.env.VITE_API_URL` in `App.jsx:45` |
| OPS-7 | MouthShut is read as a web page. A small change of the page stops it, and the terms of the site may not allow it | Check the terms. Ask for an official way |
| OPS-8 | There is no file that explains the project. `frontend/README.md` is the text of the template | Use this folder, and link it from a short `README.md` |
