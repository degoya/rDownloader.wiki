# Installation reference

This page is for looking things up: switches, exit codes, folders and rare cases. To install rDownloader, start
with [Installation](installation).

## What a release contains

- **The programs:** `rdownloader` is the service with the web interface. `rdownloader-capture` is the optional
  [desktop capture agent](capture-agent). The container image has only the service.
- **`VERSION.txt`** is beside the programs in every archive and installer. It names the version, the commit, the
  build time in UTC and the platform, so you can tell a build without starting it.
- **`SHA256SUMS`** has the checksums of the files.
- **`rdownloader-plugin-index.json`** is the signed list of the release's plugins. The built-in official
  [plugin repository](installing-and-trust#plugin-repositories) reads it by itself.

The Linux builds are made on Ubuntu 24.04 and **need glibc 2.39 or newer**. On an older system they stop with
`GLIBC_2.39 not found`. Debian 12 and Raspberry Pi OS bookworm have 2.36. Use the
[container image](installation#docker) there, which brings its own glibc. The ARM builds also run on a Raspberry
Pi with a 64-bit system.

On Windows no Visual C++ redistributable is needed. The minimum versions of all systems are in the
[support matrix](support-matrix#server).

## Windows installer: switches and exit codes

The program goes to `%LOCALAPPDATA%\Programs\rDownloader`. To install without a window:

```powershell
msiexec /i rdownloader-windows-x86_64.msi /qn             # install
msiexec /i rdownloader-windows-x86_64.msi /qn AUTOSTART=1 # and start the service at every login
msiexec /x rdownloader-windows-x86_64.msi /qn             # uninstall; your data stays
```

| Switch | What it sets up for your user |
| --- | --- |
| `AUTOSTART=1` | The start at every login |
| `ASSOCIATION=1` | The [file association](capture-agent#files-handed-to-the-agent) for `.nzb`, link containers and `.torrent` |
| `DROPSHORTCUT=1` | The shortcut **Add to rDownloader** on the desktop |
| `SENDTO=1` | The entry **rDownloader** under *Send to* |

Uninstalling removes all of them, and the handler for `rdownloader://` links. A start at login, a file
association or a link handler that belongs to another copy or program stays.

| Exit code | Meaning |
| --- | --- |
| `0` | Done |
| `1602` | Cancelled |
| `1603` | Failed |
| `1638` | Another version is installed |
| `3010` | Done, but Windows wants a restart |

**Languages.** `rdownloader-windows-x86_64.msi` is in English. The files with `-de.msi`, `-es.msi` and `-fr.msi`
are in German, Spanish and French, with their dialogs and Start menu entries: *Stop rDownloader* is
*rDownloader beenden*, *Detener rDownloader* or *Arrêter rDownloader*. An update from inside rDownloader installs
the English one, so the Start menu entries are in English afterwards.

**Older versions.** The installer refuses a version older than the installed one. To go back, uninstall first.
Your data stays.

## Capture agent installer

`rdownloader-capture-windows-x86_64.msi` installs the agent for your user only, into
`%LOCALAPPDATA%\Programs\rDownloader Capture`. Your Start menu gets a folder *rDownloader Capture* with
**rDownloader Capture** and **Stop rDownloader Capture**. It comes in the same four languages.

```powershell
msiexec /i rdownloader-capture-windows-x86_64.msi /qn             # install
msiexec /i rdownloader-capture-windows-x86_64.msi /qn AUTOSTART=1 # and start the agent at every login
msiexec /x rdownloader-capture-windows-x86_64.msi /qn             # uninstall
```

`ASSOCIATION=1`, `DROPSHORTCUT=1` and `SENDTO=1` work as above. An installation without a window does not start
the agent.

- **Upgrading:** run the newer capture installer. The agent's update notice leads you to the download. The box
  for the start at login is not shown again, and your earlier choice stays. **Finish** starts the agent only if
  it starts at login.
- **Uninstalling** stops the agent and removes it, its start at login, the three integrations, its handler for
  `rdownloader://` links and the Start menu folder. Entries of another copy stay, except the shortcuts on the
  desktop and under *Send to*. Its settings stay.
- **With the full rDownloader installed**, the capture installer stops with *rDownloader is installed and
  already contains the capture agent.*
- **Installing the full rDownloader later** replaces the capture installer. The start at login and the
  integrations stay, now for the agent in `Programs\rDownloader`.

## The systemd units

A systemd unit tells Linux how to run a program in the background. The deb and rpm packages bring two for your
user: `rdownloader` and `rdownloader-capture`. The program is in `/usr/lib/rdownloader`, the two commands are in
`/usr/bin`. The packages recommend `ffmpeg`, `yt-dlp` and `7zip`.

**No higher rights.** Neither the service nor anything it starts can gain higher rights. A post-processing script
therefore cannot use `sudo`. See [Security and privacy](security-and-privacy#file-system).

**Files for your user only.** New files can be read by your user alone (`UMask=0077`). To let a media server that
runs as another user read your downloads, run `systemctl --user edit rdownloader` and add:

```ini
[Service]
UMask=0022
```

**The capture agent** needs a graphical session. Start it, now and at every login:

```bash
systemctl --user enable --now rdownloader-capture
```

Then link it to the service. `rdownloader-capture link` opens the page for that. The token comes from
**Settings → Clients & API → Desktop**. For scripts there is `rdownloader-capture configure --token-stdin`.

## The apt and dnf repository in detail

The indexes and the rpm packages are signed. This is the fingerprint of the signature:

`47562DABFCFC3F17C78567CE395FA7C2B11721D1`

Compare it with the fingerprint that dnf shows on the first installation. On Debian and Ubuntu, show it with
`gpg --show-keys /etc/apt/keyrings/rdownloader.asc`.

The repository keeps the two newest versions, so you can go back one: `apt install rdownloader=<version>` or
`dnf downgrade rdownloader`.

## Homebrew, Scoop and winget in detail

### Homebrew

It runs on Apple Silicon and Intel Macs, and on Linux with x86-64 or arm64 and glibc 2.39 or newer. In
`$(brew --prefix)/var` you find:

- `rdownloader/data`: the database, the stored passwords and the plugins
- `rdownloader/downloads`: the default download folder
- `log/rdownloader.log`: the log

`brew upgrade` keeps all of it. External tools come from Homebrew too, for example
`brew install ffmpeg yt-dlp`.

The capture agent is installed along with the service. To start it at every login, it needs a formula of its own:

```bash
brew install degoya/rdownloader/rdownloader-capture
rdownloader-capture configure --token-stdin   # the token from Settings → Clients & API → Desktop
brew services start rdownloader-capture
```

On macOS it runs with its tray icon. See [Capture agent with Homebrew](capture-agent#with-homebrew).

The macOS programs are signed ad hoc and not notarized by Apple. Files that Homebrew downloads carry no
quarantine mark, so macOS lets them run. An archive from a browser has that mark, and Gatekeeper, the check
macOS makes before it opens a program, stops it.

### macOS: the keychain after an upgrade

The key for your stored passwords is in your login keychain, in the item `rDownloader` with the account
`master-key`. macOS lets only the build that created it read it without asking. A background service cannot show
that question, so after an upgrade it may stop at once. Its log then says `keychain_interaction_refused`. Nothing
in your stored passwords is changed meanwhile.

1. Stop the service: `brew services stop rdownloader`
2. Start it once in a terminal:

   ```bash
   cd "$(brew --prefix)/var/rdownloader" && "$(brew --prefix)/opt/rdownloader/libexec/rdownloader" serve
   ```

3. Choose **Always Allow** when macOS asks, then stop it with <kbd>Ctrl</kbd>+<kbd>C</kbd>.
4. Start the service again: `brew services start rdownloader`

Instead, you can open **Keychain Access**, find the item `rDownloader` and allow the new program under **Access
Control**.

### Scoop

`start-rdownloader`, `stop-rdownloader`, `start-capture`, `stop-capture` and both programs work in every terminal.
The Start menu has *rDownloader* and *rDownloader Capture*. Scoop keeps `data` and `downloads` in its persist
folder, so updates keep them.

To start both programs at every login, link the capture agent once and register them:

```powershell
rdownloader autostart install
'<TOKEN>' | rdownloader-capture configure --token-stdin   # the token from Settings → Clients & API → Desktop
rdownloader-capture autostart install
```

These entries point to Scoop's `current` folder, as do `rdownloader-capture scheme install` and
`association install`. They therefore survive `scoop update rdownloader` and `scoop cleanup`.

### winget

winget puts the portable archive into
`%LOCALAPPDATA%\Microsoft\WinGet\Packages\degoya.rDownloader_…\` and makes the programs and the four launchers
available in every new terminal. **Your data is in the same folder**: `data\`, `downloads\`, `logs\` and `run\`.

`winget upgrade` replaces only the program's own files. Windows cannot replace a running program, so stop both
programs first. `winget uninstall` leaves your data in place, unless you add `--purge` or your settings purge
portable packages.

A new stable release appears in winget after the winget community has reviewed it.

> With Scoop and winget, start the service with `start-rdownloader`. If you type `rdownloader serve`, it uses the
> folder your terminal is in and so finds no data.

## The launchers of the portable archive

The start and stop scripts take `all` (the default), `server` for the service or `capture` for the capture agent:

```bash
./start-rdownloader.sh server          # service only
./stop-rdownloader.sh capture          # capture agent only
```

`start-capture` and `stop-capture` do the same as `capture`. Use them on a PC whose service runs on a NAS or in
Docker. The first time an agent runs without a link to a service, it opens its
[link page](capture-agent#capture-agent-on-another-computer) in your browser. Later, choose **Link
capture agent** in its tray menu, or run `rdownloader-capture link` in its folder.

| System | Endings of the scripts | Notes |
| --- | --- | --- |
| Windows | `.bat` | No registry entries. The script starts the log files anew each time |
| Linux | `.sh` | The capture agent has no tray icon |
| macOS | `.command` | Keep `rDownloader Capture.app` beside `rdownloader-capture`. It makes `.nzb` files open with the agent |

Log files are in `logs`, the process numbers in `run`. With the Windows installer, the Start menu entries use the same
scripts, and both folders are in `%LOCALAPPDATA%\rDownloader`.

**A harmless message:** *another Click'n'Load listener already has port 9666*. A second capture agent is running,
usually from the start at login, or another download manager uses the port.

Any other message is a real failure. The Windows launcher then keeps its window open so that you can read it.
Set `RDOWNLOADER_NO_PAUSE=1` to avoid that when nobody is watching.

## Moving to another kind of installation

1. Stop rDownloader. If you registered the start at login, run `autostart remove` for both programs,
   [as described below](#start-at-login-in-detail).
2. Install the new kind, but do not start it yet.
3. Move the folders `data` and `downloads` from the old place to the new one. Both are in the
   [table](installation#installed-or-portable-where-the-data-lives).
4. Start it.

This works in every direction. For another computer or user account, use a
[full backup](backup-and-restore#moving-to-another-machine-or-system) instead: the key for the stored
passwords does not move with the folder.

**How rDownloader knows.** The Windows installer and the deb and rpm packages put a small marker file beside the
program. A program with that marker always uses your user's data folder, whatever folder you start it from. So an
upgrade or uninstall never touches your data. Without the marker, a program uses the folder it is started in. The
launchers start it in its own folder.

With an installed build, `rdownloader serve`, `doctor`, `stop` and `auth` find the data by themselves. So do
`plugin keys` and `plugin install`, but a file you name on the command line is still read from the folder your
terminal is in. `--database` and `--root` name another data folder.

## Start at login in detail

The service and the capture agent are registered separately. With Scoop and winget, the commands work in every terminal:

```powershell
rdownloader autostart install
rdownloader-capture autostart install
```

With the Windows installer, name the folder of the programs:

```powershell
& "$env:LOCALAPPDATA\Programs\rDownloader\rdownloader.exe" autostart install
& "$env:LOCALAPPDATA\Programs\rDownloader\rdownloader-capture.exe" autostart install
```

With the portable archive, open a terminal in its folder. On Windows, write `.\rdownloader.exe` and
`.\rdownloader-capture.exe` in place of the names above. On Linux and macOS:

```bash
./rdownloader autostart install
./rdownloader-capture autostart install
```

With the deb and rpm packages use [`systemctl --user enable`](#the-systemd-units), and with Homebrew use
[`brew services`](#homebrew).

**On Linux, run `autostart install` again if you ran it before version 1.65.** The systemd unit written then does not load.
rDownloader does not change an existing unit by itself. With the new unit, the service also comes back after **Restart
now** and after an update. After a crash or `systemctl --user stop` it stays off.

`autostart remove` in place of `autostart install` ends the start at login. A program that is running keeps running. Linux uses systemd user
units, macOS uses LaunchAgents, and Windows uses an entry for your user that opens no window.

`autostart status` says whether this copy starts at login. If you moved a portable folder or have two copies, it
names the program that starts instead. Run `autostart install` in the copy you want. `autostart remove` leaves the
entry of another copy alone. If you switched the entry off in Windows' Task Manager, switch it on there.

The Windows installer's box and `AUTOSTART=1` register the service for you.

**Start at login** in the tray menu of the agent does the same for the agent. The entry is there only if the agent is
installed without rDownloader.

**The service runs on a NAS.** Link only the agent on your PC, and register only the agent. On Linux and macOS, in the
folder of the agent:

```bash
printf %s '<TOKEN>' | ./rdownloader-capture configure --service https://nas.example --token-stdin
./rdownloader-capture autostart install
```

> **Do not use `--token <TOKEN>`.** It works, but other users of the computer can read it in the process list, and
> your shell keeps it in its history. `--token-stdin` avoids both.

**An address on another computer should start with `https`.** The token is sent with every request, and plain `http` does
not encrypt it. `configure` therefore refuses such an address, unless you add `--allow-insecure-service`. On the link
page you have to tick **Connect unencrypted – only advisable in your own network**. An older `http` link keeps
working, but the agent writes a warning with the address at every start until you link it again over `https`.

## Starting the service by hand

```bash
rdownloader serve \
  --database data/rdownloader.sqlite3 \
  --downloads downloads \
  --listen 127.0.0.1:8710
```

Every option can also be set as an environment variable:

| Option | Environment variable | Default |
| --- | --- | --- |
| `--database` | `RDOWNLOADER_DATABASE` | `data/rdownloader.sqlite3` |
| `--downloads` | `RDOWNLOADER_DOWNLOADS` | `downloads` |
| `--listen` | `RDOWNLOADER_LISTEN` | the port from the settings (`ui_port`), else `127.0.0.1:8710` |
| `--plugin-root` | `RDOWNLOADER_PLUGIN_ROOT` | `data/plugins` |
| `--bundled-plugins` | `RDOWNLOADER_BUNDLED_PLUGINS` | `plugins/` beside the program |

`--listen` and `RDOWNLOADER_LISTEN` always win over the port in the settings. If you saved a wrong port, use them
to get back in.

## rdownloader stop in detail

This command is for scripts and for the portable archive. For the other kinds, use the way under
[Stopping the service](installation#stopping-the-service).

> **Do not use it with Homebrew or Docker.** Both start the service again when it ends by itself.

```bash
rdownloader stop                 # waits up to 60 seconds for the service to end
rdownloader stop --wait 120      # waits longer
rdownloader stop --wait 0        # returns as soon as the service has accepted
```

The command stops the service **on this machine** whose data it finds. Where to run it depends on the installation:

| Installed through | Where to run it |
| --- | --- |
| Windows installer | Anywhere, with the full path: `& "$env:LOCALAPPDATA\Programs\rDownloader\rdownloader.exe" stop` |
| deb or rpm package | Anywhere |
| Portable archive | In the folder of the archive: `.\rdownloader.exe stop` or `./rdownloader stop` |
| winget | In the [package folder](#winget) |
| Scoop | In the app folder. `scoop prefix rdownloader` shows it |

> **In a wrong folder it says *rDownloader is not running* and ends with `0`, although the service is running.** This
> concerns the last three. There the command looks for `data` below the current folder.

Instead of changing the folder, you can name the database with `--database` or `RDOWNLOADER_DATABASE`.

It needs no password and no token. It uses a key that the running service writes into its data folder.

| Exit code | Meaning |
| --- | --- |
| `0` | Stopped, or nothing was running there |
| `1` | The service did not end within `--wait` |
| `3` | The service could not be reached. Usually it was killed and left its key behind |
| `4` | The service refused the key |

### How long each way waits

The service gives itself at most 60 seconds for a clean stop. Some ways end it earlier by force:

| Way | What happens |
| --- | --- |
| `rdownloader stop` | Waits 60 seconds, or as long as `--wait` says. Never ends the service by force |
| Stop script on Windows, also the Start menu, Scoop and winget | Waits 70 seconds, then asks Windows to close the program. Ends it by force 10 seconds later |
| Stop script on Linux and macOS | Sends the termination signal. Ends the service by force after 70 seconds, and the capture agent after 10 |
| `docker stop` | Sends the termination signal. Ends the service by force after 10 seconds, or after the time in `-t` |
| Closing the console window, shutting down Windows | Windows ends the service within a few seconds |

`systemctl --user stop` and `brew services stop` send the termination signal too. <kbd>Ctrl</kbd>+<kbd>C</kbd> in the
terminal is a clean stop as well.

A second <kbd>Ctrl</kbd>+<kbd>C</kbd> or signal meanwhile ends the service
at once, with exit code `130`. What was not saved is recovered at the next start.

## What an upgrade changes

- **The database** is converted by itself at the first start of the new version.
- **A bundled plugin** is installed if it is newer than yours. The older version stays, and you can remove it from
  the plugin list once nothing uses it any more. Other updates come from the
  [plugin repositories](installing-and-trust#the-catalogue-and-updates).

> **Some releases change the interface between rDownloader and its plugins.** Plugins made for the old one no longer
> load. The bundled ones are replaced, and waiting downloads continue by themselves. A plugin from somebody else has
> to be rebuilt by its author. Only a download that is running through a transfer plugin has to be started again.
> See [Plugin overview](overview).

## Related pages

- [Installation](installation)
- [Updates](updates)
- [Docker and NAS](docker-and-nas)
- [Desktop capture agent](capture-agent)
- [Command line client](command-line-client)
- [`README.md`](https://github.com/degoya/rDownloader/blob/main/README.md) and
  [`docker/README.md`](https://github.com/degoya/rDownloader/blob/main/docker/README.md) in the repository
