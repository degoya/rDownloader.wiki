# The LinkGrabber

The LinkGrabber is the review stage in front of the queue. Links arrive here from every intake
route, get grouped into packages, are checked for availability, and only reach the download list
when you say so — the workflow JDownloader users already know.

Open it from the sidebar or with <kbd>2</kbd>.

## What arrives here

![The LinkGrabber with two packages: online links with sizes and hosts, video links with metadata chips and a variant choice, category and priority per package, and the Enqueue and Add paused actions](images/screenshots/08-linkgrabber.png)

| Route | Notes |
| --- | --- |
| **Add links** in the interface | One link, many links, or any text with links embedded in it |
| Clipboard and Click'n'Load 2 | Via the [desktop capture agent](capture-agent) |
| The [browser extension](browser-extension) | Context menu, popup, intercepted browser downloads, and NZB, torrent and ZIP files from a site you allowed |
| [Watched folders](hotfolders) | `.nzb`, `.torrent`, `.dlc`, `.ccf`, `.rsdf` |
| Drag and drop | `.nzb`, `.torrent`, `.dlc`, `.ccf`, `.rsdf` and `.txt`, dropped anywhere in the app |
| [Subscriptions](subscriptions) | Channels, playlists, galleries, feeds, indexers and release pages |
| A job that ran at a provider | What a provider account finished with a remote job arrives here as one batch |
| [REST API](rest-api) and [MCP](mcp-server) | `collect_links` and the collector endpoints |
| [Command line](command-line-client) | `rdownloader links add` |

Intake batches, link candidates and packages are all persistent — a restart mid-review loses
nothing.

## Adding links by hand

![The Add links dialog: three example addresses pasted in with surrounding text, a package name and an empty archive password field](images/screenshots/09-linkgrabber-add-links.png)

**Add links** opens a dialog:

- **Links** — several HTTP(S) links, or text with links in it. Multi-part archives are grouped
  into one package automatically.
- **Package name (optional)** — empty means the name is derived from the file names.
- **Archive password (optional)** — stored with the package and used later when unpacking.

Two things can silently reduce what you pasted, and both are reported with a count: links dropped
by the **domain blocklist**, and links whose **service is switched off**
(see [The download queue](download-queue)).

Known short and alias domains are normalised on the way in — `youtu.be`, `ddl.to` and others.

**The part of an address after a `#` is dropped at intake**, on every route — pasted text, a
container, an NZB import, a watched folder, a subscription poll, a handed-over torrent. Nothing
distinguishes a share password written there from an anchor name, so no LinkGrabber row, event or
log line carries one. The single exception is a provider that *declares* its file key lives in the
fragment, MEGA being the one that does: for those the fragment goes into the encrypted vault
before the address is shortened, and is put back one call before the plugin is asked. It still
appears in no row, no event, no log and no diagnostic. Deleting whichever row owns it removes the
secret with it.

A link whose address will not parse is refused by its **position in the batch** — `link 3` — never
by quoting what you pasted, which would put a password in the message.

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
a hoster account whose sign-in is broken fails the whole batch — says something about the check,
not about the file. Such links are counted and labelled **not checkable**, and the package can
still be enqueued.

There are eleven distinct reasons a check can come back without an answer, each with its own
translated message, rather than one sentence covering all of them. The one worth knowing: a
hoster whose *check* needs an account this installation does not have says exactly that — the
*download* may still work without one.

**Cached: when a provider says it holds the file.** A provider can report that a file sits in its
own cache, ready to be served at once. A neutral chip beside the link reads **cached**, and its
tooltip names the provider that answered and the moment it did: *TorBox reported on … that it
holds this file in its cache.* That is when it was measured, **not a promise** — a cache changes
without notice.

Two ways lead to the chip:

- **The account that checks a hoster link says so.** Premiumize does this when it is the account
  that checks the link: a hoster link on Premiumize's hoster list, for which you have **no account
  of that hoster's own** and **no multihoster account that sorts alphabetically before
  Premiumize** and covers it.
- **A provider you run [remote jobs](remote-jobs) on is asked before the online check** — one
  account per provider — about the links it can take: a **magnet**, a stored **`.torrent`** (by
  its info hash), an indexer's **NZB link**, or a **hoster link** another plugin resolves. TorBox
  answers for torrents, Usenet and web downloads; Premiumize answers for magnets.

A cache answer only ever raises a link. It never turns one offline, never changes who resolves it
and never queues anything. A hoster link you have no account for stays *not checked* and still
shows the chip, so you can see that a provider has it. A link to Premiumize's own download servers
is never checked through Premiumize and shows no chip.

*Already in the list* means the address is in the LinkGrabber or in the download list, finished
or not. A download you have deleted does not count, so a container imported, queued, deleted and
imported again arrives as new links. A duplicate can deliberately be added again after a
confirmation.

*Not resolvable* is the one state that **cannot** be queued: the address answered with a page
rather than with a file. It is told apart from *offline* and from *not checkable* on purpose, and
the reason stands in the badge's title.

### Nothing that is a web page becomes a file

A crawler — a plugin or a site rule, both described below — may answer with any address, so every
address one returns is judged before a row exists for it. An address a resolver, a transfer
backend or a known provider claims goes through untouched and is deliberately not probed. An
address nobody claims is probed, and kept only if the response really is file content. One that
answers with a page is dropped and counted, and the intake says so: `12 of 40 found links were not
files and were dropped`, instead of the LinkGrabber looking like an empty page.

An address whose probe gets **no** answer at all — a timeout, a refused connection — is kept
unconfirmed, because a failed check must not cost a link more than a proven-dead one.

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
behind it rather than as five candidates of which four get deleted by hand.

**A mirror is not a duplicate.** A duplicate is the same address a second time and is set aside; a
mirror is a *different* address for the same bytes and is kept, because it is what remains when
the chosen one goes offline. The only place the two meet is the rule that two links with the same
address are never mirrors of each other.

### How a group is formed

Three sources, in the order they are trusted:

| Evidence | The badge reads | Confidence |
| --- | --- | --- |
| The page said so — a site rule that declares its links are copies of one file | `5 mirrors` | Stated by the source |
| File name **and** size agree, once the online check has run | `5 mirrors` | Corroborated |
| Only the file name is shared | `5 possible mirrors` | A proposal |

A proposal changes the **noun**, not just the colour: it reads *possible mirrors*, in warning
colour with a dashed edge, and its title says that nothing has confirmed the links are the same
file. The evidence is spelled out in the title in every case.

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
- **Ungroup these links** takes a *proposal* apart when you can see the two links are different
  cuts of the same release. It asks once, and the decision is remembered — including against the
  online check later handing those two links a matching size, and against a third link arriving
  with the same name. A group a site rule declared, or one two sizes corroborated, is **not**
  offered this: contradicting those is a finding about the source, and clicking it away would fix
  one package and leave the rule to repeat itself on the next page.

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

![Settings → Site rules: the form for writing a rule, and the rules grouped by kind](images/screenshots/36-settings-siterules.png)

A release page is not a hoster: it is a page carrying somebody else's links. rDownloader
recognises such pages with **site rules** — data, not code — and a rule turns the page into one
package named after the release, holding the hoster links and none of the page's own. **The
release title the rule read is kept** — the regrouping after the online check does not replace
it with a name derived from the file names or the host.

**No rule arrives with the program.** A fresh installation recognises no release page by rule
until you give it some. The project's rules are one signed file, `rdownloader-site-rules.json`,
that every release carries beside its packages. It recognises eight services: the release boards
`scnlog.me`, `downmagaz.net` and Scene-RLS, GetComics, AvaxHome, CGPersia, the ControlC pastebin,
and the ViperGirls board. Library Genesis and SatDL have no rule: a rule that claims an address
and delivers nothing would keep the generic crawlers from trying.

### Importing the project's rules

**Settings → Site rules → Import rules** takes that file. It is verified against the site-rules
key this version trusts, from the bytes exactly as they arrived; a file altered after signing,
damaged, signed by another key, withdrawn or expired is **refused whole**, with the reason, and
no rule from it is stored. A file that verifies has its rules stored **as your own, switched
off** — from then on each one is an ordinary rule you can edit, duplicate, switch and remove.
Switching a rule on is a separate, deliberate step per rule or per group.

Importing the same file again leaves the rules you already have alone: a rule whose identifier is
taken is refused on its own and counted, so an edit is never written over. The import dialog
also takes a rule export (below); an exported rule is unsigned and likewise arrives switched off.

### The rule list

Rules are listed by group — **Boards**, **Paste services**, **Adult**, **E-books** and
**Graphics** — with a switch per rule and one per group (**Switch the whole group**). Each row
names the hosts the rule claims and what its last self-test found: *Working*, *Changed*,
*Blocked*, *Dead* or *Not checked*, with the reason in the badge's title. A rule keeps *Not
checked* until you test it.

- **New rule** opens an **editor whose fields are fields** — the seven step kinds each draw what
  that kind needs, the steps can be reordered because their order is what they mean, and there is
  no JSON box anywhere. The group is picked from the groups this installation already has, or
  typed as a new one, so a typo does not open a second group by accident. Before saving, run it
  against a real address: the trial shows the links it found, the package name it read, how many
  requests it took, and which of the links would be dropped as pages rather than files.
- **Duplicate** on a row makes a copy under a free identifier (`<id>-copy`, `<id>-copy-2`, …) with
  a copy name, stores it switched off and opens it in the editor. The original stays untouched —
  the way to try a change to a working rule without losing it.
- **Export rules** writes the rules to a file; **Import rules** reads such a file back, on this
  installation or another.

Both switches take effect on the next paste rather than after a restart.

### What a rule can and cannot do

A rule fetches pages, reads them with patterns, follows a redirect without being sent anywhere
else, submits a form, decodes a value and, where the page asks for one, has a captcha answered.
Base64, hexadecimal, rot13, percent-encoding and concatenated JavaScript string literals are
decoded.

**There is no JavaScript interpreter and there will not be one**, and no browser either. A page
that hands out its links by running a program, or that answers a non-browser with a challenge
instead of a document, is refused with a stated reason rather than half-read. That is why several
well-known release and paste sites carry no rule: they were measured, and what they answer is a
program or a bot gate, not a page.

Every run is bounded — depth, number of requests, number of links, total time and response size —
and a run that returns to an address it has already fetched ends there rather than spending its
budget. No rule may be pointed at an address on your own network.

### Rules say when they have aged

`rdownloader doctor site-rules` asks every rule about a real address it names itself and sorts the
answer into *Working*, *Changed* (reachable, but nothing came back — the site's layout moved),
*Blocked* (something answered and refused) or *Dead* (nothing answered, or the page is gone). The
result is stored per rule and shown in the list.

A rule found **dead** is skipped from the next start on — skipped, not deleted: it keeps its
place, stays switched on, and comes back the next time the service is found alive. The check is
always something you trigger: a download manager does not go knocking on board pages by itself.

A rule also carries the domains its service used to have. An address on one of those is rewritten
to the living host rather than refused, so an old bookmark still works and the redirect costs no
request.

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

**Edit package** opens with the whole name selected, so a pasted name replaces the old one.

Metadata a [metadata enricher](overview#metadata-enrichers) added shows as chips under
a package or link name. **Show metadata** in the toolbar hides them — nothing is deleted, the
choice is kept per browser, and they are shown by default.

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
- **Enqueue all** — everything in the list.
- **Add paused** — adds to the download list without starting anything.
- **Delete all** — clears the LinkGrabber; nothing that was already queued is touched.

**What a filter hides stays behind.** While a filter is set or a hoster is hidden, **Enqueue**,
**Enqueue all** and **Add paused** — on a selection too — take only the links the list shows: with
the hoster filter on one hoster, the other hosters' links of the same packages remain in the
LinkGrabber, in their package, for later.

**A mirror group reaches the queue whole.** A shown or selected link takes its mirrors along as
fallbacks, even a mirror the state filter or a hidden hoster keeps out of sight, so the queued
download has something to fall back to when its chosen mirror fails. A link that is hidden on its
own, outside any shown group, stays behind.

Links whose state is queueable — which includes *not checkable* — go through. The list of
queueable states is derived once on the service side and mirrored once in the interface, so the
two cannot disagree.

## Captured browser downloads

A link that came from an intercepted browser download keeps its request metadata: effective URL,
method, referrer, user agent, content disposition and the permitted headers. **Show captured
request** displays it per link before you queue anything.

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

Four container formats are imported through one endpoint, by upload, drag and drop, or a watched
folder. Each becomes a reviewable package carrying the names, sizes, package name and archive
password the container declares.

| Format | Key handling | On by default? |
| --- | --- | --- |
| **DLC** | The key can only be unwrapped by an online service | No |
| **CCF** | Same | No |
| **RSDF** | Decrypted on this machine — its key is published | Yes |
| **`.txt`** | No key needed | Yes |

DLC and CCF are off by default and are enabled under **Settings → Storage & rules → Collector**.
Once enabled, the only thing sent to the configured decryption service is the container key —
the links themselves never leave your installation.

A `.txt` link list is one link per line. `[A Name]` on a line of its own opens a package, and `;`
or `#` starts a comment.

Watched folders accept `.ccf` and `.rsdf` but deliberately **not** `.txt`, which is also a format
people keep notes in.

## NZB and torrent imports

`.nzb` and `.torrent` files share the LinkGrabber view with collected links. Press <kbd>n</kbd> or
use **Import NZB/torrent**; drag and drop works anywhere in the application.

- An NZB shows its file list and segment counts, whether a password was detected, and whether it
  is a duplicate. Limit: **64 MiB**. **NZB history** lists everything imported with status, size
  and date; deleting an entry lets the same NZB be imported again.
- A torrent shows its complete file tree, name and total size, and lets you select which files to
  take before queueing. Limit: **16 MiB**. Magnets resolve their metadata on demand, without
  starting a transfer, and are then reviewed like an uploaded file.

See [Usenet and NZB](usenet) and [BitTorrent](torrents).

## Indexer hits awaiting review

Hits from [subscriptions](subscriptions) held for review live in a **drawer**, not in the page. One
line under the link list names the open decisions and opens the hits over the dimmed page; nothing
opens by itself, and the line appears only when there is an indexer subscription and something to
decide. Inside, hits are grouped per subscription with its own name and count, and each group can
be queued or dismissed at once behind a confirmation naming the search and the number.

Dismissing deletes nothing — it only stops the hit being suggested again. There is deliberately no
action that spans every subscription at once. **Check all** asks every indexer subscription to
check now.

## Recognising what a file really is

When a server's content type is unhelpful, the first bytes decide: an NZB is XML with an `<nzb>`
root, a torrent is bencode. The decision is logged either way.

**A link that turns out to be a `.torrent` is named after the torrent.** The check
reads the file and names the link — and with it the package and its folder — after the torrent's
own name, rather than after the download token the address ended in. Its file tree is stored for
review just as for an uploaded `.torrent`. Only when the file cannot be read during the check does
the link keep the name it would otherwise get, a `Content-Disposition` name or the host name.

**Such a torrent is fetched once.** The check keeps the file it read, and queueing the link stores
that copy the way an uploaded `.torrent` is stored, so the download starts from it instead of
asking the address a second time — which matters at an indexer that counts or limits grabs. The
copy is kept for a day and until its link leaves the LinkGrabber; a restart does not discard it.
Without a copy the address stays the source and the download fetches it as usual, with a log
line saying so.

An indexer hit keeps the title its feed gave it, rather than being named after the `…/api` address
every hit is fetched from, falling back to `Content-Disposition` and `X-DNZB-Name`.

## The domain blocklist

A text file of domains that are never accepted at intake, with comment support and subdomain
matching. Configure it under **Settings → Storage & rules → Collector**.

## Related pages

- [Your first download](first-download)
- [The download queue](download-queue)
- [Hosters and accounts](hosters-and-accounts)
- [Watched folders](hotfolders)
- [Subscriptions](subscriptions)
