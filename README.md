[![codecov](https://codecov.io/gh/levk-m/yabk-dump/branch/main/graph/badge.svg)](https://codecov.io/gh/levk-m/yabk-dump)

Look up info or download books from [books.yandex.ru](https://books.yandex.ru) — no account needed for metadata, Yandex Plus to download.

Compatible with macOS and Linux. On Windows, use [WSL](https://learn.microsoft.com/en-us/windows/wsl/install).

## install

```bash
uv tool install yabk-dump
yabk-dump
```

Python 3.12 or newer and [uv](https://docs.astral.sh/uv/) are required.

## What happens when you run it

You're greeted with a menu of two actions:

### Download

Paste book URL(s) — comma-separated for batch — and the tool shows metadata for each right away:

title, authors, translators, language, publication date, annotation, editor's notes, reader and bookshelf counts — straight from the Yandex public API. No auth needed for this.

Then it asks if you'd like to download each book. If you say yes:

1. **Session ID** — grabbed once at the start from browser cookies via `rookiepy` if available. Falls back to manual paste or `SESSION_ID` env variable.
2. **Output folder** — defaults to `~/Downloads/yandex_books`.
3. **Processing options** — download, strip CSS, pack into `.epub`, and optionally delete the source files after.

Result lands next to the output directory (e.g. `~/Downloads/yandex_books.epub`).

### Search

Search books by title without a URL. Results show index, title, and author. Pick one and the flow continues into the same download pipeline as above. Input is validated — non-numeric entries and out-of-range indices are caught with a clear error message.

## Manual session ID

If automatic cookie extraction fails:

1. Log into [books.yandex.ru](https://books.yandex.ru) in your browser.
2. Open Developer Tools (`F12`), go to **Application** > **Cookies** > `https://books.yandex.ru`.
3. Copy the value of `Session_id`.

You can also export it as an environment variable to skip the prompt entirely:

```bash
export SESSION_ID="your-session-id-here"
yabk-dump
```
### also you can use cli args:
```bash
usage: yabk-dump [-h] [-u URL] [-d DIR] [-dcss] [-e] [-dd] [-v]

yabk-dump args

options:
  -h, --help            show this help message and exit
  -u URL, --url URL     URL of book
  -d DIR, --dir DIR     Outdir path
  -dcss, --delete_css   Delete css styles
  -e, --epub            Package as epub
  -dd, --delete_downloaded
                        Delete source files after packaging
  -v, --version         show program's version number and exit
```

## Why strip CSS?

Yandex books embed inline styles that some EPUB readers render poorly. Clearing them leaves a clean document that you can reformat with [Calibre](https://calibre-ebook.com/) or your preferred reader.

## Related

- [Calibre](https://calibre-ebook.com/) — cross-platform ebook management and format conversion

Inspired by [bookmate_downloader](https://github.com/ilyakharlamov/bookmate_downloader).
