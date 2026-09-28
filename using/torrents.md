# BitTorrent

rDownloader embeds a BitTorrent engine (`librqbit`) — no external client is needed. Magnets and
`.torrent` files go through the same LinkGrabber review as everything else and end up on the same
queue.

Settings live on their own page, **Settings → BitTorrent**; per-torrent controls are in the
torrent's detail view, which has tabs for **files**, **trackers**, **peers** and **seeding**.

> **Sharing data with other peers is off by default**, at the engine. A new installation uploads
> nothing — not even while a torrent is still downloading. Downloading without ever uploading is
> unfair to the swarm and gets clients banned from some private trackers, which is why the switch
> says so rather than being flipped for you. Category and per-torrent overrides cannot re-enable
> sharing that is globally off.

![Settings → BitTorrent: the switches for sharing and seeding, both off, the network interface and kill switch, peer transports, listen port and upload limit](images/screenshots/38-settings-torrent.png)

## Adding a torrent

- Paste a **magnet link** — into the Downloads input for a direct add, or into the LinkGrabber for
  review. A magnet resolves its metadata on demand, without starting a transfer, and is then
  reviewed exactly like an uploaded file.
- Upload or drop a **`.torrent` file** — limit **16 MiB**. Metadata is validated before queueing.
- Drop `.torrent` files into a [watched folder](hotfolders), in review or direct-queue mode.
- Paste an ordinary link that turns out to serve a `.torrent`: the online check recognises it
  and names it after the torrent itself — see
  [Recognising what a file really is](linkgrabber#recognising-what-a-file-really-is).

The complete file tree, the name and the total size appear in the LinkGrabber before you commit
to anything.

Each torrent gets its own package directory.

## Choosing files

The file tree offers folder **tri-state selection**: individual files and whole folders can be
excluded, and the selected total size updates as you choose. The selection is stored on the link,
carried into the queue and applied to the engine, so deselected files are neither requested nor
preallocated.

You can still change the selection on a **running** torrent; it takes effect immediately.

### Priorities and exclusion patterns

Each file has a priority tier: **high**, **normal**, **low** or **skip**. On top of that,
comma-separated **exclusion patterns** apply — `*.nfo`, `extras/*`, `**/sample.mkv`. Saving them
answers with the resolved tree, marking each dropped file with *Excluded by the pattern …*, so you
see what a pattern did the moment you set it. Clearing the field is the undo.

When selection, patterns and priority disagree, the rules are deterministic:

- An explicit per-file decision beats every pattern.
- Patterns only touch files you never decided yourself.
- `skip` is equivalent to deselecting.
- A pattern-excluded file **keeps its priority**, so re-including it restores the previous state.

## Trackers

The tracker tab lists the torrent's trackers in BEP 12 tiers. You can view, add, remove and
reorder them, force a fresh announce (rate limited to once a minute), and refresh scrape counters
over HTTP (BEP 48) or UDP (BEP 15).

Counters carry the time they were fetched and are marked **stale** after fifteen minutes rather
than being presented as current.

## Peers and statistics

Live per torrent, pushed over the event stream: share ratio, uploaded bytes, transfer rates,
connected peers and piece progress. Pulled while the detail view is open: a paginated peer list
and bucketed piece availability.

Values from a torrent that has left the session are marked as **not live** instead of being shown
as current measurements.

## Seeding

Seeding sits inside the global data-sharing switch — with sharing off, nothing seeds.

The policy inherits **global settings → category → torrent**, and each of the three values —
enabled, target ratio, seed time — inherits independently. The effective value and the level it
came from are shown per torrent, and either override can be set or cleared on its own.

Defaults: seeding **disabled**; target ratio **1.0** once seeding is enabled; upload limit
**unlimited**.

Seeding also follows the general [upload limit](bandwidth-and-power#uploads): the stricter of that
limit and the torrent upload limit applies.

Seed time is persisted, so it keeps counting across service restarts instead of resetting, and
ongoing seeding resumes after a restart.

## Network and privacy

| Control | What it does |
| --- | --- |
| **Interface binding** | Binds all torrent sockets to one network interface (Linux and macOS) |
| **Kill switch** | Pauses every torrent within ten seconds of that interface disappearing, and resumes them when it returns |
| **IP blocklist** | Loaded from an `http(s)` URL |
| **Peer transports** | TCP, uTP, or both |
| **Peer limit** | Per torrent |
| **Upload / download limits** | Global, on top of the queue's speed limit |
| **SOCKS5 peer proxy** | Routes outgoing peer connections through an existing proxy profile |
| **Listen port** | Random by default; configurable |
| **UPnP** | Port forwarding for the listen port, with a separate announced port for routers that map to a different external one |

Interface binding plus the kill switch is the combination that makes a VPN tunnel safe.

**The SOCKS5 proxy covers peer connections only** — tracker and metadata traffic is not routed
through it, and the setting says so.

A failed UPnP mapping never blocks outgoing downloads.

Changes to port, interface, proxy, blocklist and transport rebuild the engine session on save
rather than waiting for a restart. A failed rebuild keeps the previous session running.

## Removing a torrent

Removing a torrent download also takes the torrent out of the engine's session, so it is not
restored at the next start. This holds for **every** way a download leaves the queue:
the single delete, the list's bulk removal, deleting one or several packages, clearing the list,
auto-removal of finished packages, the SABnzbd- and qBittorrent-compatible APIs and the MCP
server. It also works after a restart, when the engine has not run the torrent since — the
torrent is found by the info hash stored with the download.

At start, before the engine loads its saved session, every torrent in it that no queue entry
claims is dropped, **without** its folder and files being created first.

Removing never deletes what a download already wrote — a torrent writes straight into its package
folder, so its files stay, as they do for every other kind of download.

## Housekeeping

Stored `.torrent` metadata can be deleted automatically after completion.

## What the embedded engine cannot do

`GET /api/v1/torrents/capabilities` reports what the engine actually supports, so the interface
disables what it cannot do and the API rejects it with a stable error code — instead of accepting
an option and quietly ignoring it.

Known limitations, all reported through that endpoint:

- **File priorities are emulated** by opening one tier at a time rather than being native, so
  files within a tier still download concurrently.
- **Not available:** sequential download, first/last-piece prioritisation, protocol encryption
  (MSE/PE), separate proxies per traffic class, NAT-PMP and PCP.
- **BEP 19 web seeds** are parsed and displayed but never fetched.

## Handing a magnet to a provider account instead

A magnet or a `.torrent` does not have to be fetched by the engine on this machine. Where a
provider account takes torrents — Real-Debrid, TorBox, Premiumize.me, Put.io, Offcloud (magnets
only) and Seedr — it can be handed to it and the finished files collected afterwards. That work
has its own view, **Remote jobs** in the sidebar: it is not a download but a job running at
somebody else's service, with its own stage and its own progress. Real-Debrid asks which files
you want; the others fetch everything and you pick in the LinkGrabber. What the provider finished with arrives in the LinkGrabber as
one batch and is checked, reviewed and routed like any pasted list.

See [Remote jobs](remote-jobs).

## Switching BitTorrent off

**Settings → Services → BitTorrent**. Matching links are then refused at intake and anything already
queued moves to *Blocked* with that reason; switching it back on returns them to the queue.

## Related pages

- [The LinkGrabber](linkgrabber)
- [The download queue](download-queue)
- [Watched folders](hotfolders)
- [Automation tool compatibility](automation-tool-compatibility) — the
  qBittorrent-compatible API for Sonarr and Radarr
- [Remote jobs](remote-jobs) — a magnet fetched at a provider instead of here
- [Bandwidth and power](bandwidth-and-power)
