# CLI Options

This page explains the main command-line options supported by Website Downloader.

## `--url`

```bash
--url https://example.com
```

Defines the starting URL for the crawl.

This is the page the downloader starts from when building the offline copy.

---

## `--destination`

```bash
--destination example_backup
```

Defines the output folder where the mirrored site will be saved.

If you do not provide this option, the script will usually create a folder name based on the target hostname.

---

## `--max-pages`

```bash
--max-pages 50
```

Limits how many HTML pages the crawler will visit.

Use this when you want to keep a crawl small, fast, or controlled.

---

## `--threads`

```bash
--threads 6
```

Controls how many worker threads are used for downloading assets.

A higher value may improve download speed, especially on larger sites with many assets.

---

## `--download-external-assets`

```bash
--download-external-assets
```

Allows the script to download external static assets, such as CDN-hosted CSS, JavaScript, fonts, and images.

This is useful when the site depends on external resources to render correctly offline.

---

## `--external-domains`

```bash
--external-domains cdn.example.com fonts.gstatic.com
```

Allows only specific external domains to be downloaded.

This is the recommended option when you want external asset support without downloading every third-party resource on the page.

In most cases, this is cleaner and safer than allowing all external assets.

---

## Typical Example

```bash
python website-downloader.py \
  --url https://example.com \
  --destination site_copy \
  --max-pages 200 \
  --threads 8 \
  --external-domains cdn.example.com fonts.gstatic.com
```

A typical run can combine the main options together to control crawl size, output location, download speed, and approved external asset sources.

This lets you keep the mirror focused while still supporting the resources needed for proper offline rendering.