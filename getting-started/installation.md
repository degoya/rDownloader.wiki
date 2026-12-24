# Installation

Pick your system and follow its steps. You then have rDownloader running and open it in your browser at
<http://127.0.0.1:8710/>.

| Your system | Recommended way |
| --- | --- |
| Windows | [Windows installer](#windows) |
| Debian, Ubuntu, Fedora, openSUSE | [apt or dnf repository](#linux) |
| macOS | [Homebrew](#macos) |
| A NAS or a server | [Docker](#docker) |

You can also use a [package manager](#homebrew-scoop-and-winget) such as winget or Scoop, or a
[portable archive](#portable-archive), which is a folder that you can move or delete as a whole.

rDownloader runs under your own user account and never needs administrator rights to run. Which systems,
browsers and tool versions it needs is in the [support matrix](support-matrix). Switches, exit
codes and rare cases are in the [installation reference](installation-reference).

## Windows

> **Windows may show *Windows protected your PC*.** The installer has no code signature yet, so Windows warns
> about files it has not seen often. Check the file first: open PowerShell in the download folder and run
> `Get-FileHash .\rdownloader-windows-x86_64.msi`. The result must match the line for this file in `SHA256SUMS`
> on the release page. Upper and lower case do not matter. Then choose **More info → Run anyway**.

1. Download `rdownloader-windows-x86_64.msi` from the
   [release page](https://github.com/degoya/rDownloader/releases/latest).
2. Run it. On the last page, tick **Start the rDownloader service at every login** if you want that.
3. Open the Start menu and choose **rDownloader**. On the first start, your browser opens by itself. If it
   does not, open <http://127.0.0.1:8710/>.
4. Follow the [setup assistant](first-run).

More about the [Windows installer](#windows-installer-msi) is below. If Microsoft Defender puts one of the
programs in quarantine, see
[Windows Defender quarantined rDownloader](faq#windows-defender-quarantined-rdownloader).

## Linux

You need **glibc 2.39 or newer**, a basic library of your system: Ubuntu 24.04, Debian 13, current Fedora or
Arch. On Debian 12 and Raspberry Pi OS bookworm use [Docker](#docker) instead.

1. Add the repository and install rDownloader.

   Debian and Ubuntu:

   ```bash
   sudo install -d -m 0755 /etc/apt/keyrings
   curl -fsSL https://degoya.github.io/rdownloader-packages/rdownloader.asc | sudo tee /etc/apt/keyrings/rdownloader.asc > /dev/null
   curl -fsSL https://degoya.github.io/rdownloader-packages/rdownloader.sources | sudo tee /etc/apt/sources.list.d/rdownloader.sources > /dev/null
   sudo apt update
   sudo apt install rdownloader
   ```

   Fedora:

   ```bash
   sudo curl -fsSL -o /etc/yum.repos.d/rdownloader.repo https://degoya.github.io/rdownloader-packages/rdownloader.repo
   sudo dnf install rdownloader
   ```

   openSUSE:

   ```bash
   sudo zypper addrepo https://degoya.github.io/rdownloader-packages/rdownloader.repo
   sudo zypper install rdownloader
   ```

2. Start it, now and at every login. Run this as your normal user, without `sudo`:

   ```bash
   systemctl --user daemon-reload
   systemctl --user enable --now rdownloader
   ```

3. Open <http://127.0.0.1:8710/> and follow the [setup assistant](first-run). The first start can take a
   minute. Reload the page if it does not answer yet.

On a server, rDownloader stops when you log out. To keep it running, use
`sudo loginctl enable-linger $USER`.

More is under [Linux packages](#linux-packages-deb-and-rpm).

## macOS

1. Install [Homebrew](https://brew.sh) if you do not have it.
2. Install rDownloader and start it, now and at every login:

   ```bash
   brew install degoya/rdownloader/rdownloader
   brew services start rdownloader
   ```

3. Open <http://127.0.0.1:8710/> and follow the [setup assistant](first-run).

Homebrew is the recommended way because macOS blocks the programs in an archive that you downloaded with a
browser. They are not notarized by Apple.

> **After an upgrade, macOS may want your approval** before rDownloader can read its stored passwords. If the
> service does not answer after `brew upgrade`, see
> [The keychain after an upgrade](installation-reference#macos-the-keychain-after-an-upgrade).

## Docker

rDownloader runs in a container here, a closed-off environment with its own files. A **mounted** folder is a folder
of your computer that the container may use.

> **Files outside a mounted folder are lost when the container is recreated.** Mount `/config` and every
> folder you download to. `/downloads` is only the fallback, so each further
> [storage root](storage-categories-and-rules) needs a mount of its own. rDownloader marks a storage
> root that is not mounted.

1. Start the container. Change `$HOME/Downloads` to the folder you want:

   ```bash
   docker run -d --name rdownloader --restart unless-stopped --stop-timeout 70 \
     -p 127.0.0.1:8710:8710 \
     -v rdownloader-config:/config \
     -v "$HOME/Downloads:/downloads" \
     -e PUID="$(id -u)" -e PGID="$(id -g)" \
     ghcr.io/degoya/rdownloader:latest
   ```

2. Open <http://127.0.0.1:8710/> and follow the [setup assistant](first-run). The first start takes about a
   minute.

With this command only the machine itself can reach rDownloader. How to open it to your network, and an
example for Docker Compose, are on [Docker and NAS](docker-and-nas#start-the-published-image). For a Synology NAS there is
a [step-by-step guide](synology).

The image is for x86-64 (`amd64`) and 64-bit ARM (`arm64`). It brings the tools for media, streams, unpacking,
repair and Apprise notifications. It has no [capture agent](#the-capture-agent).

## The capture agent

rDownloader consists of two programs:

- `rdownloader` is the service. It downloads, and it serves the web interface.
- `rdownloader-capture` is the [desktop capture agent](capture-agent). It takes links from the
  clipboard and Click'n'Load buttons, and it opens `.nzb` files. It is optional.

Every way of installing above except Docker brings both. If your rDownloader runs on a NAS or a server, pair
the [browser extension](browser-extension), or install the agent alone on your PC as described
next.

### Capture agent only (Windows installer)

1. Download `rdownloader-capture-windows-x86_64.msi` and run it. It needs no administrator rights.
2. Leave **Start the capture agent at login** ticked if you want that, and click **Finish**. The agent starts.
3. Link it to your server from its tray icon. See
   [Capture agent on another computer](capture-agent#capture-agent-on-another-computer),
   which also lists the files for macOS and Linux.

The full rDownloader already contains the agent, so this installer refuses to install beside it. Upgrades,
switches and what happens when you install the full version later are in the
[reference](installation-reference#capture-agent-installer).

## Installed or portable: where the data lives

rDownloader keeps its database, its stored passwords and the installed plugins in a folder `data`. The default
download folder `downloads` is beside it. Where the two are depends on how you installed rDownloader:

| Installed through | Your data |
| --- | --- |
| Windows installer | `%LOCALAPPDATA%\rDownloader` |
| deb or rpm package, apt or dnf | `~/.local/share/rdownloader` |
| Portable archive | The folder of the archive |
| Homebrew | `$(brew --prefix)/var/rdownloader` |
| Scoop | Scoop's persist folder for rdownloader |
| winget | `%LOCALAPPDATA%\Microsoft\WinGet\Packages\degoya.rDownloader_…` |
| Container image | The `/config` mount |

A [storage root](storage-categories-and-rules) that you set up yourself stays where you put it.

To move from the portable archive to an installer or back, see
[Moving to another kind of installation](installation-reference#moving-to-another-kind-of-installation).

## Other ways to install

### Windows installer (MSI)

The installer is for **your user only** and asks for no administrator rights. Your Start menu gets a folder
*rDownloader*:

| Entry | What it does |
| --- | --- |
| **rDownloader** | Starts the service and the capture agent |
| **rDownloader Capture** | Starts only the capture agent, for a service on a NAS or another PC |
| **Stop rDownloader** | Stops both |

The installer also exists in German (`-de.msi`), Spanish (`-es.msi`) and French (`-fr.msi`).

**To upgrade**, run the newer installer, or let rDownloader do it with
[Install and restart](updates). It stops the running programs first and keeps your data and the
start at login.

**To uninstall**, use Windows' *Settings → Apps*. This stops both programs and removes them, but never your
data in `%LOCALAPPDATA%\rDownloader`.

Installing without a window, and all switches, are in the
[reference](installation-reference#windows-installer-switches-and-exit-codes).

### Linux packages (deb and rpm)

Every release also has `.deb` and `.rpm` files for x86-64 and 64-bit ARM. Install a downloaded file like this:

```bash
sudo apt install ./rdownloader-linux-x86_64.deb    # Debian, Ubuntu
sudo dnf install ./rdownloader-linux-x86_64.rpm    # Fedora
```

The package starts nothing by itself. Use the `systemctl` commands [above](#linux), or choose **rDownloader** in
your desktop's application menu. That entry starts the service if needed and opens your browser.

After an upgrade, the old program keeps running until you restart it:

```bash
systemctl --user restart rdownloader
```

Removing the package keeps your data in `~/.local/share/rdownloader`.

The service saves files so that only your user can read them. If a media server that runs as another user
should read them, see
[The systemd units](installation-reference#the-systemd-units). To start the capture agent at login, see
[Running it at login](#running-it-at-login).

### apt and dnf repository

The repository at <https://degoya.github.io/rdownloader-packages> has the packages of every release. Once it is
set up [as above](#linux), `apt upgrade` and `dnf upgrade` install each new release. Beta versions are not in
it. Install those from their file on the release page.

How to check the signing key and how to go back one version is in the
[reference](installation-reference#the-apt-and-dnf-repository-in-detail).

### Homebrew, Scoop and winget

These package managers install and upgrade rDownloader with one command. They carry stable releases only.

**Homebrew** works on macOS and on Linux. Install it [as above](#macos). To upgrade:

```bash
brew upgrade rdownloader
brew services restart rdownloader
```

Leave the start at login to `brew services`. `rdownloader autostart install` would put the database in another
folder. If the service does not answer after an upgrade on macOS, see
[The keychain after an upgrade](installation-reference#macos-the-keychain-after-an-upgrade).

**Scoop**, for Windows:

```powershell
scoop bucket add rdownloader https://github.com/degoya/scoop-rdownloader
scoop install rdownloader
start-rdownloader
```

**winget**, for Windows. Open a new terminal before the second command, because the old one does not know it
yet:

```powershell
winget install degoya.rDownloader
start-rdownloader
```

With Scoop and winget, stop rDownloader and the capture agent with `stop-rdownloader` before you upgrade.
Then run `scoop update rdownloader` or `winget upgrade degoya.rDownloader`. Your data stays.

> **winget can delete your data on uninstall.** With `--purge`, or if your winget settings purge portable
> packages, the folder with your data goes too.

Folders, log files and the start at login are in the
[reference](installation-reference#homebrew-scoop-and-winget-in-detail).

### Portable archive

Extract the archive to a folder you can write to, and start it there. Everything stays in that folder.

| System | Archive | Start | Stop |
| --- | --- | --- | --- |
| Windows | `rdownloader-windows-x86_64.zip` | `start-rdownloader.bat` | `stop-rdownloader.bat` |
| Linux | `rdownloader-linux-x86_64.tar.gz`, `rdownloader-linux-aarch64.tar.gz` for 64-bit ARM | `./start-rdownloader.sh` | `./stop-rdownloader.sh` |
| macOS | `rdownloader-macos-aarch64.tar.gz` for Apple Silicon, `rdownloader-macos-x86_64.tar.gz` for Intel | `./start-rdownloader.command` | `./stop-rdownloader.command` |

On the first start, your browser opens the [setup assistant](first-run). If it does not, open
<http://127.0.0.1:8710/> yourself.

<a id="starting-the-service-by-hand"></a>

This starts the service and the capture agent. How to start only one of them, and which start messages are
harmless, is in the [reference](installation-reference#the-launchers-of-the-portable-archive).
To start the service from a terminal, see
[Starting the service by hand](installation-reference#starting-the-service-by-hand).

<a id="building-from-source"></a>

To build rDownloader yourself, see [Building from source](building-from-source).

## Running it at login

- **Windows installer:** tick **Start the rDownloader service at every login** on its last page.
- **deb or rpm:** `systemctl --user enable --now rdownloader`
- **Homebrew:** `brew services start rdownloader`
- **Scoop or winget:** `rdownloader autostart install`
- **Portable archive:** in the folder of the archive, `.\rdownloader.exe autostart install` on Windows and
  `./rdownloader autostart install` on Linux and macOS

If you did not tick the box of the Windows installer, run this in PowerShell:

```powershell
& "$env:LOCALAPPDATA\Programs\rDownloader\rdownloader.exe" autostart install
```

The capture agent has its own start at login. If you installed only the agent, use **Start at login** in its tray
menu. The menu does not have this entry when the agent is installed together with rDownloader. The commands for that,
and how to switch it off, are in the [reference](installation-reference#start-at-login-in-detail).

## Stopping the service

A clean stop saves the queue and the progress of every download. Everything continues at the next start.

- **Windows installer:** **Stop rDownloader** in the Start menu
- **deb or rpm:** `systemctl --user stop rdownloader`
- **Homebrew:** `brew services stop rdownloader`
- **Scoop or winget:** `stop-rdownloader`
- **Docker:** `docker stop -t 70 rdownloader`. Without `-t 70`, Docker waits only 10 seconds, unless you created the
  container with `--stop-timeout 70` as above
- **Portable archive:** in the folder of the archive, `.\rdownloader.exe stop` on Windows and `./rdownloader stop` on
  Linux and macOS. The stop script does it too and also stops the capture agent

The service may need up to 60 seconds to save everything. The stop scripts and the Start menu entry end it by force
if it takes longer than they wait: [how long they wait](installation-reference#how-long-each-way-waits). What was not
saved is recovered at the next start.

On Windows, do not just close a console window in which rDownloader runs. Windows then ends it after a few seconds,
saved or not.

Options and exit codes for scripts are in the
[reference](installation-reference#rdownloader-stop-in-detail).

## Upgrading

rDownloader looks for new releases by itself and shows them in the sidebar. The Windows installer and the
portable archive then update themselves with one click. With a package manager or a container, rDownloader
shows you the command. See [Updates](updates).

> **Before you replace anything by hand, back up the `data` folder.** It holds the database, the stored passwords
> and the plugins. See [Backup and restore](backup-and-restore).

By hand it is always the same: stop rDownloader, install the new version over the old one, and start it again.
What happens to the database and the plugins is in the
[reference](installation-reference#what-an-upgrade-changes).

## Related pages

- [First run](first-run)
- [Installation reference](installation-reference)
- [Updates](updates)
- [Docker and NAS](docker-and-nas)
- [Synology NAS](synology)
- [External tools](external-tools), for example yt-dlp and ffmpeg
- [Support matrix](support-matrix)
- [Desktop capture agent](capture-agent)
