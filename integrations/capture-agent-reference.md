# Capture agent reference

This page is for looking things up: commands, shortcuts, exit codes, limits and rare cases. To set the agent
up and use it, start with [Desktop capture agent](capture-agent).

## Commands

The program is `rdownloader-capture`.

| Command | What it does |
| --- | --- |
| `run` | Starts the agent |
| `link` | Opens the link page of the running agent. `--print` prints its address instead |
| `configure` | Pairs the agent. See [Pairing with commands](#pairing-with-commands) |
| `pause`, `resume` | Pauses or resumes clipboard watching |
| `status` | Says whether clipboard watching is paused, and lists the shortcuts |
| `send-clipboard` | Hands over the links in the clipboard once, also during a pause |
| `open <PATH>...` | Hands over one or more files: NZBs, link containers and torrents |
| `handle <URL>` | Hands over one `rdownloader://` address. It takes nothing else |
| `autostart install`, `remove`, `status` | Start at login: on, off, or which program starts instead |
| `association install`, `remove` | File association for `.nzb`, link containers and `.torrent` |
| `scheme install`, `remove` | Makes the agent the handler of `rdownloader://` (Windows and Linux) |
| `drop-shortcut install`, `remove` | **Add to rDownloader** on the desktop (Windows) |
| `send-to install`, `remove` | **rDownloader** under **Send to** (Windows) |
| `start-service` | Starts the rDownloader in the same folder in the background. The login start on Windows uses it |
| `update` | Looks for a newer agent and installs it. See [Updates of the agent](#updates-of-the-agent) |

The portable launchers (`start-rdownloader.sh`, `.bat`, `.command`) start the agent together with
rDownloader. With `capture` behind the name, they start only the agent.

**On Windows**, `cmd` and PowerShell do not wait for the agent, and the exit code is lost. To wait for a
command, use `start /wait rdownloader-capture status` in `cmd` or `rdownloader-capture status | Out-Host` in
PowerShell.

### Flags

| Flag | Command | What it does |
| --- | --- | --- |
| `--service <URL>` | `run`, `configure`, `pause`, `resume`, `status`, `send-clipboard`, `open` | The address of rDownloader. Or `RDOWNLOADER_SERVICE`, except for `configure`. For `handle`, only the variable works |
| `--cnl-listen <address>` | `run` | Where to listen for Click'n'Load. Repeatable. Default `127.0.0.1:9666` and `[::1]:9666` |
| `--no-notifications` | `run` | No desktop notifications. Or `RDOWNLOADER_NO_NOTIFICATIONS=1` |
| `--no-tray` | `run` | No icon, and no shortcuts on Windows and macOS. Or `RDOWNLOADER_NO_TRAY=1` |
| `--no-link-page` | `run` | The link page never opens by itself. For scripts and test machines |
| `--token-stdin` | `configure` | Reads the token from standard input |
| `--token <TOKEN>` | `configure` | Takes the token from the command line. [Not recommended](#pairing-with-commands) |
| `--allow-insecure-service` | `configure` | Allows plain `http` to another computer |

`run` accepts plain `http` only for this computer. For another one, pair with
`configure --allow-insecure-service` or on the link page.

Clipboard watching is on when the agent starts, unless it is paused or you start it with `run --clipboard=false`.

### Exit codes

| Code | Meaning |
| --- | --- |
| `0` | Fine |
| `1` | Something failed |
| `11` | Already running: another agent of this user account, or another program on the Click'n'Load port |

The portable launchers report `11` as a result, not as a failed start.

Only one agent runs per user account. A second one waits up to ten seconds for the first to end, then stops
with code `11`.

## Pairing with commands

```bash
rdownloader-capture configure --service https://nas.example --token-stdin
```

Leave out `--service` if rDownloader runs on the same computer.

**Use `--token-stdin`.** With `--token <TOKEN>`, every user of the computer can read the token in the list of
running programs, and it stays in the history of your shell. The command you can copy from the pairing card uses
`--token-stdin` too. It is for a terminal on Linux and macOS and for PowerShell, not for the Windows Command Prompt (`cmd`).
**Your shell may still keep the copied line, with the token in it, in its history.**

**An address on another computer must be `https`**, because the token is sent with every request. Plain
`http` is refused unless you add `--allow-insecure-service`. The agent then warns you at every start.

Other commands do not take a token as an argument. They read it from the places below, or from the environment
variable `RDOWNLOADER_CAPTURE_TOKEN`.

### Where the token and the address are stored

The token is in the keyring of your operating system. On Linux and macOS, if there is no keyring, it is in a
file that only you can read (`0600`). While this file exists, its token is used. It is removed when you link
again and the keyring accepts the token. The address is stored together with the token. `capture.json` only
repeats it, so link the agent again to change it. The file is in this folder:

| System | Folder |
| --- | --- |
| Linux | `~/.config/rdownloader-capture/`, or `$XDG_CONFIG_HOME/rdownloader-capture/` |
| Windows | `%APPDATA%\rDownloader\Capture\config\` |
| macOS | `~/Library/Application Support/org.rDownloader.Capture/` |

### Who gets the token

Before the agent sends its token, it asks the address who answers there. Only rDownloader gets the token. Any
other program at this address gets nothing. The agent writes that to its log, and for a file or an
`rdownloader://` link you also get a notification.

**This check tells rDownloader from other programs. It does not stop a program that pretends to be
rDownloader.**

### Rights when an API token creates the pairing

In the web interface you can give both extra rights. If a program creates the capture token through the REST
API, it can pass on only what it holds itself:

- **May control the queue** needs `api:queue`
- **May install server updates** needs `api:admin`

Otherwise the pairing is refused with `api.scope_exceeds_grant`. The list of paired connections shows
`capture:queue` beside an agent that may control the queue.

## The Click'n'Load port

The agent listens on `127.0.0.1:9666` and `[::1]:9666`, so only your own computer can reach it. If one of the
two addresses is taken, the agent reports it.

**Your browser is on this computer too, so every open web page can reach the port.** Click'n'Load needs that.
These limits apply:

- Pages may call only the Click'n'Load addresses (`/flash…`).
- The port takes no NZB files. Double-clicked files and `rdownloader://` links go straight to rDownloader
  with the agent's token.
- At most 30 hand-overs a minute are accepted. Packages refused for another reason count
  too. After that, a page gets `429` with the code
  `cnl_rate_limited`, and nothing reaches the LinkGrabber.
- A package name is cut to 200 characters. A password longer than 1,024 characters is refused. Every address
  has a size limit of its own.
- A page may send a small script that builds its key. It runs in a process of its own for at most a quarter
  of a second, at most 30 times a minute.
- A refusal contains only a code. It never says why something could not be decrypted. Details are in the
  agent's log.

For developers of such pages: the agent allows the headers `Content-Type` and `X-Referer` (it does not read
the second) and answers `Access-Control-Allow-Private-Network: true`, which Chrome asks for.

## The clipboard in detail

Clipboard watching works on Windows, macOS, X11 and Wayland. Under Wayland the desktop must support the
*data-control* protocol. If it does not, the agent writes that to its log, and Click'n'Load still works.

The agent neither hands over nor logs what a password manager marks as secret. It knows these marks:

| System | Marks |
| --- | --- |
| Windows | `ExcludeClipboardContentFromMonitorProcessing`, `CanIncludeInClipboardHistory` |
| macOS | `org.nspasteboard.ConcealedType`, `TransientType` |
| Linux | `x-kde-passwordManagerHint` |

During a pause, the agent does not read the clipboard at all.

You can pause in the tray menu, with a shortcut, on the settings page, with `rdownloader-capture pause`, or
with the MCP tool `update_capture_agent_settings`. All of them are the same switch. rDownloader stores it, and
the running agent follows within five seconds. The agent keeps a copy, so it also starts paused when
rDownloader is not running yet.

## `rdownloader://` addresses

| Address | What it does |
| --- | --- |
| `rdownloader://add?url=<link>` | Adds a link. `url` can be repeated, and magnet links are allowed. `urls=` takes a list with one link per line |
| `rdownloader://open?path=<absolute path>` | Imports a local `.nzb` file |

Any web page can use such an address. Everything else is therefore refused:

- `file:`, `javascript:` and `data:` links
- relative paths, `..` and network shares
- **`.torrent` files** and everything else that is not an `.nzb`, with `open`
- more than 50 links or 8,192 characters

On macOS, a program without an app bundle cannot take over such addresses. `scheme install` says so.

## Tray menu details

- **The title** shows the version of the agent. The first line below it shows the address and the queue, for
  example *paused until 18:30*. The second shows the server: *Server v… — running* or *Server — not
  reachable*.
- **Open rDownloader** and **About rDownloader** are grey while the server does not answer.
- **Start all** and the pause entries are grey when they would do nothing.
- **Pause while gaming** is grey with *(set up in Settings)* until you choose a program or full screen.
- **Restart server** is grey while an update is being installed or a restart has begun.
- **Install updates automatically** appears only for an agent installed without rDownloader.
- **Link capture agent**, or **Change link…** once linked, always works. Until then the menu says **Not
  linked**. If the agent is linked but cannot read its token, it says **Keyring locked or not available**.

If the icon cannot be created, for example in a remote session, the agent logs a warning and works without
it. On Linux, the systemd user unit from `autostart install` shows the status.

Login start uses a systemd user unit on Linux, a LaunchAgent on macOS and an entry under your user's `Run` key
on Windows. No window opens.

## Keyboard shortcuts

| Command | Windows and Linux | macOS |
| --- | --- | --- |
| Open rDownloader | <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>O</kbd> | <kbd>Cmd</kbd>+<kbd>Option</kbd>+<kbd>O</kbd> |
| Start all | <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>G</kbd> | <kbd>Cmd</kbd>+<kbd>Option</kbd>+<kbd>G</kbd> |
| Pause all | <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>P</kbd> | <kbd>Cmd</kbd>+<kbd>Option</kbd>+<kbd>P</kbd> |
| Pause for 30 minutes | <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>K</kbd> | <kbd>Cmd</kbd>+<kbd>Option</kbd>+<kbd>K</kbd> |
| Pause for 1 hour | <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>Shift</kbd>+<kbd>K</kbd> | <kbd>Cmd</kbd>+<kbd>Option</kbd>+<kbd>Shift</kbd>+<kbd>K</kbd> |
| Pause clipboard watching | <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>Z</kbd> | <kbd>Cmd</kbd>+<kbd>Option</kbd>+<kbd>Z</kbd> |
| Hand over clipboard now | <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>V</kbd> | <kbd>Cmd</kbd>+<kbd>Option</kbd>+<kbd>V</kbd> |

These twelve have no shortcut until you set one:

- Hand over clipboard and download
- Add all from LinkGrabber
- Add all from LinkGrabber paused
- Pause while gaming
- Install server update
- Restart server
- Install agent update
- Install updates automatically
- Link capture agent
- Start at login
- About rDownloader
- Quit

Rules:

- A combination needs two of <kbd>Ctrl</kbd>, <kbd>Alt</kbd>/<kbd>Option</kbd> and
  <kbd>Win</kbd>/<kbd>Cmd</kbd>. <kbd>Shift</kbd> can be added.
- Combinations of the system, such as <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>Delete</kbd>, and ones you already
  use for another command are refused when you save.
- If another program already uses a combination, the settings page names the command. Choose another one.
- A shortcut follows the same rules as the menu entry. If the entry would be grey, the shortcut does nothing
  and says why.

**<kbd>AltGr</kbd> on Windows** is the same as <kbd>Ctrl</kbd>+<kbd>Alt</kbd>. The defaults avoid the
characters of German, French and Spanish keyboards. On others, such as Polish or Czech, change a default that
blocks a character you need.

**Linux:** shortcuts work only in an X11 session, not under Wayland. There, put
`rdownloader-capture pause`, `resume` or `send-clipboard` on a key in the settings of your desktop.

An assistant can change the shortcuts and game mode over MCP with `update_capture_agent_settings`.

## Notifications

- What arrives while the agent is disconnected is announced when it is back.
- The notification about new links appears in German, English, French or Spanish, following your desktop or
  system. Any other language gets English. **The tray menu and all other notifications are in English.**
- On Windows, run `rdownloader-capture association install`. Otherwise the notifications carry the name of
  PowerShell.
- On Linux they use the desktop's notification service. Without one, the agent only writes a warning to its
  log.
- The agent's event stream holds only new links and the number of waiting captchas, no paths and no
  credentials.

## Game mode in detail

The agent sets the pause or the profile for 15 minutes and renews it while the program runs. It does not take
over a pause or a profile that somebody else switched on. **Quit**, signing out and shutting down end what
the agent set. Switching game mode off does too, at once. The switch survives a restart.

macOS cannot recognise full-screen programs, because that would need the permission to record the screen.

## Updates of the agent

This applies to an agent installed **without** rDownloader.

| Command | What it does |
| --- | --- |
| `update` | Looks for a new version, installs it and says how it ended |
| `update --check` | Only looks |
| `update --auto-check on\|off` | The daily check |
| `update --auto-install on\|off` | Installs a found version by itself. Off by default |
| `update --allow-remote on\|off` | Lets rDownloader ask the agent to install. Off by default |

- The first check comes a minute after the start, then one a day. The agent uses the update channel of your
  rDownloader, or *stable* if it cannot tell.
- Every version is checked against rDownloader's signature before it is installed.
- **rDownloader cannot make the agent install anything** unless you allow it with `--allow-remote on`. Even
  then the agent installs only the version it found itself.
- **Settings → System → Updates** shows when a connected agent has an update.

Beside rDownloader, the setting [Install updates
automatically](updates#installing-updates-automatically) of rDownloader counts for both programs.

### While the server is updated

The server line reads *Server — updating to v…*. You are also told how it ended if the update restarted the
agent.
