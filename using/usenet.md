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
form; the password is not copied and has to be entered again. The chain is a fallback order: a block missing on the first server is asked
of the next.

**Test** checks the whole path: proxy, TCP, TLS and login. Do that before queueing anything. A
certificate authority you configured under **Settings → Network** applies to NNTP as well as to
web and FTP downloads, including to this test.

Authenticated connections are kept reusable in a prioritised pool rather than reopened per
segment, and the pool respects each server's connection limit.

## Importing an NZB

Any of these work:

- **Import NZB/torrent** in the LinkGrabber, or the <kbd>n</kbd> shortcut.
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

**An NZB that will not parse is recorded too**, as a failed import carrying the reason, and shown
in the LinkGrabber as a row naming the file. It cannot be queued, and deleting the row is what
makes room for the file to be imported again. The same bytes arriving a second time update the
reason rather than adding a second row, and an import that has already become a package is never
retracted.

**An archive password written into the NZB is kept.** Newznab's own flag only says that a release
is protected; where the real value arrives inside the downloaded NZB it is carried onto the import
and the package for extraction, whatever route the NZB came in by. An explicit package password or
a `{{password}}` marker in the file name still wins.

The history is retained by default and configurable under **Settings → General**.

## How the download works

- **Every connection the enabled servers allow is used per file by default.** The setting is
  *NNTP connections per file* under **Settings → General**, and its default is `0`, which
  means exactly that; a number caps one file at that many connections per server. The page tells
  you whether the value binds and what the largest enabled server allows.

  > **If you saved settings before this changed, the field still reads `8`.** Set it to `0` once
  > to use every connection your servers allow.

- **Several Usenet files download at once, so every connection stays busy across file
  boundaries.** The setting is *Usenet files at once* under **Settings → General**, `0` —
  automatic — by default: another file starts while the running ones hold fewer unanswered
  article requests than two request windows (the primary servers' connections × two requests per
  connection), at least two files and at most eight. Large files run two at a time, releases of
  small ones more. A fixed value from 1 to 8 is possible too. However many run, **all Usenet
  files together take one slot of *Parallel files***, because they share one connection pool.
- Every connection carries two article requests at a time. An article is written at the offset
  its own yEnc range names, so one slow article delays nothing but itself.
- Segments are yEnc-decoded and **CRC-checked**, both per segment and for the complete file.
- Duplicate or zero-based segment numbers are handled rather than tripped over.
- File names are reconstructed from the yEnc header and the Subject line, which is what makes
  obfuscated posts usable.
- The destination file is persistent and its path is written down **before** the rename, so a
  crash cannot leave a finished file somewhere nobody looks. Completion is atomic.

### Resume

Confirmed yEnc part ranges are CRC-checked again after a restart and only the genuinely missing
segments are fetched again. Every checkpointed range is judged **on its own** rather than by
walking from the front to the first gap, so a `.part` file may legitimately have a hole in the
middle; the gaps no article covered are filled when the file is finished. An article on disk
without its checkpoint is discarded and fetched again, never counted as confirmed. Checkpoints are
written in batches of up to sixteen articles while articles queue up, so a fast line does not
wait on the database; a crash costs at most the articles of the unconfirmed batch, which are
fetched again. An existing final file is validated against all segment CRCs before it is
accepted.

### A server that cannot answer costs nothing

Only a refusal that means *this server does not have the article* leaves a hole for PAR2 to close.
Anything else — a server that says it is temporarily offline, a body that does not decode, a
connection that breaks mid-article — is the server's problem, and the article is asked for again
on a fresh connection, three times, with a short and growing pause. Across several servers, one
that *could not* answer outweighs every one that said no. If no server delivers, the file goes
back into the queue as a retryable failure with its partial file and checkpoints intact.

That is the difference between a file that is genuinely incomplete and one that merely met a bad
afternoon: without it, thousands of such refusals can produce files the queue calls complete and
that are full of zeros.

## PAR2 and post-processing

PAR2 files are detected by **name and by content**, so a renamed recovery set still works and a
file whose header says `PAR2` is treated as repair data whatever it is called. Renaming a file
yourself re-decides the marking.

This matters most with obfuscated posts, where the subject line is not a file name. The name is
taken from the last quoted group in the subject that looks like one, and once a file is on disk
its row is settled with the real name — otherwise a package holding seven PAR2 files can report
that the NZB contains no repair data at all.

Fully obfuscated posts often give every article of a file its own random yEnc name. When the
articles disagree, the NZB subject decides the name, as in SABnzbd, and the log says so **once
per file** — how many segments disagreed and the name the file actually receives — instead of one
warning line per article.

### A file with missing segments waits for its PAR2

A payload file that finishes with segments missing does not fail at once. It waits in *Verifying*,
saying how many segments are missing, for as long as any member of the package is still queued,
resolving, downloading, verifying, repairing or waiting on a retry. The verdict is taken on the
settled package: repair data present sends it to repair, none fails it. A restart in the middle
keeps the assembled file rather than fetching it again.

Removing the files it waits for settles the package like any other change, so the verdict is
taken then. A waiting file can itself be cancelled, and removed or deleted with its package, like
any other row.

### Recovery volumes are fetched only when they are needed

An NZB's `vol` recovery volumes are **postponed** at enqueue rather than downloaded whether or not
anything is damaged. If the PAR2 stage then reports missing blocks, only as many volumes as are
needed are released — smallest first — the package goes back to downloading, and the pipeline runs
again once they land. The main index is never postponed, and a set without one postpones nothing.

In the queue such a volume reads **Postponed** until it is released.

While volumes are on their way the step says it is waiting, not that it is broken, and where the
postponed volumes together cannot cover the gap the shortfall is reported with the number of
blocks needed against the number available.

**Download all PAR2 volumes** under **Settings → Post-processing** restores the old behaviour of
fetching every volume. It is off by default, as it is in SABnzbd.

A recovery volume whose segments are all gone is reported as its own case, taken out of the error
count and the size total, and raises no notification — whether it was needed is not known at the
moment it fails. A missing **payload** file still fails the package, still counts and still
notifies.

Verification and repair run as their own post-processing step with dedicated crash-recovery
checkpoints, followed by unpacking if the package's post-processing level asks for it. Source
archives are preserved.

The full pipeline — levels, SFV verification, the RAR integrity test, cleanup, user scripts and
what was and was not taken over from SABnzbd — is on [Post-processing](post-processing).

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
- [Subscriptions](subscriptions) — Newznab indexers
- [Desktop capture agent](capture-agent) — `.nzb` file association
