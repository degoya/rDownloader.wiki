# REST API

With the REST API, your own programs and scripts can do what the web interface does: add links, control the queue,
change settings. The web interface uses the same API and has no other way in. A stream of events tells you what
changes.

## A first request

1. [Create an API token](accounts-sessions-and-permissions#issuing-a-token) under **Settings →
   Clients & API → API & MCP**, with only the areas your script needs.
2. Send it with every request:

   ```bash
   curl -H "Authorization: Bearer <TOKEN>" http://127.0.0.1:8710/api/v1/downloads
   ```

To add links, send them to `POST /api/v1/collector/batches`. The field names of every request are in the OpenAPI
document.

## The OpenAPI document

```
GET /api/v1/openapi.json
```

Or without a running service:

```bash
rdownloader openapi --output openapi.json
```

It describes every operation, always matches your version, and can generate a client in any language. Each operation
names the permission area it needs (`security` and `x-required-scope`) and the errors it can answer with.

## Authentication

```
Authorization: Bearer <TOKEN>
```

- Tokens can also be managed through `/api/v1/api-tokens`: create, list, revoke. `expires_in_days` (1 to 3,650) sets
  an expiry. Without it, the token never expires. An expired token is refused and stays in the list with its
  `expires_at` until it is revoked.
- A **capture token** of the desktop agent or the browser extension does not work here and cannot be turned into an API
  token.
- The web interface signs in with a session cookie. That works for the API too.

### Permission areas

There are seven areas, from `api:read` to `api:admin`. `api:*` means all of them. What each one allows is under
[Permission areas](accounts-sessions-and-permissions#permission-areas).

If an area is missing, the answer is `auth.scope_insufficient` and names it.

**Archive passwords (since 1.64.0):** only a signed-in session and tokens with `api:queue` or `api:*` get the archive
password of a package in `password`. Every other token, also one with `api:read`, gets `has_password` instead. **A script
that needs the password needs `api:queue`.** This holds for:

- `GET /api/v1/packages` and `GET /api/v1/packages/{id}`
- the items of a subscription (`GET /api/v1/subscriptions/{id}/items/page`)
- NZB imports in the answer to an upload, a container import, an indexer grab and the capture routes
- the MCP tools for these routes

<a id="shortened-addresses"></a>
### Shortened download addresses

> **Breaking change in 1.65.0:** a token without `api:queue` no longer reads whole download addresses. **If your script
> needs the whole address, give its token `api:queue`.**

Such a token gets the scheme, the host, the port and the file name. The login, the path, the parameters and the
fragment are left out. A magnet link keeps its display name. A signed-in session and tokens with `api:queue` or `api:*` read
the whole address.

This holds for every answer that names a download address:

- the queue, its mirrors and trackers, and remote jobs
- the [download history](download-history) and its export
- the items of a subscription
- the answer to what an intake token or a capture token hands in
- the events of `GET /api/v1/events`, and the [MCP tools](mcp-tools)

What else is different for such a token:

- `GET /api/v1/history?q=` searches the short form. An entry is not found by a part of the address the token cannot read.
- A package or file name that is only a piece of the address, such as a hoster's id, is given as the name of the host. A
  search by name does not find it.
- `info_hash` is `null`, and `content_key` of a remote job is empty.

[Notifications and webhooks](notifications-reference#shortened-addresses) always carry the short form. The
[interfaces for other tools](automation-tool-compatibility) give whole addresses, as before.

## Route groups

All groups under `/api/v1`. The OpenAPI document lists the operations in each.

| Subject | Groups |
| --- | --- |
| LinkGrabber | `collector`, `containers`, `dlc`, `nzb`, `link-filters`, `site-rules`, `site-rule-groups`, `indexers` |
| Downloads | `downloads`, `packages`, `queue`, `torrents`, `history`, `duplicates`, `collision-policies`, `collision-prompts` |
| Subscriptions and streams | `subscriptions`, `streams` |
| Accounts and providers | `accounts`, `oauth`, `providers`, `auth-profiles`, `remote-credentials`, `object-storage`, `remote-jobs`, `usenet` |
| Captchas | `captchas`, `captcha-answerers`, `captcha-config` |
| Folders and rules | `categories`, `category-rules`, `category-import`, `routing`, `storage-roots`, `storage`, `hotfolders`, `postprocess` |
| Network and speed | `bandwidth`, `proxy-profiles`, `reconnect` |
| Automations, notifications, plugins | `automations`, `notifications`, `plugins` |
| Settings and system | `settings`, `setup`, `system`, `backups`, `power`, `health` |
| Signing in and tokens | `auth`, `mfa`, `sessions`, `api-tokens`, `capture` |
| Records | `diagnostics`, `audit`, `stats`, `metrics`, `events` |

## Useful routes

### Adding links and jobs

| Endpoint | What it does |
| --- | --- |
| `POST /api/v1/collector/batches` | Puts links into the LinkGrabber |
| `POST /api/v1/capture/batches` | The same with a capture token |
| `POST /api/v1/downloads` | Adds a direct link to the download list. `"paused": true` adds it paused |
| `POST /api/v1/capture/file` | Takes a file, or its address with cookies, from the [browser extension](browser-extension) (capture token) |
| `POST /api/v1/accounts/{id}/remote-jobs` | Hands a job to an account: one `magnet`, `address` or `container` (base64, up to 16 MiB) |
| `POST /api/v1/nzb/imports/{id}/remote-job` | Hands the NZB of an import to an account whose provider takes NZB files |
| `POST /api/v1/packages/{id}/remote-job` | The same for a queued package |
| `POST /api/v1/collector/packages/{id}/remote-job` | Hands over a LinkGrabber package, one job per link. Names what stayed, with a code |
| `GET /api/v1/remote-jobs/providers` | Lists providers for remote jobs. `?container=nzb` only those that take NZB files |
| `POST`, `GET`, `DELETE /api/v1/accounts/{id}/browser-session` | Asks the browser extension for a session, reads the state, withdraws the request |

With `"enqueue": true` in the two `batches` routes, the links that are online are queued after the check, and the rest
waits for review. `start_paused` adds them paused. With a capture token, `enqueue` needs `capture:queue`. Without it, the
answer is `auth.scope_insufficient`, and nothing is stored.

### Controlling downloads

| Endpoint | What it does |
| --- | --- |
| `GET`, `PUT /api/v1/packages/{id}/speed-limit` | The speed limit of a package: `download_bytes_per_second`, `null` for none |
| `GET`, `PUT /api/v1/packages/{id}/download-window` | The [download window](download-queue#download-windows) of a package. `null` follows the category |
| `PUT /api/v1/categories/{id}/download-window` | The window of a category. `null` follows the bandwidth schedule |
| `POST /api/v1/packages/{id}/extract/force` | Post-processes despite a failed verification |
| `POST /api/v1/storage/capacity/{target}/resume` | Continues on a storage root that was blocked for lack of space |
| `PUT /api/v1/accounts/order` | The order of all accounts. It decides [which multihoster gets a link first](hosters-and-accounts#which-account-a-link-goes-to) |
| `POST /api/v1/power/cancel` | Stops the countdown to standby or shutdown |

- A speed limit is refused for a package with a torrent (`torrent.capability_unsupported`).
- A torrent is not moved while it is being checked or added (`409 torrent.move_busy`), and not checked while it is
  being moved (`409 torrent.relocation_running`). Try again shortly.
- `download_window` contains the weekly `windows` and `ignore_schedule_pause`. Reading it also gives the window of the
  category, and `held` says what holds the package: `window`, `schedule` or `null`. Errors:
  `download_window.window_invalid`, `download_window.too_many_windows` (more than 28).
- The order must contain every account once (`account.order_unknown`, `account.order_incomplete`).

### State, records and maintenance

| Endpoint | What it does |
| --- | --- |
| `GET /api/v1/health` | Says that rDownloader answers, and its version. `503` with `status: "unavailable"` if the database cannot be written |
| `GET /api/v1/system/about` | Version, commit, build time, plugin contract, platform and licences (`api:read`) |
| `GET /api/v1/torrents/capabilities` | What the torrent engine can do |
| `GET /api/v1/bandwidth/capabilities` | Which kinds of transfer can be limited |
| `GET /api/v1/metrics` | Prometheus metrics for queue, transfers and errors |
| `GET /api/v1/diagnostics/logs` | The log, with filters |
| `GET /api/v1/audit/records` | The audit log, with filters |
| `GET /api/v1/history` | The download history, newest first. Filters: `q`, `outcome`, `kind`, `from`, `to`. Pages: `limit`, `offset` |
| `POST /api/v1/history/{id}/readd` | Puts the sources of an entry back into the LinkGrabber |
| `GET /api/v1/notifications/placeholders` | The placeholders for `title_template` and `body_template` of a rule (`api:config`) |
| `GET`, `PUT /api/v1/plugins/updates/settings` | Whether plugins update themselves |
| `POST /api/v1/settings/import/preview` | Says how many stored credentials of each kind an import would remove. Changes nothing (`api:admin`) |
| `POST /api/v1/auth/password` | Changes the administrator password. Needs the current one and ends every other session |
| `GET`, `POST /api/v1/system/restart` | Says whether a [restart is pending](updates#restarting-when-needed), or restarts (`api:admin`) |
| `POST /api/v1/capture/server-update/restart` | Restarts for the desktop agent (capture token with `capture:server_update`) |

- **Restart:** the answer has `pending`, `reasons`, `how` (`self`, `supervisor` or `manual`) and `can_restart`. During
  downloads it is refused with `restart.transfers_active`, unless you send `"allow_active": true`.
- **Package not unpacked:** if no unpack program was found, `extraction_result` of a package is `not_unpacked` while its
  `state` is `completed`. The event `package.state` carries the value too. See
  [Not unpacked](post-processing#not-unpacked).
- **Links left out:** `crawled_left_out` in the answer to added links says how many were left out, because one folder or
  document brought more than 1,000.
- **Plugin updates:** `added_permissions` says what an update [claims newly](installing-and-trust#updates-that-claim-more),
  also in `links`, `download_domains`, `credentials` and `kind_access`. While `package_compared` is `false`, only the
  index of the repository was compared, not the package. An install takes an optional `package_digest`, the package you
  previewed.
- **Settings import:** `credentials_removed` in the answer counts what was removed.
- **Standby:** `inhibit_failed` in the power status says that the system did not let rDownloader keep the machine awake.
- **Templates** of a notification rule are refused with `notification.template_syntax`,
  `notification.template_unknown_placeholder` or `notification.template_too_long`.

### Deleting records

**These routes delete for good.** All but the last need `api:admin` and are refused unless
you send `"confirmed": true`. **The last one needs only `api:config` and does not ask.**

| Endpoint | What it deletes |
| --- | --- |
| `POST /api/v1/diagnostics/logs/clear` | The log |
| `POST /api/v1/audit/records/clear` | The audit log |
| `POST /api/v1/stats/transfers/clear` | The statistics |
| `POST /api/v1/notifications/deliveries/clear` | The notification history |
| `POST /api/v1/history/clear` | The download history |
| `POST /api/v1/system/cleanup` | What a [clean-up of the data folder](diagnostics-and-maintenance#cleaning-up-the-data-folder) removes (`api:admin`) |
| `POST /api/v1/automations/{id}/versions/reset` | All versions of an automation but the current one, with their runs |

`GET /api/v1/system/data-reset` says how many records there are, and `GET /api/v1/system/cleanup` what the clean-up would
remove. The versions of an automation cannot be reset while a run of an older version is waiting, running or retrying
(`automation.version_reset_run_active`).

## Long lists in pages

These lists take an optional `limit` (1 to 1,000) and `offset`:

- `GET /api/v1/downloads` and `/api/v1/packages`
- `GET /api/v1/collector/packages`, `/api/v1/collector/batches` and `/api/v1/collector/candidates`
- `GET /api/v1/nzb/imports`

Without them you get the whole list. With them you get that part, and the header `X-Total-Count` names the length of the
whole list. An offset past the end gives an empty page. A wrong `limit` is refused with `request.page_limit`, so a short
page always means the end of the list. The download history works the same way.

## One resource, and repeating a create

Most collections answer `GET <collection>/{id}` with one entry, as the list shows it. It needs the same permission area
as the list. An unknown id gives `404` with a code. When you create an entry, the header `Location` names it.

`POST /api/v1/downloads` takes an `Idempotency-Key` header (any text of your own). For an hour the
same key with the same body returns the first download instead of creating another. With
another body the answer is `422 request.idempotency_key_reused`. The keys are kept in memory, per token
or session, so a restart forgets them.

## Changing settings

Use `PATCH /api/v1/settings`. It changes the settings you name and leaves the rest. `null` empties a setting that can be
empty. Nested values are replaced as a whole.

> **`PUT` replaces the whole document.** Every setting you leave out goes back to its default.

To avoid overwriting somebody else's change, send the `ETag` from `GET /api/v1/settings` back as `If-Match`. If something
was changed in between, the answer is `412 settings.document_changed`.

<a id="changed-addresses"></a>
## A changed address needs its credential again

> **Breaking change in 1.65.0:** a `PUT` that changes the address of an entry must bring its credential along.
> Otherwise the answer is `400 credentials.address_changed`, and nothing is changed.

As long as the address stays the same, a `PUT` without the credential keeps the stored one. If you change the address, send the
credential in the same request, or the field that removes it. `params.field` in the error names the field.

| Entry | What counts as the address | What to send |
| --- | --- | --- |
| Account | `provider` | `secret`, `cookies` |
| Usenet server | `host`, `port`, `tls` | `password` |
| Subscription | `kind`, the server in `url` | `api_key`, or `clear_api_key` to remove it |
| Indexer | the server in `url` | `api_key` |
| Captcha solver, also its test | the server in `endpoint` | `api_key`, or `clear_api_key` to remove it |
| Authentication profile | the host in `scope`, and switching on `include_subdomains` | `secret`, `certificate_pem` |
| Notification target | `kind`, `config.plugin_id`, the mail server with `config.port` and `config.tls`, the server in a plugin's address | `secret` |

Upper and lower case, a dot at the end and a default port written out are no change. Proxies, remote logins and object
storage profiles follow the same rule with codes of their own.

## Handing in a file as JSON

The four import routes (`/api/v1/containers/import`, `/api/v1/dlc/import`,
`/api/v1/torrents/import` and `POST /api/v1/nzb/imports`) take `application/json` beside
`multipart/form-data`. The file goes as base64 in `content`, next to the same fields the upload
has (`file_name`, `name`, `category_id`, `priority`, and `format` for the container route). The
result and the error codes are the same. The routes need `api:intake`.

The request limit of these routes is 65 MiB and base64 grows a file by a third, so **a JSON body
can carry a file of up to 48 MiB**. A larger file is refused with `container.too_large`, a body over the limit
with `request.body_too_large`, and invalid base64 with `container.base64_invalid`. Nothing is cut off. Send a larger NZB
as an upload.

## Request limits

**A request body may have up to 2 MiB.** Two kinds of route take more:

- **65 MiB** where a file arrives: the four imports above, the container of a remote job, files and NZBs from the capture
  agent, installing and previewing a plugin, the parts of a restore, imports of settings, routing, automations,
  subscriptions, streams, site rules and link filters, and adding through SABnzbd and qBittorrent
- a little over **8 MiB** where a browser's cookies are stored

A larger body is refused with `request.body_too_large`, which names the limit (`max_mib`, `max_bytes`).

Some routes also limit the number of entries:

| What | Limit |
| --- | --- |
| Links in `POST /api/v1/collector/batches` | 10,000 (`collector.too_many_links`) |
| Ids in `POST /api/v1/collector/candidates/check` | 500 (`request.bulk_range`) |
| Ids in `POST /api/v1/downloads/reresolve` | 500 (`request.bulk_range`) |
| `package_ids` and `download_ids` in `POST /api/v1/packages/export` | 500 each (`request.bulk_range`) |

Package names and archive passwords are checked the same way when a package is created as when it
is renamed.

## Errors

Every error has a **`code` that does not change** and parameters. Let your program decide by the code, not by the text.

- A malformed request gives `request.body_invalid`, `request.invalid_id` or `request.query_invalid`.
- `400 credentials.address_changed`: the address was changed
  [without its credential](#a-changed-address-needs-its-credential-again).
- `400 automation.target_not_supported`: the action *Call a webhook* takes only a webhook, e-mail or Apprise target.
- `409 plugin.short_name_taken`: another plugin that is switched on has the same short name.
- `409 update.not_enough_space`: `folder`, `needed` and `available` say where space is missing and how much.
- An unknown address below `/api/` gives `404` with `web.route_not_found`.
- `429` names the time to wait in `Retry-After` and as `seconds`, if it is known.

Credentials are [removed from errors](security-and-privacy#redaction). The names of parameters stay.

## Compatibility surfaces

Outside `/api/v1`, rDownloader also understands the SABnzbd API and a part of the qBittorrent Web API v2, for tools
written for those programs. See
[Automation tool compatibility](automation-tool-compatibility).

## Stability

New versions add routes and fields to `/api/v1`. **Your program should ignore fields it does not know.** A route stays
until another replaces it. If a release has to break something, for example by removing a field or requiring a new one,
its changelog names each case and the reason.

## Events

Two Server-Sent Events streams, both with keep-alive:

| Stream | Carries |
| --- | --- |
| `GET /api/v1/events` | Everything your token may see |
| `GET /api/v1/capture/events` | Only new links and the number of waiting captchas, for the capture agent |

**The stream follows the same permission areas as the routes.** A token with `api:read` gets events of the queue and its
progress, but never changes to accounts, proxies, credentials or plugins. Without `api:queue`, addresses in it are
[shortened](#shortened-download-addresses). The capture stream contains no download paths.

> **Breaking change in 1.66.0:** `reconnect.changed` needs `api:admin`, like `/api/v1/reconnect`. Until then `api:config`
> was enough.

### What arrives

Every event has an `id`, its name as `event` and an envelope in `data`: `id`, `kind`, `occurred_at`
and `payload`. An event says only what changed. Read the list again to get the current state. Fields may be missing, and
new ones may be added.

| Event | Permission area | `payload` |
| --- | --- | --- |
| `download.progress` | `api:read` | `download_id`; `recording` about a stream recording |
| `download.state` | `api:read` | `download_id`, `previous`, `state`, `failure`, or several files at once. See [Several files in one event](#several-files-in-one-event) |
| `package.state` | `api:read` | `package_id`, `previous`, `state`, `extraction_result`, `stage`, `percent`, `current`, `files`, `failed_files`; `created`, `removed`, `reset` or `reordered_downloads` |
| `collector.changed` | `api:queue` | `batch_id` and `candidate_count`, or `candidate_id`, or what else changed |
| `collector.intake` | `api:queue` | `batch_id` or `nzb_import_id`, `candidate_count` or `file_count`, `package_count`, `source`, `extension_notice`, `agent_toast`; `quiet_until` on the capture stream |
| `category.changed` | `api:config` | `resource` (`category`, `category_rule`, `storage_root`) and `id` |
| `hotfolder.changed` | `api:config` | `resource` and `id` |
| `capture.changed` | `api:secrets` | `capture_token_id` with `issued`, `revoked`, `scopes_changed` or `limits_changed`, or `resource` |
| `account.changed` | `api:secrets` | `resource` and `id`, or `entity` (`auth_flow`), `account_id` and `state` |
| `auth_profile.changed` | `api:secrets` | `resource` |
| `remote_credential.changed` | `api:secrets` | `resource` |
| `proxy.changed` | `api:secrets` | `resource` and `id` |
| `usenet.changed` | `api:secrets` | `nzb_import_id`, `nzb_segment_id` or `package_id` with `state` or `removed`, or `resource` |
| `plugin.changed` | `api:admin` | `resource` (`plugin`, `plugin_repository`, `plugin_updates`), `plugin_id` or `repository_id`, `action` |
| `plugin_trust.changed` | `api:secrets` | `resource` with `key_id` or `digest` |
| `plugin_catalog.changed` | `api:config` | `resource`, `plugin_id`, `action` |
| `postprocess_catalog.changed` | `api:queue` | `resource`, `plugin_id`, `action` |
| `managed_tool.changed` | `api:config` | `resource` (`tool`, `tool_manifest`) with `name` and `version`, or `sequence` |
| `stream.changed` | `api:config` | `resource` |
| `subscription.changed` | `api:config` | `resource`; after a poll `poll`, `subscription_id`, `found`, `accepted`, `skipped` |
| `postprocess.progress` | `api:read` | `owner_id`, `kind`, `source_path`, with `stage`, `percent` and `current`, or `state` |
| `captcha.changed` | `api:queue` | `pending` and `change`; on the capture stream only `widgets`, how many wait |
| `torrent.stats` | `api:read` | `download_id`, `stats` |
| `storage.capacity` | `api:read` | `blocked`, `change`, `target`, `name`, `path` |
| `bandwidth.changed` | `api:config` | `entity` (`active`, `manual`, `profile`, `schedule`, `budget`) and what it names |
| `power.changed` | `api:read` | `state` (`pending`, `running`, `cancelled`) with `pending` and `runs_at`, or `action` and `reason` |
| `notification.changed` | `api:config` | `entity` and `id` |
| `automation.changed` | `api:config` | `automation_id` |
| `reconnect.changed` | `api:admin` | `success`, `old_address`, `new_address`, `error` |
| `remote_job.changed` | `api:read` | `entity`, `id`, `account_id`, with `state` or `removed` |
| `site_rule.changed` | `api:config` | `resource` with `rule_id`, `removed`, `rules` or `key` |
| `settings.changed` | `api:config` | `fields`: the names of the changed settings, empty when unknown |
| `queue.stop_mark` | `api:read` | `action`, `download_id`, `package_id` |
| `queue.state` | `api:read` | `state` (`paused`, `resumed`, `finished`); `reason` when paused |
| `system` | `api:config` | not sent by this version |

#### Several files in one event

`download.state` can speak about many files at once. Then it has `count` and the first 100 `download_ids`.
A field with the value `true` names the change. For a single file with a new name, this is `renamed`.

If files were deleted, it has `removed`, and:

- `package_ids`: packages that lost a file and remain
- `removed_package_ids`: packages that are gone with all their files. **A deleted package is one event** (since 1.64.0), so
  remove every file of these packages from your list

If `count` is higher than the number of ids and a package remains, read the list again.

#### When your view is out of date

Two markers name nothing that happened, carry no `id` and say that your view is stale:
`stream.lagged` (`dropped`, how many events you were too slow for) and `stream.expired`
(`last_event_id`, the id the buffer no longer reaches back to). Read the lists again after either.

<a id="both-streams-resume"></a>
### Reconnecting

Send the last id you saw as `Last-Event-ID`, and you get what happened since, as far as your token allows. If that is too
long ago, you get `stream.expired`. Every stream begins with `retry:`, the time to wait before you reconnect. After a
restart of rDownloader, the missed events are gone.

## After changing the API

If you work on rDownloader itself: `scripts/api-contract.sh` creates `web/openapi.json` and the TypeScript types anew. Do
not edit these files by hand.

## Related pages

- [MCP server](mcp-server) — the same operations, for an AI assistant
- [Command line client](command-line-client)
- [Accounts, sessions and permissions](accounts-sessions-and-permissions)
- [Automation tool compatibility](automation-tool-compatibility)
