# Storage, categories and rules

Where a download lands is decided by three things, in this order: a **routing rule** picks a
**category**, the category names a path inside a **storage root**, and the package gets its own
directory below that.

```
<storage root>/<category path>/<package name>/<file>
```

All of it lives under **Settings → Storage & rules**, which has four tabs: *Storage roots*,
*Categories*, *Rules* and *Collector*. [Watched folders](hotfolders) used to be the fifth; they
have a settings page of their own now.

## Storage roots

![Settings → Storage & rules, Storage roots tab: the form for a new root and two roots, Downloads (the default) and Media library](images/screenshots/26-settings-routing-roots.png)

A storage root is an allowlisted base directory. You can have several — one on a fast disk, one on
a big one, one on a network share.

**Exactly one root is always the default**, and rDownloader enforces that rather than hoping —
and categories now behave the same way, so creating the first one without ticking the switch, or
deleting the default one, can no longer leave routing with no fallback:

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

![The Categories tab: the form for a new category and the category list with folder, colour and post-processing defaults](images/screenshots/27-settings-routing-categories.png)

A category has a **name**, a **colour** and a **relative destination structure** inside a storage
root. Packages get their own subdirectory within it.

A category can also carry defaults that override the global ones:

- post-processing level,
- user script,
- cleanup extension list,
- SFV verification,
- "post-process only verified packages",
- PAR2 deletion,
- rclone upload target.

See [Post-processing](post-processing) for what each of those does.

### Moving a package to another category

Changing a package's category **moves its data** into the new
`<category-path>/<package-name>/` and clears the directory it came from.

- Files still transferring keep their partial file and are promoted into the new folder when they
  finish, so the move never interrupts a running download.
- A directory is only removed while it is empty.
- A destination on another disk is handled by a copy-and-remove fallback rather than failing.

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

- [Watched folders](hotfolders) — a settings page of their own now
- [Post-processing](post-processing) — what category defaults control
- [The LinkGrabber](linkgrabber)
- [The download queue](download-queue)
- [Docker and NAS](docker-and-nas) — mounting every root as a volume
