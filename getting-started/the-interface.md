# The interface

rDownloader's web interface is a single application with nine main views and a settings area. It
is responsive, works in English, German, French and Spanish, and follows the system theme unless
you tell it otherwise.

This page is the map: what each screen is, and which wiki page explains it.

## Layout

![The Downloads view: the sidebar with the nine views and Settings on the left, the package list with progress, sizes and categories in the middle, and the status bar with the total rate, running transfers and speed limit at the bottom](images/screenshots/05-downloads.png)

- **Sidebar** — the nine views and the expandable **Settings** group. Three of the entries carry a
  live badge: **Downloads** shows active packages against the total, **LinkGrabber** the number of
  packages waiting for review, **Streams** the number of channels. It can be collapsed to a 64 px
  rail with the switch in its header or with <kbd>b</kbd>; on the rail the rDownloader mark *is*
  that switch, so the way back out never leaves the screen. Open, it is at least 240 px wide, so
  no entry is cut off in any of the four languages. On a settings page the **Settings** group is
  open with that page highlighted, and the bar at the top names the page — *Bandwidth*, *Tools* —
  rather than just *Settings*.
- **Transfer rail** — a compact strip showing what is currently moving, visible from every view,
  so you do not have to switch back to Downloads to see progress.
- **Footer** — a gear named **Language and theme** holding those two preferences, and
  **Sign out**. It spans the sidebar's full width, however wide you drag it. On the collapsed rail
  the connection dot and the **Sign out** button stack one above the other.
- **Browser tab title** — while transfers are running the tab reads
  `1.5 MiB/s · 3 active · rDownloader`, and falls back to the application name at rest. Switch it
  off under **Settings → Interface** if a changing title distracts you.

Dialogs appear for anything destructive or ambiguous: deletions, resets, replaying a captured
request, and bulk actions name what they will affect and how many.

### Forms and copies

Every form has the same shape. The field that decides which others exist comes first — the type
of a subscription, for example — then one field per row. Success and error messages appear
above the form, and one action row closes it: the primary action first, and while you edit an
entry, a cross to leave the edit without saving. <kbd>Enter</kbd> submits everywhere.

Lists whose entries are often near-copies of each other offer **Duplicate**: automation and
notification rules, notification targets, bandwidth profiles and schedule windows, stream
schedules, Usenet servers, categories, category rules, watched folders, subscriptions and site
rules. The copy takes every setting under a free name and opens in the form to be adjusted.
**Secrets are never copied** — a password, key or token has to be entered again, and until then the
copy has none.

## The nine views

| View | Shortcut | What it is for | Page |
| --- | --- | --- | --- |
| **Downloads** | <kbd>1</kbd> | The queue: packages, files, states, progress, speed limit, post-processing | [The download queue](download-queue) |
| **LinkGrabber** | <kbd>2</kbd> | Intake and review before anything downloads | [The LinkGrabber](linkgrabber) |
| **Streams** | <kbd>3</kbd> | Livestream channels and recording schedules | [Livestream recording](livestreams) |
| **Subscriptions** | <kbd>4</kbd> | Channels, playlists, galleries, feeds, indexers and release pages, polled on a schedule | [Subscriptions](subscriptions) |
| **Remote jobs** | <kbd>5</kbd> | Work that runs at a provider — a magnet, `.torrent` or `.nzb` handed to a provider account — watched and answered here | [Remote jobs](remote-jobs) |
| **Automation** | <kbd>6</kbd> | Event-triggered rules: when X happens, do Y | [Automation](automation) |
| **Statistics** | <kbd>7</kbd> | Six figures, bytes per hour or day, and the range by kind and by provider; the figures survive a restart | [Statistics](statistics) |
| **Logs** | <kbd>8</kbd> | The service's own records, filtered by level, component, code, correlation id and text — and the place a diagnostic bundle is built | [Diagnostics and maintenance](diagnostics-and-maintenance) |
| **Audit log** | <kbd>9</kbd> | Who signed in, which token did what, what was deleted. Append-only | [Accounts, sessions and permissions](accounts-sessions-and-permissions) |

**Remote jobs** sits beside **Subscriptions** on purpose: work running at somebody else's service
is something to watch and answer, not a setting.

## Keyboard shortcuts

Press <kbd>?</kbd> anywhere for the list. Shortcuts are suppressed while a dialog is open or a
text field has focus — all but <kbd>Ctrl</kbd>+<kbd>K</kbd>, which opens the search from
anywhere.

| Key | Action |
| --- | --- |
| <kbd>1</kbd> … <kbd>9</kbd> | Go to Downloads, LinkGrabber, Streams, Subscriptions, Remote jobs, Automation, Statistics, Logs, the audit log |
| <kbd>0</kbd> | Go to Settings |
| <kbd>b</kbd> | Collapse or expand the sidebar |
| <kbd>n</kbd> | Import NZB/torrent |
| <kbd>p</kbd> | Start or pause all downloads |
| <kbd>?</kbd> | Show keyboard shortcuts |
| <kbd>/</kbd> or <kbd>Ctrl</kbd>+<kbd>K</kbd> (<kbd>⌘</kbd>+<kbd>K</kbd> on a Mac) | Open the search |

The numbers follow the sidebar order, read top to bottom, so the key is where the entry is:
<kbd>1</kbd> is the first entry and <kbd>0</kbd> the last, Settings.

Package and file ordering is reachable without a pointer too: focus a drag handle and use
<kbd>↑</kbd> / <kbd>↓</kbd>. See [Keyboard and accessibility](keyboard-and-accessibility).

## Search

The search finds every view, every settings page and the cards and fields on them, so you do
not need to know on which page a setting lives. Open it with <kbd>Ctrl</kbd>+<kbd>K</kbd>
(<kbd>⌘</kbd>+<kbd>K</kbd> on a Mac) — that works even while you are typing in a field — with
<kbd>/</kbd> anywhere else, or with **Search** at the top of the sidebar (a magnifier on the
collapsed rail).

- Type a few letters in the interface language: *proxy*, *passphrase*, *allowed host names*,
  *hotfolder*. Synonyms work too (*dark mode*, *watch folder*, *quota*), and so do names that are
  the same in every language: *ntfy*, *rclone*, *7-Zip*, *S3*, *SFTP*, *TOTP*.
- Results come in three groups: **Go to** (the main views, with their number key), **Settings
  pages** and **Settings** — cards and single fields, with the page they are on beside them.
- <kbd>↑</kbd> / <kbd>↓</kbd> choose, <kbd>Enter</kbd> opens, <kbd>Esc</kbd> closes.
- Opening a setting goes to its page — on **Storage & rules** also to the right tab — scrolls
  the card or field into view and outlines it for a moment. A field gets the cursor, so you can
  type straight away. With reduced motion switched on in the system, the page jumps instead of
  scrolling.

## Settings

![The Settings overview: a card for every settings page, grouped under General, Downloads and Sources & protocols](images/screenshots/22-settings-overview.png)

**Settings** (<kbd>0</kbd>) is an overview page: one card per settings page, grouped into six
rubrics, each card carrying that page's title and description. Every page has its own address —
`/settings/bandwidth` opens Bandwidth directly — and an address that names no page lands on the
overview rather than on a guess.

### General

| Page | What it configures | Page here |
| --- | --- | --- |
| **General** | Parallel files, chunks per file, connections per host, NNTP connections per file, Usenet files at once, retries, SHA-256, mirror recognition, auto-removal of finished packages, the UI port and the password protection | [The download queue](download-queue) |
| **Interface** | Language, theme, byte display, tab-title status, browser notifications | this page |
| **Desktop client** | Pairing the capture agent and the browser extension | [Desktop capture agent](capture-agent) |

### Downloads

| Page | What it configures | Page here |
| --- | --- | --- |
| **Storage & rules** | Storage roots, categories, routing rules and the collector's own options | [Storage, categories and rules](storage-categories-and-rules) |
| **Hotfolders** | The watched folders and how often all of them are checked | [Watched folders](hotfolders) |
| **Bandwidth** | Profiles, scoped limits, traffic budgets and the weekly schedule | [Bandwidth and power](bandwidth-and-power) |
| **Unattended operation** | Quiet hours, what happens once the queue is empty, and pausing on battery or a metered connection | [Bandwidth and power](bandwidth-and-power) |
| **Post-processing** | Repair, unpack, cleanup, scripts and upload destinations | [Post-processing](post-processing) |

### Sources & protocols

| Page | What it configures | Page here |
| --- | --- | --- |
| **Accounts** | Hoster, multihoster and cloud-drive logins | [Hosters and accounts](hosters-and-accounts) |
| **Captcha & solver** | Whether a captcha goes to a solver service or is asked of you, and how long it waits | [Hosters and accounts](hosters-and-accounts) |
| **Site rules** | Which release pages are recognised and by which rule: importing the project's signed rule file, the rule editor, duplicating a rule | [The LinkGrabber](linkgrabber) |
| **Usenet** | The NNTP server chain | [Usenet and NZB](usenet) |
| **BitTorrent** | Listen port, sharing and seeding, interface binding and kill switch, blocklist, peer proxy | [BitTorrent](torrents) |
| **Media** | yt-dlp, gallery-dl and streamlink — their paths, host lists, parallelism and output template | [Video and audio downloads](media-downloads) |
| **FTP, SFTP, WebDAV & S3** | Stored logins, confirmed SSH host keys, transfer limits, object storage profiles | [FTP, SFTP and WebDAV](remote-transfers), [Object storage](object-storage) |

### Integrations

| Page | What it configures | Page here |
| --- | --- | --- |
| **Services** | Switch off what this installation should not do | [The download queue](download-queue) |
| **Plugins** | Install, enable, disable, remove, signing keys, trust and withdrawn packages | [Installing and trust](installing-and-trust) |
| **Tools** | The vendor folder every tool is looked up in, the version each one reports and whether it is supported, and the managed versions the service installs itself | [External tools](external-tools) |
| **Notifications** | Webhooks, e-mail, Apprise and notifier plugins, with rules and a delivery history | [Notifications](notifications) |
| **API & MCP** | API tokens for REST, the CLI, SABnzbd- and qBittorrent-compatible clients and MCP | [MCP server](mcp-server) |

### Network & security

| Page | What it configures | Page here |
| --- | --- | --- |
| **Network** | Proxy profiles and the global fallback, your own certificate authority, authentication profiles, the reconnect script | [Security and privacy](security-and-privacy) |
| **Security** | The administrator password, second factor, passkeys, how long a sign-in lasts, live sessions, the reverse proxy this service may believe | [Accounts, sessions and permissions](accounts-sessions-and-permissions) |

### Administration

| Page | What it configures | Page here |
| --- | --- | --- |
| **Backup & restore** | Export and import of the server configuration | [Backup and restore](backup-and-restore) |
| **System** | Service status, readiness, key facts, extension pairing, the retention of the statistics, the log and the audit log, and clearing each of the three | [Diagnostics and maintenance](diagnostics-and-maintenance) |
| **About rDownloader** | Nothing to configure: the running build, the project's addresses, the author, and the licenses of everything the packages ship | [Diagnostics and maintenance](diagnostics-and-maintenance#about-rdownloader) |

Older links still work: `/settings` shows the overview, and the `?tab=` form every link used
before the pages had addresses redirects to the page it names.

## Interface preferences

![Settings → Interface: language, theme, data sizes, data size unit, state in the browser tab and browser notifications](images/screenshots/24-settings-interface.png)

Under **Settings → Interface**, or from the footer:

- **Language** — English, German, French or Spanish. Auto-detected from the browser on first
  visit.
- **Theme** — light, dark or system.
- **Byte display** — two independent choices. The *ladder* is binary (KiB/MiB/GiB) or decimal
  (KB/MB/GB); the *magnitude* is either `Scale automatically` (each value on the step that fits
  it) or a fixed step — byte, kilo, mega, giga, tera or peta — so a column spanning several orders
  of magnitude can be read straight down. A pinned figure keeps about three significant digits,
  and anything below a thousandth of its unit prints `<0.001` rather than a misleading `0.000`.
- **Tab title status** — whether the browser tab carries the rate and active count.
- **Browser notifications** — permission for the notifications the interface itself raises when
  links arrive, the queue finishes, or a download fails.

The **UI port** is not here: it sits under **Settings → General**, next to the password
protection, because it is a property of the service rather than of this browser. It takes effect
on the next start, and `--listen` and `RDOWNLOADER_LISTEN` always override it, so a wrong value
cannot lock you out.

## Installing it as an app

The web interface is a **Progressive Web App**: it carries a manifest, icons and a standalone
display mode, so your browser can install it and it gets its own window and home-screen entry.

The service worker is deliberately small. **The API, the event stream and the compatibility
adapters are never cached** — a stored queue showing a finished download as still running is
exactly what an installed app must not do. Navigation is network-first, with the shell only as a
fallback.

### Sharing a link to it

rDownloader registers as a **Web Share Target**, so sharing a link from a mobile browser opens the
LinkGrabber with it already filled in.

It is declared as a `GET` target, so nothing has to accept a form post from an unauthenticated
context. The link is taken over once and removed from the address, and a share carrying no link is
ignored rather than producing an empty batch.

## The guided tour

A seven-step tour of the interface is offered at the end of the setup wizard and can be replayed
afterwards. It is a quick orientation, not a substitute for these pages.

## Related pages

- [Your first download](first-download)
- [The download queue](download-queue)
- [Keyboard and accessibility](keyboard-and-accessibility)
- [Defaults and limits](defaults-and-limits)
