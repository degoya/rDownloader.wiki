# BitTorrent

With BitTorrent you load a file from other people's computers, called peers. rDownloader can do this itself.
You need no other program.

> **You decide whether you share.** With BitTorrent, people usually pass on what they load. In rDownloader
> this is **off by default**: nothing is uploaded, not even while a torrent is still loading. Loading without
> sharing is unfair to the others, and some private trackers ban you for it. Switch it on under **Settings →
> BitTorrent → Share data with other peers**. While it is off, no category and no single torrent can share.

> **Other people can see your IP address**, the address of your internet connection. If you use a VPN, first
> read [Using a VPN](#using-a-vpn).

<a id="adding-a-torrent"></a>

## Download a torrent

1. Copy a magnet link, or save the `.torrent` file.
2. Paste the link into the [LinkGrabber](linkgrabber), or drop the file anywhere in the app.
3. Untick the files you do not want.
4. Queue it.

A magnet link is an address that names a torrent. rDownloader first has to fetch the list of files from other
peers. Nothing else is loaded for that.

Each torrent gets its own folder. For a torrent with one file, the folder has the name of the file without the
ending.

### Other ways to add one

- **Direct job** in Downloads starts a magnet link without review.
- A [watched folder](hotfolders) takes `.torrent` files, with or without review.
- An ordinary link that turns out to be a torrent is
  [recognised by itself](linkgrabber#recognising-what-a-file-really-is). It is fetched with your sign-in for
  that site and through your proxy.
- A provider such as Real-Debrid or TorBox can [load it for you](#handing-a-magnet-to-a-provider-account-instead).

A `.torrent` file may have up to **16 MiB**. You can stop a magnet link that is still looking for its files at
any time.

## Choosing files

Tick or untick single files or whole folders. The total size changes with it. Files you leave out are not
loaded and take no space. You can also change this while the torrent is running.

### Priorities and exclusion patterns

Each file has a priority: **High**, **Normal**, **Low** or **Skip**. **Skip** is the same as unticking.

**Exclusion patterns** leave out files by name. Separate them with commas, for example `*.nfo`, `extras/*` or
`**/sample.mkv`. Such a file is marked *Excluded by the pattern …*. Empty the field to undo it. The file then
has its old priority again.

What you decide for a single file always wins over a pattern.

<a id="seeding"></a>

## Sharing after the download

Sharing a finished torrent is called seeding. There are two switches under **Settings → BitTorrent**. Both are off
by default.

- With only **Share data with other peers**, you upload while a torrent is loading. When it is finished, that
  ends.
- With **Seed finished torrents** as well, you go on uploading after the download.

Seeding ends as soon as the **first** of the two limits below is reached. **With a ratio of `0` and an empty time
neither limit ends it.** The number of [active seeds](#how-many-run-at-once) still can. To end it yourself, choose **Stop seeding** in the torrent's menu. The files stay.

| Setting | Default | What it does |
| --- | --- | --- |
| **Seed ratio limit** | 1.0 | Stops when you have uploaded this many times what you loaded. `0` means no stop |
| **Seed time limit** | Empty | Stops after this many minutes. Empty means no limit |
| **Upload limit** | Empty | For all torrents together. The general [upload limit](bandwidth-and-power#uploads) applies too, and the stricter one wins |

A download limit for all torrents together has no field in the settings. You can set it through the
[REST API](rest-api) as `torrent_download_limit_bytes_per_second`.

You can set seeding, ratio and time differently for a category or a single torrent, each on its own. The
**Seeding** tab of a torrent shows the value in force and where it comes from.

Seeding continues after a restart, and the time counts on.

## How many run at once

Under **Settings → BitTorrent**:

- **Active torrent downloads**: how many load at the same time, 1 to 32, normally 4. The others wait. The
  general limit of the download list applies too.
- **Active seeds**: how many share at the same time. Empty means no limit. If there are more, the ones that
  have shared longest stop first. A torrent whose data is being checked counts, but is never stopped by this.

<a id="network-and-privacy"></a>

## Using a VPN

A VPN sends your traffic through another computer, so that others see its address and not yours. If the VPN
stops, torrents could go on over your normal connection. Two settings under **Settings → BitTorrent** prevent
this. **Use both together:**

1. **Bind to network interface**: choose the connection of your VPN. Torrents then use only this one. This
   works on Linux and macOS.
2. **Stop when the interface disappears**: this is the kill switch. If the VPN connection is gone, all
   torrents are paused within ten seconds. When it returns, exactly those continue. A torrent you stopped
   yourself stays stopped.

> **On Windows these two settings do not exist.** rDownloader cannot protect you there if the VPN stops.

While the kill switch holds your torrents, **Downloads** shows a warning with the name of the missing
connection. It goes away by itself. rDownloader keeps checking: a torrent that still loads is paused again,
and one that cannot be paused is named in the log.

> **A SOCKS5 proxy is not a replacement for a VPN.** The setting **SOCKS5 proxy for peer connections** covers
> only the connections you open to peers. Trackers and the file list of magnet links are still asked
> directly, and peers that connect to you arrive directly too.

## Other network settings

These are under **Settings → BitTorrent** as well. Changes apply when you save, without a restart. If one
cannot be applied, the previous settings stay in use and you see the reason.

| Setting | What it does |
| --- | --- |
| **Listen port** | The door for peers that want to connect to you. Empty means a random port |
| **Forward the listen port (UPnP)** | Asks your router to let these peers through |
| **Announced port** | Only if your router uses a different port on the outside |
| **Peer transports** | TCP, uTP or both. These are two ways to send data. Leave it on both unless your network blocks one of them |
| **Peers per torrent** | The most connections for one torrent |
| **IP blocklist URL** | The address of a list of IP addresses you do not want to connect to |
| **Show full peer addresses** | Off by default, because an address is personal data of somebody else |

If UPnP fails, downloads still work. NAT-PMP and PCP, two other ways to ask a router, are not supported.

On a system without CA certificates, for example a very small container, UPnP is skipped and the port test
tells you. Install the certificates: the torrent engine itself needs them to start.

### Testing the port

**Test port** checks with your saved settings whether peers can reach you. It asks no outside service.

| Result | What it means |
| --- | --- |
| *Reachable* | A peer has already connected to you. Everything is fine |
| *Listening* | The port is open here, but nobody has connected yet. Check the router or UPnP, and test again while a torrent runs |
| *Not listening* | rDownloader does not accept peers right now |
| *Could not be started* | The torrent engine did not start. The reason follows |
| *Another program holds port …* | Choose another port or close that program |

You also see how many torrents run and how many peers have connected to you.

**A port that another program uses is not shared.** You see the message when you save, in the port test and on
the status card. Your settings are saved, but not used: torrents go on with the previous ones, or do not start
at all after a restart. Choose another port or close the other program.

### Network status

![Settings → BitTorrent: the network status card with the bound interface, kill switch and peer proxy, then sharing with other peers switched off, the empty upload limit in MiB/s and seeding switched off](images/screenshots/38-settings-torrent.png)

The card at the top of **Settings → BitTorrent** shows the current state. The button on it reads it again.

- **Bound interface**: *present* or *missing*.
- **Kill switch**: *Off*, *Armed* (ready) or *Engaged* (every torrent is paused).
- The last change could not be applied. The previous settings are still in use.
- The peer proxy cannot be used. Without it, torrents do not start.
- **Port in use**: another program has the port.

<a id="peers-and-statistics"></a>

## Looking at a running torrent

Open a torrent to see its tabs: **Files**, **Trackers**, **Peers** and **Seeding**. You see the ratio, the
uploaded amount, the speeds, the peers and which pieces are there. If the torrent is not running, the values
are the last known ones and are marked.

### Trackers

A tracker is a server that tells peers about each other. In the **Trackers** tab you can add, remove and
reorder them as soon as the file list is known.

**Your list replaces the one in the torrent.** A tracker you remove is not asked again, also not after a
restart. Running and seeding torrents take the change over within moments, a paused one when you resume it.

- **Reannounce** asks the trackers for peers now. Use this if no peers are found. It works once a minute.
- **Scrape** updates the numbers of seeders and leechers, the people who have the whole file and those still
  loading it. Use this to see whether anybody still shares the torrent. After 30 seconds it ends, and a tracker without an
  answer keeps its old numbers. Numbers older than 15 minutes are marked **Stale**.

### Trackers on your own network

A torrent could name an address on your computer or in your home network. Such trackers are **not asked** and
are marked **Blocked**. The others work as usual. This also applies to trackers you add by hand.

If you run a tracker of your own, switch on **Settings → BitTorrent → Allow trackers on your own network**.
Torrents then ask it by themselves.

## Checking a torrent again

**Recheck** in a torrent's menu compares its data with the torrent, for example after you replaced files. You
see **Checking data…** with a percentage, and then the result. Damaged pieces are loaded again.

A seeding torrent keeps seeding meanwhile. A running one stops shortly and goes on. Any other one is checked
when it starts next. While data is missing, no ratio or time limit ends the seeding. Only **Stop seeding**
does.

While a torrent's files are being moved, it cannot be checked. Try again when the move is finished.

## Changing where a torrent lives

**Change location…** moves a seeding or paused torrent and its folder to another place. You do not have to add
it again.

1. Choose a **Storage root** and, if you like, a **Folder inside it**.
2. Click **Move**.

The package keeps a folder with its own name there. During the move it does not share. Afterwards the data is
checked once and sharing goes on.

- To another disk, files are copied and compared. The originals are deleted only after that.
- rDownloader checks first whether there is enough space, including the reserve of the storage root.
- If the move fails, everything stays where it was and you see the reason. If rDownloader stops in the middle,
  it finishes the move or takes it back at the next start.
- If a drive is missing after an interrupted move, the torrent keeps seeding where its files are complete. If its
  files are on the missing drive, it waits. rDownloader cleans up when the drive is back; for a paused torrent, when
  you resume it or at the next start. Until then you cannot move the torrent again. On Windows this works for drives
  with a letter and for network shares, not for a drive mounted in a folder.
- The move is refused if the package holds other downloads too, or if the folder already exists there.
- The new folder must not lie inside the torrent's own folder, or around it.
- While a torrent is being checked or added, it cannot be moved. Try again shortly.

## Removing a torrent

If you remove a torrent, by any way, it stops and does not come back at the next start. **The files stay on
your disk.**

They are deleted only if you delete the package and tick **Also delete finished files from disk**. See
[Housekeeping](download-queue#housekeeping). This also deletes a torrent that is still seeding. Only files on
the torrent's list inside the package folder are deleted, and folders that become empty.

### Housekeeping

rDownloader keeps the `.torrent` file after the download. To delete it automatically, switch off **Settings →
System → Logs & retention → Keep import history**. The same switch controls the
[NZB history](usenet#nzb-history).

## What the embedded engine cannot do

- **Load in order**, or the first and last piece first. The order is fixed: files by name, for each file the
  first and last piece, then from front to back.
- **Exact priorities.** rDownloader loads all files with one priority before it starts the next. Files with
  the same priority load together.
- **A speed limit for one torrent.** A package with a torrent cannot have [its own
  limit](bandwidth-and-power#a-limit-for-one-package). The limits for all torrents apply.
- **Web seeds.** They are shown, but not used.
- **Protocol encryption**, and separate proxies for trackers and peers.

For programs, `GET /api/v1/torrents/capabilities` lists what is supported.

## Handing a magnet to a provider account instead

Real-Debrid, TorBox, Premiumize.me, Put.io, Seedr and Offcloud can load a torrent for you. Offcloud only takes
magnet links. The finished files then come into the LinkGrabber as ordinary links. See
[Remote jobs](remote-jobs).

## Switching BitTorrent off

Switch off **Settings → Services → BitTorrent**. New links are then refused, and queued torrents move to
*Blocked*. When you switch it on again, they return to the queue. See
[Switching whole services off](download-queue#switching-whole-services-off).

## Related pages

- [The LinkGrabber](linkgrabber)
- [The download queue](download-queue)
- [Watched folders](hotfolders)
- [Remote jobs](remote-jobs)
- [Bandwidth and power](bandwidth-and-power)
- [Automation tool compatibility](automation-tool-compatibility), if Sonarr or Radarr should
  hand over torrents
