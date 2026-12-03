# TGIF, Claude

A simple bookmarklet to overlay time-elapsed information on your usage bars in:

- **Claude** — [claude.ai/settings/usage](https://claude.ai/settings/usage), including the Enterprise monthly spend limit
- **ChatGPT** — [https://chatgpt.com/#settings/Usage](https://chatgpt.com/#settings/Usage)

Running `make` will minify [index.js](index.js) and copy it to your clipboard.

Create a bookmark in your browser and paste the bookmarklet content (output of `make` or
simply the content of [bookmarklet.js](bookmarklet.js)), then open one of the usage pages
above and click the bookmark.

![Screenshot](screenshot.png)
