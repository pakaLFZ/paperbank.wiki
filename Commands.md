```
paperbank ingest [--dry-run] [--analyse [--jobs 16]]   # --analyse: then `analyse --pending`
paperbank filter --query '{"author": "Kitagawa", "year": {"gte": 2015}, "tags": {"all": ["mof"]}}' --json id,title,year
paperbank search 'linker rotation barrier' [--in pages|meta|claims] [--where '<filter>'] [--limit 20]
paperbank search 'Al(HCOO)3' --exact            # trigram substring search for formulas and codes
paperbank read <id> --pages 1-5                 # ≤ 40 KB per call; follow "next" until null
paperbank show <id>
paperbank                                      # the reader in your browser: search, read, annotate, review notes
paperbank open [<id>] [--page N]               # the reader (at that paper) in your browser through VS Code or your ssh session
paperbank notes search|show|reply|watch|export|highlight # the reader's notes and threads (see The reader)
paperbank cite <id>... | --query '<filter>'  --as bibtex|ris|csl-json|text [--style harvard-cite-them-right]
paperbank refs <id>                             # references in the library, and papers citing it
paperbank tags list | add <id> <tag> | remove <id> <tag> | promote [--apply]
paperbank topics                                # the library as the Topics page shows it
paperbank folder list | make PATH | file PATH <id>... | unfile <id>... | rename PATH NEW | remove PATH | apply TREE [--replace]
                                                # your own topic folders (see For AI agents)
paperbank links list [<id>] | missing [<id>] [--limit N] | add <from> <to> [--label WHY] | remove <from> <to> | restore <from> <to>
paperbank links place <id> <x> <y> | free <id> | apply EDIT
                                                # which library papers cite each other, and links of your own (see For AI agents)
paperbank analyse <id>... | --pending | --stale | --parked  [--jobs 16]
paperbank review list | resolve <id> --doi <doi> | discard <id> --confirm | reopen <library id>
paperbank review resolve <id> --supplement-of <library id>   # file a review item as a supplement of that article
paperbank review resolve <id> --no-doi --title T [--author A ...] --year Y [--kind <kind>]
                         [--version V] [--url U] [--publisher P]   # file a document that has no DOI
paperbank link-si <si-id> <parent-id>
paperbank reindex [--full]
paperbank backup --to <dir>
paperbank zotero import [--from ~/Zotero] [--linked-base DIR]   # a Zotero library's PDFs, marks and notes (see Zotero)
paperbank zotero export --out FILE.zip [<id>...]                 # papers with their marks and notes, for Zotero
paperbank update [--restart]                                      # this paperbank to the newest on GitHub; --restart restarts the reader
paperbank doctor
paperbank serve [--port 8890] [--ensure]
paperbank schema analysis|record|envelope|query|policy
paperbank openalex search '<query>' ['<query>'...] [--per-query 25] [--year-from 2015] [--grep '<regex>']
paperbank openalex cites|refs|find <W-id | DOI | title>... [--limit 1000] [--grep '<regex>'] [--no-log]
paperbank request add <W-id | DOI | title>... --batch <name> [--reason '...'] [--note '...']
paperbank request list [--batch <name>] | open --batch <name> [--limit 50] | drop [<W-id | DOI>...] --batch <name>
```

An id is the sha256 or any unique prefix of at least 4 hex characters. `--json a,b` keeps only
those fields in list results. `--format pretty` indents.

Output:

```json
{"ok": true, "command": "filter", "data": {...}, "warnings": []}
{"ok": false, "command": "show", "error": {"code": "unknown_id", "missing": "...", "fix": "paperbank filter ..."}}
```

A refusal exits with status 2. Every refusal names what was missing and the command that supplies it.
