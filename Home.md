# paperbank manual

This wiki is the full manual: what each form does, every command, the data layout and what ingest decides. A person or an agent given this wiki and `--help` can run paperbank on their own papers.

The same library comes in three forms, built from one source:

| Form | For | Start with |
|---|---|---|
| **A desktop app** (Windows, macOS) | Reading libraries on ssh hosts and on your own computer in one window, and copying papers between them | [The desktop app](Desktop-App) |
| **A Python package and command line** | Running a library on a server or a laptop: ingest, search, read, cite, analyse; and the reader in a browser | [The Python package](Install-and-Configure) |
| **Tools for AI agents** | Every action as a CLI verb with one JSON answer, and as MCP tools | [For AI agents](For-AI-Agents) |

What a paper, a note or a citation is, is the same in all three, because the app and the browser show the same web app and talk to the same server.

## Pages

| Page | What it covers |
|---|---|
| [Desktop app](Desktop-App) | Devices (ssh hosts and folders), copying and syncing papers, `connection.json`, building the app |
| [Install and configure](Install-and-Configure) | Installing the Python package, the config file and its keys |
| [For AI agents](For-AI-Agents) | The commands an agent uses in a shell, and `paperbank mcp` |
| [Data root](Data-Root) | The folders of a library and the upload contract for `inbox/` |
| [Ingest](Ingest) | What ingest decides for each PDF, the citation record, documents without a DOI, fixing a wrong DOI |
| [Commands](Commands) | Every command and the JSON envelope |
| [Reader](Reader) | The Library, the reader and the Notes page; marks, comments, keys, Settings |
| [Zotero](Zotero) | Import a Zotero library (and Mendeley, through Zotero) with its marks and notes; export papers for Zotero |
| [OpenAlex and requests](OpenAlex-and-Requests) | Searching outside the library, and keeping lists of papers to fetch |
| [Opening from a remote machine](Opening-From-a-Remote-Machine) | `paperbank connect`, `paperbank open` through VS Code or your ssh session |
| [Analysis](Analysis) | The per-paper analysis and how code verifies it |
| [Architecture and specs](Architecture-and-Specs) | The components, and the spec files every behaviour is written in |
| [Publishing](Publishing) | Building and publishing the package |

The repository's [README](https://github.com/pakaLFZ/paperbank/blob/main/README.md) is the product overview; agents start at [AGENTS.md](https://github.com/pakaLFZ/paperbank/blob/main/AGENTS.md) and the skill [skills/paperbank/SKILL.md](https://github.com/pakaLFZ/paperbank/blob/main/skills/paperbank/SKILL.md).
