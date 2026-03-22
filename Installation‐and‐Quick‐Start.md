# Installation and Quick Start

## Requirements

- Python 3.10+
- pip

## Install

```bash
git clone https://github.com/PKHarsimran/website-downloader.git
cd website-downloader
pip install -r requirements.txt

```

**Basic Usage**

```bash
python website-downloader.py \
  --url https://example.com \
  --destination example_backup \
  --max-pages 100 \
  --threads 8
```

**What This Does**
* starts from the provided URL
* crawls same-origin pages
* downloads internal assets
* rewrites references for offline browsing
* saves results into the destination folder



