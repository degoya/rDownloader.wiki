# Desktop capture agent

The capture agent is a small program for your own computer. It catches links where they appear and hands
them to rDownloader: from Click'n'Load buttons, from the clipboard, and from `.nzb` and torrent files and link
containers (files that hold a list of links, such as `.dlc`) you double-click. They arrive in the [LinkGrabber](linkgrabber).

You do not need it to use rDownloader. Without it, you paste links yourself or use the
[browser extension](browser-extension). The agent needs a desktop, so it is not part of the Docker image. If
rDownloader runs on a NAS or a server, install the agent on your own computer and link the two.

Commands, shortcuts and limits are in the [capture agent reference](capture-agent-reference).

## Setting it up

**If rDownloader runs on the same computer**, the agent is already there. The installers and archives of
rDownloader contain it, and the portable launchers start it. Go to step 3.

### Capture agent on another computer

> **An `http` address on another computer sends the token unencrypted.** Use it only in your own network. The link
> page in step 4 asks you to tick **Connect unencrypted – only advisable in your own network** first. The agent asks
> again if the address changes, and its menu shows **(unencrypted)**. With `https` there is no question.

1. **Download** it from the *Capture agent only* section on
   [rdownloader.net](https://rdownloader.net/download) or from the release page:

   | System | File |
   | --- | --- |
   | Windows, installer | `rdownloader-capture-windows-x86_64.msi` (also `-de`, `-es`, `-fr`) |
   | Windows, portable | `rdownloader-capture-windows-x86_64.zip` |
   | macOS | `rdownloader-capture-macos-aarch64.tar.gz` (Apple Silicon), `-x86_64.tar.gz` (Intel) |
   | Linux | `rdownloader-capture-linux-x86_64.tar.gz`, `-aarch64.tar.gz` |

   With Homebrew: `brew install degoya/rdownloader/rdownloader-capture`, see [With Homebrew](#with-homebrew).
2. **Install and start** it. The
   [Windows installer](installation#capture-agent-only-windows-installer) needs no
   administrator rights. On its last page, leave **Start the capture agent at login** ticked and click
   **Finish**.
3. **Create a token** in rDownloader under **Settings → Clients & API → Desktop**. Tick the
   [extra rights](#what-the-agent-may-do) you want to give. The token is shown only once, with the server
   address beside it.
4. **Link the agent.** On its first start it opens a link page in your browser. Later, choose **Link capture
   agent** in its tray menu. Enter the **Server address** you open rDownloader at, for example
   `http://192.168.1.10:8710`, and the **Token**. Click **Connect**.

The agent tests both before it saves anything and tells you what is wrong. No restart is needed.

If the tray says **Keyring locked or not available**, unlock your keyring. The agent then connects by itself
within a minute. On a Mac, if it stays disconnected although the keychain is open, choose
**Link capture agent** and allow the access when macOS asks.

On Linux the agent has no tray icon. `rdownloader-capture link` opens the link page. If your keyring was locked
at sign-in, the agent connects within a minute after you unlock it. If it does not, open the link page once.

To change the server later, choose **Change link…** in the tray menu. To start the agent with your computer,
tick **Start at login** there. The entry is missing if the agent runs beside rDownloader, whose own login
start then counts for both.

### Pairing

![Settings → Clients & API on its Desktop tab, beside Browser and API & MCP: pairing a native capture agent by name, with May control the queue, May install server updates and Expires set to Never, and no agent paired yet](images/screenshots/25-settings-desktop.png)

**Expires** on the pairing card sets how long the token lasts: *Never* (the default), or 7, 30, 90 or 365
days. An expired token is refused. It stays in the list until you revoke it. You can also create the token
in the [setup wizard](first-run).

To pair from the command line, see [Pairing with commands](capture-agent-reference#pairing-with-commands).

### What the agent may do

A capture token is not an API token. With it, the agent can hand links in and switch its own settings, and it
hears only about new links and waiting captchas. **It cannot see download paths, change other settings or reach the MCP
server.**

<a id="who-gets-the-token"></a>
Before the agent sends the token, it checks that rDownloader answers at the address. See
[Who gets the token](capture-agent-reference#who-gets-the-token).

Two boxes on the pairing card give it more. Both are off until you tick them:

- **May control the queue**: start and pause the whole queue, send everything from the LinkGrabber to the
  downloads, download the clipboard's links and use [game mode](#game-mode). It cannot touch single
  downloads, change their order or read the queue.
- **May install server updates**: [install an update of rDownloader](#installing-the-servers-update) and
  [restart it](#restarting-the-server) when a restart is pending.

To give an agent a right later, pair it again with the box ticked.

<a id="what-it-captures"></a>
## What it catches

<a id="clicknload-2"></a>
### Click'n'Load

Click a site's **Click'n'Load** button, and its links appear in the LinkGrabber. There is nothing to set up.

Only one program on a computer can receive Click'n'Load. If another one is already running, the agent says
so and ends. Decide which of the two you want to use.

**Every page open in your browser can reach the agent's Click'n'Load port.** The agent therefore limits what
a page can do there. See [The Click'n'Load port](capture-agent-reference#the-clicknload-port).

### The clipboard

Copy a link that starts with `http://` or `https://`, and it goes to the LinkGrabber.

Passwords copied from a password manager are left alone, if the password manager marks them as secret.
KeePassXC and others do. **One that sets no mark is not recognised.** Details are in the
[reference](capture-agent-reference#the-clipboard-in-detail).

#### Pausing clipboard watching

When you copy links you do not want to download, choose **Pause clipboard watching** in the tray menu, or use
the switch under **Settings → Clients & API → Desktop**. The icon turns grey.

Only the clipboard pauses. Click'n'Load, the browser extension and `rdownloader://` links keep working.
**What you copy during the pause is not delivered later.** The pause survives a restart.

#### Handing the clipboard over once

**Hand over clipboard now** in the tray menu sends the links that are in the clipboard at this moment, also
during a pause. A notification says how many there were, or *No link found on the clipboard*.

**Hand over clipboard and download** also starts the ones that are online. The rest waits in the
[LinkGrabber](linkgrabber#queueing). It needs the right **May control the queue**.

### Files handed to the agent

The agent takes `.nzb`, `.torrent` and the link containers `.dlc`, `.ccf`, `.rsdf`, `.rdlinks` and
`.crawljob`. Set it up once with these commands. The Windows installer can
[do it for you](installation#windows-installer-msi).

| Command | What you get |
| --- | --- |
| `rdownloader-capture association install` | A double-click imports an `.nzb`. All types get **Import into rDownloader** in the right-click menu and the agent under **Open with** |
| `rdownloader-capture drop-shortcut install` (Windows) | **Add to rDownloader** on the desktop. Drop files on it |
| `rdownloader-capture send-to install` (Windows) | **rDownloader** in the **Send to** menu |

`remove` instead of `install` takes each of them back. A file association that belongs to another copy or
program stays. For the containers and torrents, your default program
stays as it is.

- **Windows 11:** the entry is under **Show more options** (<kbd>Shift</kbd>+<kbd>F10</kbd>).
- **Linux:** the agent appears in the file manager's **Open With** list.
- **macOS:** there is no entry in the right-click menu. Use **Open With** and choose
  `rDownloader Capture.app`. It comes with the macOS archive and must stay in the same folder as
  `rdownloader-capture`.

Several files at once end in one notification with their number. An NZB becomes an NZB import, a container
goes through the [container import](linkgrabber#link-containers), and a torrent becomes a package.
Files of another type are refused and named. For Metalink files (`.metalink`, `.meta4`), paste their content
into **Add links**.

### `rdownloader://` links

A page or a script can hand links over with an `rdownloader://` address. Switch this on with
`rdownloader-capture scheme install` (Windows and Linux; not possible on macOS). The links arrive in the
LinkGrabber for review. What such an address may contain is in the
[reference](capture-agent-reference#rdownloader-addresses).

### What it does not do

The agent cannot answer captchas that work only on the hoster's page (reCAPTCHA, hCaptcha, Turnstile). Use
the [browser extension](browser-extension#widget-captchas) for them.

<a id="tray-icon-and-notifications"></a>
## The tray menu

On **Windows and macOS** the agent has an icon in the tray or menu bar. A badge shows that work is going on.
At the top of the menu you see the versions and what the queue is doing. Below that:

| Entry | What it does |
| --- | --- |
| **Open rDownloader** | Opens rDownloader in the browser |
| **Start all** | Ends a timed pause, or starts paused downloads again. Failed downloads stay as they are |
| **Pause all** | Pauses everything |
| **Pause for 30 minutes**, **Pause for 1 hour** | Pauses for a while. New links wait too |
| **Add all from LinkGrabber** | Queues every package with an online link and every imported NZB |
| **Add all from LinkGrabber paused** | The same, but nothing starts yet |
| **Pause while gaming** | Switches [game mode](#game-mode) on and off |
| **About rDownloader** | Opens **Settings → About rDownloader** |
| **Quit** | Ends the agent |

**Start all** down to **Pause while gaming** need the right **May control the queue**. Without it they are
grey, with the note *Pair again to control the queue*.

**Add all from LinkGrabber** leaves out whatever holds a duplicate, because only the web interface can ask
you about it. A notification says what was added.

**Linux has no tray.** Use the [commands](capture-agent-reference#commands) instead.

### Keyboard shortcuts

Every entry of the menu can have a shortcut that works in all programs. Seven have one from the start, for
example <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>P</kbd> for **Pause all** (on macOS
<kbd>Cmd</kbd>+<kbd>Option</kbd>+<kbd>P</kbd>). The menu shows them.

To change them, open **Settings → Clients & API → Desktop**:

1. Press **Record** beside a command, then the key combination. **Reset** brings the default back, **No
   shortcut** removes it.
2. Press **Save shortcuts**. The agent takes them over within a few seconds.

All defaults and rules are in the [reference](capture-agent-reference#keyboard-shortcuts).

### Desktop notifications

The agent tells you when links arrive in the LinkGrabber, also without an open browser tab. Links are
announced only once: while the agent is connected, an open rDownloader tab stays silent, and what the browser
extension hands over is announced by the extension. During
[quiet hours](notifications#delivery-and-retries) the agent stays silent and sums up afterwards.

To switch the notifications off, start the agent with `--no-notifications`. More is in the
[reference](capture-agent-reference#notifications).

## Game mode

The agent can make room while you play, watch a film or give a presentation. It needs the right **May control
the queue**. Set it up under **Settings → Clients & API → Desktop**, card **Step aside for games**:

1. Choose when: **While a program is full screen** (Windows only), or **While these programs run** (Windows
   and macOS). For the second, enter process names such as `game.exe` or `obs64`, without a path. Capitals
   and `.exe` do not matter.
2. Choose **What the agent does then**: **Pause the queue**, or **Switch on a bandwidth profile**. Create the
   [profile](bandwidth-and-power) first. Downloads then go on within its limits.
3. Press **Save game mode**.

Afterwards the downloads go on by themselves. Switch game mode on and off with **Game mode switched on** or
with **Pause while gaming** in the tray. Your programs are kept.

The agent ends only a pause or profile it set itself. If you resume the downloads during a game, they stay
resumed. If the agent crashes or the computer goes to sleep, the pause ends after 15 minutes at the latest.
**Linux has no game mode.**

<a id="running-it"></a>
## Starting it with your computer

Tick **Start at login** in the tray menu, or run:

```bash
rdownloader-capture autostart install
```

If the entry says that it is set for another folder, tick it to start this copy. If it says that it is switched
off in Windows, switch it on in Task Manager under **Startup apps**.

`autostart remove` takes it back and leaves the running agent alone. `rdownloader-capture run` starts it by
hand.

### With Homebrew

With [Homebrew](installation#homebrew-scoop-and-winget), use its own service instead:

```bash
brew install degoya/rdownloader/rdownloader-capture
rdownloader-capture configure --token-stdin
brew services start rdownloader-capture
```

**Do not also run `autostart install`.** It would start a second agent. **Quit** in the tray holds until the
next login or `brew services restart rdownloader-capture`. After a crash, the agent starts again by itself.
The log is `$(brew --prefix)/var/log/rdownloader-capture.log`.

## Updates

### Keeping it up to date

- **Beside rDownloader** (same folder, installer or Linux package): the
  [update of rDownloader](updates) replaces both programs. The agent restarts within half a
  minute.
- **On its own:** the agent looks for a new version once a day. Choose **Install update to …** in the tray
  menu, or run `rdownloader-capture update`. To let it do that by itself, tick **Install updates
  automatically**. It is off by default.
- **With Homebrew:** run `brew upgrade rdownloader-capture`.

The agent installs only versions signed by rDownloader and never an older one. If the new version does not
start within two minutes, the old one comes back. How to switch the check off is in the
[reference](capture-agent-reference#updates-of-the-agent).

### Installing the server's update

When a new version of rDownloader itself is offered, the tray menu shows **Install server update …**.

With the right **May install server updates**, the entry installs it, with the same backup, checks and
roll-back as **Settings → System → Updates**. Notifications tell you when it starts and how it ended. If
downloads are running, a notification asks you first. Then choose the entry again within two minutes. A double
click does not count as confirmation. The downloads continue after the restart.

Without the right, the entry opens the update page in the browser. For an installation that a package manager
or Docker updates, the menu only shows the command to use.

### Restarting the server

Some changes, for example a new plugin, need a restart of rDownloader. The menu then says *restart pending*
and, with the right **May install server updates**, shows **Restart server**. It does the same as **Restart
now** in the [web interface](updates#restarting-when-needed). If downloads are running, it asks
you in the same way before it restarts.

<a id="commands-and-flags"></a>
<a id="exit-codes"></a>
## Commands and exit codes

Everything you can do from the command line is in the reference: [commands](capture-agent-reference#commands),
[flags](capture-agent-reference#flags) and [exit codes](capture-agent-reference#exit-codes).

## Related pages

- [Capture agent reference](capture-agent-reference): commands, shortcuts, exit codes and limits
- [Browser extension](browser-extension)
- [The LinkGrabber](linkgrabber)
- [First run](first-run)
- [Accounts, sessions and permissions](accounts-sessions-and-permissions)
