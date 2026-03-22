# How It Works

**Workflow:** Crawl → Discover → Download → Rewrite → Save

Website Downloader follows a crawl → discover → download → rewrite → save workflow.

This design helps the tool create a browsable offline copy of a site while keeping the crawl organized and asset downloads efficient.

## High-Level Flow

The downloader works through the following main steps:

1. Parse command-line arguments
2. Validate the provided options
3. Create a shared HTTP session
4. Configure retries, headers, and request behavior
5. Start from the supplied URL
6. Crawl same-origin HTML pages
7. Parse each page with BeautifulSoup
8. Discover internal links and asset references
9. Queue assets for download
10. Rewrite references to local relative paths
11. Save rewritten HTML files
12. Wait for all downloads to finish
13. Write logs and summary details

## Crawl Model

The crawler is mainly focused on HTML page discovery.

It starts from the target URL and visits pages on the same origin, following links in a structured way. This allows the tool to build an offline copy of a site without treating every external link as part of the site.

In simple terms:

- HTML pages are crawled
- assets are downloaded separately
- same-origin pages are prioritized
- external assets are optional

## Asset Downloading

Assets such as CSS, JavaScript, images, fonts, and media files are handled separately from page crawling.

Instead of downloading everything in a single sequence, the script uses worker threads to process asset downloads more efficiently.

This helps improve speed, especially on sites with many static files.

## Link and Asset Discovery

As each HTML page is parsed, the downloader looks for references that may need to be saved locally or rewritten for offline use.

This includes common asset and reference locations such as:

- standard HTML attributes
- image and script references
- stylesheet links
- metadata image references
- inline style URLs
- CSS-based URLs and imports

The goal is to catch the most important resources needed to make the mirrored site usable offline.

## Rewriting for Offline Use

Once pages and assets are discovered, the script rewrites references so they point to the local downloaded files instead of the original live site.

This is one of the most important parts of the workflow because it allows the output to be opened locally in a browser and still function like a browsable copy of the original site.

## Output Behavior

The final output usually includes:

- rewritten HTML pages
- downloaded internal assets
- optional approved external assets
- a crawl log file for visibility into what happened during the run

This makes it easier to review results, troubleshoot problems, and understand what was downloaded.