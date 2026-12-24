`paperbank` with no command opens the reader in your browser (through VS Code or your ssh session, as `paperbank open` does). It is a
web app served by `paperbank serve` on 127.0.0.1, with three places:

| place | what it does |
|---|---|
| Library (`/`) | one search over titles, authors and abstracts, and over the full text with the page of each hit; with no search, every paper, last read or annotated first. Pointing at a paper shows delete, rename and cite at the row's right end: delete asks first (and offers to delete the paper's notes too) and moves the paper's folder to `<root>/trash/<id>/`; rename edits the full title in place, kept in `notes.db` (an empty title brings back the registry's); cite shows the formatted reference and copies it, BibTeX or RIS |
| Reader (`/read/<id>?page=N&note=<note id>&find=<words>`) | the PDF (pdf.js), one page or two side by side, its contents, find in the paper, the citation (top row), and the marks below; reopens at the page last read |
| Notes (`/notes?q=<words>`) | every note as a card: an area's picture or the commented words under their marker colour, the comment, the tags and the reference (`Peksa et al. 2015, p. 4`); one search over quotes, comments, replies, tags and references; filters by colour, tag, commented, deleted |

Marks, each kept in `<root>/notes/notes.db` (never in the PDF, whose bytes are its id):

| tool | key | makes |
|---|---|---|
| (the plain cursor) | V, Esc | select words: a bar offers a colour (highlight), underline, comment (C), copy with reference; click a mark to select it |
| Highlight, Underline | H, U | every selection becomes that mark at once |
| Draw | P | pen strokes; strokes within 1.4 s are one note, with a picture of the area |
| Erase | E | press or drag over a mark to remove it; on a drawing, only the stroke under it |
| Mark an area | R | a box over a figure, an equation or a table; its picture is kept and the comment box opens |
| Write on the page | T | words in the marker colour, drawn on the page itself |
| Pin a comment | N | a comment at a spot |

Highlights, underlines, drawings and words on the page are marks on the page; areas, commented words and pinned
comments are notes, and only notes are listed in the notes panel and on the Notes page. The eye button hides every mark.
Every write shows at once and reaches the server after: a new mark, its comment box, a sent comment, a delete.

A comment is Markdown with LaTeX (`$E_\mathrm{ads}$`, `$$...$$`), previewed as it is typed: away from the cursor's line
the marks fold away, math is typeset and images show. Enter sends, Shift+Enter starts a new line, Esc leaves the mark
without one, and a click elsewhere keeps what was typed. `@` searches the library and links a paper
(`[@Alpha 2020](/read/<id>)`, opened in the reader with a click). Files are attached with the paperclip, by pasting or
by dropping them; each is kept once under its sha256 in `<root>/notes/files/` and images show in place. An opened note saves its comment as it is edited and holds a thread of replies, the reader's and
agents'. Colours are plain; the last ones picked come first, and any other comes from the picker. Hovering a link in
the paper (a citation, a figure, an equation) shows where it leads; following one leaves a Back button. Download gives
the PDF with the marks written in as standard PDF annotations (Highlight, Underline, Ink, FreeText, Square, Text, each
with its comment and thread), the notes as Markdown, or the original. Ctrl+F finds in the paper, Ctrl+wheel and
Ctrl+=/- zoom, Ctrl+0 fits the width, `/` focuses a search field. A paper opens on a picture of its page at once, and a
zoom scales what is on screen in the same frame and sharpens it once the gesture stops; with the `[pymupdf]` extra,
`serve` keeps a picture of every page under `<root>/cache/pages/` and draws page 1 of every paper in the background.

PDFs dropped on the Library page, files or whole folders, are uploaded (one row each under the dropped file name, a
grey fill showing the upload), written into `inbox/` and filed by `paperbank ingest`; the papers added are then analysed.
A dropped PDF whose DOI is not found is filed without one, titled by its PDF title or its file name. The gear at the top row's right end opens Settings (with a switch for centring pages after a zoom out), where the citation format of the Cite menu is chosen among 19 styles (Harvard, APA,
Chicago, MLA, IEEE, Vancouver, AMA, Nature, Science, Cell, ACS, RSC, Angewandte, APS, AIP, Elsevier, Springer), each
shown on one built-in paper ("Attention is all you need", Vaswani et al. 2017); `paperbank cite --as text --style <key>` takes the same keys (`src/paperbank/citestyles.py`).

The Topics page shows the library as a mind map, an outline or folders. Papers are sorted by topic automatically, and the map is
edited where it stands: point at a folder or a paper for its menu button (or right-click it) to rename (F2), move or remove it or
to make a folder inside; drag it onto a folder, or onto Library; New folder stands beside Fit. Every edit offers Undo, and Ctrl+Z
takes edits back one after another. Changing an automatic folder makes it your own; the rest stays automatic. Removing a folder
deletes no paper: its papers go to the folder above, and from a top folder back to the automatic sorting. A row of the Library
offers File in a folder. An agent does the same with `paperbank folder` ([For AI agents](For-AI-Agents)).

Links, beside Map, is a page of its own: every paper that cites another of your papers, or is cited by one, as a living graph. Links
are found without the network, in the reference lists filed with the papers and in the papers' own text. Papers that link among
themselves are coloured and named as clusters. Click a paper for what it cites and what cites it; double-click opens it; drag it and
it stays where you put it. The wheel zooms, a right-drag or Space and a left-drag pans; on a trackpad two fingers pan and a pinch
zooms. The sliders button holds the options: arrows, curved lines, order by year, size by citations, orphans (papers without links),
colour by clusters or folders, link length, longest link and the other forces.

A paper's panel joins it to another by hand (Link to...), and each link's menu labels it, removes it or shows the page that cites it;
every edit offers Undo. Under the links, and by the button in the top right corner when no paper is selected, stands Not in your
library: the works your papers cite most that you do not hold. Each opens at its publisher; save the PDF, press Add paper, and it
joins the map.

Agents read and answer notes from the command line; the reader shows their replies at once:

```
paperbank notes search ['words'] [--paper ID] [--tag T] [--color #rrggbb] [--kind K] [--commented] [--deleted]
paperbank notes show <note id>                   # the note, its reference and its thread
paperbank notes reply <note id> 'text' [--as A]  # a reply in the thread (A defaults to agent; 'user' is the reader)
paperbank notes watch [--once] [--after SEQ]     # one JSON line per thing the reader did: note, edit, message, delete
paperbank notes export <paper id>                # the paper's notes as Markdown, each quote with its reference
paperbank notes highlight <paper id> 'sentence' ['sentence'...] [--page N] [--color #rrggbb] [--comment 'why'] [--tag T] [--as A]
paperbank viewing                                   # the paper and page open in the reader, and the words selected there
paperbank invite <paper id> ['sentence'] [--page N] [--text 'why'] [--as NAME] [--wait] [--timeout S]
paperbank invitations [--pending]
                                                 # highlight each sentence, copied from paperbank read, where it stands in the PDF
```

The web app's source is `web/` (React, pdf.js, CodeMirror); `cd web && pnpm install && pnpm build` writes it into
`src/paperbank/web`, which the package ships, so running paperbank needs no Node.
