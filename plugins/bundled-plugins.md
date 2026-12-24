# Bundled plugins

Seventy-three plugins come with rDownloader. This page lists them by type. What the types mean is on the
[Plugin overview](overview).

**Only the ones you use are installed.** You choose by service, and rDownloader keeps what is installed up to
date at every start.

## Choosing what is installed

- **To add a service**, open **Settings → Plugins → Catalogue**, find it and click **Install**. The
  [setup assistant](first-run#step-5--your-services) offers the same services in the step
  *Your services*.
- **To remove a service**, untick it in the assistant or delete its plugins under
  [Installed](installing-and-trust#enabling-disabling-and-removing). It does not come back by itself. You find
  it in the catalogue again.
- **A service is everything that belongs to it.** MEGA, for example, is its downloads, its sign-in, its folders
  and its login check.
- **A new installation** starts with everything that needs no account or destination: link lists and folder
  crawlers, the hosters without accounts (XFileSharing, MediaFire, KrakenFiles), metadata and post-processing.
- **An update never adds a plugin.** A plugin that is new in a release only appears in the catalogue.

To install all bundled plugins, start the service with `--install-all-bundled-plugins`. In Docker, set
`RDOWNLOADER_INSTALL_ALL_BUNDLED_PLUGINS` to `true`, `1`, `yes` or `on`.

rDownloader prefers the version from the plugin repository and falls back to the bundled one. See
[Where plugins come from](installing-and-trust#where-plugins-come-from). When a new plugin starts to run is under
[When it runs](installing-and-trust#when-it-runs).

> A new plugin version does not always mean new behaviour. When a shared part changes, all plugins that use it
> get a new version number. You do not have to do anything.

## Resolvers (28)

These download from hosters, cloud drives and multihosters. A multihoster downloads from many hosters with one
account. Which services work without an account, and what to enter, is on
[Hosters and accounts](hosters-and-accounts).

| Plugin | Type | Does |
| --- | --- | --- |
| `ddownload` | Hoster | DDownload, with a login, an API key or the free download |
| `rapidgator` | Hoster | Rapidgator, with a premium account or the free download |
| `nitroflare` | Hoster | Nitroflare, with a premium key or the free download |
| `katfile` | Hoster | KatFile and its mirror domains, with an API key, cookies or the free download |
| `onefichier` | Hoster | 1fichier, with an API key or the free download |
| `keep2share` | Hoster | Keep2Share, with a premium account or the free download |
| `filejoker` | Hoster | FileJoker, with the cookies of your account or the free download |
| `turbobit` | Hoster | Turbobit, with an account or the free download |
| `hitfile` | Hoster | HitFile, with an account or the free download |
| `krakenfiles` | Hoster | KrakenFiles, without an account, with a captcha |
| `mediafire` | Hoster | Public MediaFire files, without an account |
| `pixeldrain` | Hoster | Pixeldrain files, without an account or with an API key |
| `xfs-generic` | Hoster | Sites that run XFileSharing, on 206 domains, without an account |
| `dropbox` | Hoster | Dropbox files and shared links |
| `google-drive` | Hoster | Google Drive files, shared links and exported Workspace documents |
| `onedrive` | Hoster | OneDrive and SharePoint files and sharing links |
| `box` | Hoster | Box files and shared links, always in the version you queued |
| `pcloud` | Hoster | pCloud files, in both of pCloud's data centres |
| `putio` | Hoster | Files in a Put.io account |
| `seedr` | Hoster | Files in a Seedr account, with its e-mail address and password |
| `torbox` | Debrid service | Files TorBox prepared for you. The short-lived link is renewed for every attempt |
| `premiumize` | Multihoster | Other hosters' links through Premiumize.me |
| `alldebrid` | Multihoster | Other hosters' links through AllDebrid |
| `debridlink` | Multihoster | Other hosters' links through Debrid-Link |
| `linksnappy` | Multihoster | Other hosters' links through LinkSnappy |
| `realdebrid` | Multihoster | Other hosters' links through Real-Debrid |
| `offcloud` | Multihoster | Other hosters' links through Offcloud |
| `premium-to` | Multihoster | Other hosters' links through Premium.to |

*Free download* means the hoster's own way without an account, usually with a countdown and a captcha. The cloud
drives sign in through their own OAuth plugin, listed below.

**Not everything has been tried with a real account.** Box, pCloud, Put.io, Offcloud, TorBox, Seedr, Pixeldrain
and MEGA accounts follow the documentation of the provider and were tested only with recorded answers or a
rebuilt server. For Premium.to, a user confirmed the download with a real account.

## Folder crawlers (12)

A folder crawler turns the address of a folder into the files in it. The folder's name becomes the suggested
package name.

| Plugin | Lists |
| --- | --- |
| `premiumize-crawler` | A Premiumize.me cloud folder or item address |
| `mega-crawler` | A public MEGA folder link, or a folder of your own account. Folders with more than 1,000 files are refused |
| `google-drive-crawler` | A Google Drive folder or shared-drive address |
| `dropbox-crawler` | A Dropbox folder or shared-folder link |
| `onedrive-crawler` | A OneDrive or SharePoint folder sharing link |
| `box-crawler` | A Box folder or shared link |
| `pcloud-crawler` | A pCloud folder of your own drive, or a public link |
| `pixeldrain-crawler` | A Pixeldrain list (`/l/…`), named after the list |
| `mediafire-crawler` | A public MediaFire folder link, or a list of file keys |
| `nextcloud-crawler` | A public Nextcloud or ownCloud folder share, including a password-protected one |
| `peeplink-crawler` | The hoster links behind a PEEPLink or AlfaLink entry page |
| `directory-index-crawler` | An open directory listing of Apache, nginx, Caddy or lighttpd |

## Auth providers (5)

These sign your account in at the provider, or check what you entered.

| Plugin | How it works |
| --- | --- |
| `alldebrid-auth` | You enter a PIN on the website |
| `debridlink-auth` | You enter a code on the website |
| `premiumize-auth` | You enter a code on the website |
| `torbox-auth` | Checks the TorBox API key you pasted |
| `mega-auth` | Signs in with e-mail address and password. The plugin never sees the password |

If the sign-in fails, you see the reason, for example that the code expired. **The text the provider sent is never
repeated**, because it could contain a credential.

## OAuth providers (7)

These sign you in on the provider's website or with a code, and renew the sign-in by themselves.

| Plugin | Signs in to |
| --- | --- |
| `google-drive-oauth` | Google |
| `onedrive-oauth` | Microsoft, by browser or by device code |
| `dropbox-oauth` | Dropbox |
| `box-oauth` | Box, with your own application's client id and secret |
| `pcloud-oauth` | pCloud, with your own application's key and secret |
| `putio-oauth` | Put.io, with your own application's client id and secret |
| `realdebrid-auth` | Real-Debrid, with **Connect with a code** in the account form |

## Remote jobs (6)

These let a provider fetch something for you, also while your computer is off.

| Plugin | Does |
| --- | --- |
| `realdebrid-torrents` | Magnets and `.torrent` files on a Real-Debrid account. Asks which files you want |
| `torbox-jobs` | Magnets, `.torrent` and `.nzb` files and ordinary links on a TorBox account |
| `premiumize-transfers` | Magnets, ordinary links and container files on a Premiumize.me account |
| `putio-transfers` | Magnets and `.torrent` files on a Put.io account |
| `offcloud-cloud` | Magnets and ordinary links in the cloud of an Offcloud account |
| `seedr-jobs` | Magnets and `.torrent` files on a Seedr account |

The provider keeps a finished job until somebody deletes it. Only Real-Debrid asks which files you want. The
others hand every finished file to the LinkGrabber, where you choose. You follow the jobs on the page
[Remote jobs](remote-jobs).

## Stream transforms (1)

For providers that encrypt every file. rDownloader decrypts it on your computer, and the key is never sent to the
provider.

| Plugin | Does |
| --- | --- |
| `mega` | MEGA files, public ones and those of your own account |

## Intake parsers (2)

These read link lists for the LinkGrabber.

| Plugin | Reads |
| --- | --- |
| `metalink-intake` | Metalink files, `.meta4` (RFC 5854) and `.metalink` (version 3.0) |
| `crawljob-intake` | JDownloader `.crawljob` files |

- **Metalink**: each file arrives with its name and size. The best mirror becomes the link, the other mirrors
  and the checksums are kept as further sources. See
  [Metalink](download-queue#metalink-one-download-several-sources).
- **`.crawljob`**: the plugin is for pasted text. The import dialog of the LinkGrabber reads `.crawljob` files without
  it. Only the entries `text`, `packageName` and `filename` are read. A download folder or a
  command in the file is ignored.

## Metadata enrichers (2)

| Plugin | Does |
| --- | --- |
| `sponsorblock-enricher` | Shows before the download how much of a YouTube video is sponsor, self-promotion or intro. Sends only the video id |
| `metadata-enricher` | Recognises the film or series in a release name and adds rating, year, genre and running time |

**Off by default**, because an enricher asks a service on the internet. Switch it on under **Settings →
Post-processing → Scripts & upload**. See [Metadata enrichers](overview#metadata-enrichers).

## Notification destinations (6)

One plugin for each service.

| Plugin | Delivers to |
| --- | --- |
| `ntfy-notifier` | A topic on ntfy.sh or your own ntfy server, with an access token if needed |
| `discord-notifier` | A Discord webhook. Its token is kept in the encrypted vault |
| `telegram-notifier` | A Telegram chat, with a bot token and a chat id |
| `plex-notifier` | Plex: refreshes the libraries when a package finishes. The token is optional if your server allows its own network |
| `jellyfin-notifier` | Jellyfin: refreshes the libraries when a package finishes, with an API key |
| `emby-notifier` | Emby: refreshes the libraries when a package finishes, with an API key |

With a path mapping, Plex scans only the folder of the package, and Jellyfin and Emby scan the folder that
holds it. Plex also needs a library section for that.

See [Notifications](notifications).

## Post-processing steps (3)

These run after the cleanup and before your own script. **Installing one changes nothing until you switch it
on**, for everything or for one category.

| Plugin | Does |
| --- | --- |
| `sha256-postprocess` | Checks files against a `.sha256` file in the package |
| `md5-postprocess` | Checks files against a `.md5` file in the package |
| `rename-postprocess` | **Tidy file names**: replaces spaces with dots and shortens repeated separators |

**Tidy file names** keeps the extension and the leading dot of hidden files. It never renames or changes a
folder. If there is nothing to tidy, the step reads *skipped*.

## Upload destination (1)

| Plugin | Does |
| --- | --- |
| `webdav-storage` | Uploads each package to a WebDAV server, in a folder of its own with its subfolders. Files up to 60 MiB |

Every file is checked on the server **before your copy is deleted**. To use the plugin, set the upload target to
`plugin:<plugin-id>/<destination>`. See [Post-processing](post-processing#upload).

## Examples, not bundled

The source code also holds three example plugins: `example-oauth`, `example-stream-transform` and
`example-transfer`. They are not part of a release, and no transfer backend is bundled. To write a plugin of
your own, start with [Developing a plugin](developing-a-plugin).

## Related pages

- [Plugin overview](overview)
- [Installing and trust](installing-and-trust)
- [Hosters and accounts](hosters-and-accounts)
- [Notifications](notifications) · [Post-processing](post-processing)
