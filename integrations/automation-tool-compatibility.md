# Automation tool compatibility

Sonarr, Radarr, Lidarr, Readarr and similar tools can use rDownloader as their download client. No plugin
is needed. rDownloader answers them in a language they already know:

- as **SABnzbd** for Usenet
- as **qBittorrent** for torrents
- as **aria2** for front ends such as AriaNg, browser extensions and Android apps

Each of these adapters shows **only its own kind**: SABnzbd the Usenet packages, qBittorrent the torrents. If a
tool uses the same category for both, it still sees each job only once.

## Setting it up

1. **Create an API token** under **Settings → Clients & API → API & MCP** with the areas
   **Read**, **Add links** and **Control the queue** (`api:read`, `api:intake`, `api:queue`). These
   three do not reach settings, stored credentials or administration. A token that can only read does
   **not** work. The token list shows when the token was last used, and the audit log records its use.
2. **Add a download client** in your automation tool:
   - **SABnzbd**: host and port of rDownloader, no URL base (or `sabnzbd` if the tool insists on
     one), and the token as the **API key**.
   - **qBittorrent**: host and port, **any** username, and the token as the **password**.
   - **aria2**: switch it on first, see [The aria2 adapter](#the-aria2-adapter).
3. **Create the category your tool uses**, for example `tv-sonarr` or `movies-radarr`, under
   **Settings → Storage & rules → Categories**, with exactly that name.

> **Do not skip step 3.** The tool cannot create the category itself: rDownloader accepts the request, but
> nothing happens. Without the category, the tool does not find what it queued. Where the files go is
> decided by the category and the [routing rules](storage-categories-and-rules).

Several tools can use the adapters at the same time.

## The aria2 adapter

It is **off by default**. Switch it on under **Settings → Clients & API → API & MCP**, card
*aria2-compatible clients*, with **Answer aria2 JSON-RPC**; while it is off, the path `/jsonrpc`
does not exist (`404`). The card shows the RPC address to copy (**Copy RPC address**).

Setting up **AriaNg** (or another aria2 front end):

1. Create an API token as in [Setting it up](#setting-it-up).
2. In AriaNg's *AriaNg Settings → RPC*, enter the RPC address
   `http(s)://<host>:<port>/jsonrpc` with the **HTTP** protocol and the **POST** method. The port is
   `8710`, or the one of your reverse proxy.
3. Paste the token as the **secret token**. `Unauthorized` means that the token is wrong, was revoked or
   lacks an area.

All supported calls are under [aria2 calls](#aria2-calls).

## Deliberate departures

- **Finished files are never deleted by a tool** (`del_files=1`, `deleteFiles=true`). Its request stops the
  download and removes incomplete files. Delete finished files in rDownloader.
- **A tool cannot make rDownloader fetch an address** (`addurl`, and `urls` that are not magnets). Otherwise
  an API key could reach everything in the network of this machine. The tools upload the file instead,
  which all of them can do.
- **A tool cannot create categories.** The request is accepted, but nothing happens.
- The adapters are not in the OpenAPI document.

## Which applications work

| Application | Usenet (SABnzbd) | Torrents (qBittorrent) |
| --- | --- | --- |
| Sonarr | Contract-verified | Contract-verified |
| Radarr | Contract-verified | Contract-verified |
| Lidarr | Contract-verified | Contract-verified |
| Readarr | Contract-verified | Contract-verified |
| Prowlarr | Not applicable | Not applicable |

> **"Contract-verified" does not mean "tested with that application".** The automatic tests repeat the calls
> these four tools make: test the connection, read the configuration, add a release, follow it, inspect it
> and remove it. They were not run with the real applications.

<a id="known-limits-you-would-meet-first"></a>
## Known limits

- **No remaining time and no speed.** SABnzbd's `timeleft` and `eta` read `0:00:00` and `unknown`,
  qBittorrent's `dlspeed` is zero and its `eta` is `8640000` ("infinite"). The tools only display these.
- **Categories are matched by name.** A Usenet job without a category is reported as `*`. The `category`
  filter of qBittorrent works.
- **A package that is [not unpacked](post-processing#not-unpacked) looks busy.** SABnzbd clients see `Extracting`,
  qBittorrent clients `checkingUP`. So the tool neither imports it nor blocks the release. Install the unpack program and
  unpack the package again.
- **Seed ratio and upload are zero** in the qBittorrent adapter, except for your own seeding goals. The
  real figures are in rDownloader.

## The SABnzbd adapter

The addresses are `/api` and `/sabnzbd/api`. The token goes in the query as `apikey=` or in the header
`X-Api-Key`.

An error is answered with **`HTTP 200` and `{"status": false, "error": …}`**, as SABnzbd does.

| Mode | Status | Notes |
| --- | --- | --- |
| `version` | Supported | Reports a SABnzbd version whose API this subset matches |
| `auth` | Supported | Always `apikey` |
| `get_config` | Supported | `complete_dir` and the category list only |
| `get_cats` | Supported | `*` plus the configured categories |
| `fullstatus`, `status` | Supported | Reachability probe |
| `queue` | Supported | Usenet packages that have not reached an end state; a job with nothing left to start shows `Paused` |
| `queue&name=delete` | Supported | Single id or `value=all`; cancels and cleans up part files. The id of a torrent answers `nzo_id not found` |
| `queue&name=pause`, `name=resume` | Supported | Applies to every download of the Usenet package |
| `pause`, `resume` | Supported | Every Usenet package not finished; torrents and links are left alone |
| `history` | Supported | Completed and failed Usenet packages with `storage`, also from the [download history](download-history) |
| `history&name=delete` | Supported | Ids separated by commas, or `all`. The download history of rDownloader keeps the entry |
| `addfile` | Supported | An NZB in the part `nzbfile`, `file` or `name`. Queued at once, without review. `priority`: `-2` paused, `-1` low, `1` and `2` high |
| `addurl` | **Refused** | See [Deliberate departures](#deliberate-departures) |
| `addlocalfile` | **Refused** | Answered like `addurl`; the message points at `mode=addfile` |
| `del_files=1` | **Ignored** | See [Deliberate departures](#deliberate-departures) |
| Everything else | Reports failure | `{"status": false, "error": "not implemented: …"}` |

## The qBittorrent adapter

The address is `/api/v2`. `POST /api/v2/auth/login` answers `Ok.` or `Fails.` and sets a `SID` cookie. **The
cookie is not the API token**, and it ends when rDownloader restarts. A call without a valid cookie gets
`403`, and the tool signs in again.

| Endpoint | Status | Notes |
| --- | --- | --- |
| `auth/login`, `auth/logout` | Supported | Username ignored; password is the API token |
| `app/version`, `app/webapiVersion` | Supported | |
| `app/preferences` | Supported | `save_path`, plus fixed values for the temp-path, subfolder, preallocation, queueing, DHT, PeX, LSD and listen-port fields |
| `torrents/info` | Supported | Filters: `category`, `filter=completed\|downloading`. `save_path` is the folder that holds the content, as Sonarr and Radarr expect |
| `torrents/properties` | Supported | `save_path` as in `torrents/info` |
| `torrents/files` | Supported | The same files as in the web interface |
| `torrents/filePrio` | Partial | Priority `0` deselects, anything else selects |
| `torrents/add` | Supported | Magnets and `.torrent` files, queued at once. `paused` or `stopped` adds them paused. If one link is refused, none is queued |
| `torrents/delete` | Supported | `deleteFiles=true` does not delete finished files |
| `torrents/pause`, `stop` | Supported | Fails if nothing could be changed. If only some could, it reports success and logs the rest |
| `torrents/resume`, `start` | Supported | Same |
| `torrents/categories` | Supported | The configured categories |
| `torrents/createCategory`, `setCategory` | Accepted, no effect | Categories are configured in rDownloader |
| `torrents/setShareLimits` | Supported | Sets the seeding goals of the torrent. `-1`: the global setting, `-2`: no limit |
| Everything else | `404` | |

A torrent is named by its **info hash**. A magnet appears at once if its `xt=urn:btih:` contains the hash as
40 hex characters. With base32 or `btmh` (version 2), it appears once its data has arrived.

## aria2 calls

| Method | Status | Notes |
| --- | --- | --- |
| `aria2.addUri` | Supported | HTTP(S) and magnet links. **Only the first address** of a call is used. `out` names the file, `pause` adds it paused. **`dir` is ignored** |
| `aria2.tellStatus` | Supported | |
| `aria2.tellActive` | Supported | Running, post-processing and seeding downloads |
| `aria2.tellWaiting` | Supported | Queued, waiting, blocked and paused |
| `aria2.tellStopped` | Supported | Completed, failed and cancelled |
| `aria2.pause`, `forcePause`, `aria2.unpause` | Supported | |
| `aria2.remove`, `forceRemove` | Supported | The download leaves the list with its part data; a finished file stays |
| `aria2.removeDownloadResult` | Supported | Removes a completed, failed or cancelled download from the list. The finished file stays. For others, use `remove` |
| `aria2.purgeDownloadResult` | Supported | Every download of the stopped list leaves it; one that cannot be removed is reported |
| `aria2.getFiles`, `aria2.getUris` | Supported | The download's one file and its link |
| `aria2.getPeers`, `aria2.getServers` | Supported | Always an empty list |
| `aria2.getOption` | Supported | `dir` and `out`: where the download lands and under which name |
| `aria2.getGlobalOption` | Supported | Download folder, simultaneous downloads, connections per host, chunks per file and speed limits of rDownloader |
| `aria2.changeOption`, `aria2.changeGlobalOption` | Accepted, no effect | Change the settings in rDownloader |
| `aria2.saveSession` | Accepted, no effect | Every change is stored the moment it is made |
| `aria2.getGlobalStat`, `aria2.getVersion` | Supported | The version reported is aria2 1.37.0 |
| `system.listMethods`, `system.multicall` | Supported | `listMethods` needs the secret too |
| Everything else | Refused | JSON-RPC's `Method not found` (`-32601`) |

- One request may contain up to **100 calls**, counting each call in a batch or a `system.multicall`. A longer
  one is refused as a whole (`-32600`).
- Each download has a 16-digit GID that survives a restart.
- Not available: WebSocket and its notifications, `addTorrent` and `addMetalink`. Upload figures are always
  zero.

## Related pages

- [REST API](rest-api): rDownloader's own API
- [Storage, categories and rules](storage-categories-and-rules): creating the category
- [Watched folders](hotfolders): for tools that drop files into a folder ("blackhole")
- [Usenet and NZB](usenet) · [BitTorrent](torrents)
