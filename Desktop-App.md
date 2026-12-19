The app is the reader in its own window. Its title row is the page's own top row, with the minimise, maximise and close buttons in it. A device picker in that row chooses which library the window shows:

| Device | What it is |
|---|---|
| **An ssh host** | A library on a server. The app starts or finds `paperbank serve` there and forwards it here with your own `ssh` and key |
| **A folder on this computer** | A library on this computer (`~/Documents/paperbank` by default), served by a pip-installed paperbank |

Devices are added, edited and removed in Settings, Devices; there can be any number. A paper copies from one device to another whole, with its notes, from its row in the Library, and Sync copies every paper one library lacks, one way or both; nothing is ingested or analysed again. Agents on the host move the window with `paperbank open <id> --page N`, and `paperbank://read/<id>?page=N` links open it at a place.

![The desktop app on Windows: the Library of a library on an ssh host, with the device picker in the title row](https://github.com/pakaLFZ/paperbank/raw/main/docs/images/home.png)

Download it from [Releases](https://github.com/pakaLFZ/paperbank/releases/latest), or build it from a checkout, with Node, pnpm, stable Rust and the platform's [Tauri prerequisites](https://v2.tauri.app/start/prerequisites/):

```sh
cd web
pnpm install --frozen-lockfile
pnpm desktop:build        # a portable binary: src-tauri/target/release/paperbank(.exe)
pnpm desktop:bundle       # or an installer for this platform
```

The devices are kept in `connection.json` in the app's config folder (`%APPDATA%/org.paperbank.desktop/` on Windows, `~/Library/Application Support/org.paperbank.desktop/` on macOS), written by Settings:

```json
{
  "devices": [
    {"id": "cloud", "name": "Cloud", "kind": "ssh", "host": "cluster.example.org", "user": "me", "key": "~/.ssh/id_ed25519"},
    {"id": "local", "name": "This device", "kind": "local", "root": "~/Documents/paperbank", "paperbank": "paperbank"}
  ]
}
```

A file in the older form `{"cloud": {...}, "local": {...}}` is read as these two devices. An ssh host needs paperbank on the login shell's `PATH` and its host key in `~/.ssh/known_hosts` (the app's setup guide can add it); a folder on this computer needs nothing: the app sets up its own paperbank on first launch.

- What it must do: [spec/app/desktop.md](https://github.com/pakaLFZ/paperbank/blob/main/spec/app/desktop.md), [spec/app/settings.md](https://github.com/pakaLFZ/paperbank/blob/main/spec/app/settings.md).

### Nothing else to install

A folder on this computer whose paperbank program is left at `paperbank` runs the app's own paperbank. On first launch the app downloads `uv` (a Python installer) into its own folder, makes a Python 3.12 environment there and installs `paperbank[pymupdf,cite]` from the GitHub source of its own version: about 20 seconds and 360 MB, once. When the app is updated, its paperbank follows at the next launch. Nothing outside the app's folder is touched. To use a paperbank you installed yourself, give that program's full path in Settings, Devices.

### The host's paperbank updates itself

When the paperbank on an ssh host is older than the app's pages need, the app updates it before showing the library ("updating paperbank"): a git checkout installed with `pip install <dir>` is fast-forwarded to GitHub's main and installed again, an editable install is left alone, anything else is upgraded from GitHub; then the host's reader is restarted. A checkout with commits GitHub lacks is refused, never reset. `paperbank update --restart` on the host does the same by hand.
