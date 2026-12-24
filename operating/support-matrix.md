# Support matrix

What rDownloader runs on, which versions it needs, and how well each combination is tested.

Only current browsers and systems are supported. A minimum is the oldest version that can work, not a
promise that it is tested.

| Word in the column **Tested** | What it means |
| --- | --- |
| **Every change** | Tested automatically with every change to rDownloader |
| **Before each release** | Tested before a release comes out, automatically or by hand |
| **After each release** | The published package is installed and tested |
| **Every change to it** | Tested automatically when this part changes, for example its installer |
| **Not tested yet** | Should work, but the project has never run it. Please report if it does not |
| **Not supported** | Works with rDownloader, but without any promise. Reports are welcome |

## Server

| System | Minimum | Tested |
| --- | --- | --- |
| Linux x86-64 | glibc 2.39 | Every change |
| Linux ARM64 | glibc 2.39 | Every change, start only |
| Windows x86-64 | Windows 10 | Every change. Windows 11 by hand before each release. Windows 10 not tested yet |
| Windows ARM64 | – | Not available |
| macOS Apple Silicon | macOS 11 | Every change, start only |
| macOS Intel | macOS 10.12 | After each release |
| Container x86-64 (`linux/amd64`) | Docker or a compatible program | Every change and before each release |
| Container ARM64 (`linux/arm64`) | The same. Also a Raspberry Pi with a 64-bit system | Every change and before each release |

**glibc** is a basic library of Linux. Version 2.39 is in Ubuntu 24.04, Debian 13 and current Fedora and
Arch, but not in Debian 12 or Raspberry Pi OS bookworm. On an older Linux, use the
[container image](docker-and-nas), which brings its own.

What is tested:

- **Linux x86-64**, on Ubuntu 24.04: the full test suite, recovery after a crash and a restart, and the
  start scripts up to a running service. Each release is also built a second time independently and
  compared.
- **Linux ARM64**, on Ubuntu 24.04: the start scripts up to a running service. The test suite runs on x86-64
  only.
- **Windows x86-64**, on Windows Server 2025: the full test suite, recovery after a crash and a restart, and
  the portable version up to a running service.
- **macOS Apple Silicon**, on macOS 15: the start scripts up to a running service, and Homebrew. The test
  suite does not run on macOS.
- **macOS Intel**, on macOS 15: the published download, installed through Homebrew, up to a running service.
- **Container**: the image starts, becomes healthy and keeps its volumes, on a machine of each kind.

The files are called `rdownloader-linux-x86_64.tar.gz`, `rdownloader-linux-aarch64.tar.gz`,
`rdownloader-windows-x86_64.zip`, `rdownloader-macos-aarch64.tar.gz` and `rdownloader-macos-x86_64.tar.gz`.
The image is `ghcr.io/degoya/rdownloader`.

## Desktop capture agent

| System | What it can do there | Tested |
| --- | --- | --- |
| Windows x86-64 | Tray icon, opens `.nzb` files and `rdownloader://` links, starts at login | Every change. The tray icon by hand before each release |
| macOS | Menu-bar icon, opens `.nzb` files, starts at login | Every change. The menu-bar icon by hand before each release |
| Linux | No tray icon. Starts at login (systemd) | Every change: the test suite |

- On Windows, the tests cover storing the token, the start at login and the links, installed through Scoop.
- On macOS, they cover the helper app and the Homebrew formula. The icon is checked through `brew services`.
- Sending a link through a running agent is not tested automatically on any system yet.

See [Desktop capture agent](capture-agent).

## Browser extension and web interface

| Browser | Minimum | Tested |
| --- | --- | --- |
| Chrome, Edge and other Chromium browsers | 153 | Every change. Reviewed by both stores for each release |
| Firefox | 156 | Every change, with Mozilla's checker. Reviewed by the store for each release |
| The web interface | A current browser | Every change. In a real Chromium before each release |

An older browser refuses to install the extension. Installing it from the stores is checked by hand before
each release. Sending a link from the extension into the LinkGrabber is not tested automatically yet. See
[Browser extension](browser-extension).

## External tools

| Tool | Minimum | Tested |
| --- | --- | --- |
| `yt-dlp` | 2023.01.06 | The version check with every change. The real tool not automatically |
| `ffmpeg`, `ffprobe` | 4.4 | As above |
| `gallery-dl` | 1.25.0 | As above |
| `streamlink` | 8.2.0 | As above |
| `unrar`, `rar` | 6.12, for security | The version check with every change. The real tool not tested yet |
| `7z` (7-Zip) | 25.00, for security. p7zip is too old | As for `unrar` |
| `rclone` | None | Not supported |
| PAR2 repair | Built in | Every change, except on macOS |
| ClamAV (`clamd`) | None. Tested with 1.5.4 | Every change, except on macOS |

- **Version check:** reading the version is tested on every system. Refusing a tool that is too old is
  tested on Linux, with a stand-in instead of the real tool.
- **yt-dlp, ffmpeg, gallery-dl, streamlink:** the real tools are in the container image, but no automatic
  test uses them. The managed download of ffmpeg from its real address has not been run yet.
- **rclone:** rDownloader uses four of its commands: copy, move, delete and list. They are tested with a
  stand-in on Linux, never with a real `rclone`.
- **ClamAV:** the scan is tested with a stand-in, and with the real image `clamav/clamav:1.5.4` and the
  harmless EICAR test file. A clamd on a local socket is not tested automatically.

What each tool is for is on [External tools](external-tools).

## Automation clients

| Program | rDownloader answers as | Tested |
| --- | --- | --- |
| Sonarr, Radarr, Lidarr, Readarr with a SABnzbd client | SABnzbd 4.3.3 | Every change, with replayed requests |
| Sonarr, Radarr, Lidarr, Readarr with a qBittorrent client | qBittorrent 4.6.5, Web API 2.9.3 | Every change, with replayed requests |
| Prowlarr | – | Not needed. It manages indexers and uses no download client |

The requests these programs send are replayed on Linux and Windows. A real installation of them has not been
tested yet. All details are on
[Automation tool compatibility](automation-tool-compatibility).

## Packages

| Package | Systems | Tested |
| --- | --- | --- |
| Portable archives from the GitHub release | The five systems under [Server](#server) | Every change |
| Homebrew `degoya/rdownloader` | macOS, Linux x86-64 and ARM64 | Every change on macOS, after each release on all |
| Scoop `degoya/scoop-rdownloader` | Windows x86-64 | Every change, and after each release |
| Container `ghcr.io` | `linux/amd64`, `linux/arm64` | See [Server](#server) |
| Windows installer (`.msi`) | Windows x86-64, for one user | Every change to it. The dialogs by hand before each release |
| deb and rpm packages | Linux x86-64 and ARM64, glibc 2.39 | Every change to them. The menu entry by hand before each release |
| apt and dnf repository `degoya.github.io/rdownloader-packages` | Debian, Ubuntu, Fedora, openSUSE on x86-64 and ARM64 | Every change to it. The published one not tested yet |
| winget `degoya.rDownloader` | Windows x86-64 | Every change to it |

**Betas** come only as a GitHub release and as a container image. Homebrew, Scoop, winget, the apt and dnf
repository and the browser stores carry only stable releases.

What is tested:

- **Portable archives:** the start scripts. Each release has checksums with a signature and a list of its
  parts.
- **Homebrew and Scoop:** installing, starting, and the start at login. After each release also the update
  from an older version, with the data kept. For Homebrew, uninstalling too.
- **Windows installer:** a silent installation, the Start menu, the start, an update with the start at login
  switched on, and an uninstallation that keeps the data. It is called `rdownloader-windows-x86_64.msi`, and
  `-de.msi`, `-es.msi` and `-fr.msi` in German, Spanish and French. Of these three, the German one is
  tested.
- **deb and rpm packages:** the deb on Ubuntu 24.04 and the rpm on Fedora 44, each on x86-64 and ARM64:
  starting, installing again over itself, removing with the data kept, and the menu entry.
- **apt and dnf repository:** installing, updating and going back in a test repository, on Ubuntu 24.04,
  Debian, Fedora and openSUSE Tumbleweed. A repository with an altered index offers nothing.
- **winget:** installing, starting and uninstalling with the data kept, on Windows Server 2025. An update on
  request. Each stable release is sent to winget's community repository, whose review publishes it.

How to install each of them is under [Installation](installation).

## Updates

| Installation | Installs an update itself | Tested |
| --- | --- | --- |
| Portable archive on Linux and Windows | Yes. The old version comes back if the new one does not start | Every change to it |
| Portable archive on macOS | Yes, the same way | Not tested yet, because the macOS machines are expensive |
| Windows installer | Yes. The [first update](updates#when-the-new-version-does-not-start) cannot be taken back by itself | By hand before each release, the service's part with every change |
| deb and rpm packages | No, rDownloader shows the command | Every change |
| Homebrew, Scoop, winget, container | No, rDownloader shows the command | Every change |

The test of the portable archive runs on Ubuntu 24.04 (x86-64 and ARM64) and Windows Server 2025. It does a
real update, and one to a version that ends at once or does not answer correctly; both are taken back. An
interruption at each step is tested with every change.

What an update does is described under [Updates](updates).

## Related pages

- [Installation](installation)
- [Docker and NAS](docker-and-nas)
- [External tools](external-tools)
- [Troubleshooting](troubleshooting)
