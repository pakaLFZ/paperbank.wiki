An agent in a shell uses the same commands. It reads what you have open, shows you a place, answers your notes and moves the desktop app:

```bash
paperbank viewing                         # the paper, page and words you have open
paperbank invite 3fa9c1 'a sentence'      # a notification; Show me scrolls there
paperbank notes reply <note id> 'text'    # an answer in the note's thread, shown at once
paperbank open 3fa9c1 --page 4            # the desktop app goes there, else your browser opens
paperbank mcp                             # the same as MCP tools on stdin/stdout; from elsewhere: ssh <host> paperbank mcp
```

An agent starts at [AGENTS.md](https://github.com/pakaLFZ/paperbank/blob/main/AGENTS.md) and the skill [skills/paperbank/SKILL.md](https://github.com/pakaLFZ/paperbank/blob/main/skills/paperbank/SKILL.md).

The user's Zotero library comes in with `paperbank zotero import`, and goes out with `paperbank zotero export --out FILE.zip`; as MCP tools, `zotero_import` and `zotero_export`. See [Zotero](Zotero).
