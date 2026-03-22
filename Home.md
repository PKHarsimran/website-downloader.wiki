# Website Downloader Wiki

Welcome to the **Website Downloader** wiki.

Website Downloader is a lightweight Python CLI tool that creates a browsable offline copy of a website by:

- crawling same-origin HTML pages
- downloading internal assets such as CSS, JavaScript, images, fonts, media, and manifests
- rewriting references so the site works locally
- optionally downloading approved external assets such as CDN-hosted CSS, JS, images, and fonts

It is useful for:

- offline backups
- migration prep
- web archiving
- lab testing
- local review of site structure

## Main Features

- Same-origin page crawling
- Offline rewrite support for common HTML and CSS references
- Optional external asset downloading
- External domain allowlisting with `--external-domains`
- Concurrent asset downloads with worker threads
- Retry and backoff handling
- Safer path handling with sanitization, hashing, and long-path fallbacks

## Start Here

- [[Installation-and-Quick-Start]]
- [[CLI-Options]]
- [[How-It-Works]]
- [[External-Assets-and-CDN-Handling]]
- [[Troubleshooting]]