| incoming | outcome |
|---|---|
| bytes already in the library or review (same sha256) | incoming deleted |
| DOI on page 1–2 (or in the file name); registry title matches the page text at `title_match_min` | added |
| same confirmed DOI as a library paper, page count within `duplicate_pages_diff_max` | incoming deleted; its sha256, size, pages and name recorded in the paper's `events.jsonl` |
| same confirmed DOI as a library paper, page count further apart | `review/` (`doi_duplicate_different_length`) |
| accepted manuscript of a paper already present | incoming deleted |
| publisher version of a manuscript already present | added, manuscript deleted |
| page 1 says Supporting Information: `si_patterns` at its start, or `si_line_patterns` ("Supplementary Materials for", "Electronic Supplementary Information", "This PDF file includes") at the start of any of its first `si_line_window` lines | added as `supporting-information`, linked to its article by DOI; held unlinked until the article arrives |
| file name marks a supplement (`si_filename_patterns`: `_sm`, `_si_001`, `MOESM1_ESM`, `-sup-0001`, `mmc1`) and its DOI is already filed | added as `supporting-information` of that paper |
| sidecar `{"supplement_of": "<library id>", "doi": "<the article's DOI>"}`, or `review resolve <id> --supplement-of <library id>` | added as `supporting-information` of that paper |
| no DOI, unconfirmed DOI, or text extraction failed | `review/`, never deleted |
| a long document (see below) under a confirmed DOI that is not its own | `review/` (`page_count_mismatch` or `doi_only_on_citation_page`) |

The citation record (`record.json` → `csl`) comes only from the DOI registry, through doi.org
content negotiation, which covers Crossref and DataCite. It is kept tidy for citing: CSL's own type names
(`article-journal`, not Crossref's `journal-article`), titles without markup or HTML entities (`<i>ab initio</i>` and
`&amp;` become "ab initio" and "&"), no empty values or nameless editors, and the article number as the page when there
is no page range. The index reads every record the same way, so an older library is brought in line when `serve`
starts or `paperbank reindex` runs. Other identifiers fall back as follows:
- arXiv ids resolve with the `[manubot]` extra;
- otherwise a Crossref title query, confirmed against the page text.

Publisher cover pages (IOP, Taylor & Francis) list other papers under "You may also like", "Related
content" or "Recent citations". Ingest reads pages 1–2 cut at that heading (`related_block_patterns` in the
policy), so neither a DOI nor a title from that box can resolve or confirm a paper; DOIs right after the cover
page's own "To cite this article:" line (`cite_line_patterns`) are tried first.

A software manual, thesis or report prints the DOI and title of the paper it asks readers to cite, so the registry
confirms that paper's record for it. A PDF of at least `long_document_pages` pages (policy, default 100) goes to
`review/` instead of being filed when either holds:
- it has more than `registry_pages_ratio_max` (default 3) times the pages of the registry record (`page` range or
  `number-of-pages`): `page_count_mismatch`;
- every page that carries the record's DOI also says how to cite it (`cite_page_patterns`, e.g. "how to cite",
  "must be cited"): `doi_only_on_citation_page`.

This check runs before the duplicate check, so such a PDF never replaces or is deleted as a copy of the paper it
cites. A DOI given with `review resolve --doi` skips it.

### Documents without a DOI

Ingest never files a PDF without a confirmed DOI. A document with no DOI of its own is filed from `review/` by
stating its metadata; it is filed at once, with its page text, index entry and by-name link:

```
paperbank review resolve <id> --no-doi --title "Multiwfn Manual" --author "Tian Lu" --year 2026 \
    --kind manual --version 2026.11.3 --url http://sobereva.com/multiwfn/
```

| flag | CSL-JSON |
|---|---|
| `--title` (required) | `title` |
| `--author` (repeat in order; omitted: no author) | `author`: `"Given Family"` or `"Family, Given"`; one word is a family name |
| `--year` (required) | `issued` |
| `--kind <any word>` | `thesis`, `report`, `book` keep that `type`; any other kind is `type` `document` with the kind as `genre` (`manual` → `Manual`, BibTeX `@manual`; `lecture` → `Lecture`); omitted: `document` |
| `--version` | `version` (a book's `edition`) |
| `--url`, `--publisher` | `URL`, `publisher` (a thesis's university) |

The record carries no `DOI`, its `resolution.method` is `stated-no-doi` and `resolution.review_reason` keeps the
review reason (for a reopened paper, the DOI it was filed under). Its id stays the sha256 of the PDF.

A paper filed under the wrong DOI is corrected in three steps; its id stays the sha256 of the PDF:

```
paperbank review reopen <library id>                 # back to review/: record, by-name link and index entry go
paperbank review resolve <id> --doi <correct doi>    # requeue with the right DOI
paperbank ingest --analyse                           # refile, and redo the analysis made under the wrong title
```

When the document has no DOI of its own, the second step is `review resolve <id> --no-doi ...` (above) and no
ingest is needed.
