# FAQ

## General

**Is rDownloader open source?**
Yes — GNU GPL v3.0 or later. The source is at
<https://github.com/degoya/rDownloader>.

**Where can it run?**
Windows x86-64, Linux x86-64 and ARM64 (glibc 2.39 or newer), macOS Intel and Apple Silicon as
native builds, and as a Docker image for `linux/amd64` and `linux/arm64`. Desktops, NAS devices,
a Raspberry Pi with a 64-bit OS and servers alike.

**Does it include a web interface?**
Yes, embedded in the server binary — nothing separate to deploy. It is a responsive single-page
app at `http://127.0.0.1:8710` by default.

**Which languages is the interface available in?**
English, German, French and Spanish. Auto-detected from the browser, switchable at any time.

**Does it need an internet-facing server?**
No. It binds to loopback by default and is designed to be used locally. Remote access means
putting a TLS reverse proxy in front — see [Reverse proxy](reverse-proxy).

**Can several people use it with separate accounts and roles?**
No, and deliberately not. There is one administrator account. Delegation to scripts, dashboards
and assistants is done with scoped [API tokens](accounts-sessions-and-permissions)
instead of a user model.

## Downloading

**Which sources are supported?**
Direct HTTP/HTTPS, one-click hosters and multihosters, Usenet/NZB, BitTorrent, media sites via
`yt-dlp`, image galleries via `gallery-dl`, livestream recordings via `streamlink`, and FTP, FTPS,
SFTP and WebDAV.

**Do I need a premium hoster account?**
Mostly not. Twelve of the bundled hoster resolvers, the XFileSharing sites among them, can
download through the anonymous flow — countdown and captcha included. An account lifts the speed
and concurrency limits. Multihosters need one by design, and so do the three cloud-storage
resolvers (Dropbox, Google Drive, OneDrive), which sign in through the provider's own OAuth.

**Why does only one free download run at a time per hoster?**
Free flows share the anonymous HTTP client and its cookie jar, and hosters allow one free download
per IP anyway. A second attempt would break the first one's session and earn both an IP block.

**Are media and gallery tools included?**
The Docker image ships them. The native builds do not: install `yt-dlp`, `ffmpeg`, `ffprobe`,
`gallery-dl` and `streamlink` yourself, drop them in the vendor folder, or switch on
[managed tools](external-tools).

**Does rDownloader provide Usenet access?**
No. It is a client — you bring your own NNTP provider and configure it under
**Settings → Usenet**.

**Can it monitor feeds and channels?**
Yes. [Subscriptions](subscriptions) poll channels, playlists, gallery profiles, RSS/Atom
and podcast feeds, and Newznab/Torznab indexers, feeding hits into the LinkGrabber.

**Why is nothing uploading on my torrents?**
Data sharing with other peers is off by default, at the engine — a new installation uploads
nothing. Switch it on deliberately under **Settings → BitTorrent**. Note that downloading without
ever uploading gets clients banned from some private trackers.

## Integrating

**Can it connect to Sonarr, Radarr, Lidarr or Readarr?**
Yes. rDownloader answers as SABnzbd for Usenet and as qBittorrent for torrents. See
[Automation tool compatibility](automation-tool-compatibility) — including the one
step people miss, creating the tool's category on this side.

**What can an AI assistant control?**
Through the built-in MCP server, 179 tools — everything the interface can do: the queue, its
order and renaming, packages and unpacking, the LinkGrabber link by link, the NZB review,
container files, torrents, remote jobs, the statistics, the log and the audit log, site rules
including writing one, post-processing, the managed external tools, storage capacity, the settings
document, and create/update/delete for categories, rules, storage roots, watched folders,
accounts, proxies, NNTP servers, notification targets and rules, subscriptions, stream channels,
automations and plugins, plus the subscription review list and polling, recording
schedules, the power and reconnect status, plugin and automation run history, the metrics and
the diagnostic bundle's preview. What is left out, and why, is listed on the
[MCP server](mcp-server#what-is-deliberately-not-a-tool) page.

**Will an assistant see my passwords?**
No. **No MCP tool takes or returns a credential** — a call carrying one is refused with
`request.credential_rejected`. You create the row over MCP and fill in the secret in the web
interface. You can also issue a read-only token, or one scoped to the queue without
`api:secrets`.

**Can I give a script limited access?**
Yes. Tokens are minted with only the [permission areas](accounts-sessions-and-permissions)
they need, and the issuing form opens on reading alone. Nothing confers stored credentials or
administration implicitly.

**Which plugin types are available?**
Twelve: resolvers, folder crawlers, OAuth providers, auth providers, notification destinations,
post-processing steps, intake parsers, metadata enrichers, stream transforms, remote jobs,
transfer backends and upload destinations. Fifty-two signed components ship with the release. See
[Plugin overview](overview).

**Is there an API?**
Yes — REST under `/api/v1` with a generated OpenAPI document, two Server-Sent Events streams, and
a command line client. See [REST API](rest-api).

## Access and security

**Do I need a password, or can I use a passkey?**
Either. A passkey is an alternative to the password rather than an addition — the authenticator
verifies a PIN or fingerprint, so one step carries both factors. The password keeps working
alongside it, and an optional authenticator code (TOTP) is independent of both.

**Can it run behind a reverse proxy, or under a sub-path?**
Yes, including the API, the event stream and the MCP endpoint. Tell it about the proxy under
**Settings → Security**. See [Reverse proxy](reverse-proxy).

**Can I change the administrator password?**
Yes, under **Settings → Security → Administrator password**, with the current one. The change
ends every other session; API tokens keep working. There is no recovery without the current
password. See
[Accounts, sessions and permissions](accounts-sessions-and-permissions#changing-the-password).

**Why do my passkeys not work at `http://127.0.0.1:8710`?**
A relying party id must be a domain, and browsers reject an address. Use
`http://localhost:8710`, or set an external URL.

**Can I put authentication at the proxy instead?**
Deliberately not supported. A proxy injecting an identity header would have to be trusted
absolutely, and any request reaching the service directly would then be unauthenticated.

**Where are my credentials stored?**
In a local vault encrypted with XChaCha20-Poly1305; the master key comes from the OS keyring, with
a private `0600` fallback on Unix. Settings rows hold only references. See
[Security and privacy](security-and-privacy).

**Can I lock myself out with the login rate limiter?**
No — that is why it is per address rather than per account. This installation has one account, so
counting failures against it would let anyone who can reach the login form lock you out on
purpose.

## Operating

**How do I upgrade?**
Stop the service, replace the binaries, start it again. Migrations run on the first start. Back up
`data/` first — there is no in-app updater for the application; plugins update from their
repositories.

**What do I back up?**
The data directory (`/config` in Docker): the database, the encrypted secret store, the installed
plugins, the password list and your scripts. Separately, the settings bundle under
**Settings → Backup & restore** is the portable copy of your configuration.

**Where do I find out what the service actually did?**
*Logs* in the sidebar: every log record the service kept, redacted before it was stored, filtered
by level, component, code, correlation id or a search in the message. *Audit log* beside it
answers the other question — who asked it to. See
[Diagnostics and maintenance](diagnostics-and-maintenance).

**How do I give somebody enough to help me, without giving them a credential?**
Create a diagnostic bundle at the foot of the *Logs* page. You see an inventory of what it would
hold before it is written, can untick anything the recipient should not get, and nothing is
uploaded anywhere — the file is written on your own machine. It never contains download file names
or contents, credential-bearing URLs, or secrets of any kind.

**Why are my downloads gone after a `docker rm`?**
A storage root at a path that is not mounted as a volume lives in the container's writable layer.
rDownloader badges such a root **NOT PERSISTENT** in the routing view. See
[Docker and NAS](docker-and-nas).

**Why do my schedules fire at the wrong time in Docker?**
`TZ` defaults to UTC. Set it to your own zone.

**Is there an in-app updater or a plugin repository?**
For plugins, yes: Settings → Plugins checks the official plugin repository — and any repository you
add — for updates and offers them after a review of publisher, key and permissions; per plugin
they can also install automatically. See [Installing and trust](installing-and-trust).
The application itself is upgraded by replacing the binaries or the container image.

**Can I scrape it with Prometheus?**
Yes. `/api/v1/metrics` carries the queue, transfer and error figures, and it has a permission area
of its own — `api:metrics` — that reaches nothing else. A scrape token lives in a configuration
file for years, so it is deliberately not a token that can also read anything.

**A settings page is not where I remember it.**
The settings are grouped into six rubrics — General, Downloads, Sources & protocols,
Integrations, Network & security, Administration — and each page has an address of its own.
The overview at **Settings** lists every page; older `?tab=` links still resolve. The grouping is
in [Defaults and limits](defaults-and-limits).

**Something is not working and I do not know where to start.**
[Troubleshooting](troubleshooting) is organised by symptom.
`rdownloader doctor` and the readiness card on **Settings → System** name most misconfigurations
directly, and the log viewer has the detail.

## Related pages

- [Glossary](glossary)
- [Transfer states](transfer-states)
- [Troubleshooting](troubleshooting)
- [The interface](the-interface)
