# Settings overview

This page is for looking things up: what is on which settings page, and how saving and the forms work. If you look for
one setting, the [search](the-interface#search) is faster.

**Settings** groups its pages under six headings. The tables below follow the same order.

## General

| Settings page | What you set there | Explained on |
| --- | --- | --- |
| **Queue & retries** | Downloads at once, chunks per file, connections per host, package by package, retries, used-up account traffic, automatic removal, **Delete failed packages + files**, SHA-256 | [The download queue](download-queue) |
| **Interface** | *This browser*: language, theme, colour theme, shortcuts, notifications, push. *Display*: sizes, tab title, cover images, NZB hand-over, closed packages | [The interface](the-interface#make-it-yours) |

## Downloads

| Settings page | What you set there | Explained on |
| --- | --- | --- |
| **Hotfolders** | The watched folders and how often they are checked | [Watched folders](hotfolders) |
| **LinkGrabber** | Tabs *General*, *Blocklist*, *Containers* (DLC and CCF) and *LinkFilter* | [LinkGrabber reference](linkgrabber-reference#settings-for-the-linkgrabber) |
| **Storage & rules** | *Storage roots*: with minimum free space, headroom, name collisions and automatic resume. *Categories*. *Rules* | [Storage, categories and rules](storage-categories-and-rules) |
| **Post-processing** | Tabs *Unpacking*, *Repair & cleanup*, *Package names*, *Malware scan (ClamAV)* and *Scripts & upload* | [Post-processing](post-processing) |
| **Bandwidth** | *Status & limits*: the current state and fixed limits. *Profiles*: limits for certain cases and traffic budgets. *Schedule* | [Bandwidth and power](bandwidth-and-power) |
| **Unattended operation** | Quiet hours, what happens when the list is empty, pausing on battery or on a metered connection | [Bandwidth and power](bandwidth-and-power) |

## Sources & protocols

| Settings page | What you set there | Explained on |
| --- | --- | --- |
| **Services** | Switch off what this installation should not do | [The download queue](download-queue) |
| **Accounts** | *Accounts*: logins for hosters, multihosters and cloud drives, and their order. *Site logins*: sign-ins for protected sites | [Hosters and accounts](hosters-and-accounts) |
| **Captcha & solver** | Whether a service or you solve captchas, and how long one waits | [Hosters and accounts](hosters-and-accounts) |
| **Site rules** | The rules that read release pages: switch on, import, export, duplicate, edit and delete | [Site rules](site-rules) |
| **Usenet** | *Servers*: servers with quotas, connections per server and Usenet files at once. *Indexers* | [Usenet and NZB](usenet) |
| **BitTorrent** | Port and port test, sharing, limits for active torrents, network interface and kill switch, blocklist, proxy | [BitTorrent](torrents) |
| **Media** | *Media* (yt-dlp), *Galleries* (gallery-dl) and *Streams* (streamlink): sites, downloads at once, file names, pauses between requests | [Video and audio downloads](media-downloads) |
| **FTP, SFTP, WebDAV & S3** | *FTP, SFTP & WebDAV*: logins, confirmed SSH host keys, limits. *S3*: profiles for object storage | [FTP, SFTP and WebDAV](remote-transfers), [Object storage](object-storage) |

## Integrations

| Settings page | What you set there | Explained on |
| --- | --- | --- |
| **Plugins** | *Installed*: switch off, remove. *Catalogue*: install, update, upload. *Repositories*. *Trust*: withdrawn packages and confirmed publishers | [Installing and trust](installing-and-trust) |
| **Tools** | *Status*: versions found, and whether they are supported. *Paths*: the vendor folder and your own paths. *Managed tools*: versions that rDownloader installs | [External tools](external-tools) |
| **Notifications** | *Targets & rules*: where messages go, and when. *History*: what was sent | [Notifications](notifications) |
| **Clients & API** | *Desktop*: the capture agent, its shortcuts and game mode. *Browser*: the extension. *API & MCP*: API tokens and the aria2 switch | [Capture agent](capture-agent), [Browser extension](browser-extension), [MCP server](mcp-server), [Automation tools](automation-tool-compatibility) |

## Network & security

| Settings page | What you set there | Explained on |
| --- | --- | --- |
| **Network** | *Proxies & TLS*: proxy profiles, the global fallback, your own certificate authority. *Reconnect*: the script for a new IP address | [Security and privacy](security-and-privacy) |
| **Security** | *Sign-in*: password, *Disable admin login*, second factor, passkeys, identity provider. *Sessions*. *Reachability & reverse proxy*: port, external address, trusted proxy | [Accounts, sessions and permissions](accounts-sessions-and-permissions), [Reverse proxy](reverse-proxy) |

If you set a wrong port under **Security**, you are not locked out: the option `--listen` and the variable
`RDOWNLOADER_LISTEN` always win over it. A new port takes effect at the next start.

## Administration

| Settings page | What you set there | Explained on |
| --- | --- | --- |
| **Backup & restore** | *Configuration*: export and import the settings. *Full backup*: encrypted, with passphrase, schedule, destinations and history. *Restore* | [Backup and restore](backup-and-restore) |
| **System** | *Status*: the service, the capture agent, whether the setup is complete. *Updates*. *Logs & retention*: how long logs, statistics and history are kept, and clearing them | [Diagnostics and maintenance](diagnostics-and-maintenance) |
| **About rDownloader** | Nothing to set. *About*: version, addresses, author. *Licenses*: everything the packages contain | [Diagnostics and maintenance](diagnostics-and-maintenance#about-rdownloader) |

## Addresses of the settings pages

Every page has its own address, for example `/settings/bandwidth`. The tab is part of it, as in
`/settings/plugins?tab=trust`. You can bookmark both. **Back**, **Forward** and reloading keep the tab. An unknown page
leads to the overview, and an unknown tab to the first tab.

## How saving works

**Changes you have not saved:**

- Going to another settings page or tab keeps them and does not ask.
- Leaving the settings asks *Discard unsaved changes?* **Discard** drops the changes, **Cancel** keeps you there.
- Closing or reloading the browser tab brings up the browser's own question.
- **Exception:** the form under **Captcha & solver** and a proxy profile that you are typing under **Network** are dropped
  when you go to another settings page. You are asked first.
- Outside the settings, a subscription you are typing and an open automation draft ask the same question.

The bar with **Save** is shown only on tabs that need it. Accounts, Usenet servers, watched folders and plugins save each
entry on its own.

**Changes made elsewhere.** If another window, a tool or an assistant changes the settings meanwhile, you see the new
values, and your own unsaved changes stay. If both changed the same field, rDownloader names it and you choose which value
stays. Saving sends only the fields that you changed.

**When the settings do not load**, for example because the service is restarting, the fields, **Save** and **Reset** wait.
**Retry** loads them again. So nothing is overwritten by accident. Tabs with data of their own, such as categories, rules
and sign-in, keep working.

## How the forms work

- <kbd>Enter</kbd> submits a form. Messages appear above it. A cross at the end leaves an edit without saving.
- **Numbers** are written as in your language, for example with a decimal comma in German and French. A value above the
  maximum becomes the maximum.
- **An empty number field** means what its description says, usually no limit. If a number is required, you cannot save, and
  you see *A number field is empty. Enter a value to save.*
- **File fields** take a file that you choose or drop. They go by the ending of the file name.
- **Tokens, commands and addresses to copy** have a copy button beside them.
- **A dashed box** stands for an empty list and says what would be in it.

**Duplicate** copies an entry with all its settings under a new name and opens it for editing. **Passwords, keys and tokens
are not copied.** Enter them again. You can duplicate:

- automation rules, notification rules and notification targets
- bandwidth profiles, schedule windows and stream schedules
- Usenet servers, categories, category rules and watched folders
- subscriptions and site rules

**Names must be unique** among notification targets, categories, Usenet servers, bandwidth profiles, storage roots and
watched folders. For the last two, the folder must be unique as well. Otherwise nothing is saved, and you see a message such
as *A category with this name already exists*.

## Related pages

- [The interface](the-interface)
- [Defaults and limits](defaults-and-limits)
- [Keyboard and accessibility](keyboard-and-accessibility)
