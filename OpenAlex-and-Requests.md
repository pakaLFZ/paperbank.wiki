## Searching outside the library: OpenAlex

`paperbank openalex` searches the OpenAlex catalogue, not the library. `search` runs every query in parallel;
`cites` lists every work citing the seeds (forward hop); `refs` lists the seeds' references (backward hop);
`find` resolves a DOI or title to its OpenAlex record. Each work comes back with `id` (OpenAlex), `year`,
`cited`, `doi`, `title`, `abstract`, `references`, `origin` (the queries or seeds that found it) and `paperbank`
(the library id when its DOI is already in the library, else null). Works are sorted by how many queries or
seeds found them, then by citations.

Every run is recorded under `<root>/openalex/`: `runs/<UTC time>-<action>.json` holds the run, and
`works.json` folds every run into one record per OpenAlex id with the runs that found it. These are search
history, never library papers: a paper joins the library only as a PDF through `ingest`.

Requests go out without a key, on OpenAlex's free budget shared by everyone on the same IP. When OpenAlex
answers 429 (budget used up) or 401 (paging past the first page needs a key), the rest of the run sends the key from `$OPENALEX_API_KEY` or `openalex_key_file`, and the
result says `"keyed": true`.

## Requesting papers

`paperbank request` keeps papers wanted in the library in named batches (`<root>/requests/<batch>.json`), so
an agent can ask for the PDFs it cannot fetch. `add` resolves each id, DOI or title through OpenAlex and queues
it with an optional reason. `list` shows each batch with every paper `pending` or `received`: received means a
library paper now has that DOI, so uploading the PDF and running `ingest` settles it. `open --batch <name>` sends
the publisher page of every pending paper (doi.org, or the OpenAlex page when there is no DOI) to your browser.
In a VS Code terminal it goes through your VS Code window, all in one request: VS Code opens them one after another and the command returns when all are open. If VS Code asks whether to open an external site, choose to trust doi.org once. In a plain ssh terminal each page goes through your session's `folio opener` as the reader's `http://localhost:8890/go?to=<page>`, which sends the browser on to the publisher (serve starts if needed; set up as in Opening a paper from a remote machine). `drop` removes papers from a batch, or the whole batch when no
paper is named.
