# Docker and NAS

The container image carries the service, the embedded web interface and the external helper
binaries. It does **not** carry the desktop capture agent — on a NAS, use the
[browser extension](browser-extension) or run the agent on your desktop against
the remote service.

Images are published for `linux/amd64` and `linux/arm64` to the GitHub Container Registry
(`ghcr.io`), built by the project's GitHub release workflow for every version tag and tagged with
the version (`v1.2.3`) and `latest`. They are signed with cosign and carry an SBOM and build
provenance.

## Quick start

```bash
docker compose -f docker/compose.yml up -d
```

Then open <http://127.0.0.1:8710> and work through the
[setup wizard](first-run).

> **The first start takes about a minute.** The service installs the bundled plugin packages and
> loads the resolver components and intake parsers before it begins listening — which is why the
> health check has a 90-second start period. `docker logs -f rdownloader` shows progress; the line
> to wait for is `rDownloader listening`.

## Running the published image

```bash
docker run -d --name rdownloader \
  -p 127.0.0.1:8710:8710 \
  -v rdownloader-config:/config \
  -v /srv/media/movies:/media/movies \
  -e PUID=1000 -e PGID=1000 -e TZ=Europe/Berlin \
  ghcr.io/degoya/rdownloader:latest
```

Verify the signature before you trust it:

```bash
cosign verify ghcr.io/degoya/rdownloader:latest \
  --certificate-identity-regexp 'https://github.com/degoya/rDownloader/.*' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

The compose example publishes on the host loopback only, runs as an unprivileged user with
`no-new-privileges`, and keeps `/config` and `/downloads` as persistent mounts.

## Volumes

| Path | Holds | Back up |
| --- | --- | --- |
| `/config` | SQLite database, installed plugins, encrypted credentials, `vendor/` | **Yes** |
| `/downloads` | Fallback destination for a download with no category | Your call |

### Mount every path you use as a storage root

**This is the one mistake that costs data.**

`/downloads` is not hard-wired — it is only the fallback the scheduler uses when a download has no
category. [Storage roots](storage-categories-and-rules) are free absolute paths, and you
are meant to have several: `/media/movies`, `/media/series`, `/media/music`.

If you configure a storage root at a path that is **not mounted**, the directory is created inside
the container's writable layer. Downloads run normally, everything looks healthy, and all of it is
deleted the moment the container is removed or recreated — which includes every image update.

rDownloader detects this and says so: such a root gets a **NOT PERSISTENT** badge in
**Settings → Storage & rules**, an explanation above the form, and a note on the readiness card in
**Settings → System**. It is a warning, not a refusal, so a deliberate throwaway setup still works.
But if you see that badge, fix the mount before you download anything you want to keep.

So: for every storage root you intend to configure, add a volume **first**.

```yaml
volumes:
  - ./config:/config
  - /srv/media/movies:/media/movies
  - /srv/media/series:/media/series
```

Then create the storage roots inside the application, pointing at `/media/movies` and
`/media/series`.

## PUID, PGID and file ownership

A bind mount belongs to a user on the host. Unless the user inside the container has the same
numeric id, **every write into it fails** — this is the single most common reason a NAS setup does
not work.

Find your ids on the host:

```bash
id -u   # -> PUID
id -g   # -> PGID
```

The entrypoint starts as root, adopts those ids, and drops privileges with `gosu` before the
service runs.

`/downloads` is deliberately **not** chowned recursively — on a NAS share that would run for
minutes on every start.

## Time zone

`TZ` defaults to **UTC**. Schedules, quiet hours, bandwidth windows and queue-completion actions
all run on the container's clock, so set it or everything fires at the wrong time:

```yaml
environment:
  TZ: "Europe/Berlin"
```

## External tools in the image

The image ships ffmpeg, yt-dlp, streamlink, gallery-dl, 7-Zip, par2 and Apprise at pinned versions,
visible under **Settings → Tools**. Media downloads, streams, galleries, unpacking, PAR2 repair and
[Apprise notifications](notifications#apprise) therefore work out of the box.

A newer binary can be dropped into `/config/vendor`, which is searched before `PATH`.

**`unrar` is deliberately absent**: it is non-free, and Debian's `unrar-free` cannot read RAR5 —
which 7-Zip can.

See [External tools](external-tools).

## Environment variables

The image sets these defaults:

| Variable | Default |
| --- | --- |
| `RDOWNLOADER_DATABASE` | `/config/rdownloader.sqlite3` |
| `RDOWNLOADER_DOWNLOADS` | `/downloads` |
| `RDOWNLOADER_PLUGIN_ROOT` | `/config/plugins` |
| `RDOWNLOADER_BUNDLED_PLUGINS` | `/usr/local/lib/rdownloader/plugins` |
| `RDOWNLOADER_LISTEN` | `0.0.0.0:8710` |

Plus `PUID`, `PGID`, `TZ` and `RUST_LOG`.

## Synology and other NAS devices

The repository carries a step-by-step Synology walkthrough — preparing the folders, finding the
user ids, creating the container, the first start, and reaching it from outside. The same shape
applies to QNAP, Unraid and TrueNAS.

The three things that decide whether it works:

1. Every storage root has a volume.
2. `PUID`/`PGID` match the folder owner on the host.
3. `TZ` is set.

## Remote access

Do **not** publish the container port directly. Put a TLS reverse proxy in front and tell
rDownloader about it — the trusted range in Docker is the container network, not loopback. See
[Reverse proxy](reverse-proxy).

## Troubleshooting

| Symptom | Where to look |
| --- | --- |
| Container never becomes healthy | `docker logs rdownloader`; wait for `rDownloader listening` |
| Is the service alive? | `curl -fsS http://127.0.0.1:8710/api/v1/health` |
| Environment and paths sane? | `docker exec rdownloader rdownloader doctor` |
| No hoster resolvers | The startup log says `no bundled plugin packages found` |
| Downloads fail with permission errors | `PUID`/`PGID` do not match the folder owner on the host |
| A storage root is badged NOT PERSISTENT | The path is not mounted — add a volume for it |
| Media downloads fail | **Settings → Tools**; try a newer yt-dlp in `/config/vendor` |
| Schedules fire at the wrong time | `TZ` is unset, so the container runs on UTC |

## Related pages

- [Installation](installation)
- [Storage, categories and rules](storage-categories-and-rules)
- [Reverse proxy](reverse-proxy)
- [External tools](external-tools)
- [Troubleshooting](troubleshooting)

**Reference in the repository:**
[`docker/README.md`](https://github.com/degoya/rDownloader/blob/main/docker/README.md),
which carries the full Synology walkthrough.
