# Troubleshooting

Find what you see, and read what to do.

**Look here first:** the checklist under **Settings → System → Status** names most wrong settings.
[`rdownloader doctor`](diagnostics-and-maintenance#rdownloader-doctor) names most of the rest. If you have
an error code such as `storage.capacity_blocked`, search this page for it.

Jump to: [Starting up](#starting-up) · [Installing and updating](#installing-and-updating) ·
[Nothing downloads](#nothing-downloads) · [Hosters and captchas](#hosters-and-captchas) ·
[Media, galleries and streams](#media-galleries-and-streams) · [Usenet](#usenet) · [Unpacking](#unpacking) ·
[Torrents](#torrents) · [Remote transfers](#remote-transfers) ·
[Signing in and access](#signing-in-and-access) · [Docker](#docker) · [Plugins](#plugins) ·
[Diagnostics](#diagnostics) · [Still stuck](#still-stuck)

## Starting up

### `GLIBC_2.39 not found`

Your Linux is too old for the normal download, for example Debian 12 or Raspberry Pi OS bookworm. Use the
[container image](docker-and-nas) instead. What each system needs is on the
[support matrix](support-matrix#server).

### *another rDownloader service already runs on …*

Only one rDownloader may use a data folder. Stop the other one with `rdownloader stop`. `rdownloader doctor`
shows which one runs.

### *listen on …; is another program using this port?*

Another program, or a second rDownloader with its own data folder, uses the port. Close it, or start
rDownloader with another port (`--listen` or `RDOWNLOADER_LISTEN`). Nothing has started yet, so nothing is
damaged.

### *the stored setting `…` cannot be used*

A stored value cannot be read. Stop rDownloader and run the `json_remove` command from the message. The
setting then has its default value. See [When a stored setting stops the
start](diagnostics-and-maintenance#when-a-stored-setting-stops-the-start).

### `secret.master_key_unreadable`

rDownloader may not read the key file of your credentials, mostly because it runs under another user
account. Give that account the right to read the file, or restore the file from a backup. Your credentials
are untouched. See [The secret vault](security-and-privacy#the-secret-vault).

### *the doctor does not migrate beside a running service*

The `doctor` you started is newer than the rDownloader that runs. Stop rDownloader first, or use the
`doctor` of the running version.

### The Windows start window says the capture agent is not paired

That is not an error. Pair it under **Settings → Clients & API → Desktop**, or ignore it if you do not use
the agent.

### The Windows start window says port 9666 is busy

That is not an error. A second capture agent or another download manager already uses the Click'n'Load port.
Decide which of them should keep it.

### The start window closes before I can read the error

It stays open only for a real error. If the environment variable `RDOWNLOADER_NO_PAUSE=1` is set, it never
stays open. Remove the variable.

### rDownloader does not stop

Press Ctrl+C a second time, or send `SIGTERM` again. It then ends at once with exit code 130. Interrupted
work continues at the next start.

### I set a wrong port and cannot get in

Start rDownloader with `--listen` or `RDOWNLOADER_LISTEN`. Both always override the port in the settings.

### A build from source fails in `rd-api`

Build the web interface first. See
[Building from source](building-from-source#running-from-source).

### I cannot find a settings page

**Settings** opens an overview of all pages. The list is also under
[Where the settings live](defaults-and-limits#where-the-settings-live).

## Installing and updating

### *Windows protected your PC*

The installer is not signed for Windows yet. First compare the file with `SHA256SUMS` on the release page.
Then choose **More info → Run anyway**. See
[Windows installer](installation#windows-installer-msi).

### Microsoft Defender removed rDownloader

Defender wrongly takes `rdownloader-capture.exe` or `rdownloader.exe` for malware, for example as
`Trojan:Win32/Bearfoos.A!ml`. Check the file before you restore it. All steps are under [Windows Defender
quarantined rDownloader](faq#windows-defender-quarantined-rdownloader).

### `start-rdownloader` is not found after `winget install`

Open a new terminal. The old one does not know the new program path yet.

### rDownloader does not start at login on Linux, or stays off after **Restart now**

You ran `rdownloader autostart install` before version 1.65. Run it again, and also `rdownloader-capture autostart install`
if you use it. See [Start at login](installation-reference#start-at-login-in-detail).

### The deb or rpm package is installed, but port 8710 does not answer

The package starts nothing by itself. Run
`systemctl --user daemon-reload && systemctl --user enable --now rdownloader`.

### My data is gone after I changed from the portable version to an installed one

It is still there. An installed rDownloader keeps its data in your user folder, not beside the program. Move
`data/` and `downloads/` to the place named under [Where the data
lives](installation#installed-or-portable-where-the-data-lives).

### `secret.unreadable` after moving the data folder

The key for your credentials stayed on the old machine or in the old user account. Enter the credentials
again, or restore a [full backup](backup-and-restore#moving-to-another-machine-or-system). It brings those
of accounts, Usenet servers and indexers. You have to enter those of notification targets again in any case.
`rdownloader doctor` counts how many are affected.

### `update.backup_failed`

The backup before the update failed, so the update did not start. Nothing has changed. The message names the
reason, usually too little free space or the backup passphrase. See
[The backup before an update](updates#the-backup-before-an-update).

### `update.not_enough_space`

There is not enough free space for the update, and nothing has changed. The message names the folder, how much it needs and
how much is free. The copies of the database count too, so a large database needs more. Free space and try again.

### After an update the old version runs again

The new version did not start properly, so rDownloader went back. The dialog names the reason. Please report
it with a [diagnostic bundle](diagnostics-and-maintenance#the-diagnostic-bundle).

### `update.msi_rollback_unavailable`

The first update after installing by hand cannot be taken back by itself, so the new version stayed. Install
the previous one from its release page if you need it. See
[When the new version does not start](updates#when-the-new-version-does-not-start).

### Another `update.…` code

Look it up in the [list of codes](operating-reference#update-and-restart-codes).

### macOS: no answer after `brew upgrade`, the log says `keychain_interaction_refused`

macOS does not let the new program read the stored key and cannot ask you in the background. Start
rDownloader once in a terminal and choose **Always Allow**, or allow it for the item `rDownloader` in
**Keychain Access**. Then start it normally again. Your credentials are not changed. See [The keychain after
an upgrade](installation-reference#macos-the-keychain-after-an-upgrade).

## Nothing downloads

### Everything stays *Queued*

Look whether everything is paused (**Start all**). By default, only three files download at the same time.

### *Blocked*, and a service is named

This kind of download is switched off under **Settings → Services**. Switch it on, and the entries go back
to the queue.

### *Blocked* with `storage.capacity_blocked`

The drive has less free space than the limit you set. Make room and then release the storage root. The block
survives a restart. See [Free space](storage-categories-and-rules#free-space).

### *Retrying* with `download.drive_missing`

The drive of the target folder is not connected. Connect it again, and the downloads continue within about a
minute. If you moved the folder to another place on purpose, restart rDownloader. See
[When a drive disappears](storage-categories-and-rules#when-a-drive-disappears).

### `storage_root.protected_directory`

The folder is one of rDownloader's own folders, contains one or lies inside one. Choose another folder. See
[Storage roots](storage-categories-and-rules#storage-roots).

### Downloads stop at certain times

A [bandwidth profile](bandwidth-and-power) applies, or a traffic budget is used up. The status
shows which one.

### The queue waits because of the battery or a metered connection

You asked for that in the [power settings](bandwidth-and-power). Change them there.

### Every secure download fails with a certificate error

The system has no list of trusted certificates. Install the package `ca-certificates`. `rdownloader doctor`
shows the problem under *TLS / CA certificates*. A custom container image often lacks it.

### The torrent engine does not start, port forwarding was skipped

This has the same cause: install `ca-certificates`. See
[Testing the port](torrents#testing-the-port).

## Hosters and captchas

### A free download waits a long time

Without an account, rDownloader downloads one file at a time from each hoster. A second one would break the
first. See [Hosters and accounts](hosters-and-accounts).

### All free links of one hoster wait

The hoster has blocked your IP address for a while. Wait until the time it names is over, or 15 minutes if
it names none. Downloads with an account are not affected.

### A captcha shows a hint instead of a picture

reCAPTCHA, hCaptcha and Turnstile work only on the hoster's own page. Solve them through the
[browser extension](browser-extension), or set up a solver service.

### The browser extension does not offer the captcha

The extension has to be paired, and it asks only every 30 seconds. Check in its options that it is
connected.

### The captcha service does not solve anything

Test the key under **Settings → Captcha & solver**. You see your balance or the reason. With a wrong key or
no balance, the attempt stops, and you are not asked instead.

### A captcha disappeared after a restart

Open captchas are not saved. The download is in the queue again and asks for a new one.

### An account test ends with "showed no captcha in your browser"

You are probably already signed in at the hoster in your browser. Click **Take over from browser** at the
account, or sign out in the browser and test again. See [Taking a session
over](hosters-and-accounts#taking-a-session-over-from-the-browser).

### Cookies are refused when saving

One of the cookies belongs to another website, or to a whole ending such as `com`. Nothing was saved. Export
only the cookies of the site itself. See
[Where a cookie may go](security-and-privacy#where-a-cookie-may-go).

### `plugin.address_carries_marker`

The address contains `{{`, also in the form `%7B%7B`. That could be used to get at your sign-in data. A real
link does not contain it, so check where the link comes from. See [the
explanation](security-and-privacy#a-credential-placeholder-counts-only-where-the-plugin-wrote-it).

### `download.not_a_file`

The hoster sent a web page instead of the file. The error quotes what it says. rDownloader never saves such
a page as your file.

### `credentials.address_changed`

You changed the address or the provider of an entry, but did not enter its password or key again. Stored credentials are kept
only for the address you entered them for. Enter them again and save. An assistant cannot make this change.
See [the rule](security-reference#a-changed-address-asks-for-the-credential-again).

### The provider of an account is gone

Its plugin was uninstalled. Install it again, or switch the account off.

## Media, galleries and streams

### Only a few formats are offered for a video

`ffmpeg` or `ffprobe` is missing. Without both of them, video and sound cannot be joined. See
[External tools](external-tools).

### `media.merge_ffmpeg_unreachable`

Video and sound were downloaded but not joined, because yt-dlp did not find ffmpeg. Check the path under
**Settings → Tools → Paths** and the result under **Status**. Then retry.

### `media.tool_incompatible`

The named tool is too old or known to be broken. Update it. The error names the version you have, the lowest
one that works and what is blocked.

### A tool has the version `unknown`

Its version could not be read, for example with an FFmpeg made from the newest source. That blocks nothing
here. Only archive tools can be [refused for it](external-tools#the-archive-tools-security-floor), if you
want that.

### "no format selected that can be downloaded"

The page has no downloadable video, or one without any sound. Check the link again or remove it.

### My choice of format finds nothing

The dialog shows how many formats each condition leaves on its own. Loosen the one that leaves none.

### The package says **first 200 only**

The playlist has more than 200 videos. Add the missing ones by their own addresses. See
[Adding a media link](media-downloads#adding-a-media-link).

### *Last probe failed*: *streamlink has no plugin for this URL*

`streamlink` cannot record from this address. Correct it or remove the channel.

### A stream is refused as DRM-protected

rDownloader does not record copy-protected streams. Ordinary AES-128 encryption is no problem.

### Subtitles or chat are missing from a recording

Recordings do not support them. The history notes the reason.

### A private page fails although I set a cookie profile

The profile is switched off, has expired or belongs to another site. rDownloader then stops instead of
downloading the public version. Check the profile.

## Usenet

### NZB downloads do not start

There is no news server, or none is switched on. Add one under **Settings → Usenet** and click **Test**.

### An NZB is refused

It is larger than 64 MiB, or you imported it before. To import it again, delete its entry in the NZB
history.

### PAR2 says the set cannot be used

The repair files themselves are damaged, or they name files outside their package (a full path or `../`). In
the second case rDownloader ignores them on purpose.

### A package is stuck after a failed check

By default, only packages whose check succeeded are processed further. Click **Post-process anyway** on the
package. This applies once and does not change the setting.

## Unpacking

### A package says *Not unpacked*

No unpack program was found, neither `unrar` nor 7-Zip, or the one you set is gone. The archives are kept. Install the
program, then unpack the package again. See [Not unpacked](post-processing#not-unpacked).

### `extract.tool_outdated`

Your `unrar` is older than 6.12 or your 7-Zip older than 25.00. **With those, an archive could write files
anywhere on your system**, so rDownloader does not start them. Get a current version and either

- enter it under **Settings → Tools → Paths → External RAR tool** (for `unrar`),
- put it into the vendor folder (for 7-Zip), or
- remove the old program from `PATH`.

More is under [External tools](external-tools#the-archive-tools-security-floor).

### `extract.tool_too_old`

Your `unrar` is older than 6.10 and cannot be used at all. Replace it in the same way.

### `extract.tool_version_unknown`

The version of `unrar` or 7-Zip could not be read, and **Refuse archive tools of unknown version** is on.
Set the program path to the program itself, or update it. See
[The archive tools' security floor](external-tools#the-archive-tools-security-floor).

### *archive created a hard link*

The archive tried to link to a file outside its folder. **Do not unpack it by hand: it is not safe.**
Nothing has reached the package folder.

### `extract.password_has_quote`

On Windows, 7-Zip cannot take a password with a `"` in it. rDownloader tries the next password. Unpack such
an archive by hand.

## Torrents

### Nothing is uploaded

Sharing is **off by default**. You can switch it on under **Settings → BitTorrent**.

### An option is greyed out

The built-in torrent engine does not support it. `GET /api/v1/torrents/capabilities` lists what it can do.

### Files of the same priority download at the same time

That is normal. rDownloader finishes one priority level after the other, but within a level all files run
together.

### A web seed is shown but not used

rDownloader shows web seeds (BEP 19) but does not download from them.

### All torrents paused by themselves

The network connection you chose for torrents is gone, for example the VPN. They continue when it is back.
**Settings → BitTorrent → Network status** shows which one is missing.

### *Another program holds port …*

Another program, often a second torrent client, uses this port. Choose another **Listen port**, or close the
program and save again.

## Remote transfers

### An SFTP server is blocked, and one fingerprint is shown

rDownloader does not know this server yet. Compare the `SHA256:` value with the one from the server's owner,
and confirm it once.

### An SFTP server is blocked, and **two** fingerprints are shown

The server has another key than before, or one of another type. **Ask its owner before you confirm.** It may
have been set up again, but somebody could also be reading along. rDownloader cannot tell the two apart and
never accepts this by itself.

### `ftp.tls_required`

The stored login asks for FTPS, but the server offers no encryption. Correct the login under **Settings → FTP, SFTP,
WebDAV & S3**. **Without FTPS, your password is sent unencrypted.**

### An upload to WebDAV is refused because the file is too large

An upload over WebDAV takes files up to 60 MiB. The file stays on your computer. For larger files, set the server up as an
rclone remote and choose it as the upload destination. See
[WebDAV and other plugin destinations](post-processing-reference#webdav-and-other-plugin-destinations).

### `sftp.listing_too_large`

The folder has too many entries. Use the address of a subfolder.

### An interrupted transfer does not continue

The file on the server has changed since. The partial file is kept. Start the transfer again.

### An FTP or WebDAV transfer has to start again

The server cannot continue a file in the middle (no `REST` or no `Accept-Ranges`).

## Signing in and access

### `403` with `request.host_not_allowed`

This also reads *This service does not answer to the name …*. You opened rDownloader by a name it does not
know.

1. Open it by its IP address, or by `localhost` on the same machine.
2. Add the name under **Settings → Security → Reachability & reverse proxy → Allowed host names**.

See [Allowed host names](reverse-proxy#allowed-host-names).

### *rDownloader does not answer to this host name* through a Cloudflare Tunnel

Open rDownloader at `http://127.0.0.1:8710` on its own machine, or by its address in your network. Enter the
tunnel's address as the external URL and `127.0.0.1` as trusted proxy. See
[Cloudflare Tunnel](reverse-proxy#cloudflare-tunnel).

### The login is off, but I still have to sign in

**Disable admin login** applies only on the computer rDownloader runs on. From other devices, through a
reverse proxy and in Docker you always sign in.

### After signing in, the login page comes back

rDownloader expects an encrypted connection, but you use plain `http`. Correct **External URL** or **Session
cookie**, see [The settings](reverse-proxy#the-settings).

### All devices have the same address in the session list

rDownloader does not know your reverse proxy. Enter it as a [trusted proxy](reverse-proxy#the-settings).
Until then, all devices also share one limit for failed sign-ins.

### The page is blank under a path such as `/downloads`

Set the [external URL](reverse-proxy#the-settings) with the path in it.

### Passkeys are refused

Without an external URL, passkeys work only at `http://localhost:<port>`, not at `127.0.0.1`. See
[Passkeys need the external URL](reverse-proxy#passkeys-need-the-external-url).

### Passkeys stopped working after the address changed

They are tied to the old address. Sign in with your password and add them again.

### I lost my authenticator

Sign in with a recovery code. If you have none, run this on the machine rDownloader runs on:

- `rdownloader auth reset-password --disable-totp`
- in Docker: `docker exec -it rdownloader rdownloader auth reset-password --disable-totp`

It sets a new password, shows it, and removes the authenticator and its recovery codes. Every session ends.
If you are still signed in somewhere, you can switch the second factor off there with your password instead.

### I want to change the administrator password

Go to **Settings → Security → Sign-in → Administrator password**. You need the current one. All other
sessions end. **API tokens keep working**, so check them too.

### I forgot the administrator password

Run `rdownloader auth reset-password` on the computer rDownloader runs on, or in Docker
`docker exec rdownloader rdownloader auth reset-password`. It shows a new password once and ends all
sessions. Change it afterwards. See
[A forgotten password](accounts-sessions-and-permissions#a-forgotten-password).

### The capture agent cannot be paired over the network

The address has to start with `https`, because the agent sends its token with every request. If you accept
the risk in your own network, use `--allow-insecure-service`.

### The token of an MCP client is always refused

It probably sends two `Authorization` headers, and only the first one is read. Set it in one place only.

### `mcp-remote` stops with `404`

It has no token and looks for another way to sign in, which rDownloader does not have. Add
`--header "Authorization: Bearer <TOKEN>"`. See [MCP server](mcp-server).

### `auth.scope_insufficient`

The token is not allowed to do this. Add the missing area to it in the token list, or create a new one.

### A token of the capture agent does not work for the API

That is intended. Create an API token.

### `capture.fetch_address_refused`

The address of the file, or one it leads to, is on the computer rDownloader runs on. The extension may not
fetch from there. Addresses in your home network work.

## Docker

### Permission errors when writing

`PUID` and `PGID` do not match the owner of the folder. See
[PUID, PGID and file ownership](docker-and-nas#puid-pgid-and-file-ownership).

### `PUID=… is not a numeric id` or `would run the service as root`

Enter the numbers that `id -u` and `id -g` print. `0` is accepted only with `RDOWNLOADER_ALLOW_ROOT=1`.

### **NOT PERSISTENT** on a storage root

**Files there are lost with the next update.** The folder has no volume. Add one before you download
anything you want to keep. See [Mount every path you use as a storage
root](docker-and-nas#mount-every-path-you-use-as-a-storage-root).

### The container never becomes healthy

The first start takes about a minute, longer on a slow NAS. Wait for `rDownloader listening` in
`docker logs`.

### The container stayed off after **Restart now**

It has no restart policy. Start it with `docker start rdownloader` and add `restart: unless-stopped`. See
[Restarting from the interface](docker-and-nas#restarting-from-the-interface).

### Sonarr, Radarr or the browser get `403`

They use a name rDownloader does not allow, such as `nas.lan`. Simple names such as `nas` or `rdownloader`
always work. [Allow the name](reverse-proxy#allowed-host-names).

### Something runs at the wrong time

There are two clocks: `TZ` in the compose file, and the time zone under **Settings → Bandwidth**. Which one
counts for what is under [Time zone](docker-and-nas#time-zone).

### There are no hosters

The log says `no bundled plugin packages found`. This happens with an image you built yourself without the
plugins. Use the [published image](docker-and-nas#start-the-published-image).

## Plugins

### A plugin is incompatible

It was made for an older rDownloader or asks for a permission this version does not know. The reason stands
beside it.

### A plugin I switched off is still listed

So that you can switch it on again. Switching works from the next start.

### Two versions of a plugin are installed

That is normal, the old one is kept. **Versions** on the plugin's card shows which one runs now and which
one after the next start.

### An update or another version of a plugin does nothing

It works from the next start. Click **Restart now**, or switch on
[**Restart automatically when needed**](updates#restarting-when-needed).

### A plugin is not updated automatically

It is marked **Asks for more**: the new version wants to do more than the old one, for example handle more links or reach
more servers. Look at it and confirm. See
[Updates that claim more](installing-and-trust#updates-that-claim-more).

### `plugin.short_name_taken`

Another plugin that is switched on has the same short name, and only one of the two can run. Switch the other one off
first. The message names it.

### `plugin.pinned_version_withdrawn`

The plugin version this download started with was withdrawn. Resume the download, and it uses the current
one.

### "does not match its index entry"

The plugin package is not what its repository describes. **Nothing was installed.** Tell the operator of the
repository.

### "Last check failed" at a repository

Its list could not be loaded, has expired or is not signed correctly. The last good list stays in use while
it is still valid.

## Diagnostics

### The log says entries were dropped

There was too much at once. A download never waits for the log. If it keeps happening, choose a lower
[log level](diagnostics-and-maintenance#the-log-level).

### I do not find a line in the log

The log level may be too low. Use [**Debug for a while**](diagnostics-and-maintenance#the-log-level) and
repeat what you did. The level `trace` is never saved, and a plugin may write only 50 lines at a time.

### An entry is gone from the audit log

Either it was older than the time you set, or somebody cleared the whole log. In that case the first entry
says who and when. Single entries can never be deleted.

### The diagnostic bundle is refused because it is out of date

Something changed since the preview. Look at the preview again and then create it.

### The diagnostic bundle cannot be written

rDownloader has no data folder set.

### The health check answers `503`

rDownloader can no longer write its database, so **nothing it does is saved**. Restart it. The log names the
reason. See [Health check](diagnostics-and-maintenance#health-check).

### `system.cleanup_rewrite_busy`

The database was made before version 1.24 and is rewritten once. This does not work while something
downloads, unpacks or records. Try again when everything is done. See
[Cleaning up in detail](operating-reference#cleaning-up-in-detail).

### `system.cleanup_rewrite_no_space`

This rewrite needs free space of twice the size of the database plus 1 GiB. Make room and clean up again.

### Old entries of a subscription have disappeared

Skipped and dismissed entries lose their title and link after 30 days. They do not come back as new ones. To
keep them, set **Keep skipped subscription entries whole** to `0`. See
[Every item exactly once](subscriptions#every-item-exactly-once).

## Still stuck

1. Run [`rdownloader doctor`](diagnostics-and-maintenance#rdownloader-doctor).
2. Look into the [log](diagnostics-and-maintenance#the-log-viewer), if needed with **Debug for a while**.
3. Look into [Defaults and limits](defaults-and-limits). Perhaps it is meant to be like that.
4. Read the [FAQ](faq).
5. Create a [diagnostic bundle](diagnostics-and-maintenance#the-diagnostic-bundle) before you ask somebody
   for help.

## Related pages

- [Diagnostics and maintenance](diagnostics-and-maintenance)
- [Defaults and limits](defaults-and-limits)
- [Support matrix](support-matrix)
- [Updates](updates)
- [Transfer states](transfer-states)
- [FAQ](faq)
