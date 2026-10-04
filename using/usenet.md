# Usenet and NZB

rDownloader has a native NNTP client: NZB files are imported, reviewed and downloaded on the same
queue as everything else, with yEnc decoding, CRC verification, segment-level resume and PAR2
repair. No external Usenet client is involved.

You need at least one NNTP server before anything can download. Configure servers under
**Settings → Usenet**.

## Setting up servers

![Settings → Usenet: the form for a new NNTP server and a server chain of two demo servers in fallback order](images/screenshots/37-settings-usenet.png)

**Settings → Usenet** holds a server chain. Per server:

| Field | Notes |
| --- | --- |
| Host and port | |
| TLS | |
| Username and password | Stored in the encrypted vault |
| Provider connections | The maximum this provider allows you, across all requests. One file uses all of them unless *NNTP connections per file* caps it |
| Proxy | An existing SOCKS5 proxy profile |

Servers are ordered by priority — move a row up or down — and each one can be enabled or disabled
without deleting it. **Duplicate** copies a server under a free name and opens the copy in the
form; the password is not copied and has to be entered again. The chain is a fallback order: an
article missing on the first server is asked of the next.

**Test** checks the whole path: proxy, TCP, TLS and login. Do that before queueing anything. A
certificate authority you configured under **Settings → Network → Proxies & TLS** applies to NNTP as
well as to web and FTP downloads, including to this test.

## Indexers

An indexer is where NZBs are found. Define each one once under **Settings → Usenet → Indexers**:

| Field | Notes |
| --- | --- |
| Name | How the search and the subscription form call it |
| API address | The Newznab API base, e.g. `https://api.omgwtfnzbs.org/api`. An NZBHydra or Prowlarr on your own network works too |
| API key | Stored in the encrypted vault and never shown again. Leave it empty when editing to keep it |
| Default categories | What a search asks for when it names no category. **Load categories from the indexer** fills the choice |
| Search list style | **Compact** — one line per hit — or **Detailed**, with a small cover and the indexer's metadata (see below). Compact unless you choose otherwise |
| Enabled | Only enabled indexers are searched |

**Test** asks the indexer for its capabilities (`t=caps`) with the stored key and says how many
categories it offers — the cheapest request that proves address and key.

### Searching indexers from the LinkGrabber

The [LinkGrabber](linkgrabber) shows a search at the top; <kbd>f</kbd> puts the keyboard in it.
Until at least one indexer is enabled under **Settings › Usenet › Indexers**, the field is
disabled and a hint below it links there — an indexer subscription alone is not searched, the
indexer has to be defined once (above); <kbd>f</kbd> then lands on that link. With an indexer
enabled, choose one indexer or all of them, then:

- **Search term** — sent as `q`, as you wrote it: `!word` excludes a word. Leave it empty for the
  newest releases, otherwise use at least three characters; a shorter term is refused before
  anything is sent, because the indexer would refuse it too.
- **Categories** — category ids such as `5040`; empty uses each indexer's default categories.
- **Max. age** in days, **Hide passworded** (`pw=2`) and **hits per page** (50 to 500).

**Search** sends one request per indexer — never more, and nothing is searched while you type.
Indexers count requests against a daily limit, and some keep an answer for ten minutes, so the
next page is the arrows' next request rather than anything automatic. The hits come in a table
you sort by title, size, age or category; a lock marks a release the indexer calls passworded. A
long release name is cut with an ellipsis — point at it for the whole name — so the download
button always stays in view; on a phone the table scrolls sideways with that button pinned to the
right edge. An indexer that refuses — a wrong key, a rejected search, a reached limit — is named
above the table with its reason, while the others' hits still show.

An indexer set to the **Detailed** list style draws its hits with a small cover left of the title
and, under it, one line of what the indexer sends along — year, genre, IMDb score, language,
resolution and a short description; point at the line to read all of it. Size, age, category and
the download button stay where they are. The covers load only while **Show cover images**
is on ([Collector options](storage-categories-and-rules#collector-options), the same switch the
[subscription hits](subscriptions) follow); without one, or when it does not load, the row shows
the rDownloader mark in its place, so the titles still start in one column. Searching all indexers, each hit follows its own indexer's style. Which
indexers send covers and metadata differs — set the style per indexer where it pays off.

Press the download button at the end of a row for that one release, or tick the releases you
want and press **Add selected**: rDownloader fetches each NZB with the indexer's key and imports
it exactly like an uploaded file, so it appears in the list below for review. The row's button
shows how it went — busy while the NZB is fetched, a check mark once it is in the list, a warning
sign when it could not be fetched (press it again to retry). The key never reaches the browser — a hit's address carries a placeholder where the key
stands, and it is put back only for the indexer's own server.

An [indexer subscription](subscriptions#newznab-and-torznab-indexers) can take a defined indexer
over, together with a search term of its own.

## Importing an NZB

Any of these work:

- **Import** in the LinkGrabber, or the <kbd>n</kbd> shortcut.
- Drag the file anywhere into the application.
- Double-click the `.nzb` file, once the [capture agent](capture-agent) has
  installed the file association.
- Drop it into a [watched folder](hotfolders).
- `POST` it to the [REST API](rest-api) — as an upload, or as JSON with the file
  in base64 (at most 48 MiB that way), which is also how the MCP tool `import_nzb` hands one in.

An `.nzb` can also be handed to a TorBox or Premiumize.me account instead, which fetches it there
and returns the files as links — see [Remote jobs](remote-jobs).

The limit is **64 MiB** per NZB file.

The import dialog asks for package name, category, priority and archive password, and shows the
file list and segment counts before anything is queued. Whether a password was detected, and
whether this NZB is a duplicate, is shown too.

Import lands in the [LinkGrabber](linkgrabber) for review, next to collected links — it is one
list, not a separate Usenet screen.

### NZB history

Every imported NZB is recorded with its status, size and date. Deleting an entry from the history
makes the same NZB importable again — that is the switch that turns duplicate detection off for
one file.

**An NZB that will not parse is recorded too**, as a failed import with its reason, and shown in
the LinkGrabber as a row naming the file. Its *failed* badge opens the import with its error, its
files and its steps — and says so when the service reported no reason at all. It cannot be
queued; delete the row to import the file again.

**An archive password written into the NZB is used** for extraction, whatever route the NZB came
in by. An explicit package password or a `{{password}}` marker in the file name still wins.

The history is retained by default and configurable under **Settings → General**.

## How the download works

- **Every connection the enabled servers allow is used per file by default.** The setting is
  *NNTP connections per file* under **Settings → General**; its default `0` means exactly that,
  and a number caps one file at that many connections per server. The page tells you whether the
  value binds and what the largest enabled server allows.
- **Several Usenet files download at once, so every connection stays busy across file
  boundaries.** The setting is *Usenet files at once* under **Settings → General**. The default
  `0` is automatic — between two and eight files, fewer when they are large; a fixed value from 1
  to 8 is possible too. However many run, **all Usenet files together take one slot of *Parallel
  files***, because they share the server connections.
- Segments are yEnc-decoded and **CRC-checked**, both per segment and for the complete file.
- File names are reconstructed from the yEnc header and the Subject line, which is what makes
  obfuscated posts usable.

### Resume

After a restart the segments already on disk are CRC-checked again and only the missing ones are
fetched. A crash costs at most the last few articles. An existing final file is validated against
all segment CRCs before it is accepted.

### A server that cannot answer costs nothing

Only a refusal that means *this server does not have the article* leaves a hole for PAR2 to close.
Anything else — a server that is temporarily offline, a body that does not decode, a connection
that breaks mid-article — is retried on a fresh connection, three times, with a growing pause. If
no server delivers, the file goes back into the queue as a retryable failure with its partial data
intact, rather than being called complete while full of zeros.

## PAR2 and post-processing

PAR2 files are detected by **name and by content**, so a renamed or obfuscated recovery set still
works. Renaming a file yourself re-decides the marking.

When the articles of a fully obfuscated file disagree on its yEnc name, the NZB subject decides
the name, as in SABnzbd, and the log says so once per file.

### A file with missing segments waits for its PAR2

A payload file that finishes with segments missing does not fail at once. It waits in *Verifying*,
saying how many segments are missing, until the rest of the package has settled. Then repair data
present sends it to repair; none fails it. A restart in the middle keeps the assembled file. A
waiting file can be cancelled, removed or deleted like any other row.

### Recovery volumes are fetched only when they are needed

An NZB's `vol` recovery volumes are **postponed** — shown as **Postponed** in the queue — rather
than downloaded whether or not anything is damaged. If PAR2 verification reports missing blocks,
only as many volumes as are needed are released, smallest first, and the pipeline runs again once
they land. The main index is never postponed. Where the postponed volumes cannot cover the gap,
the step reports the blocks needed against the blocks available.

**Download all PAR2 volumes** under **Settings → Post-processing** fetches every volume instead.
It is off by default, as it is in SABnzbd.

A recovery volume whose segments are all gone is not counted as an error and raises no
notification; a missing **payload** file still fails the package and notifies.

Verification and repair are followed by unpacking if the package's post-processing level asks for
it.

The full pipeline — levels, SFV verification, the RAR integrity test, cleanup and user scripts — is
on [Post-processing](post-processing).

## Controls and statistics

Usenet packages sit in the same **Downloads** view as everything else, with the same priorities,
the same global speed limit, the same bulk actions and the same statistics. A package carrying an
NZB is marked **Usenet**, and its segments can be inspected from the package header.

## Switching Usenet off

**Settings → Services → Usenet** switches the whole service off. NZB links are then refused at
intake, and anything already queued moves to *Blocked* with that reason. Switching it back on
returns those entries to the queue.

## Related pages

- [The LinkGrabber](linkgrabber)
- [The download queue](download-queue)
- [Post-processing](post-processing) — PAR2 repair and unpacking
- [Watched folders](hotfolders) — dropping `.nzb` files into a directory
- [Subscriptions](subscriptions) — Newznab indexers polled on a schedule
- [Desktop capture agent](capture-agent) — `.nzb` file association
