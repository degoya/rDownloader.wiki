# Automation tool compatibility

Sonarr, Radarr, Lidarr, Readarr and similar tools talk to download clients they already know.
rDownloader answers as **SABnzbd** for Usenet and as **qBittorrent** for torrents, so it can be
used as their download client without a plugin on either side.

Both adapters are translations at the edge: they reuse the native handlers, validation and removal
logic underneath, and **neither can reach anything the native API does not already expose**.

## Setting it up

1. **Create an API token** under **Settings → API & MCP**. It carries the `api:*` scope.
   A read-only token does **not** work — these adapters add and delete.
2. **Add a download client** in your automation tool:
   - **SABnzbd** — host and port of rDownloader, no URL base (or `sabnzbd` if the tool insists on
     one), and the token as the **API key**.
   - **qBittorrent** — host and port, **any** username, and the token as the **password**.
3. **Create the category your tool uses** — `tv-sonarr`, `movies-radarr` — under
   **Settings → Storage & rules**, with exactly that name.

> Step 3 matters more than it looks. The tool asks rDownloader to create its category on every
> connect, and that request is accepted without effect — categories are configured here, and
> [routing rules](storage-categories-and-rules) decide the destination. So the category
> has to exist on this side for the tool's own queue filter to find what it queued.

Both adapters can be used at the same time, from different tools, against one installation.

## The SABnzbd adapter

Served at `/api` and `/sabnzbd/api`, kept strictly apart from the native `/api/v1`. Authenticated
with `apikey=` in the query or an `X-Api-Key` header.

Failures answer **`HTTP 200` with `{"status": false, "error": …}`** — SABnzbd's own convention.
Such clients read the body and treat a non-200 as the server being down.

| Mode | Status | Notes |
| --- | --- | --- |
| `version` | Supported | Reports a SABnzbd version whose API this subset matches |
| `auth` | Supported | Always `apikey` |
| `get_config` | Supported | `complete_dir` and the category list only |
| `get_cats` | Supported | `*` plus the configured categories |
| `fullstatus`, `status` | Supported | Reachability probe |
| `queue` | Supported | Packages that have not reached an end state |
| `queue&name=delete` | Supported | Single id or `value=all`; cancels and cleans up part files |
| `queue&name=pause`, `name=resume` | Supported | Applies to every download of the package |
| `pause`, `resume` | Supported | Everything not finished |
| `history` | Supported | Completed and failed packages, with `storage` |
| `history&name=delete` | Supported | Comma-separated ids or `all` |
| `addfile` | Supported | Multipart NZB; queued immediately, not held for review |
| `addurl` | **Refused** | See *Deliberate departures* |
| `addlocalfile` | **Refused** | Answered like `addurl`; the message points at `mode=addfile` |
| `del_files=1` | **Ignored** | See *Deliberate departures* |
| Everything else | Reports failure | `{"status": false, "error": "not implemented: …"}` |

## The qBittorrent adapter

Served at `/api/v2`, following qBittorrent's Web API v2. `POST /api/v2/auth/login` answers `Ok.`
or `Fails.` and sets a `SID` cookie.

**The cookie is an opaque session value, not the API token.** It used to *be* the credential, set
for the whole origin, so anything else served from the same address could read a full API token.
Clients are unaffected in what they send; what changed is that signing in no longer puts a
reusable credential into a cookie, and that **a session ends with a restart** — which is what
qBittorrent itself does. An unauthenticated call answers `403`, which clients read as "log in
again".

| Endpoint | Status | Notes |
| --- | --- | --- |
| `auth/login`, `auth/logout` | Supported | Username ignored; password is the API token |
| `app/version`, `app/webapiVersion` | Supported | |
| `app/preferences` | Supported | `save_path`, plus fixed values for the temp-path, subfolder, preallocation, queueing, DHT, PeX, LSD and listen-port fields |
| `torrents/info` | Supported | `category` and `filter=completed\|downloading` narrowing; the category is reported and matched the way qBittorrent does it |
| `torrents/properties` | Supported | |
| `torrents/files` | Supported | Resolved through the same evaluator as the interface |
| `torrents/filePrio` | Partial | Priority `0` deselects, anything else selects |
| `torrents/add` | Supported | `.torrent` upload and magnets; queued immediately |
| `torrents/delete` | Supported | `deleteFiles=true` does not delete finished files |
| `torrents/pause`, `stop` | Supported | A call that matched torrents and changed none of them reports failure, so the client comes back to it instead of marking the item handled. A partial application reports success and logs the rest |
| `torrents/resume`, `start` | Supported | Same |
| `torrents/categories` | Supported | The configured categories |
| `torrents/createCategory`, `setCategory` | Accepted, no effect | Categories are configured in rDownloader |
| `torrents/setShareLimits` | Supported | Mapped onto the per-torrent seeding override; `-1` means "use the global setting", `-2` means "no limit" |
| Everything else | `404` | |

Torrents are addressed by their real BitTorrent **info hash**, read from the stored metadata. A
magnet whose metadata has not resolved yet is listed under the hash from its `xt=urn:btih:`
parameter, so a torrent is findable the moment it is added rather than minutes later.

Only the 40-character v1 hex form is used. A base32 or v2 `btmh` magnet is not listed until real
metadata arrives — a converted-by-guesswork hash would never match what the client is waiting for.

## Deliberate departures

- **`addurl` and non-magnet `urls` are refused.** Fetching a URL chosen by the caller would turn
  an API key into a way to reach whatever the machine running the service can reach. Clients fall
  back to uploading the file, which all of them support.
- **`del_files=1` / `deleteFiles=true` do not delete finished files.** The native removal path
  already cancels transfers and clears part files. Deleting completed data a client may have just
  imported stays a deliberate action inside the application.
- **Categories are not created by a client.** Clients create their category on every connect and
  treat a refusal as a broken server, so the call is acknowledged without effect.
- **Neither adapter appears in the OpenAPI document.** The contracts belong to SABnzbd and
  qBittorrent; publishing them as rDownloader's own would make promises on somebody else's behalf.

## Which applications work

| Application | Usenet (SABnzbd) | Torrents (qBittorrent) |
| --- | --- | --- |
| Sonarr | Contract-verified | Contract-verified |
| Radarr | Contract-verified | Contract-verified |
| Lidarr | Contract-verified | Contract-verified |
| Readarr | Contract-verified | Contract-verified |
| Prowlarr | Not applicable | Not applicable |

> **"Contract-verified" is not "tested against that application."** These four use the same
> download-client implementations, and the test suite replays the call sequence they issue — test
> connection, read configuration, add a release, poll for it, inspect it, remove it — asserting on
> the fields each step depends on. That proves the contract holds end to end. It does not prove
> that a particular version of Sonarr is satisfied, because no such instance runs in the suite.
> Verification against real instances is still open.

## Known limits you would meet first

- **Progress reporting is a snapshot.** SABnzbd's `timeleft` and `eta` are `0:00:00` and
  `unknown`; qBittorrent's `dlspeed` is zero and its `eta` is `8640000` — qBittorrent's own value
  for "infinite". A queue-wide estimate cannot be derived from one poll. Clients display these but
  do not act on them.
- **The SABnzbd adapter reports `cat` as `*`.** The qBittorrent adapter does report the real
  category and honours the `category` filter.
- **Seed ratio and upload counters are zero** on the qBittorrent side outside the seeding
  override. The native API is where torrent statistics live.

## Related pages

- [REST API](rest-api) — the native API these sit beside
- [Storage, categories and rules](storage-categories-and-rules) — creating the category
- [Watched folders](hotfolders) — the blackhole alternative
- [Usenet and NZB](usenet) · [BitTorrent](torrents)

**Reference in the repository:**
[`docs/compatibility.md`](https://github.com/degoya/rDownloader/blob/main/docs/compatibility.md)
