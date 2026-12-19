From your own machine, with no VS Code and no ssh config, install paperbank there (it needs only Python 3.10 and
jsonschema) and run:

```
paperbank connect <user>@<ssh-host>
```

It starts or finds `paperbank serve` on the host over ssh, forwards its port to this machine, opens the reader in this
machine's browser and keeps the forward until Ctrl-C. When the forward drops (laptop asleep, network change), run it
again. It is folio's `folio connect`.

`paperbank open [<id>] [--page N]` opens the reader (at that paper) in your browser when paperbank runs on a machine you reach through VS
Code (Remote-SSH or a tunnel), from any shell on it, and checks that the page loaded. It is folio's `folio open`
mechanism:

- `serve` starts in the background if it is not running.
- The server opens a fresh loopback port for this open (`POST /api/open-port`), because a forward VS Code already
  holds for a port is often dead: it accepts and relays nothing.
- paperbank asks VS Code through its command-line socket (`POST /` with `{"type": "openExternal", "uris": [URL]}`;
  only `200 OK` counts), which forwards the port and opens the page on your machine. The socket in
  `VSCODE_IPC_HOOK_CLI` is asked first, then every `vscode-ipc-*.sock` in its folder and in `$XDG_RUNTIME_DIR`,
  newest first; dead sockets are passed over and the first answer decides. Each answer is waited for at most 5 s.
- The browser's page load on that port is waited for (6 s), then on a second fresh port (4 s).

Answers: `"loaded": true` with the URL; `no_vscode_window` (no VS Code accepted: open the printed address yourself);
`not_loaded` (VS Code accepted but no browser loaded the page: the refusal gives the `ssh -L` line). Over ssh, when
VS Code does not open it, `folio opener` is asked as below.

In a plain ssh terminal (no `VSCODE_IPC_HOOK_CLI`, `TERM_PROGRAM` not `vscode`) VS Code is not asked. paperbank
asks `folio opener` on your machine at once, through the session's return channel (`~/.folio/opener.json` on this
machine holds its port and secret, shared with folio and tabula), to open `http://localhost:8890/...`. Answered: the
envelope says `"opened": "through your ssh session"`. Not answered: refusal `no_session_opener`, whose fix is the
one-time setup on your machine: run `folio opener setup <ssh-host>` once, keep `folio opener` running, and give the
host's block of `~/.ssh/config` `LocalForward 8890 127.0.0.1:8890` and the `RemoteForward <port> 127.0.0.1:4329` it
prints, then reconnect. The refusal says which of three things failed: this machine has no `~/.folio/opener.json`;
nothing listens on the channel port (the session carries no `RemoteForward`); or the port listens and `folio opener`
does not answer (it is not running on your machine, or another ssh session holds that port). Its `links` open the
page by hand meanwhile.

Run by a person in a terminal (stdout is a tty), `open` and `request open` print what tabula prints instead of the
envelope: each address alone on its own line, ready to click, then one line on what happened, and on a refusal why and
the setup lines. Pipes and agents get the JSON envelope.
