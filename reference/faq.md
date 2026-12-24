# FAQ

## General

**Is rDownloader open source?**
Yes — GNU GPL v3.0 or later. The source is at
<https://github.com/degoya/rDownloader>.

**Where can it run?**
Windows x86-64, Linux x86-64 and ARM64, macOS Intel and Apple Silicon as native builds, and as a
Docker image for `linux/amd64` and `linux/arm64` — desktops, NAS devices, a Raspberry Pi with a
64-bit OS and servers alike. The minimum versions, and which combinations are tested, are on the
[support matrix](support-matrix).

**Does it include a web interface?**
Yes, embedded in the server binary — nothing separate to deploy. It is a responsive single-page
app at `http://127.0.0.1:8710` by default.

**Which languages is the interface available in?**
English, German, French and Spanish. Auto-detected from the browser, switchable at any time.

**Does it need an internet-facing server?**
No. It binds to loopback by default and is designed to be used locally. Remote access means
putting a TLS reverse proxy in front — see [Reverse proxy](reverse-proxy).

**Can several people use it with separate accounts and roles?**
No. There is one administrator account; scripts, dashboards and assistants get scoped
[API tokens](accounts-sessions-and-permissions) instead.

## Downloading

**Which sources are supported?**
Direct HTTP/HTTPS, one-click hosters and multihosters, Usenet/NZB, BitTorrent, media sites via
`yt-dlp`, image galleries via `gallery-dl`, livestream recordings via `streamlink`, and FTP, FTPS,
SFTP and WebDAV.

**Do I need a premium hoster account?**
Mostly not. Thirteen of the bundled hoster resolvers, the XFileSharing sites among them, and
MEGA can download through the anonymous flow — countdown and captcha included. An account lifts
the speed and concurrency limits. Multihosters need one by design, and so do the cloud drives and
cloud-storage services (Google Drive, OneDrive, Dropbox, Box, pCloud, Put.io, Seedr). See
[Hosters and accounts](hosters-and-accounts#the-bundled-providers).

**Why does only one free download run at a time per hoster?**
Hosters allow one free download per IP; a second attempt would break the first one's session and
earn both an IP block. See [Hosters and accounts](hosters-and-accounts#downloading-without-an-account).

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
Sharing with other peers is off by default — a new installation uploads nothing. Switch it on
under **Settings → BitTorrent**. Downloading without ever uploading gets clients banned from some
private trackers.

## Integrating

**Can it connect to Sonarr, Radarr, Lidarr or Readarr?**
Yes. rDownloader answers as SABnzbd for Usenet and as qBittorrent for torrents. See
[Automation tool compatibility](automation-tool-compatibility) — including the one
step people miss, creating the tool's category on this side.

**What can an AI assistant control?**
Through the built-in MCP server, 276 tools — everything the interface can do, from the queue,
the LinkGrabber and remote jobs to categories, rules, accounts, subscriptions, automations,
plugins, the settings, the log and the diagnostic bundle's preview. What is left out, and why, is
listed on the [MCP server](mcp-server#what-is-deliberately-not-a-tool) page.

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
transfer backends and upload destinations. Seventy-three signed components ship with the release. See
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
**Settings → Security → Reachability & reverse proxy**. See
[Reverse proxy](reverse-proxy).

**Can I change the administrator password?** Yes, under **Settings → Security → Sign-in →
Administrator password**, with the current one. The change ends every other session; API tokens keep
working. A forgotten password is reset on the computer rDownloader runs on, with `rdownloader
auth reset-password`. See [Accounts, sessions and
permissions](accounts-sessions-and-permissions#a-forgotten-password).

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
No. It counts failures per address, not per account, so nobody who reaches the login form can
lock you out on purpose.

## Operating

**How do I upgrade?**
rDownloader tells you in the sidebar when a new version is out. The portable archive and the
Windows installer install it themselves with **Install and restart**; with a package manager or the
container image the dialog shows the command. See [Updates](updates).

**What do I back up?**
The data directory (`/config` in Docker): the database, the encrypted secret store, the installed
plugins, the password list and your scripts. Stop rDownloader before you copy it, and keep the copy
private: with the key beside it, it opens every stored credential. A
[full backup](backup-and-restore) is the encrypted way, on a schedule. Separately, the settings bundle under
**Settings → Backup & restore → Configuration** is the portable copy of your configuration.

**Where do I find out what the service actually did?**
*Logs* in the sidebar: every log record the service kept, redacted before it was stored, filtered
by level, component, code, correlation id or a search in the message. *Audit log* beside it
answers the other question — who asked it to. See
[Diagnostics and maintenance](diagnostics-and-maintenance).

**How do I give somebody enough to help me, without giving them a credential?**
Create a diagnostic bundle on the *Diagnostic bundle* tab of the *Logs* page. You see an inventory of what it would
hold before it is written, can untick anything the recipient should not get, and nothing is
uploaded anywhere — the file is written on your own machine. It never contains download file names
or contents, credential-bearing URLs, or secrets of any kind.

**Why are my downloads gone after a `docker rm`?**
A storage root at a path that is not mounted as a volume lives in the container's writable layer.
rDownloader badges such a root **NOT PERSISTENT** in the routing view. See
[Docker and NAS](docker-and-nas).

**Why do my schedules fire at the wrong time in Docker?**
There are two clocks. Automations and subscriptions use `TZ`, which defaults to UTC: set it to your own
zone. Bandwidth windows, quiet hours and the update window use the time zone under **Settings →
Bandwidth**, which is `Europe/Berlin` until you change it. See
[Time zone](docker-and-nas#time-zone).

**Is there an in-app updater or a plugin repository?** For plugins, yes: Settings → Plugins checks
the official plugin repository — and any repository you add — for updates and offers them on its
**Catalogue** tab after a review of publisher, key and permissions; per plugin they can also install
automatically. See [Installing and trust](installing-and-trust). The application checks
for new versions too, and the portable archive and the Windows installer install them on one click;
see [Updates](updates).

**Can I scrape it with Prometheus?**
Yes. `/api/v1/metrics` carries the queue, transfer and error figures behind a permission area of
its own, `api:metrics`, that reaches nothing else — so a scrape token in a configuration file
cannot read anything more. A Grafana dashboard for it comes with the repository; see
[Statistics](statistics#scraping-the-same-figures).

**A settings page is not where I remember it.**
The settings are grouped into six rubrics — General, Downloads, Sources & protocols,
Integrations, Network & security, Administration — and each page has an address of its own.
The overview at **Settings** lists every page. The grouping is in
[Defaults and limits](defaults-and-limits).

**Something is not working and I do not know where to start.**
[Troubleshooting](troubleshooting) is organised by symptom. `rdownloader doctor` and
the readiness card on **Settings → System → Status** name most misconfigurations directly, and the
log viewer has the detail.

## Windows Defender quarantined rDownloader

Microsoft Defender can report `rdownloader-capture.exe` or `rdownloader.exe` as a threat and move
it to quarantine — one tester saw `Trojan:Win32/Bearfoos.A!ml`. The program is then simply gone:
the capture agent does not start at login, and the Start menu entry does nothing.

**What happened.** The `!ml` at the end means a machine-learning verdict, not a match with a known
piece of malware: Defender judged the file by its traits. rDownloader is not code-signed yet, and
a program that starts at login, listens on a local port for Click'n'Load and watches the clipboard
resembles what such a model warns about. It is a false positive. Every release is scanned with
Microsoft Defender before it is published, and a detection stops the release — but Defender on
your PC sees the program run, which a scan on a build machine does not. Since 1.40.1 the agent
starts at login as itself, without a script host or a hidden console, and starts no PowerShell
helpers, which removes the traits that looked most like malware.

**Check that the file is ours** before you restore it. Download the Windows archive of the same
version (`rdownloader-windows-x86_64.zip`) together with `SHA256SUMS` and
`SHA256SUMS.sigstore.json` from the [release page](https://github.com/degoya/rDownloader/releases).
The installers are built from that archive and hold exactly its programs.

1. If you have [cosign](https://docs.sigstore.dev/cosign/system_config/installation/), check that
   `SHA256SUMS` comes from this project's release workflow:

   ```powershell
   cosign verify-blob SHA256SUMS --bundle SHA256SUMS.sigstore.json `
     --certificate-identity-regexp 'https://github.com/degoya/rDownloader/.*' `
     --certificate-oidc-issuer https://token.actions.githubusercontent.com
   ```

2. Check the archive against `SHA256SUMS` — the two values must be equal (upper or lower case
   does not matter):

   ```powershell
   (Get-FileHash rdownloader-windows-x86_64.zip).Hash
   Select-String rdownloader-windows-x86_64.zip SHA256SUMS
   ```

3. After restoring (below), compare the restored program with the one in the archive, for
   example `(Get-FileHash "$env:LOCALAPPDATA\Programs\rDownloader\rdownloader-capture.exe").Hash`
   against the same command on the extracted `rdownloader-capture.exe`.

**Restore it.** Open *Windows Security → Virus & threat protection → Protection history*, select
the entry for the file, and choose **Actions → Restore**. Windows asks for administrator rights.

**Keep it from happening again.** Under *Windows Security → Virus & threat protection → Virus &
threat protection settings → Manage settings → Exclusions → Add or remove exclusions*, choose
**Add an exclusion → File** and pick the program itself — with the installer
`%LOCALAPPDATA%\Programs\rDownloader\rdownloader-capture.exe` (or `rdownloader.exe`; the capture
agent's own installer uses `rDownloader Capture` as the folder), with the archive the file in the
folder you extracted it to. Exclude the file, not a whole folder, and
remove the exclusion once Defender no longer flags the program.

**Report the false positive to Microsoft.** Submit the file from the archive at
<https://www.microsoft.com/en-us/wdsi/filesubmission> as a home customer, choose *Incorrectly
detected as malware/malicious*, and give the detection name from Protection history. Once Microsoft
has corrected its definitions, an update of them (*Virus & threat protection updates → Check for
updates*) clears the verdict. A short note to the project with the version and the detection name
helps too: [open an issue](https://github.com/degoya/rDownloader/issues).

## Related pages

- [Glossary](glossary)
- [Transfer states](transfer-states)
- [Troubleshooting](troubleshooting)
- [The interface](the-interface)
