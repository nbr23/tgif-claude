# TGIF, Claude

A simple bookmarklet to overlay time-elapsed information on your usage bars in:

- **Claude** — [claude.ai/settings/usage](https://claude.ai/settings/usage), including the Enterprise monthly spend limit
- **ChatGPT** — [https://chatgpt.com/#settings/Usage](https://chatgpt.com/#settings/Usage)

Each supported bar gets a marker at the current point in its window, a hover tooltip mapping
any position on the bar to a date and time, and a label showing time elapsed, time until reset,
and how far ahead of or behind an even pace your usage is.

## Supported

### Claude

- **Personal plans (Pro, Max)** — current session (5 hours) and weekly bars. Before a window
  has started, shows when it would end if started now.
- **Enterprise** — monthly spend limit, with spend versus the expected amount at this point of
  the month and the daily budget left before hitting the cap.
- **Languages** — English and French for the session and weekly bars; English only for the
  monthly spend limit.

### ChatGPT

- **5-hour and weekly limits**, both in the Settings dialog and on the full-page usage view,
  with the exact reset time.
- **Credits** — remaining credits are shown with their dollar equivalent.

## Usage

Running `make` will minify [index.js](index.js) and copy it to your clipboard.

Create a bookmark in your browser and paste the bookmarklet content (output of `make` or
simply the content of [bookmarklet.js](bookmarklet.js)), then open one of the usage pages
above and click the bookmark.

![Screenshot](screenshot.png)
