# Docker and NAS

On a NAS or a small server, rDownloader runs as a **container**: a ready-made package that brings
everything the program needs. You use it from the browser of any device at home.

You have a Synology? [Synology NAS](synology) goes through every click. Unraid and TrueNAS have
[ready files](#synology-and-other-nas-devices).

## Before you start: folders that keep your files

> **A folder you do not connect to the container is deleted with it.** Every update replaces the
> container. Downloads in a folder that is not listed under `volumes` are then gone.

`/downloads` needs its line too. Without one, Docker puts the files into a nameless volume of its own. A
container you create again may no longer see them, and rDownloader does not warn you.

So list every folder you want to download to **before** the first download. Details are under
[Mount every path you use as a storage root](#mount-every-path-you-use-as-a-storage-root).

<a id="quick-start"></a>
<a id="running-the-published-image"></a>

## Start the published image

An image is the file a container is started from. rDownloader's is published with every release.

1. Create a folder for rDownloader, for example `/srv/rdownloader`, and in it the folders `config` and
   `downloads`.
2. Find the numbers of the user who owns your folders. Sign in to the server as this user, over SSH or in
   its terminal, and run:

   ```bash
   id -u   # the number for PUID
   id -g   # the number for PGID
   ```

3. Save this as `compose.yml` in the folder. Change the two numbers and the time zone:

   ```yaml
   services:
     rdownloader:
       image: ghcr.io/degoya/rdownloader:latest
       container_name: rdownloader
       restart: unless-stopped
       stop_grace_period: 70s
       ports:
         - "8710:8710"
       volumes:
         - ./config:/config
         - ./downloads:/downloads
         # One line for every further folder. Create it first, as your user:
         # - /srv/media/movies:/media/movies
       environment:
         PUID: "1000"
         PGID: "1000"
         TZ: "Europe/Berlin"
       cap_drop: [ALL]
       cap_add: [CHOWN, DAC_OVERRIDE, SETGID, SETUID]
       security_opt: ["no-new-privileges:true"]
   ```

4. Start it from that folder. **Set the password right after the start.** Until then, the first person in
   your network who opens the page can set it and owns the installation.

   ```bash
   docker compose up -d
   ```

5. Open `http://<address of the server>:8710` and follow the
   [setup wizard](first-run).

**The first start takes about a minute**, longer on a slow NAS, because the plugins are installed.
`docker logs -f rdownloader` shows the progress. Wait for `rDownloader listening`.

> **Do not forward port 8710 in your router.** The connection is not encrypted. For access from
> outside, see [Remote access](#remote-access).

With `"127.0.0.1:8710:8710"` under `ports`, only the computer itself reaches rDownloader.

**To update,** take a [backup](backup-and-restore) first. Then run `docker compose pull` and
`docker compose up -d`.

**To stop it by hand,** use `docker stop -t 70 rdownloader`. rDownloader needs up to 60 seconds to save
everything, and Docker otherwise ends it after 10. `stop_grace_period` in the file does the same for
`docker compose`.

### Without a compose file

This is for you if you start containers with single commands. Create the folders on the left first. Written
like this, only the same computer can open rDownloader. For your whole network, write `-p 8710:8710`.

```bash
docker run -d --name rdownloader --restart unless-stopped --stop-timeout 70 \
  -p 127.0.0.1:8710:8710 \
  -v rdownloader-config:/config \
  -v /srv/rdownloader/downloads:/downloads \
  -v /srv/media/movies:/media/movies \
  -e PUID=1000 -e PGID=1000 -e TZ=Europe/Berlin \
  --cap-drop ALL --cap-add CHOWN --cap-add DAC_OVERRIDE \
  --cap-add SETUID --cap-add SETGID \
  --security-opt no-new-privileges:true \
  ghcr.io/degoya/rdownloader:latest
```

## Volumes

A volume connects a folder of your server to a path inside the container. On the left stands your
folder, on the right the path rDownloader sees.

| Path in the container | What it holds | Back up |
| --- | --- | --- |
| `/config` | The database, plugins, encrypted credentials and `vendor/` | **Yes** |
| `/downloads` | Downloads whose category has no folder of its own | As you like |

### Mount every path you use as a storage root

A [storage root](storage-categories-and-rules) is a folder rDownloader downloads to. You can
have several, for example `/media/movies` and `/media/series`.

**If its path is not a volume, everything looks normal, but the files lie inside the container.** They
are deleted when the container is removed or replaced, and every update of the image replaces it.

1. Add a line for each folder first:

   ```yaml
   volumes:
     - ./config:/config
     - ./downloads:/downloads
     - /srv/media/movies:/media/movies
     - /srv/media/series:/media/series
   ```

2. Then create the storage roots in rDownloader with the paths on the right: `/media/movies` and
   `/media/series`.

rDownloader marks a storage root without a volume with **NOT PERSISTENT** under **Settings → Storage &
rules → Storage roots**, and warns on the readiness card under **Settings → System → Status**. It does
not stop you. Add the volume before you download anything you want to keep.

Plex, Jellyfin or Emby in a container of its own needs the same folders as a library. How rDownloader
then starts a library scan is under
[Plex, Jellyfin and Emby](notifications#media-server-in-docker).

## PUID, PGID and file ownership

`PUID` and `PGID` are the numbers of the user and the group rDownloader writes files as. They have to
match the owner of your folders. **If they do not, rDownloader cannot write there.** This is the most
common reason why a NAS setup does not work.

`id -u` and `id -g` show the numbers of the user you are signed in as.

- Both have to be numbers above 0. With anything else the container does not start, and `docker logs`
  names the reason. If you leave them out, the image uses 10001.
- `0` is the administrator (root). The container accepts it only with `RDOWNLOADER_ALLOW_ROOT=1`.
- At every start the container makes `/config` with all its content, and the folder `/downloads`
  itself, the property of this user. It does not touch files already in `/downloads`, nor any other
  folder. Give the user write access there yourself.

## Time zone

rDownloader has two clocks. Set both:

| Clock | What follows it | When not set |
| --- | --- | --- |
| `TZ` in the compose file | Automations at a set time, subscriptions with a cron schedule, date and time in notifications | UTC |
| The time zone under **Settings → Bandwidth** | Bandwidth windows, quiet hours, the reconnect window, the time spans of a package, the window for automatic updates and restarts | The one from the first step of the setup assistant, normally that of your browser. Otherwise `Europe/Berlin` |

The full backup and each recording schedule have a time zone of their own. More on the second clock is
under [The schedule](bandwidth-and-power#the-schedule).

## Synology and other NAS devices

**Synology:** follow [Synology NAS](synology). The same steps work in principle on QNAP.

**Unraid** has a template,
[`packaging/unraid/rdownloader.xml`](https://github.com/degoya/rDownloader/blob/main/packaging/unraid/rdownloader.xml).

1. Add it under *Docker → Add Container → Template repositories*, or copy it to
   `/boot/config/plugins/dockerMan/templates-user/` on the flash drive.
2. Check the paths. The template places `/config`, `/downloads` and `/media` below `/mnt/user/`, with
   `PUID` 99 (*nobody*) and `PGID` 100 (*users*).

**TrueNAS SCALE** (24.10 or newer) has a compose file,
[`packaging/truenas/compose.yml`](https://github.com/degoya/rDownloader/blob/main/packaging/truenas/compose.yml).

1. Create the datasets the file mounts.
2. Give the user `apps` (568) write access to them, or set `PUID` and `PGID` to their owner.
3. Replace `tank` in the file with the name of your pool.
4. Paste the file under *Apps → Discover Apps → ⋮ → Install via YAML*.

On every NAS, three things decide whether it works:

1. Every storage root has a volume.
2. `PUID` and `PGID` match the owner of the folders.
3. `TZ` and the time zone under **Settings → Bandwidth** are yours.

## Remote access

Never open port 8710 to the internet. Put a program with encryption in front, a
[reverse proxy](reverse-proxy), and tell rDownloader about it. In Docker, the trusted range is the
[container network](reverse-proxy#in-docker), not `127.0.0.1`.

**Names in the address bar.** An IP address and simple names such as `http://nas:8710` always work. A
name such as `http://nas.lan:8710` is refused until you
[allow it](reverse-proxy#allowed-host-names).

**The password is always asked for.** You can switch the login off only for requests from the same
machine. In a container every request comes from the Docker network, so the switch has no effect.

## Restarting from the interface

After a plugin was installed or updated, rDownloader offers **Restart now**. The container then stops,
and Docker starts it again. **That works only with a restart policy**: `restart: unless-stopped` in the
compose file or `--restart unless-stopped` with `docker run`. Without one the container stays stopped,
and you start it with `docker start rdownloader`.

More is under [Restarting when needed](updates#restarting-when-needed).

## External tools in the image

The image brings ffmpeg, yt-dlp, streamlink, gallery-dl, 7-Zip, par2 and Apprise. Media downloads,
recordings, galleries, unpacking, repair and
[Apprise notifications](notifications#apprise) work right away. **Settings → Tools → Status**
shows the versions.

To use a newer version of a tool, put it into `/config/vendor`. rDownloader looks there first. See
[External tools](external-tools).

**RAR archives can be unpacked, RAR5 included, but not created.** 7-Zip does this with the codec
`7zip-rar`. `unrar` is not in the image.

| Tool | Licence |
| --- | --- |
| `ffmpeg`, `ffprobe` (Debian) | GPL-2.0-or-later |
| `yt-dlp` | Unlicense |
| `streamlink` | BSD-2-Clause |
| `gallery-dl` | GPL-2.0-only |
| `apprise` | BSD-2-Clause |
| `7z` (Debian `7zip`) | LGPL-2.1-or-later, parts BSD-3-Clause |
| RAR codec for `7z` (Debian non-free `7zip-rar`) | unRAR licence: extracting is allowed, creating RAR archives is not |
| `par2` | GPL-2.0-or-later |

The licence texts are in the image under `/usr/share/doc`:

- `<package>/copyright` for the Debian packages
- `rdownloader/python/<package>/` for the Python packages
- `rdownloader/LICENSE` for rDownloader and `rdownloader/THIRD-PARTY-NOTICES.txt` for what it contains
- `rdownloader/SOURCES.txt` says where to get the source code of the installed versions

## Scanning packages with ClamAV

The [malware scan](post-processing#malware-scan) needs the virus scanner ClamAV. It is not in
the image. Run it beside rDownloader:

1. Add this under `services` in your compose file and run `docker compose up -d`:

   ```yaml
     clamav:
       image: clamav/clamav:1.5.4
       restart: unless-stopped
       volumes:
         - ./clamav:/var/lib/clamav
   ```

2. Enter the clamd address `clamav:3310` under **Settings → Post-processing → Malware scan (ClamAV)**.
3. Press **Test clamd**. After the first start ClamAV needs a minute or two before it answers.

ClamAV keeps its virus signatures up to date by itself. The volume saves them across restarts.

ClamAV refuses files above its `StreamMaxLength`, 25 MiB by default. To scan larger files, mount a
`clamd.conf` with a higher value and raise **Largest scanned file** to match.

## Monitoring with Prometheus and Grafana

Prometheus is a program that collects figures over time. rDownloader offers its queue, transfer and
storage figures at `/api/v1/metrics`.

1. Create a token with only the *Metrics* area ticked. See
   [Statistics](statistics#scraping-the-same-figures).
2. Save it as `prometheus/rdownloader.token`. Prometheus runs as user 65534 (`nobody`) and has to be able
   to read the file:

   ```bash
   sudo chown 65534 prometheus/rdownloader.token && chmod 600 prometheus/rdownloader.token
   ```

3. Save this as `prometheus/prometheus.yml`:

   ```yaml
   scrape_configs:
     - job_name: rdownloader
       metrics_path: /api/v1/metrics
       authorization:
         credentials_file: /etc/prometheus/rdownloader.token
       static_configs:
         - targets: ['rdownloader:8710']
   ```

4. Add Prometheus under `services` in your compose file:

   ```yaml
     prometheus:
       image: prom/prometheus:v3.15.0
       restart: unless-stopped
       volumes:
         - ./prometheus/prometheus.yml:/etc/prometheus/prometheus.yml:ro
         - ./prometheus/rdownloader.token:/etc/prometheus/rdownloader.token:ro
   ```

   To keep the collected history when the container is replaced, add a volume on `/prometheus`.

In Prometheus, **Status → Target health** shows the job after the first successful query:

![Prometheus's target health page: the rdownloader scrape pool with its metrics endpoint, its instance and job labels, the last scrape a moment ago and the state UP](images/screenshots/51-prometheus-targets.png)

For charts in Grafana, add Prometheus as a data source (`http://prometheus:9090` from a container in the
same project) and import the [ready dashboard](statistics#scraping-the-same-figures).

## Troubleshooting

| Symptom | What to do |
| --- | --- |
| The container never becomes healthy | Wait for `rDownloader listening` in `docker logs rdownloader`. The health check allows 90 seconds |
| It stayed stopped after **Restart now** | It has no [restart policy](#restarting-from-the-interface). `docker start rdownloader` |
| Is it running at all? | `curl -fsS http://127.0.0.1:8710/api/v1/health` |
| Are the settings and paths right? | `docker exec rdownloader rdownloader doctor` |
| Links of a hoster are not recognised, no hoster plugins | The log says `no bundled plugin packages found`: an image you built yourself, without the plugins |
| Permission errors | [`PUID` and `PGID`](#puid-pgid-and-file-ownership) do not match the owner of the folder |
| **NOT PERSISTENT** on a storage root | Its path has [no volume](#mount-every-path-you-use-as-a-storage-root) |
| Media downloads fail | Look at **Settings → Tools → Status**. Try a newer yt-dlp in `/config/vendor` |
| Schedules run at the wrong time | Check [both clocks](#time-zone) |

More is under [Troubleshooting](troubleshooting#docker).

## About the image

- **Systems:** `linux/amd64` and `linux/arm64`, so also a Raspberry Pi with a 64-bit system.
- **Older Linux:** the image runs where the normal Linux download fails with `GLIBC_2.39 not found`,
  for example on Debian 12 and Raspberry Pi OS bookworm. That download needs glibc 2.39, a basic
  system library, and these systems have 2.36.
- **Versions:** every release has its own tag, such as `v1.2.3`. `latest` follows the newest release.
- **Content:** the same `rdownloader` program as in the Linux download, on `debian:trixie-slim`. The
  desktop capture agent is not included. Use the [browser extension](browser-extension),
  or run the [agent](capture-agent) on your PC and connect it to the server.
- **Rights:** the service runs as your user, not as root. The four capabilities in the compose file are
  needed only at the start, to take on `PUID` and `PGID`.

Every image is signed and comes with a list of its parts (SBOM) and a proof of where it was built. You
can check the signature with cosign:

```bash
cosign verify ghcr.io/degoya/rdownloader:latest \
  --certificate-identity-regexp 'https://github.com/degoya/rDownloader/.*' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

**The file `docker/compose.yml` in the repository is not for this.** It compiles rDownloader from the
source code and needs the whole repository. See
[Building from source](building-from-source#the-container-image).

### Environment variables

These are set in the image. You rarely need to change them.

| Variable | Default |
| --- | --- |
| `RDOWNLOADER_DATABASE` | `/config/rdownloader.sqlite3` |
| `RDOWNLOADER_DOWNLOADS` | `/downloads` |
| `RDOWNLOADER_PLUGIN_ROOT` | `/config/plugins` |
| `RDOWNLOADER_BUNDLED_PLUGINS` | `/usr/local/lib/rdownloader/plugins` |
| `RDOWNLOADER_LISTEN` | `0.0.0.0:8710` |

You can also set `PUID`, `PGID`, `TZ`, `RDOWNLOADER_ALLOW_ROOT` and `RUST_LOG`. Leave `RUST_LOG` out
normally: it overrides the [log level](diagnostics-and-maintenance#the-log-level) you set in rDownloader.

## Related pages

- [Installation](installation)
- [Synology NAS](synology)
- [Storage, categories and rules](storage-categories-and-rules)
- [Reverse proxy](reverse-proxy)
- [External tools](external-tools)
- [Troubleshooting](troubleshooting)
- [`docker/README.md`](https://github.com/degoya/rDownloader/blob/main/docker/README.md) in the repository
