```
inbox/                     drop <name>.pdf (+ optional <name>.json sidecar); dotfiles are ignored
library/<aa>/<sha256>/     paper.pdf pages.txt record.json crossref.json analysis.json tags.json events.jsonl
review/<sha256>/           anything ingest could not settle, with reason.json
by-name/                   symlinks FirstAuthor_Year_Journal_Short-title_<sha8>.pdf
policy/policy.json         what counts (see `paperbank schema policy`)
index.db                   SQLite FTS5 index, rebuildable with `paperbank reindex --full`
log/                       ingest.jsonl analyse.jsonl reads/ pi/
requests/<batch>.json      papers wanted in the library, one file per batch
notes/notes.db, shots/     the reader's notes, threads and reading positions, and pictures of marked areas
trash/<sha256>/            papers deleted in the reader, whole; move one back to library/<aa>/ and run `paperbank reindex`
cache/pages/<aa>/<sha256>/ a picture of each page (<n>.jpg) the reader shows until it has drawn the page; deletable
openalex/                  runs/<UTC time>-<action>.json, works.json: every OpenAlex work found, by OpenAlex id
```

### Upload contract

1. Write `inbox/.<sha256>.pdf.part`.
2. Check the sha256 on the receiving side.
3. Rename it to `<sha256>.pdf`.

Any name ending in `.pdf` that does not start with a dot is picked up. The optional sidecar
`<name>.json` carries `{"source_name", "downloaded_at", "host_url"}`. A `"doi"` key in the
sidecar forces that DOI, without the title check.
