# REP.Tell! documentation

REP.Tell! collects news, videos and posts about the company, decides if they are positive or negative, and shows the result on one dashboard.

| Document | What is in it |
|---|---|
| [ARCHITECTURE.md](ARCHITECTURE.md) | How the app works, with diagrams |
| [BUGS.md](BUGS.md) | Things that behave wrongly, worst first |
| [ISSUES.md](ISSUES.md) | Privacy, data and operations risks |
| [CLEANUP.md](CLEANUP.md) | Dead code, duplicates and leftovers |
| [OPTIMIZATIONS.md](OPTIMIZATIONS.md) | Ways to make it faster |

## Fix these first

The dashboard should not be used for decisions before the first five are repaired.

1. [An invented complaint is shown as a live emergency](BUGS.md#bug-1), and [an alert about a regulator's notice has no source](BUGS.md#bug-2).
2. [Many numbers on the dashboard are fixed or made up](BUGS.md#bug-5).
3. [Serious news is ignored when it mentions a manager or an advocate](BUGS.md#bug-3).
4. [Most real complaints count as neutral](BUGS.md#bug-27), while ["vibrant" and "warranty" count as negative](BUGS.md#bug-4).
5. [Everything collected is lost at each restart](BUGS.md#bug-7).
6. [Each pass sends all mentions to the AI again](BUGS.md#bug-8). This costs money and uses up the daily limits.

## How this was written

- Based on branch `main` at commit `dcb1927`. Line numbers refer to that commit.
- All Python files, `App.jsx`, the workflows and the deploy files were read. The style sheet was checked with a script.
- The server code was run on its own with the stored data and stand-ins for the outside services. The real dashboard was opened on a local page with the same data. Bugs found that way are marked *tested*.
- On the live service only read requests were made. Nothing was changed there.
- A second review compared the stored labels with the texts, and tested typical complaints.
- No application code was changed.
