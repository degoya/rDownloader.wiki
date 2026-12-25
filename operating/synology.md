# Synology NAS

On a Synology NAS, rDownloader runs as a container: a ready-made package that brings everything the
program needs. You set it up as a project in **Container Manager**. This page goes from empty folders to
access from outside.

Steps 1 to 3 are enough for use at home. Every volume, variable and tool is explained on
[Docker and NAS](docker-and-nas).

## Requirements

- **DSM 7.2 or later with Container Manager** from the Package Center. On DSM 7.0 and 7.1 the package is
  called **Docker** and has no project page. There the same compose file works over SSH, with
  `sudo docker-compose up -d` in the project folder.
- **A 64-bit CPU**, x86-64 or ARM64. *Control Panel → Info Center → General* names it. Over SSH,
  `uname -m` prints `x86_64` or `aarch64`. If it prints `armv7l`, the image cannot run. If the Package
  Center does not offer Container Manager at all, your model runs no containers.
- **Space** for the downloads, and a few hundred megabytes for `/config` (database, plugins,
  credentials).

## 1. Prepare the folders

The container needs one folder for its own data and one for every place downloads go. For example:

```text
/volume1/docker/rdownloader/config     own data: database, plugins, credentials, vendor/
/volume1/downloads                     downloads whose category has no folder of its own
/volume1/media/movies                  optional: further storage roots
```

Create them in *File Station*. Container Manager creates the shared folder `docker` itself. Create
`downloads` and `media` as shared folders under *Control Panel → Shared Folder*.

### The user the container runs as

rDownloader writes its files as the user whose numbers you enter as `PUID` and `PGID`. That user needs
**read/write** on every folder above: *Control Panel → Shared Folder → Edit → Permissions*, or *File Station → right-click
the folder → Properties → Permission*.

You have two good choices:

- **Your own DSM user.** The downloads belong to you, and you can edit them over the network as usual.
- **A user created only for the container** (*Control Panel → User & Group → Create*, e.g.
  `rdownloader`), with read/write on exactly these folders and nothing else. The
  service then reaches only what you allowed.

To find the numbers, switch on SSH under *Control Panel → Terminal & SNMP*, sign in with an
administrator account and run:

```bash
id rdownloader
# uid=1030(rdownloader) gid=100(users) groups=100(users)
```

`uid` is `PUID`, `gid` is `PGID`. Usually the first DSM user is `1026` and the group `users` is `100`, but
look up the real values. **Wrong numbers are the most common reason why downloads fail with permission
errors on a Synology.**

> **Do not use root (`PUID=0`).** rDownloader and its helper programs could then reach every share on the
> NAS, and the downloaded files would belong to root.

## 2. Create the project

> **Every folder you download to needs its own line under `volumes`.** Files in any other folder are
> deleted with the next update.

*Container Manager → Project → Create*:

- **Project name**: `rdownloader`
- **Path**: `/volume1/docker/rdownloader`
- **Source**: *Create docker-compose.yml*, and paste:

```yaml
services:
  rdownloader:
    image: ghcr.io/degoya/rdownloader:v1.68.0
    container_name: rdownloader
    restart: unless-stopped
    stop_grace_period: 70s
    ports:
      - "8710:8710"
    volumes:
      - /volume1/docker/rdownloader/config:/config
      - /volume1/downloads:/downloads
      # Every further folder for downloads needs a line of its own:
      # - /volume1/media/movies:/media/movies
    environment:
      PUID: "1026"
      PGID: "100"
      TZ: "Europe/Berlin"
    cap_drop:
      - ALL
    cap_add:
      - CHOWN
      - DAC_OVERRIDE
      - SETGID
      - SETUID
    security_opt:
      - no-new-privileges:true
```

Replace `PUID`, `PGID`, `TZ` and the left-hand paths with your own values.

- **The version** at the end of the `image` line: the newest one is on the
  [releases page](https://github.com/degoya/rDownloader/releases). A fixed version changes only when you
  change it. `:latest` takes the newest release instead, so a container that is created again can move to a
  new version without asking you.
- **`restart: unless-stopped`** starts the container again after a reboot of the NAS and when rDownloader
  [restarts itself](updates#restarting-when-needed). If you stop it yourself, it stays stopped.
- **`stop_grace_period`** gives rDownloader 70 seconds to save everything when it stops. It needs up to 60. Docker
  otherwise ends it after 10.
- **`TZ`** is one of [two clocks](docker-and-nas#time-zone). The other is under **Settings → Bandwidth**.
- **`cap_drop`, `cap_add` and `security_opt`** leave the container only the few rights it needs at its
  start.
- The **health check** is part of the image. You need no line for it.

Leave the optional web portal setting off and finish the wizard. Container Manager downloads the image
and starts the container.

## 3. First start

> **Set the password as soon as the page opens.** Until then, the first person in your network who opens it
> can set the password and owns the installation.

Open `http://<nas-ip>:8710`, for example `http://192.168.1.20:8710`.

**Give it a minute or two.** rDownloader first installs its plugins, which takes longer on a NAS. Until
then Container Manager may show the container as unhealthy. *Container Manager → Container → rdownloader
→ Log* shows the progress. Wait for `rDownloader listening`.

Then the [setup assistant](first-run) opens:

- **The password is always required.** You cannot switch the login off in a container.
- **Use the paths inside the container for storage roots**, so `/downloads` or `/media/movies`, never the
  DSM path. `/volume1/downloads` does not exist in the container. A folder without a volume gets the mark
  **NOT PERSISTENT**, and its files are lost with the next update. See
  [Mount every path you use as a storage root](docker-and-nas#mount-every-path-you-use-as-a-storage-root).

To add another storage root later, add its line under `volumes`, rebuild the project, and then add the
root under **Settings → Storage & rules → Storage roots**.

## 4. Access from outside the NAS

> **Do not forward port 8710 in your router.** Its connection is not encrypted.

Use DSM's reverse proxy instead. It encrypts the connection, and DSM renews the certificate for you.

**The certificate.** A host name such as `rd.example.com` has to point at your public address. Use a
DNS record of your own or a Synology DDNS name under *Control Panel → External Access → DDNS*.
*Control Panel → Security → Certificate → Add* obtains a Let's Encrypt certificate for it. Your
router forwards port 443 to the NAS.

**The proxy rule.** *Control Panel → Login Portal → Advanced → Reverse Proxy → Create*:

| | Protocol | Host name | Port |
| --- | --- | --- | --- |
| **Source** | HTTPS | `rd.example.com` | 443 |
| **Destination** | HTTP | `localhost` | 8710 |

You need no custom headers and no WebSocket setting. Then assign the certificate to the new entry
under *Control Panel → Security → Certificate → Settings*.

**Tell rDownloader about it.** Under **Settings → Security → Reachability & reverse proxy**:

- **External URL**: `https://rd.example.com`. The sign-in cookie is then sent only over encrypted
  connections, and passkeys are tied to this address.
- **Trusted proxies**: the container network, `172.16.0.0/12`, because DSM's requests arrive from there.
  `sudo docker network inspect rdownloader_default` over SSH shows the exact range.
- **Allowed host names**: only for further names such as `nas.example.com`. The external URL, IP addresses
  and simple names like `diskstation` always work. See
  [Allowed host names](reverse-proxy#allowed-host-names).

The details are on [Reverse proxy](reverse-proxy).

## 5. Updates

> **The database only moves forward.** The first start of a new version changes it, and an older version
> should not run on it afterwards. To go back you need the older version *and* the backup from before the
> update.

1. **Take a [full backup](backup-and-restore) first.** For its *Folder or NAS* destination, add a volume,
   for example `- /volume1/backup/rdownloader:/backups`, and enter `/backups` as the folder. The user from
   `PUID` needs **Read/Write** on `/volume1/backup/rdownloader`.
2. **Change the image.** With a fixed version, stop the project, change the version in its YAML (*Container
   Manager → Project → rdownloader*) and rebuild it. Container Manager downloads the new image and creates
   the container again. With `:latest`, *Container Manager → Image* offers the update when a newer image
   exists.
3. **Wait for `rDownloader listening`** in the log, as on the first start.

Everything in `/config` stays, and so do the downloads on their volumes.

## 6. Helper tools

The image brings all the usual [tools](docker-and-nas#external-tools-in-the-image). You install nothing on
the NAS. **Settings → Tools → Status** shows each version and where it was found.

yt-dlp ages fast. Put a newer one into `/volume1/docker/rdownloader/config/vendor`, and it is used instead.
`rclone` is not in the image. If you use it, put it there too. See [External tools](external-tools).

## 7. The browser extension

With the [browser extension](browser-extension) you send links from your browser to the
NAS.

1. Press **Pair** under **Settings → Clients & API → Browser**.
2. Enter the token and the address of the NAS in the extension's options: `http://192.168.1.20:8710` at
   home, or `https://rd.example.com` through the reverse proxy.
3. Press **Test connection** and **Save**. The browser asks once whether it may reach that address.

**Over plain `http` the token is sent unencrypted.** Outside your home network, use the `https` address.

The desktop capture agent does not run on the NAS, but it can run on your PC and connect to it. It accepts
an address on the network only with `https`, unless you
[allow it explicitly](capture-agent).

## Troubleshooting

| Symptom | What to do |
| --- | --- |
| Pulling the image fails with `no matching manifest` | The NAS has a 32-bit ARM CPU. The image needs x86-64 or ARM64 |
| The setup wizard cannot save the download folder, permission error | You entered the DSM path. Enter the path in the container, `/downloads` or a folder below it |
| Downloads fail with permission errors | Compare `PUID`/`PGID` with `id <user>`. Then give that user **Read/Write** on the shared folder; DSM's permissions count more than the folder's owner |
| The project does not start: port 8710 is already allocated | Change only the left number, `"8711:8710"`, and open that port |
| The container stays unhealthy | Wait 90 seconds. After that the container's *Log* names the reason |
| Every device has the same address in the session list | **Trusted proxies** does not cover the container network |

For refused host names, **NOT PERSISTENT** and schedules at the wrong time, see
[Troubleshooting](troubleshooting#docker).

## Related pages

- [Docker and NAS](docker-and-nas)
- [Reverse proxy](reverse-proxy)
- [Backup and restore](backup-and-restore)
- [First run](first-run)
- [Browser extension](browser-extension)
