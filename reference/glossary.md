# Glossary

Terms as rDownloader uses them, with a link to the page that explains more.

**Archive password**: a password saved with a package. rDownloader tries it before the shared password list when
unpacking. See [Post-processing](post-processing#passwords).

**Audit log**: the record of who did what and how it ended, for example sign-ins, settings changes and deletions.
Single entries cannot be changed or deleted. Old ones go after the retention time, and an administrator can clear
the whole log, which is itself recorded. See
[Diagnostics and maintenance](diagnostics-and-maintenance#the-audit-log).

**Automation**: a rule of the form "when this happens, and if this is true, do that". See
[Automation](automation).

**Bandwidth profile**: a set of speed limits and traffic budgets that you can switch on by a weekly schedule. It
can also pause downloads. See [Bandwidth and power](bandwidth-and-power).

**Capture token**: the key a desktop capture agent or browser extension uses. It may put links into the
LinkGrabber and read a small event stream. Only if you allowed it when pairing, it may also control the queue
(`capture:queue`) or install server updates (`capture:server_update`). It is not an API token. See
[Accounts, sessions and permissions](accounts-sessions-and-permissions#capture-tokens-versus-api-tokens).

**Category**: a name, a colour and a folder for your packages, with defaults for post-processing. It decides where
the files go. See [Storage, categories and rules](storage-categories-and-rules).

**Click'n'Load (CNL2)**: a way for a web page to send links to a program on your computer. The
[desktop capture agent](capture-agent) receives them on `127.0.0.1:9666`.

**Compacted subscription entry**: an item you skipped or dismissed, reduced to what is needed to recognise it
after 30 days (by default). It never comes back. See
[Cleaning up the data folder](diagnostics-and-maintenance#cleaning-up-the-data-folder).

**Compatibility verdict**: what rDownloader thinks of the version of an external tool: `supported`, `too_old`,
`known_bad` or `unknown`. Only `too_old` and `known_bad` block anything. See
[External tools](external-tools).

**Conformance**: the check whether rDownloader would run a plugin package. See
[Developing a plugin](developing-a-plugin#conformance).

**Container** (link container): a file with a list of links: `.dlc`, `.ccf`, `.rsdf`, `.txt`, `.rdlinks` or
`.crawljob`. It has nothing to do with a Docker container. See
[Link containers](linkgrabber#link-containers).

**Correlation id** (trace id): a value that connects all log entries of one request or download. Paste it into the
filter of the log viewer to see them together. See
[Diagnostics and maintenance](diagnostics-and-maintenance).

**Debrid / multihoster**: a service that downloads from many hosters with one account. The bundled ones are
Premiumize.me, AllDebrid, Debrid-Link, LinkSnappy, Real-Debrid, Offcloud, Premium.to and TorBox. See
[Hosters and accounts](hosters-and-accounts).

**Diagnostic bundle**: an archive for a support request, with versions, settings without secrets, checks and the
latest errors. You see and approve its contents first, and it is never uploaded. See
[Diagnostics and maintenance](diagnostics-and-maintenance).

**Download window**: the times when downloads may run, for everything or for one package or category. See
[Downloading only at certain times](bandwidth-and-power#downloading-only-at-certain-times)
and [Download windows](download-queue#download-windows).

**Free flow** (free download): a hoster's way without an account, usually with a countdown and a captcha. One at a
time per hoster. See
[Downloading without an account](hosters-and-accounts#downloading-without-an-account).

**Hotfolder**: see *watched folder*.

**Idempotency key**: a value by which a receiver recognises a message it already got. It works
like an order number: if the same order arrives twice, it is delivered once. Notifications and automation runs carry
one, because both can be sent twice.

**Intake source**: where a link came from, for example the clipboard, the browser extension, a watched folder or
the API. Rules can use it. See [Storage, categories and rules](storage-categories-and-rules).

**LinkGrabber**: the place where new links wait, are checked and get a category before anything downloads. See
[The LinkGrabber](linkgrabber).

**Managed tool**: a helper program such as `yt-dlp` that rDownloader downloads, checks and updates for you. Off by
default. A path you set yourself always wins. Stored under `<data>/tools/<name>/<version>/`. See
[External tools](external-tools).

**Manifest** (plugin): the file in a plugin package that names its type, the contract version it was built for
and everything it asks for. See
[Plugin reference](plugin-reference#the-manifest).

**Metrics endpoint**: `/api/v1/metrics`, the figures for Prometheus. A token needs the area `api:metrics`. See
[Statistics](statistics#scraping-the-same-figures).

**Mirror**: a second link to the same file in the same package. Only one downloads. If it fails for good, another
takes over. See [Mirrors](download-queue#mirrors).

**Mirror group**: the links that rDownloader recognised as the same file, shown as one row. If only the names
match, they are *possible* mirrors. You can take a wrong group apart, and it stays apart. Two links with the same
address are duplicates, not mirrors. See
[Mirror groups](linkgrabber#mirror-groups--one-release-not-five).

**Multipart archive**: an archive in several files, such as `file.part1.rar` and `.part2.rar`, or `.7z.001`. The
parts always go into one package and are never taken for mirrors.

**NZB**: a small file that says where a post is stored on Usenet. Up to 64 MiB. See
[Usenet and NZB](usenet).

**Package**: files that belong together, with one category, priority, archive password and post-processing level.
Each gets its own folder: `<storage root>/<category path>/<package name>/`.

**Package withdrawal**: blocking exactly one version of a plugin from the next start on. The author's key stays
trusted, unlike when you revoke the key. See
[Withdrawing one build](installing-and-trust#withdrawing-one-build).

**PAR2**: repair data for Usenet posts. It shows whether a file is complete and can restore missing parts.
rDownloader recognises it by its content, not by its name. See
[Post-processing](post-processing#par2).

**Passkey** (WebAuthn): a way to sign in with a PIN or fingerprint instead of the password. It works only at the
address it was made for, so a fake site cannot use it. See
[Passkeys](accounts-sessions-and-permissions#passkeys-webauthn).

**Pending restart**: a change waits for the next start, for example a plugin update. The sidebar shows **Restart
pending** with **Restart now**. See
[Restarting when needed](updates#restarting-when-needed).

**Permission area**: what an API token may do. There are seven: `api:read`, `api:intake`, `api:queue`,
`api:config`, `api:secrets`, `api:admin` and `api:metrics`. See
[Accounts, sessions and permissions](accounts-sessions-and-permissions#permission-areas).

**Plugin cache**: the compiled code of your plugins in `plugin-cache/`, so that a start is faster. rDownloader
cleans it up by itself and keeps at most 256 MiB. See
[Cleaning up the data folder](diagnostics-and-maintenance#cleaning-up-the-data-folder).

**Plugin repository**: a signed list of plugins on the web that rDownloader checks for updates. Every package in
it still needs a key you trust. See
[Plugin repositories](installing-and-trust#plugin-repositories).

**Post-processing level**: what happens after the download: `None`, `+Repair`, `+Unpack` or `+Delete`. The package
decides, then its category, then the global default. See
[Post-processing](post-processing#levels).

**Postponed**: a Usenet repair file that is downloaded only if a repair needs it.

**Proven update**: an update whose new version has started and answered. Only then are the older backups from
before it removed; the newest stays. See
[Cleaning up the data folder](diagnostics-and-maintenance#cleaning-up-the-data-folder).

**`.rdplug`**: a plugin package: manifest, WebAssembly component, translations if any, and signature. See
[Packaging, signing and distribution](packaging-signing-and-distribution).

**Readiness card**: the list on **Settings → System → Status** that shows whether the setup is finished: login,
storage folder, category and setup assistant.

**Reconnect**: a script of yours that asks the router for a new internet address when a hoster's limit blocks free
downloads. Off by default. See [Reconnect](bandwidth-and-power#reconnect).

**Remote job**: a magnet, `.torrent`, `.nzb` or link that a provider fetches for you, also while your computer is
off. It stays in the account until somebody deletes it. See [Remote jobs](remote-jobs).

**Resolver**: the type of plugin that turns the address of a hoster page into a download. See
[Plugin overview](overview#the-twelve-types).

**Rollback target**: the plugin version that ran before the active one. **Roll back** returns to it at the next
start. See [Versions](installing-and-trust#versions-running-under-test-previous).

**Runner**: the part of rDownloader that carries out one kind of download: HTTP, Usenet, torrent, media, gallery,
stream or remote. When you download a video and a torrent, two different runners work side by side.

**SFV**: a file with CRC32 checksums. rDownloader checks it before unpacking. See
[Post-processing](post-processing#sfv).

**Site rule**: a description of how to read a release page and find its links. It never runs JavaScript. A few come
with rDownloader, switched off, and you can export and import rules. See [Site rules](site-rules).

**Staging**: the temporary folder an archive is unpacked into. The finished contents then move to the package
folder.

**Storage root**: a base folder that rDownloader may write downloads to. Exactly one is the default. See
[Storage, categories and rules](storage-categories-and-rules).

**Stream transform**: the type of plugin for providers that encrypt their files, such as MEGA. rDownloader itself
decrypts and checks the file. See [Encrypted downloads](overview#encrypted-downloads).

**Structured log store**: the searchable log behind **Logs** in the sidebar. Secrets are removed before an entry is
stored.

**Subscription**: a channel, playlist, gallery, feed or indexer that rDownloader checks regularly. Each item is
handled exactly once. See [Subscriptions](subscriptions).

**Transfer service**: one of six kinds of download you can switch off: torrent, Usenet, media, gallery, recording
and remote. All are on by default. See
[Switching whole services off](download-queue#switching-whole-services-off).

**Trust on first use (TOFU)**: rDownloader shows you the fingerprint of an unknown plugin key and trusts it only
after you confirmed it. See [Trust](installing-and-trust#trust).

**Under test** (plugin version): a plugin version that only downloads you start with it on purpose use, until you
activate or discard it. See
[Versions](installing-and-trust#versions-running-under-test-previous).

**Vendor folder**: where rDownloader looks for helper programs before it searches the system: the folder you set,
`vendor/` beside the program, then `vendor/` in the data folder. See
[External tools](external-tools#where-a-tool-is-looked-up).

**Watched folder** (hotfolder): a folder that rDownloader watches for `.nzb`, `.torrent`, `.dlc`, `.ccf`, `.rsdf`
and `.rdlinks` files. See [Watched folders](hotfolders).

**WIT**: the language that describes the contract between rDownloader and its plugins:
`rdownloader:plugin@0.12.0`, with thirteen plugin worlds (the intake type has two). See
[Plugin reference](plugin-reference#the-contract).

**yEnc**: how files are encoded on Usenet. rDownloader decodes them and checks every part and the whole file.

## Related pages

- [Transfer states](transfer-states)
- [FAQ](faq)
- [The interface](the-interface)
