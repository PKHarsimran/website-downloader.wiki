# How It Works

**Workflow:** Crawl → Discover → Download → Rewrite → Save

## High-level flow

1. Parse and validate command-line options.
2. Build an HTTP session with your cookies, headers, User-Agent, and a retry/backoff policy.
3. Optionally seed the page queue from `sitemap.xml`.
4. Fetch each page (optionally rendering it with Playwright first).
5. Parse the HTML with BeautifulSoup (lxml when the `[fast]` extra is installed).
6. Discover page links and asset references.
7. Queue assets for download and follow same-origin pages up to `--max-pages`.
8. Rewrite references to local relative paths.
9. Save rewritten HTML and downloaded assets into the destination folder.
10. Optionally write zip / WARC archives.

## Crawl model

The crawler does a breadth-first walk of **same-origin HTML pages**:

- Only `<a href>` links to same-site, page-like URLs are queued as pages.
- Everything else that looks like an asset goes to a separate download queue.
- External links are ignored unless you opt in (see [[External Assets and CDN]]).

Page fetching is sequential by default (polite) and can be parallelized with `--page-threads`. Asset downloads always run on a pool of worker threads (`--threads`), each with its own HTTP session.

## What gets discovered

As each page is parsed, the tool looks for resources in the places modern sites actually use:

- standard attributes: `src`, `href`, `data-src`, `poster`
- responsive images: `srcset`
- metadata images: `og:image`, `twitter:image`
- inline `style="… url(…)"` and `<style>` blocks
- CSS `url(...)` and `@import` (including inside downloaded stylesheets)
- common static-asset strings inside JavaScript files

Downloaded CSS and JS are themselves scanned so nested assets (fonts, images, imports, sourcemaps) are captured recursively.

## Rewriting for offline use

References are rewritten to local relative paths so the saved copy works from disk. The tool also:

- inserts `index.html` for directory-style URLs and adds `.html` to extensionless pages
- hashes query strings into filenames to avoid collisions
- sanitizes Windows-reserved names and shortens over-long paths with a hashed fallback
- drops `<base>` tags and strips SRI/CORS attributes on localized CDN tags

## Output

A typical run produces:

```text
example_backup/
  index.html
  about.html
  assets/  (css, js)
  img/     (images)
  fonts/
  cdn/<domain>/  (approved external assets)
```

Plus a `web_scraper.log` crawl log, and optional zip / WARC archives.

See also: [[Incremental Updates]], [[JavaScript Rendering]], [[Exports Zip and WARC]].
