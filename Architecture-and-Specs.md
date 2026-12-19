## How it is built

| Component | What it owns |
|---|---|
| **core** (`src/paperbank`: `doi`, `match`, `csl`, `query`, `policy`, `analyse/verify` ...) | Values in, values out: no paths, network or printing |
| **library** (`store`, `ingest`, `index`, `resolver`, `transfer`, `portable`) | The data root: filing, the index, bundles between libraries, what differs on Windows |
| **server** (`serve`, `notes/`) | The reader's HTTP routes, notes, the event stream, agents' attention |
| **CLI and MCP** (`cli/`) | One JSON envelope per command; `paperbank mcp` |
| **reader** (`web/`) | The web app (React, pdf.js), built into `src/paperbank/web` |
| **desktop shell** (`src-tauri/`) | Tauri v2: the window, the ssh forward, the local server, deep links |

## Specifications

Every behaviour is written down as the user asked for it, one topic a file, in [spec/](https://github.com/pakaLFZ/paperbank/blob/main/spec/README.md): the demand in the user's words, what a person sees, the designs that were rejected, and the tests that hold it. Code follows the spec.

| Folder | Covers |
|---|---|
| [spec/reader/](https://github.com/pakaLFZ/paperbank/blob/main/spec/README.md) | The panels, marks and comments, rendering and zoom, page numbers, links, agent highlights and attention |
| [spec/library/](https://github.com/pakaLFZ/paperbank/blob/main/spec/README.md) | The Library's layout, paper actions, topics and pins, search, drop to add |
| [spec/comments/](https://github.com/pakaLFZ/paperbank/blob/main/spec/README.md) | Mentions and attachments in comments |
| [spec/app/](https://github.com/pakaLFZ/paperbank/blob/main/spec/README.md) | The desktop app, opening pages from a remote machine, Settings |
