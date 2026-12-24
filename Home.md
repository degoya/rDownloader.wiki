# rDownloader

rDownloader is an independent, local-first, cross-platform download manager. One persistent queue
handles direct HTTP downloads, one-click hosters, Usenet/NZB, BitTorrent, video and audio sites,
image galleries, livestream recordings and remote file transfers. It is a Rust service with an
embedded Vue web interface, a desktop capture agent, a browser extension, signed WebAssembly
plugins and a built-in MCP endpoint for AI assistants.

This wiki is the handbook: it explains what every feature does and how to use it. The
[repository](https://github.com/degoya/rDownloader) holds the source; building it and writing a
plugin for it are covered here too, in [Building from source](building-from-source)
and the [plugin pages](overview).

> This wiki describes the current release. Features that have not been released yet are not documented here.

## Start here

| If you are | Read |
| --- | --- |
| New to rDownloader | [Installation](installation) → [First run](first-run) → [Your first download](first-download) |
| Looking for a specific feature | [The interface](the-interface), which maps every screen to its page |
| Running it on a NAS or a server | [Docker and NAS](docker-and-nas) → [Reverse proxy](reverse-proxy) → [Accounts, sessions and permissions](accounts-sessions-and-permissions) |
| Wiring it into other tools | [REST API](rest-api), [MCP server](mcp-server), [Sonarr, Radarr and other automation tools](automation-tool-compatibility) |
| Writing a plugin | [Plugin overview](overview) → [Developing a plugin](developing-a-plugin) → the page of its type, e.g. [Resolver](resolver-plugin) |
| Stuck | [Troubleshooting](troubleshooting) · [FAQ](faq) |

## What it does

- **One queue for every source.** HTTP and HTTPS, one-click hosters and multihosters, Usenet
  articles, BitTorrent, `yt-dlp` media sites, `gallery-dl` galleries, livestream recordings, and
  FTP/FTPS/SFTP/WebDAV — all in the same list, with the same priorities, the same speed limit and
  the same post-processing.
- **A LinkGrabber in front of it.** Links are grouped into packages, checked for availability and
  reviewed before anything is downloaded. Release pages are
  recognised by *site rules* you exchange as plain exports, and a release posted to several hosters
  arrives as a single row with the rest behind it as mirrors.
- **Automatic intake.** A desktop capture agent (Click'n'Load, clipboard, `.nzb` files), a browser
  extension, watched folders, subscriptions to channels and feeds, and a REST API.
- **Post-processing that finishes the job.** PAR2 repair, checksum verification, unpacking,
  cleanup, user scripts and upload to a remote destination.
- **It says what it did.** A statistics page that survives a restart, a searchable log, an
  audit log whose entries cannot be edited, and a diagnostic bundle you can hand to a support request.
- **Local by default.** The service binds to `127.0.0.1:8710`, credentials live in an encrypted
  vault, and nothing is sent anywhere you did not configure.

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

**Getting started** — [Installation](installation) ·
[Building from source](building-from-source) ·
[Translating rDownloader](translating) ·
[First run](first-run) · [Your first download](first-download) ·
[The interface](the-interface)

**Using rDownloader** — [The download queue](download-queue) ·
[The LinkGrabber](linkgrabber) · [Hosters and accounts](hosters-and-accounts) ·
[Usenet and NZB](usenet) · [BitTorrent](torrents) ·
[Video and audio downloads](media-downloads) · [Image galleries](galleries) ·
[Livestream recording](livestreams) · [FTP, SFTP and WebDAV](remote-transfers) ·
[Object storage](object-storage) · [Subscriptions](subscriptions) · [Remote jobs](remote-jobs) ·
[Storage, categories and rules](storage-categories-and-rules) ·
[Watched folders](hotfolders) · [Post-processing](post-processing) ·
[Bandwidth and power](bandwidth-and-power) · [Notifications](notifications) ·
[Automation](automation) · [Statistics](statistics) ·
[Download history](download-history) ·
[Site rules](site-rules) ·
[Keyboard and accessibility](keyboard-and-accessibility)

**Integrations** — [Browser extension](browser-extension) ·
[Desktop capture agent](capture-agent) ·
[Command line client](command-line-client) · [REST API](rest-api) ·
[MCP server](mcp-server) ·
[Automation tool compatibility](automation-tool-compatibility)

**Operating** — [Docker and NAS](docker-and-nas) ·
[Synology NAS](synology) · [Reverse proxy](reverse-proxy) ·
[Accounts, sessions and permissions](accounts-sessions-and-permissions) ·
[Sign in with an identity provider](sign-in-with-an-identity-provider) ·
[External tools](external-tools) · [Backup and restore](backup-and-restore) ·
[Updates](updates) ·
[Security and privacy](security-and-privacy) ·
[Diagnostics and maintenance](diagnostics-and-maintenance) ·
[Troubleshooting](troubleshooting) ·
[Defaults and limits](defaults-and-limits) ·
[Support matrix](support-matrix)

**Plugins** — [Overview](overview) ·
[Installing and trust](installing-and-trust) ·
[Bundled plugins](bundled-plugins)

**Plugin development** — [Developing a plugin](developing-a-plugin) ·
[Resolver](resolver-plugin) ·
[Transfer backend](transfer-plugin) ·
[Intake parser](intake-plugin) ·
[Intake parser with mirrors](intake-mirrors-plugin) ·
[Folder crawler](crawler-plugin) ·
[Remote job](remote-job-plugin) ·
[Sign-in](auth-plugin) ·
[OAuth sign-in](oauth-plugin) ·
[Metadata enricher](enricher-plugin) ·
[Notification destination](notifier-plugin) ·
[Post-processing step](postprocess-plugin) ·
[Upload destination](storage-plugin) ·
[Stream transform](stream-transform-plugin) ·
[Plugin reference](plugin-reference) ·
[Packaging, signing and distribution](packaging-signing-and-distribution) ·
[Running a plugin repository](running-a-plugin-repository)

**Reference** — [FAQ](faq) · [Glossary](glossary) ·
[Transfer states](transfer-states)

## For providers

Run a hosting, debrid, Usenet or cloud service and would like rDownloader to support it? Sponsored
accounts for testing and integration are very welcome — open a
[provider support request](https://github.com/degoya/rDownloader/issues/new?template=provider_support.yml). Never post credentials there; the account handover is arranged
privately.
