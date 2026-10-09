# Desktop capture agent

`rdownloader-capture` is a separate, per-user desktop program. It catches links where they appear
— Click'n'Load buttons, the clipboard, a double-clicked `.nzb` file — and hands them to the
service's LinkGrabber.

It is optional. The service works fine without it; you just paste links yourself.

**It is a desktop program.** The Docker image does not contain it. On a NAS or a server, use the
[browser extension](browser-extension) instead, or run the agent on your desktop pointed at the
remote service.

## Pairing

![Settings → Clients & API on its Desktop tab, beside Browser and API & MCP: pairing a native capture agent by name, with May pause the queue and Expires set to Never, and no agent paired yet](images/screenshots/25-settings-desktop.png)

The agent needs a **capture token**, issued in the web interface under **Settings → Clients & API →
Desktop** (or during the [setup wizard](first-run)). It is shown exactly once.
**Expires** sets how long it lasts — *Never*, the default, or 7, 30, 90 or 365 days; an expired
token is refused and stays listed until you revoke it.

```bash
rdownloader-capture configure --token-stdin
```

`--token-stdin` reads the token from standard input and is **the recommended way**: an argument is
readable by every local user through `ps` or the task manager and lands in the shell history.
`--token <TOKEN>` works too and is what the pairing card's copyable command uses.

For a remote service, name it too:

```bash
rdownloader-capture configure --service https://nas.example --token-stdin
```

**A non-loopback address must be `https`.** The capture token is a long-lived credential sent with
every request, so pairing over plain HTTP to another machine is refused unless you pass
`--allow-insecure-service`. An existing plain-HTTP pairing to another machine is named in a warning
on every start until it is paired again over `https`.

The token is stored in the operating-system keyring, with a user-private `0600` file fallback on
Unix. The service address goes into `capture.json` in the per-user configuration directory.

**A capture token is not an API token.** It may push links into the LinkGrabber, read one
narrow event stream and read and switch the agent's own settings (the clipboard pause and the
shortcuts below) — nothing else. It cannot read download paths, change any other setting, or
reach the MCP endpoint, and it cannot be minted as an API token. See
[Accounts, sessions and permissions](accounts-sessions-and-permissions).

**May pause the queue.** Tick this box on the pairing card to let the agent pause and start the
whole queue from its tray (see below). It is off unless you tick it, it is offered for the desktop
agent only, and it adds exactly that: pausing everything, for a while or until resumed, and
resuming it — no single download, no reordering, no reading the queue. To give an agent that is
already paired the right, pair it again with the box ticked; the list of paired connections shows
`capture:queue` beside the ones that have it.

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

Installed through [Homebrew](installation#homebrew-scoop-and-winget), the agent's
login start is a formula of its own:

```bash
brew install degoya/rdownloader/rdownloader-capture
rdownloader-capture configure --token-stdin
brew services start rdownloader-capture
```

It runs the `rdownloader-capture` of the `rdownloader` formula, so `brew upgrade` keeps it
current. On macOS it is a LaunchAgent in your login session, so the tray icon appears; the tray's
**Quit** stays quit until the next login or `brew services restart rdownloader-capture`, while a
failure restarts it. The log is `$(brew --prefix)/var/log/rdownloader-capture.log`. Use this
instead of `rdownloader-capture autostart install`, which would start a second agent that finds
port 9666 taken.

## Keeping it up to date

Where the agent runs beside rDownloader — the same folder, the installer, a Linux package — the
[service's update](updates) replaces both programs, and the agent restarts as the new
version by itself within half a minute. Nothing else to do.

An agent **installed without rDownloader** — the service on a NAS, in Docker or on another
computer — updates itself from 1.21 on:

- A minute after it starts, and then once a day, it asks for a newer version on the channel your
  rDownloader reads (stable when it cannot tell). It accepts only a release signed with
  rDownloader's update key, and never offers a version older than the one it runs.
- The tray menu then shows **Install update to 1.21.0**. Choose it, and the agent downloads its own
  archive, checks it against the signed release, replaces its program files and restarts as the
  new version. If the new version does not start within two minutes, the previous one is put back
  and runs again.
- Without a tray (Linux), or from a terminal: `rdownloader-capture update`. It checks, installs
  and says how it ended; `rdownloader-capture update --check` only says what is offered.
- An agent installed with Homebrew's `rdownloader-capture` formula is told to run
  `brew upgrade rdownloader-capture` instead.
- **Settings → System → Updates** in rDownloader shows when a connected agent offers itself an
  update.

To switch the agent's own check off, or back on:

```bash
rdownloader-capture update --auto-check off
```

rDownloader cannot make the agent install anything. It can only ask once the agent allows it —
`rdownloader-capture update --allow-remote on`, off by default — and the agent then installs only
the version it found itself.

## What it captures

### Click'n'Load 2

The agent serves a JDownloader-compatible Click'n'Load endpoint on **`127.0.0.1:9666`** and
**`[::1]:9666`**, loopback only. A site's "Click'n'Load" button therefore works exactly as it
would with JDownloader running.

If port 9666 is already taken — a second capture agent from autostart, or JDownloader itself —
the agent reports it and exits with code `11`; decide which program should have the port. A bind
to only one of the two addresses is reported, not counted as success.

Only one agent runs per user account. A second one started while the first runs waits up to ten
seconds — long enough for the restart after an update, where the new agent starts before the old
one has ended — and then says the agent is already running and exits with code `11` as well.

**Loopback is not a boundary against a browser**: every page open in your browser can reach
`127.0.0.1:9666`. So the port decides per route who may call it.

- The JDownloader-compatible `/flash*` routes allow cross-origin calls, because a hoster's page
  calls them from its own origin.
- The port takes no NZB file. A double-clicked `.nzb` and an `rdownloader://` link go to the
  rDownloader service directly, with the agent's pairing token — never through the port, which
  another account on the same machine could hold while no agent runs.
- A refusal answers with a **stable code**; the detail stays in the log. The answer never says why
  a payload failed to decrypt.
- Each route has its own size limit, enforced before the body is decoded.
- At most **30 hand-overs a minute** are accepted; past that a page gets `429` with the code
  `cnl_rate_limited` and nothing reaches the LinkGrabber. A package name is cut to 200
  characters, and a password longer than 1024 characters is refused.
- The preflight answer names the headers `Content-Type` and `X-Referer` — some hoster pages send
  their address in `X-Referer` and the browser drops the request otherwise; the agent never reads
  it — and says `Access-Control-Allow-Private-Network: true`, which Chrome asks for before a
  public page may call `127.0.0.1`. Both open the JDownloader-compatible routes only, which any
  page may reach anyway; that is what Click'n'Load is.

### The clipboard

HTTP(S) links copied to the clipboard are picked up and offered to the LinkGrabber. Enabled by
default; `--clipboard=false` turns it off.

The native clipboard is used on Windows, macOS, X11 and supported Wayland compositors. A pure
Wayland session needs the data-control protocol; where the compositor does not provide it,
Click'n'Load keeps working and the limitation is written to the capture log.

What a password manager marks as concealed is left alone: neither handed over nor written to the
log. The agent honours the marks password managers set on each platform —
`ExcludeClipboardContentFromMonitorProcessing` and `CanIncludeInClipboardHistory` on Windows,
`org.nspasteboard.ConcealedType` and `TransientType` on macOS, `x-kde-passwordManagerHint` under
X11 and Wayland. Password managers such as KeePassXC set them for a copied password; one that
sets none of them is not recognised.

#### Who gets the token

Before the agent sends its token anywhere, it asks the service address who answers there. Only
rDownloader gets the token. Any other program listening on that address — another account's
server on a shared machine, a development server, a mistyped port — gets nothing, and the agent
writes it to its log; a double-clicked `.nzb` or an `rdownloader://` link says so in a
notification. The check tells rDownloader apart from other programs, not from a program built to
pass for it.

#### Pausing clipboard watching

When you copy links you do not want downloaded, pause the watching:

- the tray's **Pause clipboard watching** entry (ticked while paused),
- its keyboard shortcut (see below),
- the switch on **Settings → Clients & API → Desktop**, or the MCP tool
  `update_capture_agent_settings`,
- on a desktop without a tray: `rdownloader-capture pause`, `resume` and `status`.

Only the clipboard pauses. Click'n'Load, the browser extension and `rdownloader://` links keep
working, because you trigger those on purpose. While paused the agent does not read the clipboard
at all, and **links copied during the pause are not delivered when you switch it back on** — only
what you copy afterwards. The tray icon turns grey and the status line and tooltip end on
*capture paused*.

The service keeps the setting, so every switch — tray, settings page, command — is the same one,
and a change made in the web interface reaches the running agent within five seconds. The agent
keeps a copy, so it starts paused after a restart even when the service is not up yet.

#### Handing the clipboard over once

**Hand over clipboard now** reads the clipboard once and delivers its links, also while
watching is paused — for the one link you do want. It is in the tray menu, has its own shortcut,
and on any desktop `rdownloader-capture send-clipboard` does the same. A notification says how
many links were handed over, or *No link found on the clipboard*.

### `.nzb` files

```bash
rdownloader-capture association install
```

Double-clicking an `.nzb` file then imports it. The command also adds an **"Import into
rDownloader"** entry to the right-click menu, regardless of which application is the default
handler:

- **Windows 11** — it appears under **Show more options** (<kbd>Shift</kbd> + <kbd>F10</kbd>),
  not at the top level.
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

A scheme handler is reachable from any web page, so everything else is refused:

- no `file:`, `javascript:` or `data:` links,
- no relative paths, no `..` and no network share,
- **no `.torrent`** with `open` — only `.nzb` files are imported this way,
- at most 50 links and 8,192 characters.

What it accepts goes into the same LinkGrabber review the clipboard and the file association use.

**macOS is not supported** — a bare executable cannot claim a URL scheme there; `scheme install`
says so.

## What it does not do

**It does not answer widget captchas** (reCAPTCHA, hCaptcha, Turnstile); answering one by hand goes
through the [browser extension](browser-extension#widget-captchas).

## Tray icon and notifications

On **Windows and macOS**, `run` shows a tray or menu-bar icon with the paired service, a status
item, **Open rDownloader** and **Quit**. The icon carries a badge while work is going on, and
"Open" is enabled only when there is something to open. On macOS the agent stays out of the Dock.

Below them the menu lists the queue controls, named like the **Start all** / **Pause all** control
in the web interface. Each is enabled while it would do something:

- **Start all** while a timed pause holds or downloads are paused: it ends the timed pause, or
  starts the paused downloads again. Failed downloads stay as they are — restart those in the web
  interface.
- **Pause all** while anything downloads or waits.
- **Pause for 30 minutes** and **Pause for 1 hour** while no timed pause holds — the same timed
  pause the web interface sets, which also keeps new links waiting until it ends.

While a timed pause holds, the status line starts with *paused until 18:30*.

The controls work only for an agent paired with **May pause the queue** ticked. An agent paired
without it shows them greyed out with *Pair again to control the queue*: pair it again with the
box ticked to use them.
An icon that cannot be created — in a remote session, for instance — is logged as a warning and the
agent keeps running headless.

`--no-tray` (or `RDOWNLOADER_NO_TRAY=1`) forces headless mode. Without the tray there are no
keyboard shortcuts on Windows and macOS: the tray's event loop is what receives them.

**Linux is always headless**; the systemd user unit from `autostart install` provides the status
instead.

### Keyboard shortcuts

Every tray command has a system-wide keyboard shortcut, so you can pause, resume or hand the
clipboard over without opening the menu. The menu shows each one beside its entry.

| Command | Windows and Linux | macOS |
| --- | --- | --- |
| Open rDownloader | <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>O</kbd> | <kbd>Cmd</kbd>+<kbd>Option</kbd>+<kbd>O</kbd> |
| Start all | <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>G</kbd> | <kbd>Cmd</kbd>+<kbd>Option</kbd>+<kbd>G</kbd> |
| Pause all | <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>P</kbd> | <kbd>Cmd</kbd>+<kbd>Option</kbd>+<kbd>P</kbd> |
| Pause for 30 minutes | <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>K</kbd> | <kbd>Cmd</kbd>+<kbd>Option</kbd>+<kbd>K</kbd> |
| Pause for 1 hour | <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>Shift</kbd>+<kbd>K</kbd> | <kbd>Cmd</kbd>+<kbd>Option</kbd>+<kbd>Shift</kbd>+<kbd>K</kbd> |
| Pause clipboard watching | <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>Z</kbd> | <kbd>Cmd</kbd>+<kbd>Option</kbd>+<kbd>Z</kbd> |
| Hand over clipboard now | <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>V</kbd> | <kbd>Cmd</kbd>+<kbd>Option</kbd>+<kbd>V</kbd> |
| Quit | none | none |

Change them on **Settings → Clients & API → Desktop**: press **Record** beside a command and
then the combination; **Reset** brings the default back, **No shortcut** removes it. The running
agent takes the change within a few seconds, without a restart. MCP sets them with
`update_capture_agent_settings`, and `rdownloader-capture status` lists them.

A combination needs two of <kbd>Ctrl</kbd>, <kbd>Alt</kbd>/<kbd>Option</kbd> and
<kbd>Win</kbd>/<kbd>Cmd</kbd> (<kbd>Shift</kbd> may come on top), so it cannot take away a
program's own shortcut such as copy and paste. Combinations the system already uses (such as
<kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>Delete</kbd>) and one that another command has are refused
when you save. If another program already holds a combination, the agent reports it and the
settings page names the command — pick another one there.

On Windows, <kbd>AltGr</kbd> is <kbd>Ctrl</kbd>+<kbd>Alt</kbd>. The defaults avoid the
<kbd>AltGr</kbd> characters of German, French and Spanish keyboards; on a layout that types more
letters with <kbd>AltGr</kbd> (Polish, Czech), change a default that hides a character you need.

**Linux:** shortcuts work in an X11 session only. Wayland gives no program a system-wide
shortcut; there the agent registers none and the settings page says so — use
`rdownloader-capture pause`, `resume` and `send-clipboard`, for example from your desktop's own
shortcut settings.

### Desktop notifications

The agent raises a native desktop notification when links arrive in the LinkGrabber, one per
import — so a handoff is visible without a browser tab open. The event stream it reads carries
only intake events and a bare captcha count, so the token cannot see download paths or credential
changes. After a reconnect, imports that arrived meanwhile are still announced.

Linux uses the freedesktop D-Bus interface. On Windows, run `association install` so the
notification is attributed to rDownloader rather than PowerShell. A desktop with no notification
daemon is a log warning and nothing more.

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
| `pause` / `resume` | Pause or resume clipboard watching |
| `status` | Whether clipboard watching is paused, and the shortcuts |
| `send-clipboard` | Hand the clipboard's links over once, also while paused |
| `update` | Check for a newer agent and install it — only for an agent installed without rDownloader ([above](#keeping-it-up-to-date)); `--check` only looks |
| `update --auto-check on\|off`, `--allow-remote on\|off` | Switch the agent's own daily check, and whether rDownloader may ask it to install |

Flags for `run`: `--service` (`RDOWNLOADER_SERVICE`; https, or plain http on this machine only —
a plain-http address elsewhere is accepted only from `configure --allow-insecure-service`),
`--cnl-listen` (repeatable, defaulting to `127.0.0.1:9666` and `[::1]:9666`), `--clipboard`,
`--no-notifications` (`RDOWNLOADER_NO_NOTIFICATIONS`), `--no-tray` (`RDOWNLOADER_NO_TRAY`).

Flags for `configure`: `--service`, `--token`, `--token-stdin`, `--allow-insecure-service`.

`pause`, `resume`, `status`, `send-clipboard`, `open` and `handle` take `--service` like `run`.

The token is never a command-line argument of these commands: every account on the machine can
read a command line. It comes from the keyring, the private fallback file, or the environment
variable `RDOWNLOADER_CAPTURE_TOKEN`.

### Exit codes

| Code | Meaning |
| --- | --- |
| `0` | Fine |
| `10` | Not paired yet |
| `11` | Already running — another agent of this account, or JDownloader holding the Click'n'Load port |
| `1` | A real failure |

`10` and `11` are reported by the portable launchers as outcomes, not as a failed start.

## Related pages

- [Browser extension](browser-extension) — the alternative for NAS and Docker
- [The LinkGrabber](linkgrabber) — where everything it captures lands
- [First run](first-run) — issuing the pairing token
- [Accounts, sessions and permissions](accounts-sessions-and-permissions)
