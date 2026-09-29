# The download queue

The **Downloads** view is one persistent queue for every kind of transfer rDownloader can do:
direct HTTP, one-click hosters, Usenet articles, BitTorrent, media sites, galleries, livestream
recordings and remote file transfers. They share the same priorities, the same speed limit, the
same statistics and the same post-processing — there is no separate list per protocol.

The queue survives restarts. A transfer interrupted by a crash resumes from its last checkpoint
rather than starting over.

## Packages and files

![A package opened in the download queue with metadata chips under its name, one file row expanded to its source address, media variant, target folder and size](images/screenshots/06-downloads-package-expanded.png)

Everything is grouped into **packages**. A package is the unit that carries a category, a
priority, an archive password and a post-processing level; the files inside it inherit them.

Each package downloads into its own directory:

```
<storage root>/<category path>/<package name>/
```

Click the destination on the package header to copy the path to the clipboard.

A package header shows `{finished} of {total} files finished`, the number of active transfers, the
error count, its own speed and its own estimated time remaining. It has start, pause, extract,
edit and delete actions, and expands to show the individual files.

Its menu also opens **Collisions and duplicates**: what happens when one of its file names is
already taken, and which of its files already exist — see
[Name collisions and duplicates](storage-categories-and-rules#name-collisions-and-duplicates).

Where a [metadata enricher](overview#metadata-enrichers) found out more about a
package — title, series, season, episode, year, rating, genre, runtime — it shows as chips under
the name. **Show metadata** in the toolbar hides them; nothing is deleted, the choice is kept per
browser, and they are shown by default.

## States

A row is always in exactly one of fourteen states — *Queued*, *Resolving*, *Downloading*,
*Paused*, *Mirror*, *Retrying*, *Verifying*, *Repairing*, *Extracting*, *Blocked*, *Failed*,
*Cancelled*, *Completed*, *Seeding*. [Transfer states](transfer-states) explains each
one and what moves a row between them.

A Usenet recovery volume held back until a repair needs it reads **Postponed** where a waiting
mirror reads *Mirror*. Both are the same state underneath — set aside, settled for auto-removal —
but a postponed volume has no second source to fall back on; the label says *when* it will be
fetched, not that it is redundant. See [Usenet and NZB](usenet#recovery-volumes-are-fetched-only-when-they-are-needed).

## Controls

**Globally**, from the Downloads toolbar:

- **Start all** / **Pause all** — or press <kbd>p</kbd> from anywhere in the application.
- **Limit** — the global speed limit in MiB/s. Empty means unlimited. It applies live; no
  restart, no re-queue.
- **Live** — the current combined rate of everything running.
- Filters: **All**, **Active**, **Waiting**, **Completed**.
- List housekeeping: **Remove completed**, **Delete failed + files**, **Remove all entries**.

**Per package and per file**, from their own rows: start, pause, cancel, remove, rename, extract,
reset. A file whose hoster plugin has a loaded version under test also offers **Test with {name}
v{version}**, which starts that one download on the tested version — see [Versions: running, under
test, previous](installing-and-trust#versions-running-under-test-previous).

**A refused action says so.** When a pause, resume, cancel, removal or delete is not possible —
a state that does not allow it, another link to the file already downloading — the reason stays
above the list until your next action or until you close it.

**For a selection** — tick several files or packages and a bulk bar appears: start, pause, cancel,
remove, extract, rename, category, priority, post-processing level, reset. Category, priority and
post-processing level apply to whole packages, so the interface asks you to select all of a
package's files rather than silently applying it to part of one.

## Priorities and ordering

Three priorities: **High**, **Normal**, **Low**. Within a priority you set the order yourself —
drag a row's handle, or focus the handle and use <kbd>↑</kbd> / <kbd>↓</kbd>, so ordering works
without a pointer.

The order is stored and survives a restart. Two moves are refused rather than quietly ignored:

- Reordering while a **filter is active**, because the visible list is only part of the package
  and the hidden rows would end up somewhere you did not choose.
- Moving a package **out of its priority tier** — set the priority first, then order within it.

## How many things run at once

![Settings → General, one field per row: chunks per file, connections per host, NNTP connections per file, Usenet files at once, speed limit, upload limit, retries per file and the web interface port](images/screenshots/23-settings-general.png)
*The values shown are those of a demo installation, not the defaults in the table below.*

| Setting | Default | Where |
| --- | --- | --- |
| Parallel files | 3 | Settings → General |
| Chunks per file | 4 | Settings → General |
| Connections per host | 6 | Settings → General |
| NNTP connections per file | 0 = as many as the servers allow | Settings → General |
| Usenet files at once | 0 = automatic (2–8); all of them take one *Parallel files* slot | Settings → General |
| Parallel media jobs | 2 (1–8) | Settings → Media |
| Parallel gallery jobs | 2 (1–8) | Settings → Media |
| Parallel recordings | 2 (1–8) | Settings → Media |

**Connections per host is a budget shared by every running transfer**, not a per-file figure. A
file is split into chunks, each its own ranged request, and several files of one hoster can run at
once — without a ceiling, one installation could open dozens of connections against one service,
which hosters answer with throttling, a landing page or a refusal. `0` lifts it. Bytes per second
is a separate budget; see [Bandwidth and power](bandwidth-and-power).

All of them apply at dispatch time, so a change takes effect on the next job rather than after a
restart.

## Retries

A failed transfer is retried automatically. The default is **8 attempts**, configurable from 0 to
100 under **Settings → General**. The wait between attempts backs off, and a server's
`Retry-After` header is honoured rather than overridden.

After the budget is spent the row rests in *Failed* with the reason. **Reset** gives it a fresh
budget.

## Mirrors

When one package holds several links to the same file, rDownloader downloads one and parks the
rest as its fallback, shown as **Mirror** instead of an error. If the active link gives up for
good, another takes over. A link backed by an account wins the turn, because it is not subject to
the free-download limits the others would queue behind.

The recognition is deliberately conservative:

- Only a name the source itself gave — or one the online check read from the server — counts as
  evidence. A guessed name does not.
- Sizes are compared with a tolerance rather than rounded into buckets.
- Archive volumes, Usenet files and torrent files are **members** of one download, not routes to
  it, so none of them are ever grouped as mirrors.

A waiting mirror can be promoted by hand. The whole feature can be switched off under
**Settings → General**, where it is called *Recognise mirrors*.

### When the running mirror gives up

If the link holding a group's turn fails for a reason that lies **at the hoster** — offline, gone,
a limit, a login refused, a web page served instead of the file — the next mirror takes over by
itself. The partial data of the one that was given up is discarded, so a file can never contain
bytes from two sources, and the abandoned mirror's row says what happened and who took over.

A cause that lies **on this machine** never moves the job on: a full disk, a destination that
cannot be written to, a file that could not be put in its place. Five mirrors are not burnt
discovering what the first one already said. A plain server hiccup still waits for its retry on
the same mirror rather than spending one.

Each mirror is tried at most once per attempt, so a fallback cannot become a loop, and which ones
have been through survives a restart. A group that has run out ends with the reason the **chosen**
mirror gave, not whichever happened to be tried last.

How a mirror group is formed in the first place is the LinkGrabber's business — see
[The LinkGrabber](linkgrabber).

### Metalink: one download, several sources

A mirror group is several downloads of which one runs. A file from a **Metalink** document
(`.meta4` or `.metalink`) is different: it is **one** download with every mirror the document
names as a source, ordered by the document's priority and then by its order, with each mirror's
location and protocol kept.

- **When the document states a whole-file or piece hash**, the chunks of the file come from
  several mirrors at once. Without a hash, one mirror works at a time and the others stand by.
- **A mirror that fails** hands its chunk to the next one, which continues from the last confirmed
  byte; the failed mirror waits out a backoff of 30 seconds, doubling up to 30 minutes, before it
  is asked again.
- **A piece that does not match its hash** excludes the mirror that sent it, and the file does not
  complete until another mirror has delivered that piece. A mirror that offers a different file
  size is excluded as well.
- **A mirror pointing at this machine** — a loopback address, the service's own address — is
  never requested, and neither is a link-local or cloud metadata address. **A mirror in your own
  network** is used only when you handed the Metalink document over yourself; a document that
  arrived otherwise cannot make rDownloader fetch from a machine behind your router.
- **FTP and SFTP mirrors** deliver chunks like HTTP ones, through the FTP and SFTP transfers, with
  the login stored for their host. Their host is resolved once, and only the addresses checked
  are connected to; an FTP server's passive-mode reply cannot redirect the connection elsewhere.
- Order, backoffs and exclusions survive a restart.

The details of such a transfer list its **Sources**: each mirror with its priority, what it has
delivered, its failures and its state — *Ready*, *Waiting* (with the time it is asked again),
*Excluded* (with the reason) or *Not used yet*. The same list is available as `GET /api/v1/downloads/{id}/sources` and
through the MCP tool `get_download_sources`.

## Reset

**Reset** discards everything about an attempt and starts it from zero: partial data,
checkpoints, progress, the retry budget, the recorded error and the package's post-processing
steps.

It works for every transfer kind and every state a job can rest in — including a finished one.
A finished file is only deleted when the confirmation explicitly asks for it; otherwise the new
attempt lands beside it under a collision-free name, so a reset never destroys your only copy by
accident.

Available per row, over a whole selection, through the REST API and over MCP.

## When a download is refused rather than finished

The queue would rather fail a transfer than hand you a file that is not the file:

- **A size that contradicts the hoster.** When the length offered for the body disagrees with the
  size the hoster announced, the transfer fails instead of completing. Both numbers have to exist
  and to disagree by more than one percent, so a small file is never affected by rounding.
- **A page instead of the payload.** A resolved link whose response turns out to be markup fails
  and quotes the hoster's own wording, rather than a hoster's landing page being stored under the
  name of your file.
- **A remote file that moved.** Size and validators are recorded on the first attempt and
  rechecked before a resume continues. If either moved, the partial file is kept and the transfer
  is refused rather than corrupted.
- **A range request that was ignored.** A server that answers a range request with the whole body
  is judged by what it actually sent rather than by its status code. A genuine refusal is retried,
  and that host is planned as a single connection for the rest of the session.

Each of these carries its own translated reason, so the row says which one it was.

## Where a package's name comes from

A package is named after what it holds. When a single link arrives with nothing better than its
hoster to go by, the package is briefly called after the hoster; the moment the resolver reports a
real file name, a package still called exactly after its hoster and holding that one file takes
the release name instead. **The folder is named, not renamed** — this runs before the destination
directory is created, so normally nothing on disk moves.

A package you named yourself keeps its name, a package with a second file is left to grouping, and
a resume with committed bytes is not moved.

The package editor can also rename the folder on purpose, as a switch beside the name — renaming
the label alone deliberately does not move data. A name that is already taken is refused rather
than given a numbered suffix, and a package with a file still transferring is refused outright.

## Speed, time remaining and statistics

The **service** measures the rate, not each client. The web interface, the desktop tray, MCP and
automations therefore all read the same figure instead of each computing its own. A two-minute
throughput history is charted in the queue summary.

Time remaining is derived from the current rate, per running row, per package and for the queue as
a whole. It is left **blank** rather than invented where there is no honest number: an unknown
total size, a paused transfer, or a rate of zero shows nothing at all — no placeholder, no
infinity.

Entries that are waiting, verifying, repairing, unpacking or seeding are outstanding but are not
being fetched, so they stay out of the estimate. The "remaining bytes" figure beside it counts
them and says so.

The statistics row carries active, queued, completed and failed counts, transferred and remaining
data, the queue's remaining time, and free space per storage destination.

Those are the figures of the moment. The **Statistics** view in the sidebar holds the ones that
survive a restart: six totals, bytes per hour or per day as bars, and the range broken down by
kind and by provider. Every completion, retry and final failure is added to its bucket in the same
transaction that changes the download's state, so the figures never disagree with the queue. See
[Statistics](statistics).

## Housekeeping

**Finished packages can leave the queue by themselves** after a configurable number of hours
(**Settings → General**, off by default). Clearing the list by hand — *Remove completed*,
*Delete failed + files*, *Remove all entries* — works on **whole packages**: a package goes
completely or not at all, so clearing can never strip finished files out of a package whose
post-processing still needs them. A package with a member still running, waiting, paused, seeding
or being post-processed is kept, and the notice groups the skipped packages by reason.

Deleting a package outright does cancel running files and discard partial data, which is why it is
refused unless the confirmation — which names that cost — is answered. Anything still unpacking, still seeding, or — unless you
say otherwise — holding a file that did not finish, stays where it is. A package records when it
finished, so renaming it or changing its priority does not restart the clock.

## Switching whole services off

Under **Settings → Services**, each transfer service can be switched off individually: BitTorrent,
Usenet, media downloads, galleries, stream recordings and remote file transfer. All are on by
default.

A switched-off service:

- refuses matching links **at intake**, reporting how many links a paste lost, and
- moves anything it already had queued to **Blocked** with that reason, rather than leaving
  entries waiting for a runner that will never come.

Switching it back on returns those entries to the queue. Enforcement happens when a job is
dispatched, so the change takes effect at once.

## Direct HTTP downloads

For plain HTTP(S) links the engine:

- downloads several files at once, and each file in several byte-range chunks;
- detects size, range support, `ETag` and `Last-Modified`, and resumes against those validators
  rather than assuming the remote file is unchanged;
- writes checkpoints only after data has actually been synchronised to the file system;
- falls back from `HEAD` to a one-byte range request when the server gives no metadata;
- completes atomically into the destination directory, with collision-free names;
- optionally generates SHA-256, and validates expected MD5, SHA-1, SHA-256 and CRC32 values.

Signed and expiring addresses are renewed before an interrupted download reuses its partial file —
through the resolver that owns the link, or by one plain re-request of the original address.
Neither runs JavaScript. When nothing can renew the address, the download is blocked with an
explanation and the partial file is kept.

A download captured from a form-based browser download is repeated as a `POST` with its original
body and user agent, and is deliberately **never** split into parallel chunks: no specification
defines range semantics for a `POST`, and repeating it could trigger the site's side effect more
than once. A `POST` the server will not resume is blocked rather than silently sent again, and can
be restarted from the beginning as an explicit action.

## Notifications

The web interface raises browser notifications when links reach the LinkGrabber, when the queue
completes, and when a download fails. This needs no desktop agent — grant the permission under
**Settings → Interface**. Server-side delivery to webhooks, e-mail and Apprise services is a
separate feature; see [Notifications](notifications).

## Related pages

- [The LinkGrabber](linkgrabber) — how links get here
- [Transfer states](transfer-states)
- [Storage, categories and rules](storage-categories-and-rules) — where files land
- [Post-processing](post-processing) — what happens after the last byte
- [Statistics](statistics) — the figures that survive a restart
- [Bandwidth and power](bandwidth-and-power) — limits beyond the global one
- [Defaults and limits](defaults-and-limits)
