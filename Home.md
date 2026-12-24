# rDownloader

rDownloader is a download manager. You give it links. It checks them, downloads the files, unpacks them and
puts them where you want them. It runs on your own computer or NAS, and you use it in the browser.

It downloads from file hosters, Usenet, BitTorrent, video and audio sites, image galleries, livestreams and your
own servers. Everything is in one list, with one speed limit.

> This handbook describes the current release. Features that have not been released yet are not in it.

## Start here

1. [Install rDownloader](installation) on Windows, macOS, Linux or a NAS.
2. Go through the [setup assistant](first-run). It asks for a password and a download folder.
3. Make [your first download](first-download).

Something does not work? See [Troubleshooting](troubleshooting) or the [FAQ](faq). A word you do
not know is probably in the [glossary](glossary).

## What would you like to do?

| I want to | Read |
| --- | --- |
| Add links and check them before downloading | [The LinkGrabber](linkgrabber) |
| Pause, sort or delete downloads | [The download queue](download-queue) |
| Use my premium account | [Hosters and accounts](hosters-and-accounts) |
| Save a video or only its sound | [Video and audio downloads](media-downloads) |
| Send links from the browser | [Browser extension](browser-extension) |
| Have archives unpacked | [Post-processing](post-processing) |
| Sort downloads into folders | [Storage, categories and rules](storage-categories-and-rules) |
| Download only at night, or more slowly | [Bandwidth and power](bandwidth-and-power) |
| Get a message when something is done | [Notifications](notifications) |
| Get new episodes or uploads by itself | [Subscriptions](subscriptions) |
| Run it on a NAS or in Docker | [Docker and NAS](docker-and-nas), [Synology NAS](synology) |
| Reach it from outside my network | [Reverse proxy](reverse-proxy), and first [Security and privacy](security-and-privacy) |
| Back it up or move to another computer | [Backup and restore](backup-and-restore) |
| Connect Sonarr, Radarr or a script | [Automation tool compatibility](automation-tool-compatibility), [REST API](rest-api) |
| Let an AI assistant use it | [MCP server](mcp-server) |
| Find a setting | [Settings overview](settings-overview) |
| Write a plugin | [Developing a plugin](developing-a-plugin) |

## What it does

- **One list for every source**, with the same priorities, the same speed limit and the same unpacking.
- **It checks before it downloads.** The LinkGrabber groups links into packages and shows which files are still
  online. If the same file is on several hosters, the others stay ready as a reserve (*mirrors*).
- **Links come in by themselves**, if you like: from the browser, the clipboard, a watched folder, a channel or feed
  you subscribed to, or another program.
- **It finishes the job.** It checks and repairs files, unpacks them, clears up and can upload the result.
- **It says what it did**, with statistics, a history, a log and an audit log of important actions.
- **It stays with you.** Only your own computer can reach it until you change that. Passwords are kept in an
  encrypted vault. [Security and privacy](security-and-privacy) lists what is sent out, and to whom.

## Key facts

| | |
| --- | --- |
| Licence | GNU GPL v3.0 or later |
| Author | Alexander Herling |
| Publisher | DEGOYA.digital |
| Repository | <https://github.com/degoya/rDownloader> |
| Project site | <https://rdownloader.net> |
| Platforms | Windows x86-64, Linux x86-64 and ARM64, macOS Intel and Apple Silicon, Docker `amd64`/`arm64` |
| Default address | `http://127.0.0.1:8710` |
| Capture agent port | `9666`, loopback only |
| Interface languages | English, German, French, Spanish |
| API | REST under `/api/v1`, OpenAPI document, Server-Sent Events, Prometheus metrics, MCP under `/mcp` |
| Bundled plugins | 73 signed WebAssembly components across eleven plugin types |

## All pages

**Start here**

- [Installation](installation)
- [First run](first-run)
- [Your first download](first-download)
- [The interface](the-interface)
- [Keyboard and accessibility](keyboard-and-accessibility)
- [Troubleshooting](troubleshooting)
- [FAQ](faq)
- [Glossary](glossary)

**Downloading**

- [The LinkGrabber](linkgrabber)
- [The download queue](download-queue)
- [Hosters and accounts](hosters-and-accounts)
- [Video and audio downloads](media-downloads)
- [Usenet and NZB](usenet)
- [Indexers](indexers)
- [BitTorrent](torrents)
- [Image galleries](galleries)
- [Livestream recording](livestreams)
- [FTP, SFTP and WebDAV](remote-transfers)
- [Remote jobs](remote-jobs)
- [Download history](download-history)
- [Statistics](statistics)

**Sorting and unpacking**

- [Storage, categories and rules](storage-categories-and-rules)
- [Post-processing](post-processing)
- [Object storage](object-storage)

**Letting it work by itself**

- [Bandwidth and power](bandwidth-and-power)
- [Subscriptions](subscriptions)
- [Watched folders](hotfolders)
- [Notifications](notifications)
- [Automation](automation)
- [Site rules](site-rules)
- [Writing site rules](writing-site-rules)

**Browser, desktop and other programs**

- [Browser extension](browser-extension)
- [Desktop capture agent](capture-agent)
- [Automation tool compatibility](automation-tool-compatibility)
- [Command line client](command-line-client)
- [MCP server](mcp-server)
- [REST API](rest-api)

**Running it**

- [Backup and restore](backup-and-restore)
- [Updates](updates)
- [Docker and NAS](docker-and-nas)
- [Synology NAS](synology)
- [Security and privacy](security-and-privacy)
- [Accounts, sessions and permissions](accounts-sessions-and-permissions)
- [Sign in with an identity provider](sign-in-with-an-identity-provider)
- [Reverse proxy](reverse-proxy)
- [External tools](external-tools)
- [Diagnostics and maintenance](diagnostics-and-maintenance)

**Plugins**

- [Plugin overview](overview)
- [Installing plugins and trust](installing-and-trust)
- [Bundled plugins](bundled-plugins)

**Reference**

- [Settings overview](settings-overview)
- [Transfer states](transfer-states)
- [Defaults and limits](defaults-and-limits)
- [Support matrix](support-matrix)
- [Installation reference](installation-reference)
- [LinkGrabber reference](linkgrabber-reference)
- [Download queue reference](download-queue-reference)
- [Hosters reference](hosters-reference)
- [Post-processing reference](post-processing-reference)
- [Notifications reference](notifications-reference)
- [Capture agent reference](capture-agent-reference)
- [MCP tools](mcp-tools)
- [Operating reference](operating-reference)
- [Security reference](security-reference)

**For developers and translators**

- [Translating rDownloader](translating)
- [Building from source](building-from-source)
- [Developing a plugin](developing-a-plugin)
- [Resolver](resolver-plugin)
- [Transfer backend](transfer-plugin)
- [Intake parser](intake-plugin)
- [Intake parser with mirrors](intake-mirrors-plugin)
- [Folder crawler](crawler-plugin)
- [Remote job](remote-job-plugin)
- [Sign-in](auth-plugin)
- [OAuth sign-in](oauth-plugin)
- [Metadata enricher](enricher-plugin)
- [Notification destination](notifier-plugin)
- [Post-processing step](postprocess-plugin)
- [Upload destination](storage-plugin)
- [Stream transform](stream-transform-plugin)
- [Packaging, signing and distribution](packaging-signing-and-distribution)
- [Running a plugin repository](running-a-plugin-repository)
- [Plugin reference](plugin-reference)

## For providers

Run a hosting, debrid, Usenet or cloud service and would like rDownloader to support it? Sponsored
accounts for testing and integration are very welcome — open a
[provider support request](https://github.com/degoya/rDownloader/issues/new?template=provider_support.yml). Never post credentials there; the account handover is arranged
privately.
