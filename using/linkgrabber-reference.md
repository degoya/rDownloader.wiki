# LinkGrabber reference

This page is for looking things up: limits, exact rules and rare cases. To learn how to use the LinkGrabber,
start with [The LinkGrabber](linkgrabber).

## Limits at a glance

| What | Limit |
| --- | --- |
| Links in one paste | 10,000. More is refused with *Paste at most 10000 links at once* |
| Links in one container | 2,000, in every format. A larger one is refused whole, with a message |
| Links from one folder, or from one document such as a Metalink file | 1,000. A message says how many more there are |
| NZB file | 64 MiB |
| Torrent file | 16 MiB |
| Videos from one playlist | [200](media-downloads#adding-a-media-link). The package then shows **first 200 only** |
| Links checked at the same time | 4 |
| Pages waiting under **Choose before fetching** | 20 |
| File-name pattern in a LinkFilter rule | 1 MiB once compiled. Larger patterns are refused when you save |

## Intake routes

| Route | What it brings |
| --- | --- |
| **Add links** | One link, many links, or text with links in it |
| Clipboard | Links you copy, through the [desktop capture agent](capture-agent) |
| Click'n'Load 2 | Through the desktop capture agent. Without an agent, through the browser extension on a site you allowed |
| [Browser extension](browser-extension) | Context menu, popup and taken-over browser downloads |
| Browser extension, on a site you allowed | NZB, torrent, ZIP and link-container files |
| Browser extension, **Send file to rDownloader…** | Files from your computer |
| Desktop capture agent, files | A container or torrent opened with the agent, dropped on its desktop shortcut or sent with *Send to* |
| [Watched folders](hotfolders) | `.nzb`, `.torrent`, `.dlc`, `.ccf`, `.rsdf`, `.rdlinks` |
| Drag and drop, anywhere in the app | `.nzb`, `.torrent`, `.dlc`, `.ccf`, `.rsdf`, `.txt`, `.rdlinks`, `.crawljob` |
| [Subscriptions](subscriptions) | Channels, playlists, galleries, feeds, indexers and release pages |
| [Remote jobs](remote-jobs) | What a provider finished, as one batch |
| [REST API](rest-api) | The collector endpoints |
| [MCP server](mcp-server) | `collect_links` |
| [Command line](command-line-client) | `rdownloader links add` |

Short addresses and aliases such as `youtu.be` and `ddl.to` are changed to the site's main address.

## Passwords in addresses

**The part of an address after a `#` is dropped on every route**, because it may hold a share password. No
row, event or log line contains it.

Some providers, such as MEGA, put the key of the file there. For them this part is kept in the encrypted
vault. It is shown nowhere and is deleted together with the link.

An address that cannot be read is reported by its position, for example `link 3`. The message never repeats
what you pasted, because that could contain a password.

The password field in **Add links** is readable, because an archive password is not your sign-in password.
Browsers do not fill it in.

## How packages are formed

Links are put into one package when they share one of these:

- a package name you entered
- a playlist. The package is named after the playlist, or after the channel if the playlist has no title
- the beginning of the file name
- the numbering of a multi-part archive, such as `.part1.rar`, `.r00` or `.7z.001`

A link that fits nowhere gets a package named after its site, such as `facebook.com`.

If you queue a single link, its package is named after the file. A video keeps its package or its playlist's
package, and the title becomes the file name.

**Regroup** under **Filters** works out the automatic names again. It leaves alone:

- packages you named
- links you moved by hand
- links that a [LinkFilter rule](#linkfilter-conditions-and-actions) sorted into a package

The online check can give the links of a package a new name together. The package then takes that name and
keeps the links you moved into it.

## How links are checked

| Kind of link | How it is checked |
| --- | --- |
| Direct link | A short request for the file's details (`HEAD`). If the server refuses it or does not answer for eight seconds, a request for a small part of the file |
| Hoster or multihoster link | [The provider's own check](linkgrabber#who-checks-a-hoster-link) |
| Media page | Read with `yt-dlp` |

A server that does not answer is not asked twice. The check of a direct link ends after two minutes at the
latest. Each result appears as soon as it is there, so a slow server holds up only its own link.

The package row counts the results: online, checking, offline, check failed and unknown.

*Every account for this hoster is at its limit for it* is one possible reason for a link without a result. A
multihoster link is checked through the next account that covers the hoster. It stays unchecked only if all
of them are [at their limit](hosters-and-accounts#which-account-a-link-goes-to).

### Checking at the hoster without an account

Some multihosters offer no check: Premium.to, AllDebrid, Debrid-Link, LinkSnappy and Offcloud. Others often
cannot tell. rDownloader then asks the hoster itself. **The hoster sees your IP address**, but no account,
no credential and no cookie of an account. See
[Who checks a hoster link](linkgrabber#who-checks-a-hoster-link) for the switch.

This works for Rapidgator, Keep2Share, Nitroflare, MediaFire, Turbobit, HitFile, KrakenFiles and Pixeldrain.

This check never waits for a countdown and never has a captcha solved. A link that would need one stays *unknown*.

In one run, a hoster is asked at most 50 times and for two minutes. It is not asked again once it answers
that there were too many requests. The remaining links stay *unknown*.

A link is *offline* only if the hoster says that the file is gone. An error, a sign-in page or an unclear answer makes it
*unknown*, for example at Keep2Share, Nitroflare and MediaFire. Rapidgator often does not say clearly that a file was
deleted.

### Cached links

The **cached** chip means that a provider says it holds the file. Its tooltip names the provider and the
time. **This is a measurement, not a promise.** A cache changes without notice.

The answer comes in one of two ways:

- **From the account that checks the link.** Premiumize does this. The hoster must be on Premiumize's list,
  you must have no account at that hoster, and no other multihoster account that covers it may come first in
  the [account order](hosters-and-accounts#which-account-a-link-goes-to).
- **From a provider you use for [remote jobs](remote-jobs).** It is asked before the online check, with one
  account per provider. It can be asked about a magnet, a stored `.torrent`, an indexer's NZB link or a
  hoster link. TorBox answers for torrents, Usenet and web downloads. Premiumize answers for magnets.

A cache answer never makes a link *offline*, never changes who downloads it and never queues anything. A
link that nobody could check stays *unknown* and can still show the chip. Links to Premiumize's own servers
show no chip.

### Links that are already there

*Already in the list* covers the LinkGrabber and the download list, finished or not. A download you deleted
does not count. You can add a duplicate again after a question.

An NZB that is already in the download list is not queued a second time. The message offers **Show in
Downloads**, which opens its package.

**Settings → LinkGrabber → General → Look for duplicates in the history too** also marks links that are in
the download history. It is off by default.

### Pages that are not files

Plugins and [site rules](site-rules) can find links on a page. rDownloader tests the addresses it does not
know and keeps only those that lead to a file. You see a message such as *12 of 40 found links were not
files and were dropped*.

- An address that belongs to a known provider is accepted without this test.
- An address that gives no answer at all is kept, but not confirmed.

A link that is *not resolvable* has one of two reasons:

- *No resolver is installed for …*: this installation does not support the hoster, or the address only
  forwards to another one.
- *This address answers with a page, not with a file*: the host is supported, but it really sent a page.

## The list in detail

### The row above the list

From left to right:

- **Select all**
- **Open all packages** or **Close all packages**
- the state filter
- **Filters**: **Prefer a quality**, **Prefer a language**, the hoster filter, **Show hidden**, **Apply
  LinkFilter**, the sort order and **Regroup**. A number on the button shows how many settings are active.
- **Clear filters**, while a filter is set
- **Export all packages** and **Show metadata**

### The selection bar

The bar appears when something is ticked. After category, priority and post-processing it has these icons:

| Icon | What it does |
| --- | --- |
| **Download** | Sends the selection to the download list |
| **Download paused** | The same, but nothing starts yet |
| **Show in list** | Jumps to the first selected entry |
| **Export** | Saves the packages of the ticked links to a file, always whole. The tooltip says so if some of their links are not ticked |
| **To new package** | Moves the selected links into a package of their own |
| **Hand to provider** | Only with a selected NZB and an account that takes NZB files |
| **Remove** | Deletes the selection from the LinkGrabber |

The **×** at the end clears the selection. Category, priority and post-processing in the bar are empty again whenever
the selection changes.

### Counting the selection

**Select all** and the selection bar show what is ticked, for example *2 packages · 5 links selected*. A
package counts as soon as one of its links is ticked. NZB imports are counted after the links.

The status bar at the bottom adds the size: *2 packages · 5 links selected · 5.4 GiB*. A *≥* means that some
sizes are not known yet. If one package holds everything, it reads *3 links in 1 package selected*. In a
narrow window you see only the number of links. Point at it for both numbers.

The row above the list also shows how many packages and links there are, or how many links the filters
leave.

### Sorting

Under **Filters** you can sort by **Name**, **Hoster**, **Size** or **Added**, up or down. With **Manual**
you drag the rows. When the handle has the focus, <kbd>↑</kbd> and <kbd>↓</kbd> move the row.

You cannot change the order while a filter is active, because hidden links would be sorted wrongly. A
message says so.

### Columns

The columns are **Name**, **Link state**, **Size** and **Hoster · Variant**. The column without a label is
the one that shows progress in Downloads. Drag the left edge of a column, or use the arrow keys, to change
its width. The columns menu resets the widths. They are saved per browser, separately from the
[widths in Downloads](download-queue#column-widths).

### Open and closed packages

New packages start open. **Settings → Interface → Display → Show packages closed in the LinkGrabber**
changes that. What you open or close stays that way in this browser.

**Open all packages** and **Close all packages** act on every package that the filters show. They are also
in the **⋯** menu of each package.

### Metadata

A [metadata enricher](overview#metadata-enrichers) can add details to a link. They appear as
chips under the name. **Show metadata** hides them and deletes nothing. The switch is saved per browser and
is on by default.

## Mirror groups in detail

A **duplicate** is the same address a second time. It is set aside. A **mirror** is a different address for
the same file. It is kept as a fallback.

| Badge | Why the links are grouped |
| --- | --- |
| *5 mirrors* | The page said so: a site rule states that the links are copies of one file, or they stand at the same position for each hoster |
| *5 mirrors* | File name **and** size are the same after the online check |
| *5 possible mirrors* | Only the file name is the same. The badge has a warning colour and a dashed edge |

Point at the badge to see the reason. Groups are worked out when links arrive, after the online check and
when you move links to another package. They survive a restart. **Settings → LinkGrabber → General →
Recognise mirrors** switches this on or off. It is on by default.

### Which mirror is used

- **Prefer a quality** and **Prefer a language** choose the mirror inside a group. Links outside a group
  that do not match are hidden. The setting is saved on the server and stays set.
- **Use this mirror** marks a mirror as *Chosen by you*. Neither the preference nor **Regroup** changes
  that. **Undo my mirror choice** does.
- A [hidden hoster](linkgrabber#hiding-hosters) is never chosen while another one is shown. Its mirror still
  goes along as a fallback.

**Ungroup these links** works only for *possible mirrors*. It asks once. The decision is remembered, even if
the sizes match later. The other groups cannot be taken apart. If one is wrong, report it to the source of
the rule or the links.

Quality, language and hoster come from the source or from fixed words in the release name. Nothing is
guessed: `Show.2160.mkv` does not count as 2160p.

### How a group is queued

A mirror group is always queued whole, even if a filter or a hidden hoster hides some of its mirrors. The
exception is a mirror that a LinkFilter rule hid. What happens when the running mirror fails is described in
[The download queue](download-queue#mirrors).

### One file with several sources

A Metalink file (`.meta4` or `.metalink`) describes one file with several addresses. This is not a mirror
group. The row has a badge such as *5 sources*. The details list all **Sources** in the order they are
tried, with their priority. Passwords in them are blacked out. HTTP, FTP and SFTP sources are all used.

An address that points at this computer is listed but never requested. The same goes for an address in your
own network, unless you handed over the file yourself.

## Choose before fetching in detail

The list also opens for pages you copy to the clipboard or send with the browser extension or Click'n'Load.
If you are on another page of rDownloader, a notice with **Choose** takes you there. The agent or the
extension tells you where to choose.

- Releases are grouped by season if the rule can read one. A season pack is a choice of its own under
  *episode*.
- They are fetched one after the other, with at most one captcha each. The header counts them, for example
  *3 of 8*, and shows **Waiting for captcha**.
- A captcha nobody answered, or **Stop**, leaves a release open. A release that is done or running cannot be
  ticked again.
- **Take all** makes one package per release. Copies at other hosters become mirrors.

- Sending the same page again leaves its list as it is.
- The captcha window always opens in front of the list.

**The list is not saved.** It is gone after a restart, when it was discarded elsewhere, or when more than
twenty pages are waiting. **Fetch links** then reads the page again and fetches the same releases. This
costs no extra captcha. **Stop** and **Discard list** just close the list.

## LinkFilter conditions and actions

Every condition you fill in must match. An empty condition matches everything.

| Condition | What it matches |
| --- | --- |
| **File name**, type **Wildcard** | The whole name. `*` stands for any characters, `?` for one. Capitals do not matter |
| **File name**, type **Regex** | A regular expression, searched in the name as written. `(?i)` ignores capitals |
| **Size (MiB)** | From – up to, both included. A link of unknown size never matches |
| **File types** | Endings without the dot, such as `nfo` or `part1.rar`. One match is enough |
| **Hoster** | A host name without `https://`. Its subdomains match too |
| **Source** | Manual entry, Clipboard, Click'n'Load, API, NZB import, Hotfolder, Browser extension, Browser download or Subscription |
| **Without resolver** | A page that no installed plugin can download from, such as a copied GitHub link. Works only after the online check. Direct files and pages of known hosters do not count |

| Action | What it does |
| --- | --- |
| **Hide** | Keeps the link but shows it only with **Show hidden**. It is not queued with its package |
| **Accept** | Leaves the link as it is and asks no later rule |
| **Sort into** | Puts the link into the package you name, gives its package a category, or both. **Regroup** leaves it there |
| **Delete** | **Deletes the link without asking.** A package that becomes empty is deleted too |

- The first enabled rule that matches decides. Put an *Accept* rule above a broader *Hide* rule to make an
  exception. The switch on a row turns a rule off.
- Rules run when a link arrives and once more when its online check ends.
- Deleting a rule shows the links it hid again.
- **Duplicate** copies a rule. **Export** and **Import** move the rules to another installation. Categories
  are matched by name. See [Backup and restore](backup-and-restore#per-area-bundles).

**Example:** *Without resolver*, *Source: Clipboard* and *Delete* together keep copied GitHub links out of
the LinkGrabber. Direct file links stay.

**Apply LinkFilter** under **Filters**, or **Apply to LinkGrabber** in the settings, decides all links in
the list again. Use it after you changed a rule, or when the online check has found the sizes. If links
would be deleted, you are asked first and see how many. Afterwards a message counts what was hidden, shown
again, sorted in and deleted.

## Hand-overs that download straight away

These can send links to the download list without a click in the LinkGrabber:

- **Download with rDownloader** in the browser extension, and its option for taken-over downloads
- **Hand over clipboard and download** in the capture agent
- `collect_links` over MCP and `enqueue` on the intake API

The links still pass through packaging, the LinkFilter rules and the online check. Then the *online* links
are queued with their package. *Unknown* links go along if you have an account or a free way to download
them.

These stay in the LinkGrabber for review: links that are *offline*, *check failed*, *not resolvable* or
*already in the list*, *unknown* links with the note *No check source for this hoster (account missing)*,
links hidden by a rule, media links without a chosen format, and everything that was there before.

## What is handed to a remote provider

Every magnet, web address and imported `.torrent` of the package becomes one [remote job](remote-jobs).

**Your credentials stay here:**

- An NZB link is fetched by rDownloader and handed over as a file. The provider sees neither the indexer's
  address nor its key.
- Any other address with a login or a secret part, such as an access key, a token or a signature, is not
  handed over. It stays, and the message says why.

These links also stay in the LinkGrabber:

- links the provider refused, or that no plugin can hand over
- sources the provider does not take
- links hidden by a LinkFilter rule
- mirrors that are not the chosen one
- links that are being queued at that moment

The message counts both parts, for example *“Holiday”: 3 of 5 links handed to TorBox, 2 stay in the
LinkGrabber*, and names the reason. The same content is never sent twice. A link that already runs as a job
in that account counts as handed over.

Two switches under **Settings → LinkGrabber → General**, both on by default:

| Switch | On | Off |
| --- | --- | --- |
| **Show the hand-over in the package menu** | The menu entry is shown | The menu entry is hidden |
| **Remove links from the LinkGrabber after the hand-over** | Handed-over links leave. An empty package is deleted | They stay with a badge such as *Handed to TorBox* |

## Captured browser downloads

A download taken over from the browser keeps the details of the request: the effective URL, method,
referrer, user agent, content disposition and the permitted headers. Expand the row to see them.

**A download that would send credentials needs your approval first.** That means a form sent with `POST`, a
request with content, or a signed address. The dialog **Approve this download** shows:

- the target host and the method
- the addresses that redirects may follow
- the **names** of the form fields, never their values
- which kind of credential goes to which host

A plain `GET` download needs no approval.

The approval counts only for this one request. If the site signs the same address again, you are not asked
again. You can withdraw it at any time with **Withdraw approval**.

Some requests cannot be repeated: a file upload, a multi-part form, or content that is too large or
unreadable. They are still shown, with the reason. See
[Security and privacy](security-and-privacy).

## Container formats

| Format | What unlocks it | On by default? |
| --- | --- | --- |
| **DLC** | An online service | No |
| **CCF** | An online service | No |
| **RSDF** | This computer. Its key is public | Yes |
| **`.txt`** | Nothing needed | Yes |
| **`.rdlinks`** | rDownloader's own export. Asks for a passphrase if it is encrypted | Yes |
| **`.crawljob`** | JDownloader's job file. Nothing needed | Yes |

For DLC and CCF, **only the container's key is sent to the decryption service**. The links stay here.

Containers can be uploaded, dropped, put into a watched folder, or sent by the browser extension or the
[capture agent](capture-agent#files-handed-to-the-agent). The package takes over the names,
sizes, package name and archive password from the file.

A watched folder does not take `.txt`, because people also keep notes in such files. It does not take
`.crawljob` either, and `.rdlinks` only unencrypted.

The import dialog has the switch **Add to the download list once checked**. It queues the packages without
another click.

### Text lists

Write one link per line. A line such as `[A Name]` starts a new package. Lines that start with `;` or `#`
are comments.

### Crawljob files

Links, package names and archive passwords are read. The download folder and the auto-start in the file are
ignored. The category and the switch in the import dialog count instead. rDownloader can also
[export](download-queue#export-and-import-packages) this format. Use the import dialog or drop the file.

### rDownloader's own link files

You get an `.rdlinks` file with [Export](download-queue#export-and-import-packages), from Downloads or from
the LinkGrabber. It holds package names, archive passwords, categories, file names, sizes and mirror groups.
Categories are matched by name.

When you import it, each link is checked again and handled by the plugin you have installed now. Old short
addresses such as `ddl.to` are updated.

Usenet downloads and indexer hits are stored as the NZB itself. **The file never contains the indexer's
address or your API key**, and it works on any installation. They arrive like an NZB you dropped, or go
straight to the download list if you chose that. Name, archive password and category come along.

An indexer hit is fetched during the export. If the indexer refuses, for example because an API limit is
reached, the hit is left out and the message names it.

## Handing over an NZB

**Hand to provider** is on the row of an NZB and in the selection bar. It lists your accounts at providers
that take NZB files, such as TorBox and Premiumize.me. The provider downloads from Usenet, and the finished
files come back as links, like every [remote job](remote-jobs).

- The NZB stays in the list with a *Handed to …* badge. The badge opens **Remote jobs**. It goes away when
  you forget or discard the job there.
- **Enqueue** still works. It downloads the NZB here as well.
- A failed import cannot be handed over.
- To hide the offer, switch off **Settings → Interface → Display → Show the hand-over in the LinkGrabber**.
  Badges that are already there stay.

You can also hand over a package that is already in the [download queue](download-queue#packages-and-files).

An NZB row also shows the number of segments. **NZB history** shows status, size and date.

## Files recognised by their content

If the server does not say clearly what a file is, its first bytes decide whether it is an NZB or a torrent.

- **Torrent:** the link, its package and its folder are named after the torrent. You can choose its files.
  If the file cannot be read during the check, the link keeps the name the server gave (from
  `Content-Disposition`) or the host name.
- **Indexer hit:** it keeps the title from the indexer's feed. Otherwise the name comes from
  `Content-Disposition` or `X-DNZB-Name`. A torrent hit shows its seeders and leechers in the row.

**An indexer link is fetched only once.** This matters because some indexers, such as Prowlarr, count every
request as a download. The check keeps a copy, and the download starts from it:

| File | How long the copy is kept |
| --- | --- |
| Torrent | At most one day, and only while its link is in the LinkGrabber. Survives a restart |
| NZB | At most one day, and only until rDownloader restarts |

Without a copy, the download asks the indexer again. **Search indexers** sends one request per indexer each
time you click **Search**.

## Settings for the LinkGrabber

![Settings → LinkGrabber on the General tab, with mirrors, duplicates and the hand-over to a provider](images/screenshots/29-settings-linkgrabber.png)

| Tab under **Settings → LinkGrabber** | What it holds |
| --- | --- |
| **General** | Recognise mirrors, look for duplicates in the history, check at the hoster, hand packages to a provider |
| **Blocklist** | The path of the blocklist. If it is empty, `excluded_domains.txt` next to the database is used |
| **Containers** | DLC and CCF import |
| **LinkFilter** | The LinkFilter rules |

**Save configuration** saves your changes. **Factory settings** resets all runtime settings of rDownloader,
not only this page. Accounts, rules, servers and downloads are kept.

Under **Settings → Interface → Display** you find the cover images of indexer hits, the **Hand to provider**
menu for NZBs, and whether packages start closed.
