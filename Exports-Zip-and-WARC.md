# Exports: Zip and WARC

After a crawl, the mirror can also be written to a portable archive for sharing or long-term storage.

## Zip archive

```bash
website-downloader --url https://example.com --destination example_backup \
  --zip-output example_backup.zip
```

- Bundles the entire mirror folder into a single compressed `.zip`.
- Paths inside the archive are relative to the destination folder, so it unpacks cleanly.
- Handy for attaching to a ticket, moving between machines, or storing a snapshot.

## WARC archive

```bash
website-downloader --url https://example.com --destination example_backup \
  --warc-output example_backup.warc
```

- Writes downloaded resources as **WARC 1.1 response records** — the standard format used by web archives and the Wayback Machine.
- Each record includes the original request URL, a timestamp, and the stored response.
- Useful for archival workflows and future replay tooling.

> ℹ️ The WARC writer currently emits simple response records from the saved resources. It is intended for archival capture; replay-compatibility and richer metadata may improve in future releases.

## Combine both

```bash
website-downloader --url https://example.com --destination example_backup \
  --zip-output example_backup.zip \
  --warc-output example_backup.warc
```

Both archives are written after the crawl finishes, in addition to the normal on-disk mirror.

See also: [[CLI Reference]], [[Cookbook]].
