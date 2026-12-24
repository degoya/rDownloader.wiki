# Post-processing

When all files of a package have arrived, rDownloader checks them, unpacks the archives and tidies up. This is called
**post-processing**. It works without any setup. If you like, it also runs your own script and uploads the result.

The settings are under **Settings → Post-processing**. You can change most of them for a single
[category](storage-categories-and-rules#categories). Limits, script variables and rare cases are in the
[Post-processing reference](post-processing-reference).

## What happens to a finished package

<a id="the-pipeline-in-order"></a>
1. The files are checked and, if possible, repaired.
2. The archives are unpacked.
3. Left-over files are removed, see [Cleanup](#cleanup).
4. If you have switched them on: the [malware scan](#malware-scan), [plugin steps](#plugin-steps),
   [your script](#running-your-own-script), the [upload](#upload) and the [sorting](#sorting-series-and-films).

<a id="verification"></a>
<a id="par2"></a>
<a id="sfv"></a>
<a id="rar-integrity-test"></a>
<a id="what-a-failed-verification-blocks"></a>
<a id="safety-limits"></a>
The reference has the [exact order](post-processing-reference#the-order-of-the-steps), [how files are
checked](post-processing-reference#verification) and the [limits](post-processing-reference#limits-and-defaults).

You see the progress on the package in the Downloads view. The three dots on the package open more actions.

> **Extract does more than unpack.** It always works at least at the level **+Unpack**. The [cleanup](#cleanup) therefore deletes files
> even if your level is **None** or **+Repair**. Your script and the upload also run again, and with **Move** the upload deletes the local
> files.

- **Show post-processing** lists every step and its result. A step that did not run is shown as skipped, with the reason.
- **Extract** unpacks the archives by hand. It is there when all files have arrived.

<a id="controls"></a>
After a restart, rDownloader goes on where it stopped. While a package is repaired or unpacked, no new downloads start. To
change that, switch off **Pause downloads during post-processing**. [Quiet hours](bandwidth-and-power) can move repairs,
unpacking and uploads to another time.

## Levels

![Settings → Post-processing & delivery on its Unpacking tab, beside Repair & cleanup, Package names, Malware scan (ClamAV) and Scripts & upload: default level, recursive unpacking, unpacking into subfolders, dissolving a folder named like the package, unpacking while downloading, pausing downloads during post-processing and the password list](images/screenshots/33-settings-postprocess.png)

The level decides how much is done. Each level includes the ones above it.

| Level | What happens |
| --- | --- |
| **None** | No checking, repairing or unpacking |
| **+Repair** | Files are checked and repaired |
| **+Unpack** | Archives are unpacked too, and the [cleanup](#cleanup) runs. The archives stay. This is the default |
| **+Delete** | The archives are deleted after unpacking |

Archives are deleted only when the unpacked files are safely on the drive. With large packages or a slow drive, this step takes
longer than unpacking without deleting. If that cannot be confirmed, the archives stay, and the
step says why.

<a id="category-overrides"></a>
You choose it under **Default level**, in a category or in a single package. The package wins over the category, and the
category over the default. The reference lists [what a category can
change](post-processing-reference#what-a-category-can-change).

A **torrent** keeps all its files, because it is still shared with others. Its archives are never deleted, nothing is cleaned
up or sorted, and an upload copies instead of moving.

## Passwords

rDownloader tries these passwords, one after the other:

1. the password of the package. You enter it in the LinkGrabber or when you add an NZB. It can also be in the name, as
   `{{password}}`, or come from an [indexer](subscriptions)
2. no password
3. your **Password list**, a text file with one password on each line

The list is `passwords.txt` beside the database. You can choose another file under **Settings → Post-processing → Unpacking**.

## If something fails

The package then shows **Extraction failed**, **Post-processing failed** or **Not unpacked**. Click it to see the reason.

> **Post-process anyway deletes files too**, although the check failed: the cleanup runs, and at the level **+Delete** the archives are
> deleted after unpacking. Copy the archives first if you may still need them.

- **Wrong password:** enter the right one with **Edit package** and choose **Extract**.
- **Damaged files:** nothing is unpacked if the check fails. You can still try it once with **Post-process anyway**.
- **Not unpacked:** no unpack program was found. The archives are kept. See [below](#not-unpacked).
- **A message about `unrar` or 7-Zip:** the program is too old, or the settings do not fit it. See
  [External tools](external-tools).

<a id="when-unpacking-fails"></a>
More messages are explained in the [reference](post-processing-reference#when-unpacking-fails).

### Not unpacked

RAR archives, and ZIP archives in several parts, need `unrar` or 7-Zip. If neither is found, or the program you set is gone, the package
is **Not unpacked**. It does not count as finished:

- The archives and the recovery files stay. Nothing is cleaned up or sorted, and an upload with **Move** only copies.
- You get the message for a failed package. **Remove completed packages**, **Delete failed packages + files** and the automatic removal
  leave it in the list.
- Sonarr, Radarr and similar programs see it as still busy.

Set the program up as described on [External tools](external-tools). Then choose **Extract** on the package, and it is
finished as usual.

<a id="extraction"></a>
## Unpacking

rDownloader unpacks ZIP, 7z and RAR, also if they have several parts or a password. RAR needs `unrar` or 7-Zip.

> **Unpacking replaces a file of the same name** that was in the package folder before. The [collision
> rule](storage-categories-and-rules#name-collisions-and-duplicates) does not apply here.

What belongs to the package is never replaced: its archives and recovery files, a file from another archive, a folder, or a file of
another package in the same folder. The new file then gets the next free name, such as `a (1).zip`, and the step tells you. More in the
[reference](post-processing-reference#names-that-are-taken).

These settings are under **Settings → Post-processing → Unpacking**. All of them are off at first, and a category can have its
own choice.

<a id="recursive-extraction"></a>
### Archives inside archives

With **Recursive unpacking**, archives that were inside an archive are unpacked too, up to three levels deep. **The inner
archives are always deleted after that**, at every level. This does not apply to torrents.

An inner archive is unpacked into the folder it lies in: `CD1/inner.zip` into `CD1/`. Other archives in the folder, which did not come
out of the package's own, are not touched.

### A folder per archive

With **Unpack into subfolders**, each archive gets a folder of its own inside the package folder. `Film.part1.rar` is unpacked
into `Film/`, `Extras.zip` into `Extras/`. The archives themselves stay where they are. Two archives of the same name get
`Film/` and `Film (1)/`. More in the [reference](post-processing-reference#a-folder-per-archive-in-detail).

### A folder named like the package

Some releases bring a folder of their own, so your files end up in `Release/Release/`. With **Dissolve a folder named like the
package**, the files move up one level and the empty folder goes.

This happens only if nothing else is in the package folder, so it works best with the level **+Delete**. Nothing is
overwritten. More in the [reference](post-processing-reference#dissolving-a-folder-in-detail).

### Unpacking while downloading

With **Unpack while downloading**, a large Usenet package is ready soon after the download. rDownloader unpacks a RAR archive
of several parts while the rest is still arriving. This needs `unrar` and enough space for both.

If a part is damaged or missing, the archive is unpacked after the download as usual. More in the
[reference](post-processing-reference#unpacking-while-downloading-in-detail).

## Cleanup

> **The cleanup deletes files, and it is on from the start.** It runs at the levels **+Unpack** and **+Delete**, also for
> packages without an archive.

It deletes these files in the package folder and its subfolders:

- files with the endings `nfo`, `sfv`, `srr`, `url` and `nzb`. You change the list under **Cleanup extensions**. An empty list
  keeps them all. A category can have its own list
- **samples**, which are short previews: files with the word *sample* in their name and smaller than 300 MiB. To keep them,
  switch off **Ignore samples**. This applies to all categories

If the category [sorts series and films](#sorting-series-and-films), `.nfo` files stay, so that they move along with their video.

If **several packages use the same folder**, the cleanup takes only what this package downloaded or unpacked.

Folders that become empty are removed too. If unpacking failed, nothing is deleted. The same applies if the check failed, with two
exceptions: you chose **Post-process anyway**, or you switched off **Post-process only verified packages**. Then the cleanup runs.

<a id="deleting-the-par2-recovery-set"></a>
**Recovery files** (PAR2) can repair a damaged download. They are kept. With **Delete PAR2 files after
unpacking** they are deleted, but only at the level
**+Delete** and only if everything went well.

You find these settings under **Settings → Post-processing → Repair & cleanup**.

## Sorting series and films

rDownloader can move finished episodes and films into tidy folders and rename them.

1. Open the category under **Settings → Storage & rules → Categories**.
2. Switch on **Sort series and films** and write a template for each kind. For a series, for example:
   `{show}/Season {season:00}/{show} - S{season:00}E{episode:00} - {title}`
3. Look at the preview. It shows where some example names would go.
4. Save.

What rDownloader does not recognise stays where it is. Sorting stays inside the folder of the category.

> **If a file of that name is already there, the [collision
> rule](storage-categories-and-rules#name-collisions-and-duplicates) of the package or category decides.** With **Overwrite**, the old file is
> replaced.

All fields, more templates and the exact rules are in the [reference](post-processing-reference#sorting-templates).

## Tidy package names

rDownloader can clean up the names of new packages and so of their folders. For example, `Big Buck Bunny [1080p]` becomes
`Big.Buck.Bunny`. Switch on what you want under **Settings → Post-processing → Package names**:

- **Remove bracket tags**
- **Spaces → dots**
- **Collapse separators**: `Big..Buck_-_Bunny` becomes `Big.Buck.Bunny`
- **Lowercase**

All four are off at first. An example shows the result before you save. A name that you typed yourself is never changed.
A category can have its own choice. More in the [reference](post-processing-reference#package-names-in-detail).

### Regex rules

For special cases you can add up to ten rules that find a text pattern and replace it. The patterns are **regular
expressions**, a short notation for text. They run after the four switches. See the
[reference](post-processing-reference#regex-rules-in-detail).

## Plugin steps

Plugins can add steps of their own. Three come with rDownloader:

- two that check files against an `.md5` or `.sha256` file in the package
- one that replaces spaces in the **file names** with dots

Switch them on under **Settings → Post-processing → Scripts & upload → Plugin steps**. More in the
[reference](post-processing-reference#plugin-steps-in-detail).

<a id="user-scripts"></a>
## Running your own script

1. Put the script into the scripts folder. This is `scripts` beside the database, unless you choose another one under
   **Scripts directory**.
2. On Linux and macOS, make it executable or give it the ending `.sh` or `.py`. On Windows it can be `.bat`, `.cmd`, `.ps1`, `.py`
   or `.exe`.
3. Choose it in a category or with **Edit package**.

The script gets the folder of the package as its first argument. **It also runs if checking or unpacking failed.** The seventh
argument says how it went: `0` means that all is well. A script may take one hour. If it fails, the package still counts as
finished, and you find its output with **Show post-processing**.

<a id="arguments-sabnzbd-compatible-positional"></a>
<a id="environment-variables"></a>
<a id="timeout-output-and-exit-status"></a>
All arguments and variables are in the [reference](post-processing-reference#script-arguments).

### What a script inherits

A script gets only a few variables of the system, such as `PATH` and `HOME`, and no passwords of the service. The full list is
in the [reference](post-processing-reference#what-a-script-inherits).

## Upload

rDownloader can upload every finished package, for example to a cloud drive or a server.

> **With the upload mode Move, the local files of the package are deleted after the upload.** **Copy** keeps your files and is the
> default.
>
> The upload also runs if checking, unpacking or a [plugin step](#plugin-steps) failed. Your local files then stay, also with
> **Move**.

1. Open **Settings → Post-processing → Scripts & upload** and switch on **Upload to rclone remote**.
2. Enter the **Upload target**. There are three kinds:
   - a target of the program [rclone](external-tools), such as `remote:path`
   - a **plugin destination**, for example WebDAV with the bundled plugin. **WebDAV takes files up to 60 MiB.** For
     larger files, use rclone: set your server up there as a WebDAV remote and enter it as `remote:path`
   - an [object storage](object-storage) profile, for example Amazon S3
3. Choose the **Upload mode**.

The whole package is uploaded with its folders. A category can have its own target. If the upload fails, the package counts as
failed.

- **Each package gets its own folder at the destination.** If the name is taken there, it goes into `Name (2)`, and the step says so.
  For this, rclone and object storage must be allowed to list the folders. Otherwise nothing is uploaded.
- **Move only copies** if another package uses the same local folder. The step names that package.

More in the [reference](post-processing-reference#upload-in-detail).

## Malware scan

rDownloader can have every finished package checked by the virus scanner [ClamAV](https://www.clamav.net/). ClamAV is not part
of rDownloader. You need its service `clamd`, on this machine or in your network. For Docker, see
[Docker and NAS](docker-and-nas#scanning-packages-with-clamav).

1. Open **Settings → Post-processing → Malware scan (ClamAV)**.
2. Enter the **clamd address**. Empty means `127.0.0.1:3310`.
3. Click **Test clamd**.
4. Switch on **Scan packages for malware (ClamAV)**.

**If something is found**, the package fails. Plugin steps, script and upload do not run. The files stay where they are, and you
decide what to do with them.

> **If `clamd` does not answer, the package goes on without a scan** and shows a warning. Files larger than 25 MiB are not scanned
> either, unless you raise the limit.

More in the [reference](post-processing-reference#malware-scan-in-detail).

## Related pages

- [Post-processing reference](post-processing-reference)
- [The download queue](download-queue)
- [Storage, categories and rules](storage-categories-and-rules)
- [Usenet and NZB](usenet)
- [Bandwidth and power](bandwidth-and-power)
- [External tools](external-tools)
