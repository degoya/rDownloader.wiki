# Subscriptions

A subscription polls a source on its own schedule and feeds what it finds into the LinkGrabber
through the **ordinary intake** — so routing rules, grouping, categories and the online check
apply exactly as they do to a link you pasted yourself.

Open **Subscriptions** from the sidebar or with <kbd>4</kbd>.

![Subscriptions: the form for a new subscription on the left, and three subscriptions, two indexer searches and a podcast feed, on the right](images/screenshots/14-subscriptions.png)

## The six kinds

| Kind | Source |
| --- | --- |
| **Channel or playlist** | Channels, users and playlists on the sites `yt-dlp` supports |
| **Gallery profile** | Supported `gallery-dl` profiles |
| **Feed or podcast** | RSS, Atom and podcast feeds |
| **Indexer** | Newznab and Torznab indexers |
| **Release page** | A series, category or tag page whose release pages a [site rule](linkgrabber) reads |
| **Own script** | A script of yours in the scripts folder, whose output is a list of links — see [Your own script](#your-own-script) |

The form asks for the **Type** first, because the type decides which fields follow. **Duplicate**
on a subscription makes a copy and opens it in the form to be changed.

## Two modes

![A subscription opened to its items: releases waiting for review, each with IMDb rating, genre, language and size and the Queue and Dismiss actions](images/screenshots/15-subscriptions-hits.png)

Per subscription, with its own destination category and priority:

- **Review** — hits wait in the LinkGrabber for you to decide.
- **Auto-queue** — accepted hits go straight into the download list.

Hits held for review live in a **drawer** over the [LinkGrabber](linkgrabber), not in the page: one
line under the link list names the open decisions, and a button opens the hits over the dimmed
page. Nothing opens by itself. The line appears only when there is something to review, and only
when at least one indexer subscription exists at all.

Inside, the hits are grouped per subscription with its own name and count. Each group has its own
**queue all** and **dismiss all**, both behind a confirmation naming the search and the number.
Dismissing deletes nothing — it only stops the hit being suggested again. There is deliberately no
action spanning every subscription at once. **Check all** asks every indexer subscription to check
now; media, gallery, feed and release-page subscriptions are not asked, because they have no
review step.

### List or cards

![Indexer hits in the LinkGrabber's subscription drawer, shown as cards with a cover, size, IMDb rating and language](images/screenshots/10-linkgrabber-indexer-drawer-cards.png)

Each indexer subscription chooses how its hits appear in that drawer: set **View in the
LinkGrabber** in the subscription's form to **List** or **Cards**.

- **List** is the default.
- **Cards** shows a slider of equally tall cards, one per hit, each headed by its release name: the
  cover, or a coloured tile with the initials where there is none (a series keeps its colour); the
  size, with a lock for a protected archive; release group, episode and year, and chips for IMDb,
  language, resolution, codec, genre and grabs. Each card has **Queue**, **Details** and
  **Dismiss**. **Details** opens one panel under the slider with the same details the list row
  expands to.

Both views offer the same actions behind the same confirmations, and both read the same stored
attributes — what an indexer did not send is left out rather than filled in. The slider pages
with its arrows, the arrow keys, a swipe or the page dots. **It holds every open hit** — there is
no page bar under it: it loads the next fifty as you near the end of what it has, and keeps what
it loaded while you queue, dismiss and check. Past ten pages the dots give way to a counter,
*Page 3 of 40*. The list view pages as described under [How much is fetched](#how-much-is-fetched).
A narrow window shows fewer cards rather than thinner ones, and **Show cover images** switched off
is honoured here too.

With **Cards** selected, two more options appear:

- **Autoplay** — off by default. The slider turns a page every six seconds and wraps from the
  last page to the first, with a pause button. It holds while the pointer is over the slider,
  while anything in it has keyboard focus, while the details panel is open and while the browser
  tab is hidden, and it does not run at all when your system asks for reduced motion.
- **Card aspect ratio** — the shape of each card's picture: **1:1**, **2:3**, **3:2**, **16:9**,
  **4:3** or **2:1**, the default. Square suits music covers, the upright 2:3 suits posters, wide
  suits series banners. The cover fills the area and is cropped rather than stretched, the text
  part keeps a fixed height, so every card in one slider stays the same height whatever its
  picture. A ratio outside these six is refused, over the REST API and MCP alike.

All three settings are kept with the subscription: in the REST API and the MCP tools, in the
settings backup and in the subscriptions export.

## Polling

Each subscription polls on an independent schedule with backoff, jitter and a bounded retry delay.
**A failing source blocks no other one**: every poll is isolated and its error is stored on its
own row.

Requests to **one indexer** are serialised with a quiet time between them, whether the schedule or
the **Check now** button started them. The poll schedule spreads subscriptions by their own id,
which says nothing about the server at the other end — and several subscriptions to one indexer
(one per category, as they are usually configured) would otherwise arrive as several clients at
once. Different hosts never wait for each other.

Feeds are polled **conditionally** with the stored `ETag`/`Last-Modified`, so an unchanged feed
costs a `304` rather than a full download.

## Every item exactly once

A persistent archive keyed on the item's canonical identity guarantees an item is acted on once.
The key prefers the source's own id, falls back to a normalised address, and finally to a hash of
title and publication date — so a re-shared or renamed item keeps its identity, while two
genuinely different ones stay apart.

A reordered feed or a restart mid-poll therefore changes nothing.

**Switching a subscription on does not import its backlog.** Everything present at activation is
recorded as *seen*. You can deliberately collect the whole history for review instead, which never
queues anything regardless of the subscription's mode.

## Filtering

Items are filtered by:

- title **inclusion** and **exclusion**,
- **duration** bounds,
- **publication date**,
- **language**,
- **minimum resolution**.

A skipped item records **which rule** skipped it. Absent metadata never rejects, so a source that
reports no durations is not silently emptied.

### Regular expressions

A title filter **wrapped in slashes** is a regular expression:

```
/^S0\d/
```

Anything else is matched as plain text. The distinction is explicit rather than inferred, because
most substrings people already wrote are also valid expressions with a different meaning. The
regex editor from the [routing rules](storage-categories-and-rules) is available on both fields.

## Release pages

A **Release page** subscription watches a listing — a series page, a category, a tag. At most
every half hour the listing is fetched conditionally, the release pages on it that a
[site rule](linkgrabber) recognises become items, and each one enters the LinkGrabber through the
ordinary intake. The rule produces the hoster links, and the mirror grouping turns the five
hosters one episode was posted to into one row rather than five.

What makes this usable is how an item is recognised. **An episode is identified by its release
name — series, season and episode — not by its address.** The same episode posted again by another
group, in another quality, or three weeks later therefore counts as already had, instead of being
queued a second time.

Quality and language are read from the release name with a closed list of tokens, so nothing is
guessed — `Show.2160.mkv` is not 2160p — and they feed the minimum-resolution, language and
exclusion filters that are already there.

**Keep every release** is the explicit counter-choice for somebody who collects versions: with it
set, identity is the address again and every further version enters the LinkGrabber.

## Your own script

An **Own script** subscription runs a script of yours on a schedule rDownloader keeps — no cron,
no Windows Task Scheduler — and takes the links it prints. It is the way to collect links from a
source no other kind reads: a page that needs a login you script yourself, an API of your own, a
list somebody posts every morning.

1. Put the script into the **scripts folder** — the one [post-processing](post-processing) scripts
   live in, `scripts/` next to the database unless you changed it. Its name is letters, digits,
   `.`, `_` and `-`, directly inside that folder. The ending picks the interpreter: `.sh` runs
   with `sh`, `.py` with Python, `.ps1` with PowerShell. A `.bat` or `.cmd` is started as itself,
   and so is any other file, which then has to be executable.
2. **Subscriptions → Add subscription**, **Type:** Own script. **Script** is a list of the files
   in the scripts folder — the same list the [automation](automation) offers. A script that has
   left the folder since it was chosen stays visible, marked *no longer in the scripts folder*.
3. **Arguments**, if the script takes any — see [Arguments](#arguments) below.
4. Choose when it runs: **Check every (minutes)**, or **Schedule (cron)** — five fields in the service's
   local time, `0 6 * * *` for 06:00 every day. With a schedule the interval only sets how soon a
   failed run is tried again. A new or rescheduled subscription waits for its first time rather
   than running at once; **Check now** runs it immediately.
5. The mode decides where the links go — **Review first** into the subscription's list in the
   LinkGrabber, **Queue automatically** straight into the download list — with the subscription's category
   and priority.

**Every line the script prints that is exactly one link is taken** — HTTP(S), magnet, FTP, SFTP or
WebDAV, the same links the LinkGrabber recognises in pasted text. Any other line is the script
talking to itself and is ignored. A link the subscription has already delivered is not taken
again, so a script may print the whole day's list on every run. Unlike the other kinds, the first
run is taken in full rather than recorded as backlog.

```sh
#!/bin/sh
# Prints today's links from a page; rDownloader takes each line that is one link.
curl -fsS https://example.org/today.txt | grep -Eo 'https://ddownload\.com/[A-Za-z0-9]+'
```

The script runs the way a post-processing script runs: without a shell in between, from the
scripts folder as its working directory, and under the same time limit. It sees `RD_KIND`
(`subscription`), `RD_SCRIPT_DIR`, `RD_SUBSCRIPTION_ID` and `RD_SUBSCRIPTION_NAME`. **Its output may
be at most 64 KiB**; more fails the run rather than cutting the list, because half a list looks like
a whole one. A non-zero exit status fails the run, and the run history shows the status and the
end of what the script wrote to its error output.

**Only the administrator** creates, changes, switches on or off, or runs a script subscription,
because it starts a program on the machine the service runs on. Tools over [MCP](mcp-server)
can read one but neither create, change, switch nor run it, whatever scopes their token holds. A
subscriptions export leaves script subscriptions out and its import skips them; the full settings
backup, an administrator's own action, carries them with their schedule.

### Arguments

**Arguments** is one line, handed to the script as its command-line arguments. It is split at
spaces the way a shell splits words — `"…"` or `'…'` keep an argument with spaces together — and
nothing else a shell does happens: there is no shell, so `$HOME`, `>`, `;` and `&` arrive
unchanged, each argument as one entry. Under the field the form shows every argument as it will
arrive, and says so when a quotation mark is not closed.

```text
--list "Morning releases" --since 1d
```

reaches the script as `--list`, `Morning releases`, `--since` and `1d`.

- At most 32 arguments of at most 1024 characters each, without line breaks.
- A `.bat` or `.cmd` script is started as itself, so every argument is escaped for `cmd.exe`. An
  argument that cannot be escaped safely fails the run with *script.batch_arguments_refused*
  rather than reaching the script altered.
- **Arguments are not secret.** They are stored in plain text — in the database, in backups, in
  the audit log and in the API — so a password or token never belongs in one. Have the script read
  it from a file of its own instead.

Creating or changing a script subscription is recorded in the audit log as *Script subscription
created or changed*.

A script that runs on a scheduler of its own can hand its links over from outside instead:
`rdownloader links add` takes `--category`, `--package` and `--enqueue` — see
[Command line client](command-line-client).

## Feeds

RSS, Atom and podcast feeds are parsed in a single pass over both dialects. Podcast items are
downloaded by their **enclosure**, not their show-notes page, with season, episode, duration and
publication date carried through.

Feed documents are treated as hostile input: a `DOCTYPE` with an internal subset or an entity
declaration is refused rather than expanded, and a truncated document **fails the poll** instead
of being reported as a feed that emptied itself.

## Newznab and Torznab indexers

Indexers reuse the feed parser, because the protocols answer with RSS carrying
`newznab:`/`torznab:` attributes. Saved-search parameters in the configured address are preserved.
Results carry size and category and are imported through the existing NZB and torrent paths.

### The API key

The key lives in the encrypted vault, is read only when a request is built, and is **masked out of
every address** that reaches a log, an error or the interface. A key pasted into the address is
replaced by the stored one rather than sent alongside it.

An indexer that refuses the query — answered as HTTP 200 with an error document, as they do — is
reported as a **failure** instead of being mistaken for an indexer with nothing new.

### How much is fetched

A check follows **up to five pages of 100 results**, preserving a saved search's parameters and
stopping at the first short page. A warning that the limit was reached means all five pages were
exhausted, not merely that the first one happened to be full. The local title filter runs on what
came back, so a check that came back full says so rather than looking as though the filter had
been ignored.

The archive is paged on the server, fifty hits at a time, with totals for **open**, **queued**,
**dismissed** and **skipped**. It opens on the complete set of open decisions, and queue-all or
dismiss-all takes one snapshot across every page — a hit that arrives during the operation stays
open, and one that failed to queue stays open and is counted. Each subscription can delete its
**settled** hits and check records after a confirmation; open hits are never deleted.

### Capability discovery

`t=caps` fetches the category tree, the supported search types and the result limit. The same
request is the **connection test**, since it proves the address and the key without pulling
results.

Categories can be fetched **while the subscription is still being written** — a second endpoint
takes the address and key in the request, uses them for that one call and stores neither. An
indexer does not have to be saved and reopened before it can be configured.

### Categories

**Which categories to fetch** is its own field, sent as `cat`, so a subscription interested in one
category does not pull the indexer's whole feed and discards most of it.

It is deliberately **not** derived from the mapping: one can want a category fetched without
redirecting it anywhere, and keep a mapping for a category not currently being fetched. An address
that already names its categories keeps them — a saved search pasted out of an indexer's own RSS
button means what it says.

**Mapping** goes from an indexer's categories to rDownloader categories, picked from the
discovered tree by name. An unmapped category falls back to the subscription's own, and the raw
category is stored on each item, so a mapping added later still applies.

### What a hit shows

Cover image, IMDb id, score and plot, season and episode, resolution, video and audio codec,
genre, grab count and size. These travel in the `extended=1` block of the search answer the
subscription already makes, so nothing costs a second request.

The row carries the thumbnail, the size, and — where the indexer sent them — the IMDb score, the
language and the **genre**. Genre matters most for music, where it is often the one thing the
title does not already say. The rest sits behind the chevron; what the row already shows is not
repeated there, and a hit with nothing further to show offers no chevron. Attributes this
build does not know by name are **listed rather than dropped**, because indexers disagree about
what they emit.

Attributes are filtered before they are stored:

- a value carrying the subscription's own API key is **redacted**,
- an attribute named like a credential is **dropped whole**,
- a cover address that is not absolute `http`/`https` is **discarded** rather than handed to the
  browser.

Loading the pictures is a setting — on by default. Switching it off leaves every written detail in
place.

### Archive passwords from a hit

An archive password announced with a hit reaches the extractor, which tries it **before** the
shared password list. Two sources:

- the SABnzbd `{{secret}}` marker in the title, which also applies to torrent hits;
- an indexer that writes a real password where Newznab specifies its `0`/`1`/`2` flag.

The flag itself is only ever shown as a lock. Storing it as a password would make every unpack
start with a wrong one.

## Backing subscriptions up

Subscriptions, stream schedules and automations can each be written to a file and read back on
another installation. The file references categories and targets by name and carries **no
credentials** — so an indexer's API key has to be re-entered on the other side.

## Related pages

- [The LinkGrabber](linkgrabber) — where hits land for review
- [Video and audio downloads](media-downloads)
- [Image galleries](galleries)
- [Usenet and NZB](usenet) — where indexer NZB hits go
- [Storage, categories and rules](storage-categories-and-rules)
