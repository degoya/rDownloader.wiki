# Storage, categories and rules

Where a download lands is decided by three things, in this order: a **routing rule** picks a
**category**, the category names a path inside a **storage root**, and the package gets its own
directory below that.

```
<storage root>/<category path>/<package name>/<file>
```

All of it lives under **Settings → Storage & rules**, which has four tabs: *Storage roots*,
*Categories*, *Rules* and *Collector*. [Watched folders](hotfolders) have a settings page of
their own.

## Storage roots

![Settings → Storage & rules, Storage roots tab: the form for a new root and three roots, Downloads (the default), Archive and Media library](images/screenshots/26-settings-routing-roots.png)

A storage root is an allowlisted base directory. You can have several — one on a fast disk, one on
a big one, one on a network share.

**A storage root stays away from rDownloader's own folders.** It may not be, contain or lie inside
the data folder, the scripts folder, the vendor or managed-tool folders or the plugin folder, so a
download can never become a script or a program the service runs. Such a root is refused with
`storage_root.protected_directory`, naming the folder it collides with. Point the root at a folder
of its own — in the container, `/downloads` or `/media/movies`, never a folder under `/config`.

**Exactly one root is always the default**, and rDownloader enforces that rather than hoping —
and categories behave the same way, so creating the first one without ticking the switch, or
deleting the default one, cannot leave routing with no fallback:

- the first root created is the default, whatever the form said;
- the last default cannot be given up;
- deleting the default hands the flag to another root;
- restoring a backup repairs a bundle that claims none or several.

Without that guarantee, a download with no category would go to whichever root sorted first
alphabetically.

### Free space

Each root has a **minimum free space** threshold, with a global default.

- A root below its threshold is blocked **on its own**: its downloads stay queued and its intake is
  refused with `storage.capacity_blocked`, while every other destination keeps running.
- The block is **persisted**, so switching automatic resume off survives a restart instead of
  silently resuming.
- Release it by hand from the interface, or with
  `POST /api/v1/storage/capacity/{target}/resume`, which requeues exactly the downloads it held
  back.
- A transfer whose size no runner can state may start while a configurable **multiple** of the
  threshold is free.

One capacity policy covers every transport: HTTP, Usenet, torrent, media, gallery and stream jobs
all pass the same check before they start.

Preallocation distinguishes a filesystem that cannot size a file up front — best effort, the file
stays sparse — from actually running out of space, which surfaces as a real error.

### When a path will not work

A destination that cannot be used says **which part** is wrong, as a stable error code with the
path attached: the path is a file, no permission, a read-only filesystem, not creatable, not
writable, not absolute.

The check writes a probe file and removes it again — creating a directory proves nothing about
being able to write into one.

### Containers

A storage root whose path will not survive the container is badged in the routing view, flagged in
the readiness card and reported by the MCP configuration tool. A path outside a mounted volume is
created inside the container's writable layer, so downloads run normally and everything is gone on
the next `docker rm`.

The check is deliberately quiet: only a known overlay filesystem carrying `/` counts, so a
bare-metal install with a btrfs or zfs root is never accused. `tmpfs` and `ramfs` count anywhere.

## Categories

![The Categories tab: the form for a new category and the categories grouped by storage root, each with folder, colour and post-processing defaults](images/screenshots/27-settings-routing-categories.png)

A category has a **name**, a **colour** and a **relative destination structure** inside a storage
root. Packages get their own subdirectory within it.

With categories on more than one storage root, the list is **grouped by root**: one section per
root that has categories, headed by the root's name, path and number of categories, each section
folding open and shut. The section of the category you are editing, creating or copying opens by
itself.

**Duplicate** on a category makes a copy with every setting under a free name and opens it in the
form. The default mark stays with the original, and so do the rules that point at it.

A category can also carry defaults that override the global ones:

- post-processing level,
- user script,
- cleanup extension list,
- SFV verification,
- "post-process only verified packages",
- PAR2 deletion,
- recursive unpacking,
- **Subfolder per archive** — *Inherit*, *On* or *Off*: unpack each archive into a folder of its
  own,
- rclone upload target,
- **On a name collision** — see [Name collisions and duplicates](#name-collisions-and-duplicates).

See [Post-processing](post-processing) for what each of those does.

### Moving a package to another category

Changing a package's category **moves its data** into the new
`<category-path>/<package-name>/` and clears the directory it came from.

- Files still transferring keep their partial file and are promoted into the new folder when they
  finish, so the move never interrupts a running download.
- A directory is only removed while it is empty.
- A destination on another disk gets a **verified move**: the copy is written under a temporary
  name, both sides are hashed with SHA-256, and only a verified copy replaces the target before
  the original is removed. A move stopped by a crash is finished at the next start from wherever
  the data verifiably is.
- Every move is kept in the storage history — see [Moves, links and reuse](#moves-links-and-reuse).

## Routing rules

![The Rules tab: the form for a new rule and seven category rules in priority order, matched by file extension or domain](images/screenshots/28-settings-routing-rules.png)

Rules assign a category automatically. They are **prioritised and first-match**: the first rule
that matches wins, and the rest are not consulted.

**The precedence is the same for every intake, links and files alike**, and it is worth knowing
in that order:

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

A **visual regex editor** helps build the name pattern; the same editor is available on
[subscription](subscriptions) title filters.

## Name collisions and duplicates

Two different questions, answered apart: *is this file name already taken at the destination?*
and *do I already have this?*

### When a file name is taken

A finished file that meets a name already taken at its destination follows one visible policy,
**On a name collision**:

| Policy | What happens |
| --- | --- |
| **Rename** | The new file lands beside the existing one as `name (1)`; nothing is lost. |
| **Skip** | The new file is not written; the existing one stays and the download ends with a note. |
| **Overwrite** | The new file replaces the existing one. Recorded in the audit log, and never done over a file that is being transferred or seeded. |
| **Compare** | The contents are compared: identical bytes adopt the existing file, different ones are renamed. |
| **Ask** | The download waits until somebody decides. Only this download waits, and the question survives a restart. |

The policy is set at three levels, the most specific one winning: per **package** (in its
**Collisions and duplicates** dialog), per **category** (in the category form, or *Inherit the
global setting*), and globally under **Settings → General**. The package dialog shows which one
is in effect and at which level.

With **Ask**, the downloads view shows a prompt — *"name" already exists* — saying whether the
name was taken before anything was downloaded or while the transfer ran (the verified file then
waits in the staging folder), and offers **Rename**, **Skip** or **Overwrite**. The rest of the
queue keeps running. The same question can be answered over the REST API or MCP.

### Duplicates

A package's menu opens **Collisions and duplicates**, which lists two kinds of duplicate
separately:

- **Same source** — the same thing was asked for before, recognised before a byte is fetched: by
  the normalised address, a magnet's info-hash, an NZB's hash and file name, or hoster and
  address. It says whether the other copy is in the queue or in the LinkGrabber, and the
  LinkGrabber marks such links too.
- **Same content** — the same bytes are already on disk, recognised by the verified SHA-256 of
  the finished file. rDownloader keeps an index of finished files that follows moves and
  removals and marks a file that went missing. A file that is not finished yet is compared with
  the SHA-256 its source stated, if any.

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

Storage roots and categories that are still referenced cannot be deleted. Create, edit and delete
all exist for roots, categories and rules — but not at the cost of leaving a dangling reference.

## Collector options

![The Collector tab: the excluded domains file with its format, and the switch for DLC container import](images/screenshots/29-settings-routing-collector.png)

The fourth tab configures link intake itself:

- **Excluded domains** — the blocklist, a text file with comment and subdomain support.
- **Container formats** — whether DLC and CCF are enabled, and which decryption service is asked
  for their key. Both are off by default. See [The LinkGrabber](linkgrabber).
- **Indexer images** — whether cover images from indexer hits are loaded. On by default; switching
  it off leaves every written detail in place.

## Related pages

- [Watched folders](hotfolders) — a settings page of their own
- [Post-processing](post-processing) — what category defaults control
- [The LinkGrabber](linkgrabber)
- [The download queue](download-queue)
- [Docker and NAS](docker-and-nas) — mounting every root as a volume
