## The Python package

```bash
python3 -m venv .venv
.venv/bin/pip install -e '.[docling,pymupdf,cite]'
.venv/bin/paperbank init --root /path/to/data --mailto you@example.org
```

paperbank is not on PyPI yet; install it from a checkout. Python 3.10 or later, on Linux, macOS or Windows.

```bash
paperbank ingest                                  # file every PDF dropped in <root>/inbox/
paperbank search 'linker rotation barrier'        # ranked pages
paperbank read 3fa9c1 --pages 1-4                 # page-tagged text
paperbank cite 3fa9c1 --as bibtex
paperbank                                         # the reader, in your browser
```

Every command prints one JSON object and nothing prompts. More in [The data root](Data-Root), [What ingest does](Ingest), [Commands](Commands) and [The reader](Reader).

## Install

```bash
python3 -m venv .venv
.venv/bin/pip install -e '.[docling,pymupdf,cite]'   # Docling is the default text engine, PyMuPDF the fallback
.venv/bin/paperbank init --root /path/to/data --mailto you@example.org
.venv/bin/paperbank doctor
```

The config is resolved from `$PAPERBANK_CONFIG`, then `./paperbank.json`, then
`~/.config/paperbank/config.json`. Keys:

| key | default | meaning |
|---|---|---|
| `root` | required | the data root |
| `mailto` | null | contact address sent to Crossref (polite pool) |
| `engine` / `fallback_engine` | `docling` / `pymupdf` | text engines, tried in order |
| `engine_timeout_s`, `engine_threads` | 600, 8 | per-file limit and CPU threads for the engine |
| `ingest_jobs` | 5 | papers whose text extraction and DOI lookup run at once; PDFs that land in `inbox/` during a run join it; filing stays one at a time |
| `openalex_key_file` | null | file holding an OpenAlex API key, used only after the free budget answers 429 (`$OPENALEX_API_KEY` wins) |
| `port` | 8890 | `serve` port, bound to 127.0.0.1 |
| `pi` | `{"bin": "pi", "model": "matsci/deepseek-v4-flash", "thinking": "low", "jobs": 16, "timeout_s": 1800}` | analysis agent; `jobs` sessions at once |
