# Installation

rDownloader ships as a portable archive for Windows, Linux and macOS, through
[Homebrew and Scoop](#homebrew-and-scoop), and as a container image for `amd64` and `arm64`. Nothing needs a system-wide installation: the web interface is compiled
into the server binary, TLS and SQLite are bundled, and the optional helper tools live in one
folder beside the executable.

Two programs come out of a release archive:

| Binary | What it is | Needed? |
| --- | --- | --- |
| `rdownloader` | The service: download engine, REST API, web interface, scheduler | Always |
| `rdownloader-capture` | The desktop capture agent: Click'n'Load, clipboard, `.nzb` files | Optional, desktop only |

The Windows and Linux archives also carry a **`VERSION.txt`** at their root, so you can tell which
build you have without starting it: the version, the commit it was built from (marked `-dirty`
when the tree had uncommitted changes), the build time in UTC and the platform.

Beside the packages, every release carries **`rdownloader-site-rules.json`**, the project's signed
[site rules](linkgrabber#site-rules--release-pages-recognised-by-rule). No rule is built
into the program: import the file under **Settings → Site rules → Import rules** if you want release
pages recognised. It also carries **`rdownloader-plugin-index.json`**, the signed index of the
release's plugins that the built-in official [plugin
repository](installing-and-trust#plugin-repositories) reads — nothing to download by
hand.

The container image contains the service only. On a NAS or a server, pair the
[browser extension](browser-extension) or run the capture agent on your desktop
against the remote service instead.

## Homebrew and Scoop

From 1.6.0 a package manager installs and upgrades rDownloader with one command.

**Homebrew** (macOS on Apple Silicon and Intel, Linux on x86-64 and arm64):

```bash
brew install degoya/rdownloader/rdownloader
brew services start rdownloader        # now and at every login
```

Then open <http://127.0.0.1:8710/> for the [setup wizard](first-run). The service runs in
`$(brew --prefix)/var/rdownloader`: the database, the secret store and the installed plugins in
`data/`, the default download folder in `downloads/`, the log in
`$(brew --prefix)/var/log/rdownloader.log`. `brew upgrade rdownloader` keeps all of it; restart
with `brew services restart rdownloader`. Leave the login start to `brew services` — `rdownloader
autostart install` would run the service in the installed version's folder and keep its database
there, not in `var/rdownloader`. `rdownloader-capture` is installed beside it; to start it at every login as well, pair
it once and use its own formula:

```bash
brew install degoya/rdownloader/rdownloader-capture
rdownloader-capture configure --token-stdin   # the capture token from Settings → Desktop client
brew services start rdownloader-capture
```

On macOS it runs in your login session with its tray icon ([capture
agent](capture-agent#with-homebrew)). The external tools come from Homebrew as
well, for example `brew install ffmpeg yt-dlp`. The macOS binaries are ad-hoc signed, not
notarized; a Homebrew download carries no quarantine flag, so Gatekeeper lets them run. Linux still
needs glibc 2.39 or newer (below).

**Scoop** (Windows x86-64):

```powershell
scoop bucket add rdownloader https://github.com/degoya/scoop-rdownloader
scoop install rdownloader
start-rdownloader
```

The launchers (`start-rdownloader`, `stop-rdownloader`, `start-capture`, `stop-capture`) and both
executables are on `PATH`, and the Start menu has *rDownloader* and *rDownloader Capture*. The
launchers run the service in the app folder, and Scoop keeps its `data` and `downloads` folders in
its persist folder, so `scoop update rdownloader` keeps the database, the plugins and the
downloads. Stop the service and the capture agent before updating. Typed into a shell,
`rdownloader serve` uses the current folder instead, as it does from the archive.

To start both at every login, pair the capture agent once and register them:

```powershell
rdownloader autostart install
'<TOKEN>' | rdownloader-capture configure --token-stdin   # the capture token from Settings → Desktop client
rdownloader-capture autostart install
```

The login entries — and `rdownloader-capture scheme install` and `association install` — name
Scoop's `current` folder, not the version folder, so they survive `scoop update rdownloader` and
`scoop cleanup` without being installed again.

## Windows

1. Extract the release archive anywhere you have write access — no installer, no registry
   entries needed.
2. Run `start-rdownloader.bat`. It starts the service and the capture agent; pass `server` or
   `capture` to start only one of them.
3. Open <http://127.0.0.1:8710/> and work through the [setup wizard](first-run).
4. Run `stop-rdownloader.bat`, then `start-rdownloader.bat` again so the settings take effect.

**Server on a NAS, capture agent on this PC.** Double-click `start-capture.bat`: it starts only the
capture agent, and `stop-capture.bat` stops it. Pair it once — the service's web interface shows the
command under Settings → Desktop client. Until then the start reports that it is not paired yet.

The EXE files link the MSVC runtime statically, so no Visual C++ redistributable is required, and
they carry a long-path manifest.

Two messages during startup are **not** failures and need no action: the capture agent has not
been paired yet, and something already listens on Click'n'Load port `9666` — usually a second
capture agent from autostart, or JDownloader. Anything else is a real failure, and the batch
launcher keeps its window open so the reason stays readable. Set `RDOWNLOADER_NO_PAUSE=1` to
suppress that pause for an unattended run.

## Linux

Extract the archive and use the launchers next to the executables:

```bash
./start-rdownloader.sh                 # service + capture agent
./start-rdownloader.sh server          # service only
./stop-rdownloader.sh capture          # capture agent only
./start-capture.sh                     # capture agent only, server on a NAS or in Docker
./stop-capture.sh
```

Logs are appended below `logs/`, PID files are kept below `run/`.

There are two Linux archives: `rdownloader-linux-x86_64.tar.gz` for x86-64 and
**`rdownloader-linux-aarch64.tar.gz`** for 64-bit ARM, a Raspberry Pi with a 64-bit OS included.
Both are built on Ubuntu 24.04 and **need glibc 2.39 or newer**: Ubuntu 24.04 and later, Debian 13,
current Fedora and Arch. On Debian 12 or Raspberry Pi OS bookworm (glibc 2.36) they do not start
(`GLIBC_2.39 not found`) — use the [container image](#docker) there, which carries its own glibc.

The capture agent on Linux is always headless — no tray icon is linked in deliberately. Its status
comes from the systemd user unit that `autostart install` writes.

## macOS

Extract the archive and use the `.command` launchers:

```bash
./start-rdownloader.command            # service + capture agent
./stop-rdownloader.command all
./start-capture.command                # capture agent only, server on a NAS or in Docker
./stop-capture.command
```

Separate builds exist for Intel (`x86_64-apple-darwin`) and Apple Silicon
(`aarch64-apple-darwin`). The archive also contains `rDownloader Capture.app`, the helper that
makes `.nzb` file association work; keep it next to `rdownloader-capture`.

## Docker

```bash
docker compose -f docker/compose.yml up -d
```

The compose example publishes the service on the host loopback only, adopts the host user through
`PUID`/`PGID`, and keeps `/config` and `/downloads` as persistent mounts. The image carries the
external helpers the service shells out to — ffmpeg, yt-dlp, streamlink, gallery-dl, 7-Zip, par2
and Apprise — so media, streams, unpacking, PAR2 repair and Apprise notifications work without
further setup.

> **`/downloads` is only the fallback destination.** Every path you use as a
> [storage root](storage-categories-and-rules) has to be mounted as a volume too.
> Anything written outside a mount lives in the container's writable layer and is lost when the
> container is recreated. rDownloader flags such a root in the routing view and in the readiness
> card rather than letting you find out the hard way.

The full deployment guide is [Docker and NAS](docker-and-nas); a Synology NAS has a
walkthrough of its own, [Synology NAS](synology).

## Running it at login

The portable launchers are meant for portable operation and testing. For a normal per-user start
at login, install autostart for each binary separately:

```bash
rdownloader autostart install
rdownloader-capture autostart install
```

Use both on a local desktop. When the service runs on a NAS, configure only the desktop agent
against the NAS and install only its autostart:

```bash
printf %s '<TOKEN>' | rdownloader-capture configure --service https://nas.example --token-stdin
rdownloader-capture autostart install
```

`--token-stdin` is the documented way to hand the token over. `--token <TOKEN>` still works, but
an argument is readable by every local user through `ps` or the task manager, and the shell keeps
it in its history.

**A service address that is neither loopback nor `https` is refused at pairing time**, because the
capture token rides on every poll and for the whole life of the event stream.
`--allow-insecure-service` accepts one for a network you vouch for. Pairings made before that rule
keep working — it is enforced when pairing, not when connecting — and the agent writes a warning
naming the address on every start until you pair again over `https`.

`autostart remove` on either binary disables future login starts without stopping the process
that is currently running. Linux uses systemd user units, macOS uses LaunchAgents, and Windows
uses a windowless per-user launcher.

## Starting the service by hand

```bash
rdownloader serve \
  --database data/rdownloader.sqlite3 \
  --downloads downloads \
  --listen 127.0.0.1:8710
```

Every flag has an environment variable:

| Flag | Environment variable | Default |
| --- | --- | --- |
| `--database` | `RDOWNLOADER_DATABASE` | `data/rdownloader.sqlite3` |
| `--downloads` | `RDOWNLOADER_DOWNLOADS` | `downloads` |
| `--listen` | `RDOWNLOADER_LISTEN` | the `ui_port` setting, else `127.0.0.1:8710` |
| `--plugin-root` | `RDOWNLOADER_PLUGIN_ROOT` | `data/plugins` |
| `--bundled-plugins` | `RDOWNLOADER_BUNDLED_PLUGINS` | `plugins/` next to the executable |

`--listen` and `RDOWNLOADER_LISTEN` always win over the `ui_port` setting, so a bad port entered
in the interface can never lock you out.

## Upgrading

Stop the service, replace the binaries with the new release, and start it again — or let
`brew upgrade` or `scoop update` do it ([above](#homebrew-and-scoop)). The database
migrates itself on the first start, and a bundled plugin **strictly newer** than the installed one
is installed automatically; the older version stays and can be removed from the plugin list once
nothing is bound to it. There is no in-app updater for the application itself; plugins update
from their [repositories](installing-and-trust#updates).

> **When a release raises the plugin contract**, plugins built against the previous contract no
> longer load. The bundled ones are replaced by the upgrade, and queued downloads re-resolve by
> themselves; a third-party plugin has to be rebuilt. The one download that has to be started
> again is one in progress on a transfer-backend plugin. See [Plugin overview](overview).

Back up `data/` — it holds the database, the encrypted secret store and the installed plugins —
before replacing anything. See [Backup and restore](backup-and-restore).

## Building from source

Building needs Rust 1.98, Node 24 and npm 11, and the web frontend must be built before the first
`cargo build` because it is embedded into the binary. The whole procedure, for every platform, is
on [Building from source](building-from-source).

## Related pages

- [First run](first-run) — the setup wizard
- [Docker and NAS](docker-and-nas)
- [Synology NAS](synology)
- [External tools](external-tools) — yt-dlp, ffmpeg and friends
- [Desktop capture agent](capture-agent)

**Reference in the repository:**
[`README.md`](https://github.com/degoya/rDownloader/blob/main/README.md) ·
[`docker/README.md`](https://github.com/degoya/rDownloader/blob/main/docker/README.md)
