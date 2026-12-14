# OpenMail

[![Latest release](https://img.shields.io/github/v/release/michael-berardi/openmail?style=flat-square&label=release)](https://github.com/michael-berardi/openmail/releases/latest)
[![License: MIT](https://img.shields.io/badge/license-MIT-green?style=flat-square)](LICENSE)
[![Go](https://img.shields.io/badge/single_binary-Go-00ADD8?style=flat-square&logo=go&logoColor=white)](#install)
[![MCP server](https://img.shields.io/badge/MCP-approval_gated-6d28d9?style=flat-square)](#mail-and-agents)

**Local IMAP mail in SQLite for people and agents — native Mac app, web UI, CLI, and approval-gated MCP.**

[Install](#install) · [Try it](#try-it) · [Mail and agents](#mail-and-agents) · [Privacy](#privacy)

A mail client for people who use both a browser and command-line tools, with scoped MCP access for agents. One Go binary stores IMAP mail in local SQLite and provides search, drafts, SMTP sending and a web app. MIT licensed.

## Install

**macOS and Linux, one line:**

```sh
curl -fsSL https://github.com/michael-berardi/openmail/releases/latest/download/install.sh | sh
```

The installer checks `SHA256SUMS`, puts the CLI in `~/.local/share/openmail/<version>` and adds an `openmail` shim in `~/.local/bin` (add that directory to your `PATH`). On macOS, use `sh -s -- --app` instead to also install the verified OpenMail.app in `~/Applications`.

**Windows, one line (PowerShell):**

```powershell
irm https://github.com/michael-berardi/openmail/releases/latest/download/install.ps1 | iex
```

The Windows installer verifies the same checksums, installs to `%LOCALAPPDATA%\OpenMail\<version>` and adds `openmail.cmd` to `%USERPROFILE%\.local\bin`. Both installers refuse to replace binaries or shims they did not install. Override `OPENMAIL_VERSION` or `OPENMAIL_RELEASE_BASE` to pin a version or use a mirror.

### Other download options

- **macOS app (Apple silicon and Intel):** download the signed, notarized [app zip from the latest release](https://github.com/michael-berardi/openmail/releases/latest), unzip it, and drag OpenMail to Applications.
- **Command line:** download and extract your platform's CLI archive from the [latest release](https://github.com/michael-berardi/openmail/releases/latest), then put `openmail` (`openmail.exe` on Windows) on your `PATH`.

CLI binaries are available for macOS (universal), Linux (arm64 or x86-64), and Windows (x86-64). Each release includes `SHA256SUMS`. Linux and Windows use `openmail serve`; there is no desktop app for those platforms.

### From source

From a source checkout, with Go 1.26.4 or newer and Make:

```sh
make install
```

This builds the CLI and installs it in `~/.local/bin`, creating that directory if needed. Add it to your `PATH`, or run `~/.local/bin/openmail`. SQLite is compiled in. Password storage uses the OS keychain; Linux needs a running Secret Service.

To build the macOS desktop app, also install Xcode command-line tools and `rsvg-convert` (from librsvg), then run `make install-app`. This installs into `~/Applications`; a local build is not notarized.

## Try it

Use a new, separate directory for fictional mail:

```sh
openmail demo --home ./demo-mail --no-open
```

Open the printed local URL yourself. The demo does not start the sync engine. Stop it with Ctrl-C. Never point the demo at an existing mail data directory: it can display existing accounts.

For your own mailbox:

```sh
openmail accounts add you@example.com
openmail serve
```

Account setup discovers IMAP/SMTP settings and checks the login. Provider policies may require app passwords or [OAuth configuration](docs/oauth.md). `serve` opens a browser by default; use `--no-open` to print the URL without opening one. See [Apple Mail migration](docs/apple-mail.md) to import accounts, rules, signatures and VIPs.

## Mail and agents

- Local full-text search, conversations, IMAP IDLE, incremental CONDSTORE sync and queued offline changes.
- Server-synced drafts, formatted composition, snooze, rules and an undo-send window.
- Remote images blocked by default; sanitized message HTML in a sandboxed frame.
- Themes, density, text size, keyboard shortcuts and a command palette.
- Scoped MCP over stdio and HTTP, send approval and an audit log. See [agent setup and policy](docs/agents.md).

```sh
openmail ls 'from:sender subject:"q3 plan" is:unread has:attachment after:7d in:inbox budget'
openmail mcp --scope write
```

| Commands | Purpose |
|---|---|
| `ls [query]`, `read <id>`, `thread <id>` | Read mail; each accepts `--json` |
| `send`, `reply <id>`, `forward <id>`, `drafts …` | Compose and send |
| `archive`, `trash`, `junk`, `flag`, `mark`, `move`, `snooze` | Organise |
| `accounts …`, `folders …`, `sync` | Manage accounts and syncing |
| `rules …`, `config …`, `tokens …`, `audit` | Configure and inspect |
| `doctor` | Check the database, keychain and account connections |

Data defaults to `~/Library/Application Support/OpenMail` on macOS, `$XDG_DATA_HOME/openmail` (or `~/.local/share/openmail`) on Linux, and `%APPDATA%\OpenMail` on Windows. Override it with `OPENMAIL_HOME`.

The web app defaults to `127.0.0.1:7777`, requires a token or authenticated cookie, checks Host headers and protects cookie-authenticated writes. Agent scopes are `read`, `write`, `send` and `admin`; agents cannot approve their own sends. Message content is untrusted input, even after filtering.

IMAP and SMTP only: no Exchange EWS/ActiveSync, POP, calendar, contacts app, S/MIME or PGP.

If OpenMail gave you fast local mail search or safer agent email access, starring the repo helps others find it. Rough edges → [open an issue](https://github.com/michael-berardi/openmail/issues).

## Updates

OpenMail tells you when a new release is out: the CLI after a command (`openmail update` installs it), the macOS app with an in-app prompt and Settings → Updates. Automatic installation is off until you turn it on. See [Updates](docs/updates.md).

## Privacy

- No telemetry, accounts or cloud service; mail stays on your machine.
- OpenMail connects only to your mail servers, sign-in and setup lookups, and images you allow.
- An update check is one anonymous request to GitHub, at most once a day; `OPENMAIL_NO_UPDATE_CHECK=1` turns it off.
- Mail, settings and a capped audit log stay local, with private file permissions.
- What is stored, what leaves the machine and how to delete all of it: [Privacy](PRIVACY.md).

## Development

```sh
make test  # go vet, race tests and isolated install regression test
make build # CLI in bin/openmail
```

The service layer is in `internal/core`; SQLite in `internal/store`; the API and embedded UI in `internal/web`; MCP in `internal/mcpserver`. See [Contributing](CONTRIBUTING.md), [Security](SECURITY.md) and [Privacy](PRIVACY.md).

---

**Works well with** [Carl](https://github.com/michael-berardi/carl) (agent bot gateway) · [Retex](https://github.com/michael-berardi/retex) (Markdown vault & MCP) · [Concept](https://github.com/michael-berardi/concept) (Markdown workspace) · [All projects →](https://github.com/michael-berardi)

Part of [Pareto Cybernetics](https://paretocybernetics.com/projects/openmail/): free, private, open-source tools for people and AI agents.
