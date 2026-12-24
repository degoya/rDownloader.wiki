# Watched folders

rDownloader can watch a folder, also called a hotfolder. If you put a file such as an NZB or a torrent into it,
it is loaded into rDownloader by itself.

## Set up a folder

1. Open **Settings → Hotfolders**.
2. Enter a **Name** and the **Watched folder** with its full path, for example `/config/watch`.
3. Choose the **Import mode**: *Review in LinkGrabber*, or *Enqueue directly* to start NZB and
   torrent files without asking.
4. Click **Create hotfolder**.

Now put a file into the folder. When it has been read, it moves to the folder `processed`. If something is wrong
with it, it moves to `failed`.

![Settings → Hotfolders: the form for a new hotfolder, the poll interval with Save interval, and an NZB drop folder that sends its files to the LinkGrabber for review](images/screenshots/30-settings-hotfolders.png)

## Common uses

- **Your browser's download folder:** save a `.torrent` file, and it is taken in.
- **A folder on the network:** other computers put NZB or torrent files into it.
- **A blackhole folder** for Sonarr, Radarr, Lidarr or Readarr, into which they put files for a download program.
  Usually it is better to [connect them directly](automation-tool-compatibility). They then also
  learn how the download went.

## What is accepted

| File | What it is |
| --- | --- |
| `.nzb` | A Usenet post |
| `.torrent` | A torrent |
| `.dlc`, `.ccf`, `.rsdf` | Containers with links |
| `.rdlinks` | Links exported from rDownloader. An encrypted file does not work, because nobody can enter the passphrase |

**`.txt` files are left alone**, because many people keep notes in such folders. You can drag them into the
LinkGrabber instead.

<a id="modes"></a>

## Configuring one

| Field | What it does |
| --- | --- |
| **Name** | Tells your folders apart |
| **Watched folder** | The full path of the folder |
| **Category** | For everything from this folder. Empty: your rules and the default category decide |
| **Import mode** | *Review in LinkGrabber* is the usual choice. *Enqueue directly* is for NZB and torrent files from sources you trust |
| **Folder for processed files** | Where files go when they have been read. Relative to the watched folder |
| **Folder for rejected files** | Where files go that did not work, unchanged. Relative to the watched folder |
| **Subfolders** | Also watches the folders inside |
| **Enabled** | Switches watching on or off |

> **Links from `.dlc`, `.ccf`, `.rsdf` and `.rdlinks` files always wait in the LinkGrabber**, also with *Enqueue
> directly*. They have to be looked up first. Only an NZB inside a `.rdlinks` file is queued directly.

**Duplicate** copies the settings into the form. Change the path before you save, because each folder can be
watched only once.

The **Poll interval** above the list sets how often all folders are checked: 5 to 3,600 seconds, normally 30.

Changes apply at once, without a restart.

## Behaviour

- **An NZB that cannot be read** appears in the LinkGrabber with the reason. Delete the row before you try the
  file again.
- **A torrent or container that cannot be read** goes to the folder for rejected files, and the log says why.
- One bad file does not stop the others.
- The links in a container may lead into your home network, because you put the file there yourself. A link to the
  machine rDownloader runs on is marked in the LinkGrabber and not requested.
- If you deleted an NZB from the history, you can put the same file in again.
- Your [routing rules](storage-categories-and-rules) apply. *hotfolder* is a source of its own there.
- Symbolic links in the folder are skipped. They cannot lead out of the allowed folders either.
- On this computer, the watched folder must not be, contain or lie inside one of rDownloader's own folders for
  data, scripts, vendor programs, tools or plugins (`hotfolder.protected_directory`).

## Related pages

- [Storage, categories and rules](storage-categories-and-rules)
- [The LinkGrabber](linkgrabber)
- [Usenet and NZB](usenet)
- [BitTorrent](torrents)
- [Automation tool compatibility](automation-tool-compatibility)
