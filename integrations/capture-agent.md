# Desktop capture agent

`rdownloader-capture` is a separate, per-user desktop program. It catches links where they appear
— Click'n'Load buttons, the clipboard, a double-clicked `.nzb` file — and hands them to the
service's LinkGrabber.

It is optional. The service works fine without it; you just paste links yourself.

**It is a desktop program.** The Docker image does not contain it. On a NAS or a server, use the
[browser extension](browser-extension) instead, or run the agent on your desktop pointed at the
remote service.

## Pairing

![Settings → Desktop client: pairing a native capture agent by name, with no agent paired yet](images/screenshots/25-settings-desktop.png)

The agent needs a **capture token**, issued in the web interface under **Settings → Desktop
client** (or during the [setup wizard](first-run)). It is shown exactly once.

```bash
rdownloader-capture configure --token-stdin
```

`--token-stdin` reads the token from standard input and is **the documented way**: an argument is
readable by every local user through `ps` or the task manager, and a shell writes it to its
history besides. `--token <TOKEN>` still works and is what the pairing card's copyable command
uses, but prefer the former where you can.

For a remote service, name it too:

```bash
rdownloader-capture configure --service https://nas.example --token-stdin
```

**A non-loopback address must be `https`.** The capture token is a long-lived bearer credential
that rides on every poll and for the whole life of the event stream, so pairing over plain HTTP to
another machine is refused unless you pass `--allow-insecure-service` and accept that. A pairing
made before this rule existed keeps working, and the agent names the address in a warning on every
start until it is paired again over `https`.

The token is stored in the operating-system keyring, with a user-private `0600` file fallback on
Unix, and a successful pairing leaves no older copy of the token behind. The service address goes
into `capture.json` in the per-user configuration directory, written atomically.

**A capture token is not an API token.** It may push links into the LinkGrabber and read one
narrow event stream — nothing else. It cannot read download paths, change settings, or reach the
MCP endpoint, and it cannot be minted as an API token. See
[Accounts, sessions and permissions](accounts-sessions-and-permissions).

## Running it

```bash
rdownloader-capture run
```

Or let it start at login:

```bash
rdownloader-capture autostart install
```

`autostart remove` disables future login starts without stopping the process that is running.
Linux uses systemd user units, macOS LaunchAgents, Windows a windowless per-user launcher.

The portable launchers (`start-rdownloader.sh`, `.bat`, `.command`) start the agent alongside the
service; pass `capture` to start only the agent.

### With Homebrew

Installed through [Homebrew](installation#homebrew-and-scoop), the agent's
login start is a formula of its own — Homebrew gives each formula one service, and the
`rdownloader` formula's is the service:

```bash
brew install degoya/rdownloader/rdownloader-capture
rdownloader-capture configure --token-stdin
brew services start rdownloader-capture
```

It runs the `rdownloader-capture` of the `rdownloader` formula, so `brew upgrade` keeps it
current. On macOS it is a LaunchAgent in your login session, so the tray icon appears; the tray's
**Quit** stays quit until the next login or `brew services restart rdownloader-capture`, while a
failure restarts it. The log is `$(brew --prefix)/var/log/rdownloader-capture.log`. Use this
instead of `rdownloader-capture autostart install`, which would register the path of the
installed version and start a second agent that finds port 9666 taken.

## What it captures

### Click'n'Load 2

The agent serves a JDownloader-compatible Click'n'Load endpoint on **`127.0.0.1:9666`** and
**`[::1]:9666`**, loopback only. A site's "Click'n'Load" button therefore works exactly as it
would with JDownloader running.

If port 9666 is already taken — a second capture agent from autostart, or JDownloader itself —
the agent reports it and exits with code `11`. There is nothing to fix beyond deciding which
program should have the port. A bind that only half succeeded, one address out of two, is reported
rather than counted as success.

**Loopback is not a boundary against a browser**: every page open in your browser can reach
`127.0.0.1:9666`. So the port decides per route who may call it.

- The JDownloader-compatible `/flash*` routes keep the permissive cross-origin headers, as a named
  exception — a hoster's page calls them from its own origin, and those pages are the whole point
  of the mechanism.
- rDownloader's own NZB route carries no cross-origin headers at all and refuses any request that
  arrives with an `Origin` or a `Referer`. Its only caller is the agent's own `open` subcommand,
  which sends neither.
- A refusal answers with a **stable code** — not with prose, and not with the detail, which stays
  in the log. The answer never says why a payload failed to decrypt, because that would
  be an oracle against the key.
- Each route carries its own size limit, enforced **before** the body is decoded rather than after.
- There is no Flash cross-domain policy file, and preflights are registered per route instead of
  being answered for every path that does not exist.

### The clipboard

HTTP(S) links copied to the clipboard are picked up and offered to the LinkGrabber. Enabled by
default; `--clipboard=false` turns it off.

The native clipboard is used on Windows, macOS, X11 and supported Wayland compositors. A pure
Wayland session needs the data-control protocol; where the compositor does not provide it,
Click'n'Load keeps working and the limitation is written to the capture log.

### `.nzb` files

```bash
rdownloader-capture association install
```

Double-clicking an `.nzb` file then imports it. The command also adds an **"Import into
rDownloader"** entry to the right-click menu, regardless of which application is the default
handler:

- **Windows 11** — a classic verb, so it appears under **Show more options** (<kbd>Shift</kbd> +
  <kbd>F10</kbd>) rather than at the top level. Top-level placement needs a signed
  `IExplorerCommand` handler, which is out of scope.
- **Linux** — the `.nzb` MIME handler is installed through the freedesktop tools and appears in
  file managers' **Open With** list.
- **macOS** — there is no Finder context-menu item. Use **Open With** and pick
  `rDownloader Capture.app`, which ships in the macOS archive and must stay next to
  `rdownloader-capture`.

`association remove` undoes it.

## `rdownloader://` links

The agent can register as the handler for `rdownloader://` addresses, so a page or a script can
hand links over with one click:

```bash
rdownloader-capture scheme install     # Windows and Linux
rdownloader-capture scheme remove
```

Two forms are accepted:

| Address | Does |
| --- | --- |
| `rdownloader://add?url=<link>` | Adds one link. Repeatable; magnets allowed. `urls=` takes a newline-separated list. |
| `rdownloader://open?path=<absolute path>` | Imports a local `.nzb` |

Everything else is refused, and that refusal is the design. A scheme handler is reachable from any
web page, so the parser is an **allowlist**:

- no `file:`, `javascript:` or `data:` links,
- no relative paths, no `..` and no network share,
- **no `.torrent`** — the import path uploads the content as an NZB, so such an address parsed
  cleanly and then broke. It is refused up front until there is a torrent import with its own
  acceptance,
- at most 50 links and 8,192 characters.

What it accepts goes into the same LinkGrabber review the clipboard and the file association use.
No new way into the service is opened.

**macOS is not supported.** A URL scheme there is claimed through `CFBundleURLTypes` in an
application bundle, which a bare executable cannot do. `scheme install` says so rather than
appearing to succeed.

## What it does not do

**It does not answer widget captchas.** Turnstile refuses an embedded browser window, so the agent
opens none for reCAPTCHA, hCaptcha or Turnstile. Answering one by hand goes through the
[browser extension](browser-extension), in the browser you already use.

## Tray icon and notifications

On **Windows and macOS**, `run` shows a tray or menu-bar icon with the paired service, a status
item, **Open rDownloader** and **Quit**. The icon carries a badge while work is going on, and
"Open" is enabled only when there is something to open. On macOS the agent stays out of the Dock.
An icon that cannot be created — in a remote session, for instance — is logged as a warning and the
agent keeps running headless.

`--no-tray` (or `RDOWNLOADER_NO_TRAY=1`) forces headless mode.

**Linux is always headless**: no StatusNotifier/GTK stack is linked in, deliberately. The systemd
user unit from `autostart install` provides the status instead.

### Desktop notifications

The agent raises a native desktop notification when links arrive in the LinkGrabber, one per
import — so a handoff is visible without a browser tab open.

It reads a **capture-scoped event stream** carrying the intake event and, stripped to a bare count,
the captcha signal — and nothing else, so the token cannot see download paths or credential
changes.

**That stream resumes.** The agent names the last event it saw when it reconnects, and is handed
what it missed through the same filter the live stream uses, so an import that arrived while the
agent was disconnected is still announced. When the outage was long enough that the service no
longer has those events buffered, the agent is told so rather than left to assume it saw
everything.

Linux uses the freedesktop D-Bus interface, which needs no GTK and leaves the headless decision
intact. On Windows the sender is registered by `association install`, without which the toast
would arrive attributed to PowerShell. A desktop with no notification daemon is a log warning and
nothing more.

`--no-notifications` (or `RDOWNLOADER_NO_NOTIFICATIONS=1`) turns it off.

The agent's text — tray menu and notifications — is **English only**; it carries no translation
catalogue.

## Commands and flags

| Command | Does |
| --- | --- |
| `run` | Run the agent |
| `configure --service URL --token-stdin` | Pair with a service |
| `open <PATH>` | Import an NZB via the file association |
| `handle <URL>` | Handle one `rdownloader://` address |
| `scheme install` / `remove` | URL-scheme handler registration |
| `association install` / `remove` | `.nzb` file association |
| `autostart install` / `remove` | Start at login |

Flags for `run`: `--service` (`RDOWNLOADER_SERVICE`), `--token` (`RDOWNLOADER_CAPTURE_TOKEN`),
`--cnl-listen` (repeatable, defaulting to `127.0.0.1:9666` and `[::1]:9666`), `--clipboard`,
`--no-notifications` (`RDOWNLOADER_NO_NOTIFICATIONS`), `--no-tray` (`RDOWNLOADER_NO_TRAY`).

Flags for `configure`: `--service`, `--token`, `--token-stdin`, `--allow-insecure-service`.

### Exit codes

| Code | Meaning |
| --- | --- |
| `0` | Fine |
| `10` | Not paired yet |
| `11` | Click'n'Load port busy — another agent, or JDownloader |
| `1` | A real failure |

`10` and `11` are reported by the portable launchers as outcomes, not as a failed start.

## Related pages

- [Browser extension](browser-extension) — the alternative for NAS and Docker
- [The LinkGrabber](linkgrabber) — where everything it captures lands
- [First run](first-run) — issuing the pairing token
- [Accounts, sessions and permissions](accounts-sessions-and-permissions)
