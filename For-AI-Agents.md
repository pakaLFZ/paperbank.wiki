An agent in a shell uses the same commands. It reads what you have open, shows you a place, answers your notes and moves the desktop app:

```bash
paperbank viewing                         # the paper, page and words you have open
paperbank invite 3fa9c1 'a sentence'      # a notification; Show me scrolls there
paperbank notes reply <note id> 'text'    # an answer in the note's thread, shown at once
paperbank open 3fa9c1 --page 4            # the desktop app goes there, else your browser opens
paperbank mcp                             # the same as MCP tools on stdin/stdout; from elsewhere: ssh <host> paperbank mcp
```

An agent starts at [AGENTS.md](https://github.com/pakaLFZ/paperbank/blob/main/AGENTS.md) and the skill [skills/paperbank/SKILL.md](https://github.com/pakaLFZ/paperbank/blob/main/skills/paperbank/SKILL.md).

## Classify the library

The Topics page (the mind map) sorts papers into folders automatically. Folders made by the user or an agent come first; papers filed nowhere stay automatic, and filing one moves nothing else. An open page follows each change.

```bash
paperbank folder list                                  # hand-made folders, and the papers filed nowhere yet
paperbank folder file 'Batteries/Cathodes' 3fa9c1      # made as needed; levels are joined by /
paperbank folder apply @tree.json                      # many at once: {"Batteries": {"Cathodes": ["3fa9c1"]}, "Reviews": ["77be02"]}
paperbank folder make 'Batteries/Anodes'               # an empty folder
paperbank folder rename 'Batteries' 'Energy/Batteries'
paperbank folder remove 'Batteries/Anodes'             # its papers go to the folder above, from the top back to automatic
paperbank folder unfile 3fa9c1                         # back to the automatic sorting
```

`apply` files the whole tree or, when an id is wrong, nothing. `--replace` drops every earlier filing first. As MCP tools: `folder_list`, `folder_file`, `folder_apply`.

The user's Zotero library comes in with `paperbank zotero import`, and goes out with `paperbank zotero export --out FILE.zip`; as MCP tools, `zotero_import` and `zotero_export`. See [Zotero](Zotero).
