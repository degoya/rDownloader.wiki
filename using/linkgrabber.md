# The LinkGrabber

The LinkGrabber is the review stage in front of the queue. Links arrive here from every intake
route, get grouped into packages, are checked for availability, and only reach the download list
when you say so — the workflow JDownloader users already know.

Open it from the sidebar or with <kbd>2</kbd>.

## What arrives here

![The LinkGrabber with the indexer search above the packages: three hits for 2160p with size, age, category and a download button each, one ticked for Add selected; below, the hoster filter and a package of five online links with sizes, hosts, category, priority and the Enqueue and Add paused actions](images/screenshots/08-linkgrabber.png)

| Route | Notes |
| --- | --- |
| **Add links** in the interface | One link, many links, or any text with links embedded in it |
| Clipboard and Click'n'Load 2 | Via the [desktop capture agent](capture-agent) |
| The [browser extension](browser-extension) | Context menu, popup, intercepted browser downloads, and NZB, torrent and ZIP files from a site you allowed |
| [Watched folders](hotfolders) | `.nzb`, `.torrent`, `.dlc`, `.ccf`, `.rsdf`, `.rdlinks` |
| Drag and drop | `.nzb`, `.torrent`, `.dlc`, `.ccf`, `.rsdf`, `.txt`, `.rdlinks` and `.crawljob`, dropped anywhere in the app |
| [Subscriptions](subscriptions) | Channels, playlists, galleries, feeds, indexers and release pages |
| A job that ran at a provider | What a provider account finished with a remote job arrives here as one batch |
| [REST API](rest-api) and [MCP](mcp-server) | `collect_links` and the collector endpoints |
| [Command line](command-line-client) | `rdownloader links add` |

Intake batches, link candidates and packages are all persistent — a restart mid-review loses
nothing.

## Adding links by hand

![The Add links dialog: three example addresses pasted in with surrounding text, a package name and an empty archive password field](images/screenshots/09-linkgrabber-add-links.png)

**Add links** (or <kbd>a</kbd>) opens a dialog:

- **Links** — several HTTP(S) links, or text with links in it. Multi-part archives are grouped
  into one package automatically.
- **Package name (optional)** — empty means the name is derived from the file names.
- **Archive password (optional)** — stored with the package and used later when unpacking.

Two things can silently reduce what you pasted, and both are reported with a count: links dropped
by the **domain blocklist**, and links whose **service is switched off**
(see [The download queue](download-queue)).

Known short and alias domains are normalised on the way in — `youtu.be`, `ddl.to` and others.

**The part of an address after a `#` is dropped at intake**, on every route, because it may hold
a share password: no row, event or log line carries it. The exception is a provider whose file key
lives there, such as MEGA: the fragment is kept in the encrypted vault, still shown nowhere, and
deleted with its row.

A link whose address will not parse is refused by its **position in the batch** — `link 3` — never
by quoting what you pasted, which could put a password in the message.

## Searching an indexer

With at least one Newznab or Torznab indexer enabled under **Settings → Usenet → Indexers**, a
search sits at the top of the LinkGrabber; <kbd>f</kbd> puts the keyboard in it. One press of
**Search** is one request per indexer — by term, or as a TV series or film search with its ids —
the hits come as a sortable table, and **Add selected** brings the chosen releases into this list: an NZB as an NZB
import, like a dropped file, a torrent as a package with its seeders and leechers shown in the
row. The details are in
[Usenet and NZB](usenet#searching-indexers-from-the-linkgrabber).

## Packaging

Links are grouped automatically by:

- an explicit package name you gave,
- a shared name stem,
- multi-part archive naming — `.part1.rar`, `.r00`, `.7z.001`.

You can override all of it: **Regroup** re-derives automatically named packages, **To new package**
makes a package from the current selection, and links can be moved between packages. Individual
links and whole packages can be renamed.

To select several rows at once, tick one checkbox, hold <kbd>Shift</kbd> and tick a later one:
every package or link between them is selected too, as in a file manager (<kbd>Shift</kbd>+<kbd>Space</kbd>
on a focused checkbox does the same).
The status bar at the bottom then shows how much is selected, for example "3 selected · 5.4 GiB"
("≥" when some sizes are not known yet).

## The online check

An online check runs automatically after intake; **Check links** repeats it on demand. How a link
is checked depends on what it is:

- **Direct links** — `HEAD` or a range request.
- **Hoster and multihoster links** — the provider's own check, through its resolver.
- **Media pages** — analysed with `yt-dlp`.

Each link ends up in one of these states, spelled in the interface as: *online*, *offline*,
*checking…*, *check failed*, *not checked*, *already in the list*, *not resolvable*, *being added*
or *added*. The package header counts them: `{count} online`, `{count} checking`,
`{count} offline`, `{count} not checkable`.

**A failed check is not the same as an offline file.** A check that never reached a conclusion —
for example because a hoster account's sign-in is broken — says nothing about the file. Such links
are labelled **not checkable**, each with its own reason, and the package can still be enqueued.
One reason worth knowing: a hoster whose *check* needs an account this installation does not have
says exactly that — the *download* may still work without one.

**Cached: when a provider says it holds the file.** A neutral chip beside the link reads
**cached**; its tooltip names the provider and when it answered: *TorBox reported on … that it
holds this file in its cache.* That is a measurement, **not a promise** — a cache changes without
notice. Two ways lead to the chip:

- **The account that checks a hoster link says so.** Premiumize does this when it is the account
  that checks the link: a hoster link on Premiumize's hoster list, for which you have **no account
  of that hoster's own** and **no multihoster account that sorts alphabetically before
  Premiumize** and covers it.
- **A provider you run [remote jobs](remote-jobs) on is asked before the online check** — one
  account per provider — about a **magnet**, a stored **`.torrent`**, an indexer's **NZB link**,
  or a **hoster link** another plugin resolves. TorBox answers for torrents, Usenet and web
  downloads; Premiumize answers for magnets.

A cache answer never turns a link offline, never changes who resolves it and never queues
anything. A hoster link you have no account for stays *not checked* and still shows the chip. A
link to Premiumize's own download servers shows no chip.

*Already in the list* means the address is in the LinkGrabber or in the download list, finished
or not; a deleted download does not count. A duplicate can deliberately be added again after a
confirmation.

*Not resolvable* is the one state that **cannot** be queued: the address answered with a page
rather than with a file. The reason stands in the badge's title.

### Nothing that is a web page becomes a file

Every address a crawler — a plugin or a site rule, both described below — returns is judged before
a row exists for it. An address a resolver, a transfer backend or a known provider claims goes
through unprobed. Any other address is probed and kept only if the response is file content; one
that answers with a page is dropped, and the intake says so: `12 of 40 found links were not files
and were dropped`. An address whose probe gets **no** answer at all — a timeout, a refused
connection — is kept unconfirmed.

### When no resolver is installed for a host

A site rule can resolve a release page correctly and still hand over an address this
installation has no resolver for — a hoster that is not supported, or a forwarding service in
front of another address. The row then says so: *No resolver is installed for `<host>`, so this
address cannot be added to the download list. It may be a hoster this installation does not
support, or a forwarder to another address.* The message *This address answers
with a page, not with a file* appears only where it is true: a supported host that really serves
a page.

## Mirror groups — one release, not five

A release page usually offers the same file at several hosters. Links in one package that point at
the same file are put into a **mirror group**, so five hosters arrive as one row with four mirrors
behind it.

**A mirror is not a duplicate.** A duplicate is the same address a second time and is set aside; a
mirror is a *different* address for the same bytes and is kept as a fallback for when the chosen
one goes offline.

### How a group is formed

Three sources, in the order they are trusted:

| Evidence | The badge reads | Confidence |
| --- | --- | --- |
| The page said so — a site rule that declares its links (or, per release, the same position at each hoster) are copies of one file | `5 mirrors` | Stated by the source |
| File name **and** size agree, once the online check has run | `5 mirrors` | Corroborated |
| Only the file name is shared | `5 possible mirrors` | A proposal |

A proposal reads *possible mirrors*, in warning colour with a dashed edge. The badge's title
spells out the evidence in every case.

Groups are recomputed at intake, after the online check, and when links are moved between
packages. They survive a restart.

### Choosing which mirror runs

One member of a group is the **chosen mirror**; the others sit behind the chevron pair on its row.
Three controls decide which:

- **Prefer a quality** and **Prefer a language** in the toolbar are a standing preference. Inside
  a group they pick the member that will be fetched; outside one they hide what cannot match. The
  preference is stored on the server, so it still decides the package that arrives tomorrow.
- **Use this mirror** pins a member by hand. It then reads *Chosen by you*, and neither a later
  preference nor a regroup takes it back. **Undo my mirror choice** releases it.
- **Ungroup these links** takes a *proposal* apart when you can see the links are different cuts
  of the same release. It asks once, and the decision is remembered, even when the online check
  later finds matching sizes. A group a site rule declared, or one matching sizes corroborated,
  cannot be ungrouped: a wrong one there is a fault of the source to report.

A group whose mirrors are all offline says so — `No mirror available` — and stays queueable, since
the hosters may simply be wrong.

Quality, language and hoster are read from what the source said or from what the release name
spells out, using a closed list of tokens. Nothing is guessed, so `Show.2160.mkv` is not 2160p.

### A file with several sources

A link that arrives from a **Metalink** document (`.meta4` or `.metalink`) is not a mirror group but
one file with several sources. Its row carries a layers badge — hovering it reads *5 sources* —
and its details list **Sources (5)**: every address the transfer will try, in the order it tries
them, each with its priority and with any credential in it redacted. HTTP, FTP and SFTP sources
are all used. An address that points at this machine, or into your own network for a document you
did not hand over yourself, is listed but never requested.

What happens when the running mirror fails is the queue's business — see
[The download queue](download-queue).

## Site rules — release pages recognised by rule

![Settings → Site rules: the form for writing a rule beside the rules, grouped by kind into Boards, E-books and Graphics, each group in a card with its own switch](images/screenshots/36-settings-siterules.png)

A release page is a page carrying somebody else's links. rDownloader recognises such pages with
**site rules** — data, not code — and a rule turns the page into one package named after the
release, holding the hoster links and none of the page's own. A page that lists several releases
— two seasons in two qualities, say — becomes one package per release instead. The release title
the rule read is kept after the online check.

**No rule arrives with the program.** The project's rules are one signed file,
`rdownloader-site-rules.json`, that every release carries beside its packages. It recognises ten
services: the release boards `scnlog.me`, `downmagaz.net`, Scene-RLS and warez.cx, GetComics,
AvaxHome, CGPersia, the ControlC pastebin, the hide.cx link containers, and the ViperGirls board. Library Genesis and SatDL have no rule,
so the generic crawlers handle them.

### Importing the project's rules

**Settings → Site rules → Import rules** takes that file. A file altered after signing, damaged,
signed by another key, withdrawn or expired is **refused whole**, with the reason. A file that
verifies has its rules stored **as your own, switched off** — each one then an ordinary rule you
can edit, duplicate, switch and remove. Switching rules on is a separate step, per rule or per
group.

Importing the same file again leaves the rules you already have alone: a rule whose identifier is
taken is skipped and counted, so an edit is never overwritten, and a rule you deleted comes back.
An **older** rule file than one you already imported from the same signer is refused whole
(*This rule file is older than one already imported from the same signer*): it would bring back
rules a newer file fixed. The import dialog also takes a rule export (below); an exported rule is
unsigned and likewise arrives switched off.

### The rule list

Rules are listed by group — **Boards**, **Paste services**, **Adult**, **E-books** and
**Graphics** — with a switch per rule and one per group (**Switch the whole group**). Each row
names the hosts the rule claims and what its last self-test found: *Working*, *Changed*,
*Blocked*, *Dead* or *Not checked*, with the reason in the badge's title. A rule keeps *Not
checked* until you test it.

A small icon on each row says **where the rule came from**; hover it for the details:

| Icon | Origin |
| --- | --- |
| Check badge | *Signed file* — imported from the project's signed rule file; the tooltip names the signing key and the file's sequence |
| File with arrow | *Imported* — from an unsigned file or a rule export |
| Pencil | *Written here* — created or changed in the rule editor |
| Robot | *Through MCP* — written or changed by an AI assistant over MCP |
| Question mark | *Origin unknown* — stored before 1.20, when the origin was not recorded |

The editor names the origin of the rule you open as well. Switching a rule on or off keeps its
origin; saving a **changed** rule from the signed file makes it your own (*Written here*), because
the signature only covered the file's version.

- **New rule** opens a form editor: each of the seven step kinds shows the fields it needs, and
  steps can be reordered. The group is picked from the existing groups or typed as a new one.
  Before saving, run it against a real address: the trial shows the links it found, the package
  name it read, how many requests it took, and which links would be dropped as pages — for a rule
  with several packages, one block per package, each link with its mirror number.
- **Duplicate** on a row makes a switched-off copy under a free identifier (`<id>-copy`,
  `<id>-copy-2`, …) and opens it in the editor — the way to try a change to a working rule
  without losing it.
- **Export rules** writes the rules to a file; **Import rules** reads such a file back, on this
  installation or another.

Both switches take effect on the next paste rather than after a restart.

### What a rule can and cannot do

A rule fetches pages, reads them with patterns, follows a redirect without being sent anywhere
else, submits a form, decodes a value and, where the page asks for one, has a captcha answered.
Base64, hexadecimal, rot13, percent-encoding and concatenated JavaScript string literals are
decoded.

A rule can also walk an API that lists ids and answers each one separately — a link container
such as hide.cx, whose page loads its links that way. When a fetch step's address names a list of
ids, the step asks once per id and keeps every answer in order, so a two-part release yields both
parts. Only one list per address: a rule naming two is refused rather than guessing how to pair
them.

**There is no JavaScript interpreter and no browser.** A page that hands out its links by running
a program, or that answers a non-browser with a challenge, is refused with a stated reason. That
is why several well-known release and paste sites carry no rule.

Every run is bounded — depth, number of requests, number of links, total time and response size —
and a run that returns to an address it already fetched ends there. A request per id counts like
any other, so a very long list ends at the request limit instead of running on. No rule may be pointed at an
address on your own network.

A rule itself has a size limit too: at most 32 steps (and 32 more for its packages), and no
pattern longer than 1024 characters or too large once compiled. Large Unicode classes count:
`\w{60}` is refused, `[A-Za-z0-9_]{60}` is not.

### A page with several releases

Some pages list several releases at once — warez.cx shows every season of a series in every
quality, each at two hosters. A rule for such a page switches on **One package per entry** in the
editor (the `groups` field of the rule):

1. The rule's own steps leave **one entry per release** in a variable — for warez.cx, a pattern
   that takes each release's block from the site's API answer.
2. The **steps per entry** run once for every entry, with the same step kinds, and end with that
   release's links in `links`.
3. The **package name per entry** is read from the entry (warez.cx: the release's full title). A
   release whose name is not found takes the page's.
4. **Mirrors** says which links of one release are the same file: *Same position at every
   hoster* (the first link at one hoster is a copy of the first at every other, the second of the
   second, …) or *Every link is the same file*.

The LinkGrabber then shows one package per release, and each file with its copies at the other
hosters as one mirror group. A release that yields no link is left out; a link two releases list
stays with the first. Every entry's requests and links count against the same limits as the
rest of the rule.

```json
"groups": {
  "from": "releases",
  "steps": [
    { "kind": "regex", "from": "entry", "pattern": "(\"https?:[^\"]+\")", "into": "quoted", "all": true },
    { "kind": "decode", "encoding": "js-string", "from": "quoted", "into": "links" }
  ],
  "package": { "from": "regex", "pattern": "\"fulltitle\":\"([^\"]+)\"", "source": "entry" },
  "mirrors": "by-host"
}
```

A rule with several packages cannot also tick **The links are copies of one file**: with
packages, mirrors are said per package. Rules written before this keep working unchanged.

### A series page: choose first, then fetch

A series page such as serienjunkies.org lists every episode of every season in several
qualities, and each release's links sit behind a captcha. Fetching them all would mean thirty
captchas for one season you wanted. Its rule therefore only **lists** the releases, and nothing is
fetched until you choose:

1. Paste the series page as usual. Instead of links, the LinkGrabber shows **Choose before
   fetching** above the list and opens the choice: the page's releases, grouped by season.
2. Tick what you want — a whole season with the season's checkbox, or single episodes. The
   filters narrow the list by **season**, **episode** (a season pack is its own choice),
   **resolution** and **language**; *Pick all shown* takes what the filters leave.
3. Press **Fetch links**. The releases are fetched one after the other, each with **one captcha**,
   which you solve as any other — in the captcha window or through the browser extension. The
   header counts the round ("3 of 8") and says **Waiting for captcha** while one waits for you;
   **Stop** ends the round.
4. Each fetched release arrives as **one package** named after it, in the list below.

A captcha nobody answered leaves its release open to another try — it is not marked failed — and
so does stopping. A release that is done or underway cannot be ticked again.

The page does not have to be pasted here. Copied to the clipboard, sent by the browser extension
or by Click'n'Load, it lands in the same choice: on the LinkGrabber the choice opens, on any other
page a notice with **Choose** leads there, and the capture agent or the extension says where to
choose. Handing the same page in again keeps its list as it is.

The list lives in the service's memory. If it is gone — discarded elsewhere, pushed out after twenty
pages, or the service restarted — **Fetch links** reads the page again by itself (that costs no
captcha) and fetches the same releases; **Stop** and **Discard list** simply close it. The captcha
window always shows in front of the choice.

A page whose releases need no captcha offers the choice as well — warez.cx's rule lists its
releases by season, resolution and language. **Take all** fetches every release still open in one
click; each becomes its own package, with the copies at the different hosters as mirrors.

In a rule this is the `pick` field of `groups`: the attributes each entry is listed with, as
`name=pattern` (season, episode, resolution, language, hoster). Such a rule may also send a form
as **JSON**, name the **page of its captcha** and mark the captcha **invisible**; the trial run
lists the entries and asks no captcha.

```json
"groups": {
  "from": "releases",
  "pick": { "attributes": { "season": "\"season\":(\\d+)", "episode": "\"episode\":(\\d+)", "resolution": "\"resolution\":\"([^\"]+)\"" } },
  "steps": [ "… one captcha, one JSON request, the links …" ],
  "package": { "from": "regex", "pattern": "\"name\":\"([^\"]+)\"", "source": "entry" }
}
```

### Rules say when they have aged

`rdownloader doctor site-rules` asks every rule about a real address it names itself and sorts the
answer into *Working*, *Changed* (reachable, but nothing came back — the site's layout moved),
*Blocked* (something answered and refused) or *Dead* (nothing answered, or the page is gone). The
result is stored per rule and shown in the list.

A rule found **dead** is skipped from the next start on, not deleted: it stays switched on and
comes back the next time the service is found alive. The check runs only when you trigger it.

A rule also carries its service's former domains; an address on one of those is rewritten to the
current host, so an old bookmark still works.

## Reviewing before you queue

Per package you can set:

- **Category** — decides the destination directory. See
  [Storage, categories and rules](storage-categories-and-rules).
- **Priority** — High, Normal or Low.
- **Archive password**.
- **Post-processing level** and a user script. See [Post-processing](post-processing).

Sort the list by **Name**, **Hoster**, **Size** or **Added**, ascending or descending, or keep it
**Manual** and drag rows into place — the handle also responds to <kbd>↑</kbd> / <kbd>↓</kbd> once
it has focus. Reordering under an active filter is refused with a reason, because the visible list
is not the whole package.

Filters narrow the list by hoster and by state. **Prefer a quality** and **Prefer a language**
sit beside them: they apply to the whole list, stay set for the next package, and where a mirror
group offers a choice they pick the matching mirror instead of hiding anything.

The header above the list names what a link row shows: **Name**, **Link state**, **Size** and
**Hoster · Variant**. The column a download would use for its progress stays empty for a link, so
it has no label there. Link state, size, and hoster or variant can be made wider or narrower by
dragging their left edge or with the arrow keys, and the header's columns menu resets them; the
widths are kept per browser, apart from the download list's. See
[Column widths](download-queue#column-widths).

**Edit package** opens with the whole name selected, so a pasted name replaces the old one.

A link's menu has **Copy link** — on a mirror group's row **Copy links**, every mirror of it — and
the package header a **Copy links** button for all of the package's links, also the ones a filter
hides. Where the link's page is known — the page a captured browser download started from, or the
page a video or audio link points into — **Open source page** opens it in a new tab.

Metadata a [metadata enricher](overview#metadata-enrichers) added shows as chips under
a package or link name. **Show metadata** in the toolbar hides them — nothing is deleted, the
choice is kept per browser, and they are shown by default.

A package you opened or closed stays that way in this browser, across reloads. The button beside
**Select all** closes every package the filters show, or opens them again; **Open all packages**
and **Close all packages** are in the `…` menu of each package too. A new package starts open, so
its links can be reviewed — **Show packages closed in the LinkGrabber** under **Settings →
Interface → Display** changes that.

### Hiding hosters

Above the list, a row of chips — **Show and hide hosters** — names every hoster with its number
of links. A click hides that hoster's links or shows them again, several at once; a link's menu
offers the same as **Hide links of <hoster>**. While something is hidden, a line says how many
links from how many hosters are hidden, and **Show all** brings them back in one click.

The choice is part of the standing mirror preference, stored on the server like **Prefer a
quality**, so it survives a reload and a restart. **Hidden links stay in the LinkGrabber and are
neither queued nor checked.** Inside a mirror group, a hidden hoster's mirror is never the chosen
mirror while a shown one exists — it goes along as the shown link's fallback.

## Queueing

- **Enqueue** — this package.
- **Enqueue all** (<kbd>e</kbd>) — everything in the list.
- **Add paused** (<kbd>w</kbd>) — adds to the download list without starting anything.
- **Delete all** (<kbd>r</kbd>) — clears the LinkGrabber; nothing that was already queued is touched.

The keys work anywhere on this page outside a text field. **Delete all** asks first, and so do
the two enqueue buttons when duplicates would be taken along; the same key again answers yes,
<kbd>x</kbd> or <kbd>Esc</kbd> cancels.

**What a filter hides stays behind.** While a filter is set or a hoster is hidden, **Enqueue**,
**Enqueue all** and **Add paused** — on a selection too — take only the links the list shows: with
the hoster filter on one hoster, the other hosters' links of the same packages remain in the
LinkGrabber, in their package, for later.

**A mirror group reaches the queue whole.** A shown or selected link takes its mirrors along as
fallbacks, even a mirror the state filter or a hidden hoster keeps out of sight, so the queued
download has something to fall back to when its chosen mirror fails. A link that is hidden on its
own, outside any shown group, stays behind.

Links whose state is queueable — which includes *not checkable* — go through.

## Captured browser downloads

A link that came from an intercepted browser download keeps its request metadata: effective URL,
method, referrer, user agent, content disposition and the permitted headers. Expanding the link's
row displays it before you queue anything.

**A download that would send credentials has to be approved first.** That means a form `POST`, a
request with a body, or a signed address. The approval dialog states:

- the target host and the method,
- the addresses redirects may follow,
- the body's field **names** — never their values,
- each category of credential paired with the host it would be sent to.

A plain captured `GET` needs no approval.

The approval is bound to the exact request it was given for, but ignores signature parameters, so
a re-signed address for the same file does not ask again. It can be withdrawn at any time. A
capture that cannot be reproduced — a file upload, a multi-part form, an oversize or unreadable
body — is still shown, with the reason, instead of vanishing.

See [Security and privacy](security-and-privacy).

## Link containers

Six container formats are imported through one endpoint, by upload, drag and drop, or a watched
folder. Each becomes a reviewable package carrying the names, sizes, package name and archive
password the container declares.

| Format | Key handling | On by default? |
| --- | --- | --- |
| **DLC** | The key can only be unwrapped by an online service | No |
| **CCF** | Same | No |
| **RSDF** | Decrypted on this machine — its key is published | Yes |
| **`.txt`** | No key needed | Yes |
| **`.rdlinks`** | rDownloader's own export; asks for its passphrase when it is encrypted | Yes |
| **`.crawljob`** | JDownloader's job file; no key needed | Yes |

DLC and CCF are off by default and are enabled under **Settings → LinkGrabber**.
Once enabled, the only thing sent to the configured decryption service is the container key —
the links themselves never leave your installation.

A `.txt` link list is one link per line. `[A Name]` on a line of its own opens a package, and `;`
or `#` starts a comment.

Watched folders accept `.ccf` and `.rsdf` but deliberately **not** `.txt`, which is also a format
people keep notes in, nor `.crawljob`.

A **`.crawljob`** — the file JDownloader's folder watch reads, and what rDownloader's own export
writes for it — comes in through the import dialog or a drop: its links, package names and archive
passwords. Its download folder and its auto-start decide nothing here; the dialog's own category
and **Add to the download list once checked** do.

An **`.rdlinks`** file is what [Export](download-queue#export-and-import-packages) writes, from the
download list or from here. Its links come in as proposals, like the links of any document: each
is assigned to its host again (a short hoster address such as `ddl.to` becomes the hoster's own
domain), checked, and resolved by the plugin installed now — never by the version that resolved
it before. Package names, archive passwords, categories (found again by name), file names, sizes
and mirror groups come along. An encrypted file asks for its passphrase in the import dialog; a
watched folder takes only unencrypted ones.

Usenet downloads and indexer results travel in the file as their **NZB** itself, never as the
indexer's address or its API key, so they come back on any installation, even one that has never
seen the indexer. Each lands like an NZB you dropped here — or straight in the download list when
the import queues — with the package's name, archive password and category. An indexer result is
fetched at export time; one the indexer refuses then (a reached API limit, say) is left out, and
the export's message names it with the reason. The import dialog can also queue the packages of a
container once their links are checked, instead of leaving them here.

LinkGrabber packages are exported the same way: **Export** in the selection bar or a package's
menu.

## NZB and torrent imports

`.nzb` and `.torrent` files share the LinkGrabber view with collected links. Press <kbd>n</kbd> or
use **Import** (or <kbd>n</kbd>) for an NZB, a torrent or any other file the LinkGrabber reads; drag and drop works anywhere in the application.

- An NZB shows its file list and segment counts, whether a password was detected, and whether it
  is a duplicate. Limit: **64 MiB**. **NZB history** lists everything imported with status, size
  and date; deleting an entry lets the same NZB be imported again.
- **An NZB can go to a provider instead of the queue.** Where one of your accounts belongs to a
  provider that takes NZB files — TorBox, Premiumize.me — an NZB row has a **Hand to provider**
  menu listing those accounts, and so does the bar for selected NZB imports. The provider fetches
  the NZB from Usenet itself; the finished files come back here as links, like every
  [remote job](remote-jobs). The NZB stays in the list with a *Handed to …* badge that opens
  **Remote jobs**; **Enqueue** still works and then downloads it here as well. An account whose
  provider takes no NZB is not offered; a failed import cannot be handed over. The badge goes as
  soon as you forget or discard the job under **Remote jobs**. Don't want the offer at all? Switch
  off **Show the hand-over in the LinkGrabber** under **Settings → Interface → Display**; the menu
  and the selection-bar entry disappear, and a badge already shown stays. A package already in the
  queue can be handed over from the [download queue](download-queue#packages-and-files).
- A torrent shows its complete file tree, name and total size, and lets you select which files to
  take before queueing. Limit: **16 MiB**. Magnets resolve their metadata on demand, without
  starting a transfer, and are then reviewed like an uploaded file.

See [Usenet and NZB](usenet) and [BitTorrent](torrents).

## Indexer hits awaiting review

Hits from [subscriptions](subscriptions) held for review live in a **drawer**: one line under the
link list names the open decisions and opens it. Inside, hits are grouped per subscription and can
be queued or dismissed per group; see [Subscriptions](subscriptions#two-modes).

## Recognising what a file really is

When a server's content type is unhelpful, the first bytes decide whether a file is an NZB or a
torrent.

**A link that turns out to be a `.torrent` is named after the torrent** — the link, its package
and its folder — rather than after the download token the address ended in, and its file tree can
be reviewed like an uploaded `.torrent`. If the file cannot be read during the check, the link
keeps a `Content-Disposition` name or the host name.

**Such a torrent is fetched once**, which matters at an indexer that counts or limits grabs: the
copy the check read is what the download starts from. It is kept for a day and until its link
leaves the LinkGrabber, across restarts; without it the download fetches the address again.

An indexer hit keeps the title its feed gave it, falling back to `Content-Disposition` and
`X-DNZB-Name`.

## The domain blocklist

![Settings → LinkGrabber: the Blocklist card with the excluded domains file and its file format beside it, above the DLC containers card with Allow DLC import switched off and the decryption service](images/screenshots/29-settings-linkgrabber.png)

A text file of domains that are never accepted at intake, with comment support and subdomain
matching. Configure it under **Settings → LinkGrabber**, the page that also holds the container
formats above and mirror recognition ([Mirror groups](#mirror-groups--one-release-not-five)). The
two display switches — cover images of indexer hits and the *Hand to provider* menu — are under
**Settings → Interface → Display**.

## Related pages

- [Your first download](first-download)
- [The download queue](download-queue)
- [Hosters and accounts](hosters-and-accounts)
- [Watched folders](hotfolders)
- [Subscriptions](subscriptions)
