# FAQ

Short answers, with a link to the page that has the rest.

## General

**Is rDownloader open source?**
Yes, under the GNU GPL v3.0 or later. The source is at <https://github.com/degoya/rDownloader>.

**Where can it run?**
On Windows (x86-64), Linux (x86-64 and ARM64) and macOS (Intel and Apple Silicon), and as a Docker image for
`linux/amd64` and `linux/arm64`. That covers desktops, servers, NAS devices and a Raspberry Pi with a 64-bit
system. The minimum versions are in the [support matrix](support-matrix).

**Does it have a web interface?**
Yes, built in. Open `http://127.0.0.1:8710` in your browser. It also works on a phone.

**Which languages are there?**
English, German, French and Spanish. rDownloader follows your browser, and you can switch at any time.

**Does it need a server on the internet?**
No. By default only your own computer can reach it. To use it from outside, put a proxy with TLS encryption in
front. See [Reverse proxy](reverse-proxy).

**Can several people have their own accounts?**
No. There is one administrator account. Scripts, dashboards and assistants get limited
[API tokens](accounts-sessions-and-permissions) instead.

## Downloading

**What can I download from?**
Direct links, file hosters and multihosters, Usenet, BitTorrent, video sites (`yt-dlp`), image galleries
(`gallery-dl`), livestreams (`streamlink`), and FTP, FTPS, SFTP and WebDAV servers.

**Do I need a premium account at a hoster?**
Mostly not. Thirteen of the bundled hoster plugins, among them the one for XFileSharing sites, and MEGA also
download without an account, with a countdown and a captcha where the hoster asks for them. An account is faster
and allows more downloads at once. Multihosters and cloud drives always need one. See
[Hosters and accounts](hosters-and-accounts#the-bundled-providers).

**Why does only one free download run at a time per hoster?**
Hosters allow one free download per internet address. A second one would break the first and could get you
blocked. See
[Downloading without an account](hosters-and-accounts#downloading-without-an-account).

**Are the video and gallery tools included?**
In the Docker image, yes. Otherwise install `yt-dlp`, `ffmpeg`, `ffprobe`, `gallery-dl` and `streamlink`
yourself, put them into the vendor folder, or let rDownloader fetch them as
[managed tools](external-tools).

**Does rDownloader provide Usenet access?**
No. You need a Usenet provider of your own. Enter it under **Settings → Usenet**.

**Can it watch channels and feeds?**
Yes. [Subscriptions](subscriptions) check channels, playlists, gallery profiles, RSS, Atom and podcast
feeds and indexers, and put new items into the LinkGrabber.

**Why do my torrents upload nothing?**
Sharing with others is off in a new installation. Switch it on under **Settings → BitTorrent**. Some private
trackers ban you if you never upload.

## Integrating

**Does it work with Sonarr, Radarr, Lidarr or Readarr?**
Yes. To them rDownloader looks like SABnzbd for Usenet and qBittorrent for torrents. Remember to create the
tool's category in rDownloader too. See
[Automation tool compatibility](automation-tool-compatibility).

**What can an AI assistant control?**
Through the built-in MCP server, 276 tools. They cover nearly everything the interface can do. What is left out,
and why, is on the [MCP server](mcp-server#what-is-deliberately-not-a-tool) page.

**Will an assistant see my passwords?**
No. **No MCP tool takes or returns a credential.** A call that contains one is refused with
`request.credential_rejected`. The assistant creates the entry, and you type the password in the web interface.
You can also give it a read-only token, or one for the queue without `api:secrets`.

**Can I give a script limited access?**
Yes. Each API token gets only the [permission areas](accounts-sessions-and-permissions) you tick. A
new token can only read at first. Access to stored credentials or to administration is never included
unless you tick it.

**Which types of plugins are there?**
Twelve, and seventy-three plugins come with rDownloader. See the
[Plugin overview](overview#the-twelve-types).

**Is there an API?**
Yes: REST under `/api/v1` with an OpenAPI description, two event streams and a command-line client. See
[REST API](rest-api).

## Access and security

**Password or passkey?**
Either one is enough to sign in. A passkey already checks a PIN or your fingerprint. Your password keeps
working beside it, and you can add a code from an authenticator app (TOTP). See
[Accounts, sessions and permissions](accounts-sessions-and-permissions).

**Does it work behind a reverse proxy or under a sub-path?**
Yes, with the API, the event stream and the MCP server. Enter the proxy under **Settings → Security →
Reachability & reverse proxy**. See [Reverse proxy](reverse-proxy).

**Can I change the administrator password?**
Yes, under **Settings → Security → Sign-in → Administrator password**, with your current one. All other sessions
are signed out, API tokens keep working. If you forgot it, run `rdownloader auth reset-password` on the computer
rDownloader runs on. See
[A forgotten password](accounts-sessions-and-permissions#a-forgotten-password).

**Why do my passkeys not work at `http://127.0.0.1:8710`?**
Browsers accept passkeys only for a name, not for a number address. Open `http://localhost:8710` instead, or set
an external URL.

**Can the proxy do the sign-in instead?**
No, on purpose. rDownloader would have to believe the proxy blindly, and anybody who reached rDownloader
directly would be in without a password.

**Where are my credentials stored?**
In an encrypted vault on your computer (XChaCha20-Poly1305). Its master key is in the keyring of your operating
system. If there is none, it is in a file beside the vault, which on Linux and macOS only you can read. See
[Security and privacy](security-and-privacy).

**Can somebody lock me out with wrong passwords?**
No. Failed attempts are counted per internet address, not for the account. Very many wrong attempts from different
addresses only slow the sign-in down, for everybody and by two seconds at most.

## Operating

**How do I update?**
The sidebar tells you about a new version. With the portable archive and the Windows installer, click **Install
and restart**. With a package manager or Docker, the dialog shows the command. See
[Updates](updates).

**What do I back up?**
Set up the encrypted full backup under **Settings → Backup & restore → Full backup**. It holds the database with
the queue and the settings, your own scripts, the archive password list and most stored credentials.

- **Keep its passphrase safe.** Without it nobody can open the backup.
- Your downloaded files are not in it. What else is missing is under
  [What it does not contain](backup-and-restore#what-it-does-not-contain).
- **A plain copy of the data folder may not be enough.** The master key of the credentials is usually in the
  keyring of the operating system, not in this folder. On another computer the stored credentials may then be
  unreadable.
- **In Docker** there is usually no keyring. The key is then a file in `/config`, so back up the whole folder, not
  only the database.
- **Stop rDownloader before you copy the folder, and keep the copy private.** With the key beside it, it opens every
  stored credential.
- To take only your settings along, use the export under **Configuration** on the same page.

**Where can I see what rDownloader did?**
**Logs** in the sidebar shows what happened, with filters and a search. **Audit log** shows who asked for it. See
[Diagnostics and maintenance](diagnostics-and-maintenance).

**How do I give somebody enough to help me, without a password in it?**
Create a diagnostic bundle on the **Diagnostic bundle** tab of the **Logs** page. You see beforehand what goes
into it and can untick anything. It never contains the names or contents of your downloads, links with
credentials in them, or secrets. Nothing is uploaded. The file stays on your computer until you send it.

**Why are my downloads gone after a `docker rm`?**
They were in a folder that is not mounted as a volume, so they were deleted with the container. rDownloader marks
such a storage folder **NOT PERSISTENT**. See [Docker and NAS](docker-and-nas).

**Why do my schedules start at the wrong time in Docker?**
There are two clocks. Automations and subscriptions follow the variable `TZ`, which is UTC until you set it.
Bandwidth windows, quiet hours and the update window follow the time zone under **Settings → Bandwidth**, which
the setup assistant takes from your browser. See [Time zone](docker-and-nas#time-zone).

**Do plugins and rDownloader update themselves?**
rDownloader checks for new versions of both. Plugin updates are in **Settings → Plugins → Catalogue**, and you
can have them [installed automatically](installing-and-trust#the-catalogue-and-updates). For
rDownloader itself, see [Updates](updates).

**Can Prometheus read the figures?**
Yes, from `/api/v1/metrics`, with a token that has only the area `api:metrics`. Such a token cannot read anything
else. A Grafana dashboard comes with the source code. See
[Statistics](statistics#scraping-the-same-figures).

**Where is a certain setting?**
The page **Settings** lists all pages in six groups: General, Downloads, Sources & protocols, Integrations,
Network & security, and Administration. The defaults are in
[Defaults and limits](defaults-and-limits).

**Something does not work. Where do I start?**
With [Troubleshooting](troubleshooting), which is sorted by symptom. The card on **Settings → System
→ Status** and the command `rdownloader doctor` name most wrong settings directly.

## Windows Defender quarantined rDownloader

Microsoft Defender sometimes reports `rdownloader-capture.exe` or `rdownloader.exe` as a threat, for example as
`Trojan:Win32/Bearfoos.A!ml`, and moves the file to quarantine. The program is then gone: the capture agent does
not start at login, and the Start menu entry does nothing.

**This is a false alarm.** The ending `!ml` means that Defender guessed from the traits of the file. It did not
find known malware. rDownloader is not code-signed yet, starts at login, watches the clipboard and listens on a
local port. That looks suspicious to such a check. Every release is scanned with Defender before it is
published, but Defender on your PC also watches the running program. If you use a version before 1.40.1, update:
newer ones avoid the traits that looked most suspicious.

### 1. Check that the file is ours

Do this before you restore it.

1. Download `rdownloader-windows-x86_64.zip` of the same version, `SHA256SUMS` and `SHA256SUMS.sigstore.json`
   from the [release page](https://github.com/degoya/rDownloader/releases). The installers contain exactly the
   programs of this archive.
2. If you have [cosign](https://docs.sigstore.dev/cosign/system_config/installation/), check that the list of
   checksums comes from this project:

   ```powershell
   cosign verify-blob SHA256SUMS --bundle SHA256SUMS.sigstore.json `
     --certificate-identity-regexp 'https://github.com/degoya/rDownloader/.*' `
     --certificate-oidc-issuer https://token.actions.githubusercontent.com
   ```

3. Compare the archive with the list. Both values must be equal. Upper and lower case do not matter:

   ```powershell
   (Get-FileHash rdownloader-windows-x86_64.zip).Hash
   Select-String rdownloader-windows-x86_64.zip SHA256SUMS
   ```

### 2. Restore it

Open *Windows Security → Virus & threat protection → Protection history*, select the entry and choose **Actions →
Restore**. Windows asks for administrator rights.

Then compare the restored program with the one in the archive. Run this command on both files; the values must
be equal:

```powershell
(Get-FileHash "$env:LOCALAPPDATA\Programs\rDownloader\rdownloader-capture.exe").Hash
```

### 3. Keep it from happening again

1. Open *Windows Security → Virus & threat protection → Virus & threat protection settings → Manage settings →
   Exclusions → Add or remove exclusions*.
2. Choose **Add an exclusion → File** and pick the program:
   - with the installer: `%LOCALAPPDATA%\Programs\rDownloader\rdownloader-capture.exe` or `rdownloader.exe`
   - with the capture agent's own installer: the same file in the folder `rDownloader Capture`
   - with the archive: the file in the folder you extracted it to

**Exclude only the file, not a whole folder.** Remove the exclusion once Defender no longer reports the program.

### 4. Report it to Microsoft

Submit the file from the archive at <https://www.microsoft.com/en-us/wdsi/filesubmission> as a home customer.
Choose *Incorrectly detected as malware/malicious* and enter the name from the Protection history. Once Microsoft
has corrected it, *Virus & threat protection updates → Check for updates* brings the correction.

A short note to us with the version and the reported name helps too:
[open an issue](https://github.com/degoya/rDownloader/issues).

## Related pages

- [Glossary](glossary)
- [Transfer states](transfer-states)
- [Troubleshooting](troubleshooting)
- [The interface](the-interface)
