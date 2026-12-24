# Storage, categories and rules

Three things decide where a download is saved:

- A **storage root** is a folder that rDownloader may write to, such as `/downloads`.
- A **category** is a folder below it, such as `movies`, with settings of its own.
- A **rule** chooses the category by itself, for example by the ending of the file.

Each package then gets its own folder:

```
<storage root>/<folder of the category>/<package>/<file>
```

You find all of this under **Settings → Storage & rules**. If you only want one folder for everything, one storage root and one
category are enough.

## Storage roots

![Settings → Storage & rules on its Storage roots tab, beside Categories and Rules: the form for a new root, its minimum free space left empty for the global default, and the roots Downloads (the default) and Media library, which keeps space free](images/screenshots/26-settings-routing-roots.png)

1. Open the tab **Storage roots**.
2. Enter a **Name** and the **Absolute path** of the folder.
3. Click **Create root**.

You can have several, for example on different disks. One is always the **Default root**. New categories start with it. If you
delete it, another one takes over.

**The folder must not touch rDownloader's own folders**, such as those for its data, scripts, tools and plugins. Otherwise a
download could become a program that the service runs. Such a folder is refused (`storage_root.protected_directory`). In Docker,
use `/downloads` or `/media/movies`, never a folder below `/config`.

<a id="containers"></a>
> **In Docker**, a folder that is not on a mounted volume is lost when the container is removed. rDownloader marks such a root
> **NOT PERSISTENT**. See [Docker and NAS](docker-and-nas).

<a id="when-a-path-will-not-work"></a>
If a folder cannot be used, the message says why, for example that you may not write there. To find out, rDownloader writes a
small test file and removes it again.

## Categories

![The Categories tab: the form for a new category and the categories grouped by storage root, each with folder, colour and post-processing defaults, a category kept out of the selection marked Hidden](images/screenshots/27-settings-routing-categories.png)

1. Open the tab **Categories**.
2. Enter a **Name**, choose the **Storage root** and enter a **Relative path**, for example `movies`.
3. If you like, choose a **Colour** and change the settings below.
4. Click **Create category**.

You choose the category in the LinkGrabber, when you add links, or later on the package. If you choose none, a rule decides. If no
rule fits, the **Default category** applies. There is always exactly one.

**Duplicate** copies a category with all its settings, but without its rules. If you switch off **Show in the selection**, you can no
longer choose the category by hand. Rules, subscriptions, watched folders and other programs still use it. The default category is
always shown.

If the storage root of a category is gone, the category takes no new downloads until you correct it
(`category.destination_unresolved`).

### Settings of a category

What you set here applies instead of the general setting:

- **Default priority** for new packages. A priority you choose yourself wins. See
  [Priorities and ordering](download-queue#priorities-and-ordering)
- **Download window**: the times at which its packages may download. A window of the package itself wins. See
  [Download windows](download-queue#download-windows). Other programs set it with
  `PUT /api/v1/categories/{id}/download-window` or the MCP tool `set_category_download_window`
- **On a name collision**: see [below](#when-a-file-name-is-taken)
- everything about unpacking, cleanup, scripts, names, sorting and upload: see
  [What a category can change](post-processing-reference#what-a-category-can-change)

![The category editor for Podcasts at its end: Download window switched on with a night-time span on every day, Ignore the schedule's pause switched off, and Save](images/screenshots/63-settings-routing-category-window.png)

<a id="protection-against-breaking-things"></a>
### Deleting a category or storage root

> **If you delete a category, its rules are deleted too.** Finished and failed packages lose the
> category, but their files stay on the disk. Watched folders, subscriptions, stream channels and links in the LinkGrabber lose
> it too.

A category cannot be deleted while an unfinished package uses it, and a storage root not while a category uses it. Deleting a
storage root deletes no files.

### Taking categories over from SABnzbd or NZBGet

1. On the tab **Categories**, click **Import categories…**.
2. Choose your `sabnzbd.ini`, a SABnzbd backup (`.zip`) or your `nzbget.conf`. The file is only read, and its passwords are left
   alone.
3. Check the folder, the post-processing level and the priority of each category. A folder outside your storage roots gets a
   suggestion that you can change.
4. Click **Take over**.

A category whose name you already have is skipped. With **Merge**, the existing one takes over what the file contains. The category
`*` of SABnzbd is suggested as the default. SABnzbd's four levels become **None**, **+Repair**, **+Unpack** and **+Delete**. NZBGet's
unpacking becomes **+Unpack** if it is on, and **+Repair** if it is off.

**Scripts are not taken over.** The preview names them, so that you can set them up yourself. The
[setup assistant](first-run#step-6--accounts) offers the same import.

## Moving a package to another category

If you change the category of a package, **its files move to the new folder**.

- **Everything in the package folder moves**, also unpacked files and files you put there yourself. If another package uses the same
  folder, only the package's own files move.
- **Nothing is overwritten.** If a name is taken in the new folder, the moved file gets a free name.
- Running downloads go on and finish in the new folder. During post-processing, the move waits.
- On another disk, the original is deleted only after the copy has been compared with it (SHA-256). A file that you add or change
  meanwhile stays where it is.
- The old folder is removed only when it is empty.
- The new folder may lie inside the old one. The files then move there, and the folder that contains it stays.
- A link in the old folder that another package needs stays there, and so does the old folder.
- If a file cannot be moved, rDownloader tries again after one minute, then less often, at last every 16 minutes. After a crash, the
  next start finishes the move.

You can change the category again while the files move. They then end up in the folder you chose last. A slow disk does not hold up
downloads.

## Routing rules

![The Rules tab: the form for a new rule and the category rules in priority order, matched by file extension or domain](images/screenshots/28-settings-routing-rules.png)

A rule saves you choosing the category. For example, all `mkv` files go to *Movies*.

1. Open the tab **Rules**.
2. Enter a **Rule name**, choose the **Target category** and fill in one or more conditions. All of them must fit. Empty fields do
   not count.
3. Enter a **Priority**. The rule with the lowest number is checked first, and **the first rule that fits wins**.
4. Click **Create rule**.

| Condition | What to enter |
| --- | --- |
| **Intake source** | How the link arrived, such as clipboard, watched folder or subscription |
| **Protocol** | `https`, `ftp` and so on |
| **Domain** | The exact address, such as `example.com`. Subdomains do not count |
| **File extension** | `mkv`, without the dot |
| **MIME type** | The exact type that the server names, such as `video/x-matroska` |
| **Name pattern (regex)** | A pattern for the name, such as `(?i)1080p` |

A category you chose for this link or file wins over all rules. This also applies to the category of a watched folder or one that
another program sends. **Automatic** in a selection means that the rules decide.

Rules are checked once, when the links arrive. Renaming a package later changes nothing. The same file added a second time is
checked again, unless it is already a package. Downloads that the browser extension takes over are a source of their own,
**Browser download**.

### Patterns for names

The pattern is a **regular expression**, a short notation for text. **Open regex editor** helps you to build one, tests it with
example names and draws it as a diagram. Patterns that need more than 1 MiB of memory are refused.

**Match the name against** chooses the name: **File name**, **Package name** or **Either**. The package name helps if the files have
names such as `a8f3c91d0e.part1.rar`. For an NZB, it is the name of the NZB.

## Name collisions and duplicates

Two questions are separate here: is the *name* already taken, and do you already have the same *content*?

### When a file name is taken

**On a name collision** decides what happens if a file of the same name is already there.

| Choice | What happens |
| --- | --- |
| **Rename** | The new file gets a name such as `name (1)`. This is the default |
| **Skip** | The new file is not saved. The old one stays |
| **Overwrite** | **The old file is replaced and lost.** The audit log records it |
| **Compare** | If the content is the same, the old file is used. Otherwise the new one is renamed |
| **Ask** | This download waits until you decide, also after a restart. The others go on |

You can set this in three places. The first one that is set applies:

1. in the package: three dots → **Collisions and duplicates**. It also shows what applies now
2. in the category
3. for everything: the card **Storage capacity** on the tab **Storage roots**

With **Ask**, the Downloads page shows the question *"name" already exists*. Answer it with **Rename**, **Skip** or **Overwrite**. This
also works through the REST API and MCP.

A file that is being downloaded or shared is never overwritten. You are asked instead. A folder of the same name is not replaced
either.

**With Usenet**, a package stays together. If a name is taken, the whole package goes to a folder such as `Package (1)`, and the names
in it stay as they are.

- A single file gets `name (1)`. So does a file of a package that cannot have a new folder at that moment.
- **Skip** leaves out no file of a package, because it could not be unpacked then. If both files are the same, the old one is kept.
  Otherwise the new one is renamed.
- Files of one package never replace each other. Post-processing waits for your answer.

The setting does not apply to torrents, videos, galleries and stream recordings. They choose their own
names. **It does not apply to unpacking either:**
files from an archive [replace files of the same name](post-processing#unpacking) in the package folder.

<a id="duplicates"></a>
### Finding duplicates

Three dots on a package → **Collisions and duplicates** shows two lists:

- **Same source**: you have already added the same link, magnet or NZB. This is known before anything is downloaded. The LinkGrabber
  marks such links too.
- **Same content**: a file with exactly the same content is already on the disk. This is known when the file is finished, or earlier
  if the source gives a SHA-256 checksum.

**Replace with a link** saves space. Both names then lead to the same data on the disk (a **hard link**). Both files are compared
first. It works only if they are on the same disk.

> **After that, a change to one file also changes the other.** Deleting one of them leaves the other as it is.

### Moves, links and reuse

This card at the end of the tab **Storage roots** shows whether each root can have hard links, what each kind of transfer does with
data that is already there, and a **History** of all moves and links.

- **Check the content index** compares the list of finished files with the disk. This also happens at every start.
- **Clear history** empties the history. No file is moved or deleted, and an interrupted move is still finished.
- **Clear index** empties the list of finished files. No file is deleted, but duplicates are not recognised and **Replace with a
  link** is refused until the files are in the list again. **Check the content index** adds the finished downloads that are still in
  your queue. Files whose download you removed come back only when you download them again.

Clearing is recorded in the audit log. Through the [REST API](rest-api) and [MCP](mcp-server) it needs
the administration permission (`api:admin`). Checking the index needs only `api:queue`.

## Free space

rDownloader keeps **256 MiB** free on every storage root. You change this for all roots in the card **Storage capacity**, or for one
root under **Minimum free space**.

If there is less, only this root stops, for all kinds of downloads. They are *Blocked*, and new ones are refused
(`storage.capacity_blocked`). Everything else goes on.

- With **Resume automatically**, which is on at first, the downloads go on when at least one of them fits again.
- If you switch it off, you release the root yourself in the interface or with `POST /api/v1/storage/capacity/{target}/resume`. This
  also applies after a restart.
- If the size of a file is not known, four times the space must be free. You change this under **Headroom for unknown sizes**.
- A network folder that does not answer within one second is left out until it answers. The other roots go on.

## When a drive disappears

If an external disk or a network folder is missing, **rDownloader writes nothing to its place**. The downloads wait in *Retrying* with
`download.drive_missing`. rDownloader looks for the drive every minute and then goes on by itself, also with a move. This uses up no
[retry](download-queue#retries), and it also works if you allow no retries at all. If you start a waiting download by hand, rDownloader
looks at once. Downloads to other drives go on.

> **This works only for drives that rDownloader has seen since its start.** Connect the drive before you start it. Otherwise the
> downloads go to the empty folder on the disk below.

- On Windows there is no such check. The download fails, because its drive letter is missing.
- If you moved a folder to another disk on purpose, restart the service. Otherwise it waits for the old drive.
- An unfinished file that does not belong to the download is not continued. The file is downloaded again.

## Exporting and importing

**Export** saves your categories, your rules or both to a file. **Import** reads it, on this or another installation, and first shows
how much it contains. What you already have under the same name stays as it is.

A rule needs its category. If you import only rules and a category is missing, the rule is skipped and counted. The REST API has the
same export: `GET /api/v1/routing/export?part=all|categories|rules`. Without `part`, it exports everything.

## Settings on other pages

- [Watched folders](hotfolders) have a page of their own in the settings.
<a id="link-intake"></a>
- Blocked domains, containers, mirrors and filters for links are under **Settings → LinkGrabber**. See
  [The domain blocklist](linkgrabber#the-domain-blocklist) and [LinkFilter rules](linkgrabber#linkfilter-rules).
- The cover images for hits of an indexer are switched under **Settings → Interface → Display**. They are on at first.

## Related pages

- [Post-processing](post-processing)
- [The LinkGrabber](linkgrabber)
- [The download queue](download-queue)
- [Watched folders](hotfolders)
- [Docker and NAS](docker-and-nas)
