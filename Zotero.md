paperbank reads a Zotero library and writes one, so moving either way keeps your papers, highlights, comments, drawings and notes.

## Import from Zotero

In the app: **Settings, Zotero, Import from Zotero**. Leave the folder empty for `~/Zotero`, or give Zotero's data directory (Zotero, Settings, Advanced, Files and Folders). A progress bar follows it: reading the Zotero library, filing papers, placing marks and notes.

From a shell or an agent:

```
paperbank zotero import [--from ~/Zotero] [--linked-base <Zotero's base directory for linked files>]
```

| Zotero | paperbank |
|---|---|
| A PDF attachment (stored, or linked by an absolute path) | A paper, filed as a dropped PDF is; its Zotero DOI is tried first, with the title check |
| An item whose PDF shows no DOI that can be confirmed | Filed under its Zotero title, authors, editors, year, type and publisher, with no DOI |
| Highlight, underline | The same mark on the same words, with its colour, comment and tags |
| Sticky note | A pinned comment at the same spot |
| Image (area) | An area note |
| Ink | Pen strokes |
| Text | Words on the page |
| An item's own notes | Comments pinned at the top left of page 1 |
| Annotations Zotero read from the PDF file | Left out: the PDF shows them already |
| Items in Zotero's trash | Left out |

Zotero is only read: its database is copied and the copy is read, so Zotero may stay open. Importing again adds nothing twice. Imported papers are not analysed; run `paperbank analyse --pending` for that.

## Export to Zotero

In the app: **Settings, Zotero, Export library**, then **Download zip**. From a shell or an agent:

```
paperbank zotero export --out paperbank-for-zotero.zip [<id>...]   # all papers when no id is given
```

Unzip it, then in Zotero choose **File, Import...**, pick `paperbank.ris`, and choose **Copy files to the Zotero storage folder**. Each paper arrives with its record from the DOI registry, its PDF with every mark written in as a standard PDF annotation (Zotero shows them on the page), and each comment, area and thread as a Zotero note with its page and quote.

## For agents

The MCP tools `zotero_import` (`folder`) and `zotero_export` (`out`, `ids`) do the same. Settings, Zotero, Ask your agent has a prompt for each, ready to copy.

What it must do: [spec/app/zotero.md](https://github.com/pakaLFZ/paperbank/blob/main/spec/app/zotero.md).
