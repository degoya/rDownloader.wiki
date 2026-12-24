# Storage, categories and rules

Where a download lands is decided by three things, in this order: a **routing rule** picks a
**category**, the category names a path inside a **storage root**, and the package gets its own
directory below that.

```
<storage root>/<category path>/<package name>/<file>
```

All of it lives under **Settings → Storage & rules**, which has three tabs: *Storage roots*,
*Categories* and *Rules*. [Watched folders](hotfolders) and the LinkGrabber have settings pages of
their own.

## Storage roots

![Settings → Storage & rules on its Storage roots tab, beside Categories and Rules: the form for a new root, its minimum free space left empty for the global default, and the roots Downloads (the default) and Media library, which keeps space free](images/screenshots/26-settings-routing-roots.png)

A storage root is an allowlisted base directory. You can have several — one on a fast disk, one on
a big one, one on a network share.

**A storage root stays away from rDownloader's own folders.** It may not be, contain or lie inside
the data folder, the scripts folder, the vendor or managed-tool folders or the plugin folder, so a
download can never become a program the service runs. Such a root is refused with
`storage_root.protected_directory`, naming the folder it collides with. Point the root at a folder
of its own — in the container, `/downloads` or `/media/movies`, never a folder under `/config`.

**Exactly one root is always the default**, and the same holds for categories:

- the first root created is the default, whatever the form said;
- the last default cannot be given up;
- deleting the default hands the flag to another root;
- restoring a backup repairs a bundle that claims none or several.

### Free space

Each root has a **minimum free space** threshold, with a global default. The global default, the
headroom for files of unknown size, the global collision policy and automatic resume are the
**Storage capacity** card below the roots on the same tab; a root's own threshold overrides the
global one for that root.

- A root below its threshold is blocked **on its own**: its downloads stay queued and its intake is
  refused with `storage.capacity_blocked` — queueing a reviewed NZB included, from the interface,
  the API, MCP or the SABnzbd adapter — while every other destination keeps running.
- The block survives a restart, so with automatic resume off nothing resumes silently.
- Release it by hand from the interface, or with
  `POST /api/v1/storage/capacity/{target}/resume`, which requeues exactly the downloads it held
  back.
- A transfer whose size no runner can state may start while a configurable **multiple** of the
  threshold is free.

The same check applies to every kind of transfer before it starts — HTTP, Usenet, torrents, media,
galleries, streams, FTP/SFTP, buckets and plugin transfers alike — and a download it stops is
*Blocked* with the same reason whatever its kind, so releasing the root brings every one of them
back. A package's folder is usually created only when its download starts; until it exists, the
check measures the free space of the nearest folder above it that does exist, which is the disk the
folder will be created on. A filesystem that cannot preallocate a file is not an error; actually
running out of space is.

**Released only when a download can start.** With **Resume automatically** on, a blocked root is
released once at least one download waiting on it — held back by the block, queued, or waiting for
a retry — would pass the start check: the threshold plus that download's remaining size must be
free, or, for a download of unknown size, the threshold times the headroom. Free space just above
the threshold is not enough while every waiting download needs more, so the root stays blocked
instead of being released and blocked again every few seconds, and no notification or automation
fires for a release that would start nothing. A root nothing waits on is released as soon as its
free space is back at the threshold.

**A share that does not answer does not hold the queue.** Each measurement of free space gets one
second. A root whose disk does not answer in time — a network share that hangs, say — counts as
not measurable and is not asked again until the late answer arrives, while every other root is
measured as usual. A root is released only once the downloads it held back are back in the queue.

### When a path will not work

A destination that cannot be used says **which part** is wrong, with the path attached: the path
is a file, no permission, a read-only filesystem, not creatable, not writable, not absolute. The
check writes a probe file and removes it again.

### When a drive disappears

An external disk or a network share that is unmounted leaves its mount point behind as an empty
folder on the disk below. rDownloader remembers the drives your downloads went to, and **while one
of them is missing it writes nothing there**: the download waits in *Retrying* with
`download.drive_missing`, naming the path, and rDownloader looks for the drive again every
minute, for as long as it takes. Waiting spends none of the file's
[retries](download-queue#retries), and it waits with retries set to 0 as well. Files that go to
another drive keep loading meanwhile. You can pause or remove a waiting file, and starting it by
hand looks at once.

When the drive is back, the download goes on by itself, within about a minute. The same goes for a
package that was to be moved while a drive was missing: the move follows without a restart. A
partial file that is not the one the download was writing is not continued; the file is fetched
again. If the drive goes or comes back in the middle of a transfer, the file is not reported as
finished with a part missing.

What this check cannot do:

- **It remembers drives only since the service started.** After a restart an empty mount point is
  taken for an ordinary folder, and downloads go to the disk below. Mount the drive before you
  start rDownloader.
- **It does not exist on Windows.** There a missing drive takes its letter with it, and the
  download fails because its destination cannot be written.
- A folder you moved off its drive on purpose looks like a missing drive until you restart the
  service.

### Containers

A storage root whose path will not survive the container is badged in the routing view, flagged in
the readiness card and reported by the MCP configuration tool. A path outside a mounted volume is
created inside the container's writable layer, so downloads run normally and everything is gone on
the next `docker rm`.

Only a container's overlay root filesystem counts, so a bare-metal install on btrfs or zfs is never
flagged. `tmpfs` and `ramfs` count anywhere.

## Categories

![The Categories tab: the form for a new category and the categories grouped by storage root, each with folder, colour and post-processing defaults, a category kept out of the selection marked Hidden](images/screenshots/27-settings-routing-categories.png)

A category has a **name**, a **colour** and a **relative destination structure** inside a storage
root. The colour comes from the picker or is typed as an exact `#rrggbb`. A category whose storage
root is gone, or whose folder would lead out of it, refuses new work with
`category.destination_unresolved` until it is fixed. Packages get their own subdirectory within it.

With categories on more than one storage root, the list is **grouped by root** in sections that
fold open and shut.

**Duplicate** on a category makes a copy with every setting under a free name and opens it in the
form. The default mark stays with the original, and so do the rules that point at it.

**Show in the selection**, on by default, decides whether you can pick the category by hand.
Switched off, the category no longer appears in the pickers that assign a category: the
LinkGrabber's package and NZB rows, its file import and selection bar, and the Downloads' package
rows, add dialog and selection bar. Rules, subscriptions, watched folders, the compatibility
interfaces, the REST API, the MCP server and the list filters keep using it, and a package that
already has it still shows it as its value. The default category is always offered: it cannot be
switched off, and a category that becomes the default is switched back on.

A category can also carry defaults that override the global ones:

- **Default priority** — the priority of a new package of this category that brings no priority
  of its own; a package whose priority was chosen keeps it (see
  [Priorities and ordering](download-queue#priorities-and-ordering)),
- post-processing level,
- user script,
- cleanup extension list,
- SFV verification,
- "post-process only verified packages",
- PAR2 deletion,
- recursive unpacking,
- **Subfolder per archive** — *Inherit*, *On* or *Off*: unpack each archive into a folder of its
  own,
- **Dissolve a folder named like the package** — *Inherit*, *On* or *Off*: move the content of a
  single folder carrying the package's name up one level (see
  [Post-processing](post-processing#a-folder-named-like-the-package)),
- **Unpack while downloading** — *Inherit*, *On* or *Off*: unpack a Usenet package's multi-part
  RAR archive while it downloads (see [Post-processing](post-processing#unpacking-while-downloading)),
- rclone upload target,
- **Sort series and films** — templates that file finished episodes and films below the
  category's folder (see [Post-processing](post-processing#sorting-series-and-films)),
- **Tidy package names** — *Inherit*, *On* or *Off* per rule: how the name, and so the folder,
  of a new package in this category is tidied; the editor shows what *Big Buck Bunny [1080p]*
  becomes (see [Post-processing](post-processing#tidy-package-names)). This is the package
  folder's name — the **Tidy file names** step tidies the files inside it,
- **Own regex rules** — a list of find → replace rules of its own that replaces the global list
  (see [Post-processing](post-processing#regex-rules)),
- **Download window** — weekly time spans in which the category's packages may download, and
  the exception *Ignore the schedule's pause*; a package's own window wins (see
  [Download windows](download-queue#download-windows); REST
  `PUT /api/v1/categories/{id}/download-window`, MCP `set_category_download_window`),
- **On a name collision** — see [Name collisions and duplicates](#name-collisions-and-duplicates).

See [Post-processing](post-processing) for what each of those does.

![The category editor for Podcasts at its end: Download window switched on with a night-time span on every day, Ignore the schedule's pause switched off, and Save](images/screenshots/63-settings-routing-category-window.png)

### Taking categories over from SABnzbd or NZBGet

**Import categories…** on the *Categories* tab reads an uploaded `sabnzbd.ini`, a SABnzbd backup
(`.zip`) or an `nzbget.conf`. The file is only read; the server passwords it also holds are never
read on this path.

The preview shows each category with:

- **its folder**, worked out from the file and placed on the storage root it lies on. A folder
  outside every root gets the default root and the category's name as a suggestion, which you can
  change before taking it over. Two categories on one folder get a hint.
- **post-processing** — SABnzbd's four levels become `None`, `+Repair`, `+Unpack` or `+Delete`
  (see [Levels](post-processing#levels)); NZBGet's unpack setting becomes `+Unpack` when on and
  `+Repair` when off,
- **default priority** — low, normal or high, or none where the file's value has no counterpart,
- **a script**, named only: it is never taken over, set it up yourself,
- **a status** — *Ready*, *Folder outside the storage roots*, *Name taken*, *Suggestion for the
  default* or *Cannot be taken over*.

A category whose name is taken here (ignoring case) is skipped by default; you can instead
**Merge** it into the existing category, which takes over only what the file sets. SABnzbd's `*`
category is offered as a suggestion for the default category. Press **Take over** to create the
chosen ones; the summary counts what was created and what was merged. The setup assistant offers
the same import (see [First run](first-run#step-6--accounts)).

### Moving a package to another category

Changing a package's category **moves its data** into the new
`<category-path>/<package-name>/` and clears the directory it came from.

- Files still transferring keep their partial file and are promoted into the new folder when they
  finish, so the move never interrupts a running download.
- While a package is being post-processed or unpacked, the move waits and runs once that has ended.
- Changing the category again while a move is still running is carried out too: the data ends up
  in the folder of the category the package names last.
- Only the package's own finished files move. Two packages of one name share a folder; while
  another package still uses it, what else lies in the folder stays.
- A directory is only removed while it is empty.
- A destination on another disk gets a **verified move**: the original is removed only after the
  copy's SHA-256 matches. A move stopped by a crash is finished at the next start. Only what was copied
  and checked is removed: a file you add or change meanwhile stays where it is and is reported.
- A slow or silent disk holds up only moves between the same disks, never downloads or other moves. A move
  of which a file failed is tried again by itself, after a minute at first and later every 16 minutes.
- A file never lands on one that a download or `yt-dlp` puts into the new folder meanwhile: the
  second one gets a free name.
- Every move is kept in the storage history — see [Moves, links and reuse](#moves-links-and-reuse).

## Routing rules

![The Rules tab: the form for a new rule and the category rules in priority order, matched by file extension or domain](images/screenshots/28-settings-routing-rules.png)

Rules assign a category automatically. They are **prioritised and first-match**: the first rule
that matches wins, and the rest are not consulted.

**The precedence is the same for every intake, links and files alike:**

1. A category somebody chose **for this intake** — the watched folder's setting, the upload
   form's field, a SABnzbd client's `cat`.
2. The first matching rule.
3. The category marked as **default**.

The first entry of every category picker is called **Automatic**. It is not a category: it means
nothing is pinned and the rules decide. The same file dropped a second time is routed again
rather than keeping what the first drop decided; an import that has already become a package is
left alone.

Criteria:

| Criterion | Example |
| --- | --- |
| Intake source | LinkGrabber, hotfolder, extension context menu, intercepted browser download, subscription |
| Domain | `example.com` |
| Protocol | `http`, `ftp`, `nzb`, `torrent`, … |
| File extension | `.mkv` |
| MIME type | `video/*` |
| Name regex | `/^S0\d/` |

**Intercepted browser downloads count as their own intake source**, so they can be routed
separately from links you sent through the extension's context menu.

**Match the name against** decides which name the name regex is tried on:

- **File name** (the default, and what every rule written before 1.14 keeps) — the link's file
  name.
- **Package name** — the name of the LinkGrabber package the link is grouped into; for an NZB,
  its own name.
- **Either** — one of the two matching is enough.

The package name helps when the hoster files carry obfuscated names: a release such as
`Game.Update.v1.2.0.NSW-GROUP` whose parts are called `a8f3c91d0e.part1.rar` still reaches an
*Updates* category with the pattern `(?i)update.*nsw-` and **Package name** selected. The rules are
evaluated once, when the links arrive: renaming the package in the LinkGrabber later, or a regroup
after the online check, does not route it again, and a category you chose yourself is never
replaced.

A **visual regex editor** helps build the name pattern; its tester follows the name the rule
matches. The same editor is available on [subscription](subscriptions) title filters.

Under the pattern the editor draws it as a **diagram**, so you can read what it does before you
save it: boxes in a row for *Starts with*, text, *Any digit* and the other placeholders, a group
as a labelled frame (*Group #1*, or its name), alternatives and character classes as a *One of*
stack, and ↻ 1–∞ under anything that repeats. The diagram comes from rDownloader itself, from the
same regex engine the rules run with, and follows your typing. An invalid pattern shows its error
instead; a very large pattern says it is too large to draw. A wide diagram scrolls sideways inside
the editor, and a screen reader reads it as a list of steps (*Starts with, then Text "http", then
Text "s" (optional), …*).

A name regex that is too large once compiled — more than 1 MiB — is refused when you save the
rule, and the tester says so as well.

## Name collisions and duplicates

Two different questions, answered apart: *is this file name already taken at the destination?*
and *do I already have this?*

### When a file name is taken

A finished file that meets a name already taken at its destination follows one visible policy,
**On a name collision**:

| Policy | What happens |
| --- | --- |
| **Rename** | The new file lands beside the existing one as `name (1)`; nothing is lost. A Usenet package of several files gets a folder of its own instead, see below. |
| **Skip** | The new file is not written; the existing one stays and the download ends with a note. |
| **Overwrite** | The new file replaces the existing one. Recorded in the audit log, and never done over a file that is being transferred or seeded. |
| **Compare** | The contents are compared: identical bytes adopt the existing file, different ones are renamed. |
| **Ask** | The download waits until somebody decides. Only this download waits, and the question survives a restart. |

The policy is set at three levels, the most specific one winning: per **package** (in its
**Collisions and duplicates** dialog), per **category** (in the category form, or *Inherit the
global setting*), and globally in the **Storage capacity** card under **Settings → Storage & rules → Storage
roots**. The package dialog shows which one
is in effect and at which level.

The policy holds for HTTP, FTP, SFTP, object storage, plugin transfers and Usenet. Torrents and
media downloads name and place their own files. A name `yt-dlp` is still writing a video to counts
as taken, so a file that finishes in the same folder does not replace the video, nor the video the
file.

> **Changed in 1.62.** Until 1.61 FTP, SFTP, object storage and plugin downloads replaced an
> existing file of the same name, and Usenet downloads were always filed as `name (1)`. Choose
> **Overwrite** if you relied on the replacement. A policy chosen in the category form was not
> saved until 1.61; please check your categories.

For **Usenet** the question is asked once, when a file is complete, because only its articles say
what it is called. **Skip** leaves no file out of a Usenet package, since the package could not be
unpacked without it: an identical file is kept, a different one is filed as under **Rename**.

**A Usenet package of several files stays together.** Its archive volumes and PAR2 files are found
by their names, so when one name is taken under **Rename**, the whole package goes to a folder of
its own beside the first — `Package (1)` — and every file keeps its name there. A package of a
single file gets `name (1)`, and so does one that cannot have a folder of its own: while it is being
moved or post-processed, or when it lies directly in the download folder.

Files of one Usenet package never replace each other, and post-processing waits while one of them
waits for your answer.

With **Ask**, the downloads view shows a prompt — *"name" already exists* — saying whether the
name was taken before anything was downloaded or when the transfer ended (the verified file then
waits in the staging folder), and offers **Rename**, **Skip** or **Overwrite**. The rest of the
queue keeps running. The same question can be answered over the REST API or MCP.

### Duplicates

A package's menu opens **Collisions and duplicates**, which lists two kinds of duplicate
separately:

- **Same source** — the same thing was asked for before, recognised before a byte is fetched: by
  the normalised address, a magnet's info-hash, an NZB's hash and file name, or hoster and
  address. It says whether the other copy is in the queue or in the LinkGrabber, and the
  LinkGrabber marks such links too.
- **Same content** — the same bytes are already on disk, recognised by the SHA-256 of the
  finished file (for an unfinished file, the SHA-256 its source stated, if any). The index of
  finished files follows moves and removals and marks a file that went missing.

**Replace with a link** turns an identical file into a **hard link** to the other one, so the
bytes are stored once. Both files are hashed first, and it works only on the same file system;
on another one the dialog says no link is possible. Nothing is linked unless you ask for it.

### Moves, links and reuse

The *Storage roots* tab ends with **Moves, links and reuse**:

- **Hard links per storage root** — whether each root supports hard links, found out by trying.
  Reflinks are not created.
- **Reuse per kind of transfer** — what each kind of transfer (HTTP, Usenet, media, gallery,
  recording, torrent, FTP, SFTP, plugin transfers) does with data already on disk: resume,
  re-check partial data, adopt finished files, verify, and whether the collision policy applies
  to it.
- **History** — every move and every duplicate link, newest first, with its state and whether it
  was verified. **Check the content index** compares the index with the disk and reports how
  many entries it checked, found missing, found again and added.

Two buttons empty what this card keeps. Each asks first and names the count:

- **Clear history** removes the completed, failed and interrupted moves and duplicate links from
  the history for good. An operation still running stays. No file is moved or deleted, and an
  interrupted move is still carried on at the next start.
- **Clear index**, beside **Check the content index**, empties the **content index** — the list of
  finished files with their SHA-256 that tells rDownloader two files are identical. Files and
  downloads stay untouched, but **until a file is indexed again it is not recognised as a content
  duplicate** and cannot be the original of a duplicate link: **Replace with a link** is refused
  for it. **Check the content index** — which also runs at every start — indexes again every
  finished download still in the queue whose SHA-256 is known and whose file is still in place.
  The files of downloads you removed from the queue, or that were never hashed, come back only
  when they are downloaded again.

Both are recorded in the audit log with the number of entries removed. Over the
[REST API](rest-api) and the [MCP server](mcp-server) they need the
`api:admin` permission area; checking the index needs only `api:queue`.

## Exporting and importing

**Export** under **Settings → Storage & rules** writes the routing configuration to a file and
asks what goes in: **Everything (categories and rules)**, **Categories only** or **Rules only**.
**Import** reads such a file on this or another installation and says how many categories and
rules it holds before anything changes.

- Entries are **merged by name**: an existing category or rule with the same name is kept, only new
  ones are added.
- Rules refer to their category by name. A rules-only file therefore needs the categories to exist
  on the target already; a rule whose category is missing is skipped and counted in the summary.

The same export is available as `GET /api/v1/routing/export?part=all|categories|rules`; without
`part` it exports everything.

## Protection against breaking things

Storage roots and categories that are still referenced cannot be deleted.

## Link intake

The options for link intake have a page of their own, **Settings → LinkGrabber**, with the tabs
*General*, *Blocklist*, *Containers* and *LinkFilter* — the blocklist of excluded domains, the DLC and CCF containers, mirror recognition and the LinkFilter
rules, which can hide a link or sort it into a package or category as it arrives; see
[The LinkGrabber](linkgrabber#the-domain-blocklist) and
[LinkFilter rules](linkgrabber#linkfilter-rules). The switch for the cover images of indexer
hits is under **Settings → Interface → Display**: on by default, and switched off it leaves every
written detail in place.

## Related pages

- [Watched folders](hotfolders) — a settings page of their own
- [Post-processing](post-processing) — what category defaults control
- [The LinkGrabber](linkgrabber)
- [The download queue](download-queue)
- [Docker and NAS](docker-and-nas) — mounting every root as a volume
