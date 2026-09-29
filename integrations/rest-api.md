# REST API

Everything the web interface does, it does over a documented REST API under `/api/v1`, plus a
Server-Sent Events stream for live updates. The interface has no private back channel.

The API has **320 operations**, each declaring the permission area it costs.

## The OpenAPI document

```
GET /api/v1/openapi.json
```

Or from the command line, without a running service:

```bash
rdownloader openapi --output openapi.json
```

The document is generated from the handlers themselves (utoipa), so it cannot drift from the
implementation. Use it to generate a client in whatever language you like — the project's own
TypeScript client is generated from exactly this file.

## Authentication

Issue an **API token** under **Settings → API & MCP**. It is shown once and stored only as a
SHA-256 digest.

```
Authorization: Bearer <TOKEN>
```

Tokens are managed over `/api/v1/api-tokens` — create, list, revoke. A **capture token** does not
work here, and cannot be minted as an API token; the two are strictly separated.

A browser session (cookie) also authenticates, which is what the web interface uses.

### Permission areas

Seven, one per kind of delegation:

| Area | Reaches |
| --- | --- |
| `api:read` | Queue, progress, post-processing and storage status |
| `api:intake` | Adding links, files and containers |
| `api:queue` | Controlling queued and running work |
| `api:config` | Configuration that carries no credential |
| `api:secrets` | Stored credentials and the resources built on them |
| `api:admin` | Plugins, setup, reconnect, power, whole-configuration import and export, clearing the log, the audit log and the statistics |
| `api:metrics` | The Prometheus metrics endpoint, and nothing else |

`api:*` means every area. Full details, including the two properties that are enforced rather than
intended, are on
[Accounts, sessions and permissions](accounts-sessions-and-permissions).

A refusal names the permission that was missing, as a stable `auth.scope_insufficient` code.

## Route groups

The groups under `/api/v1`, roughly by size:

`collector` · `downloads` · `subscriptions` · `packages` · `capture` · `plugins` · `automations` ·
`mfa` · `streams` · `accounts` · `notifications` · `auth` · `site-rules` · `system` ·
`auth-profiles` · `bandwidth` · `nzb` · `remote-credentials` · `captchas` · `categories` ·
`diagnostics` · `postprocess` · `remote-jobs` · `settings` · `torrents` · `api-tokens` ·
`category-rules` · `sessions` · `usenet` · `audit` · `captcha-config` · `hotfolders` · `power` ·
`proxy-profiles` · `routing` · `setup` · `storage-roots` · `storage` · `captcha-answerers` ·
`containers` · `dlc` · `health` · `metrics` · `oauth` · `providers` · `reconnect` ·
`site-rule-groups` · `stats`

Seven of these carry the operational features: `site-rules` and
`site-rule-groups` (page recognition), `diagnostics` (the log store and the bundle), `audit` (the
audit log), `remote-jobs` (work running at a provider) and `stats` with `metrics` (the statistics
page and a Prometheus endpoint).

Consult the OpenAPI document for the operations in each; reproducing 320 signatures here would be
a copy that goes stale.

A few worth knowing by name:

| Endpoint | Does |
| --- | --- |
| `GET /api/v1/health` | Is the service answering; names only the version |
| `GET /api/v1/system/about` | The running build — version, commit, build time, plugin contract, platform — and the licenses, behind the sign-in (`api:read`) |
| `GET /api/v1/torrents/capabilities` | What the embedded torrent engine can actually do |
| `GET /api/v1/bandwidth/capabilities` | Which transports a limit can be enforced on |
| `POST /api/v1/storage/capacity/{target}/resume` | Release a storage root blocked on free space |
| `POST /api/v1/packages/{id}/extract/force` | Post-process anyway, despite a failed verification |
| `POST /api/v1/power/cancel` | Cancel a standby or shutdown countdown |
| `GET /api/v1/metrics` | Prometheus metrics for the queue, transfers and errors |
| `GET /api/v1/diagnostics/logs` | The stored log records, filtered |
| `GET /api/v1/audit/records` | The audit log, filtered |
| `POST /api/v1/auth/password` | Change the administrator password; needs the current one and ends every other session |
| `GET /api/v1/system/data-reset` | How many records the log, the audit log, the statistics and the notification history hold |
| `POST /api/v1/diagnostics/logs/clear`, `/api/v1/audit/records/clear`, `/api/v1/stats/transfers/clear`, `/api/v1/notifications/deliveries/clear` | Empty one store; refused without `"confirmed": true` |
| `POST /api/v1/capture/file` | The browser extension hands over a file it received, or its address with that host's cookies (capture scope) — see [Browser extension](browser-extension) |
| `GET /api/v1/remote-jobs/providers` | Which providers have a remote-job plugin installed |
| `POST`, `GET`, `DELETE /api/v1/accounts/{id}/browser-session` | Ask the browser extension for the account's hoster session, read the request's state, withdraw it |
| `POST /api/v1/accounts/{id}/remote-jobs` | Hand a job to an account: exactly one of `magnet`, `address` or `container` (base64, at most 16 MiB) |

## Handing in a file as JSON

The four import routes — `/api/v1/containers/import`, `/api/v1/dlc/import`,
`/api/v1/torrents/import` and `POST /api/v1/nzb/imports` — take `application/json` beside
`multipart/form-data`. The file goes as base64 in `content`, next to the same fields the upload
has (`file_name`, `name`, `category_id`, `priority`, and `format` for the container route). It is
the same route and the same code, so a script gets exactly the result and the error codes a
browser upload gets, at the same `api:intake` price.

The request limit is 65 MiB and base64 grows a file by a third, so **a JSON body carries a file of
at most 48 MiB**. A larger file is refused with `container.too_large` before it is decoded, a body
over the service-wide limit with `request.body_too_large`, and invalid base64 with
`container.base64_invalid` — nothing is truncated. A larger NZB still goes in as an upload.

## Events

Two Server-Sent Events streams, both with keep-alive:

| Stream | Carries |
| --- | --- |
| `GET /api/v1/events` | The general service event stream |
| `GET /api/v1/capture/events` | Capture-agent intake events only |

**The event stream applies the same permission areas as the routes.** A monitoring token with
`api:read` receives queue and progress events and never account, proxy, credential or plugin
changes. A new kind of event is a compile error until somebody decides who may see it, rather
than defaulting to everyone.

The capture stream is deliberately narrow — the intake event a desktop notification needs, and the
captcha signal stripped to a bare count — which is why a capture token can be given to a desktop
agent without exposing download paths.

### Both streams resume

A client that names the last id it saw in `Last-Event-ID` is handed what the service buffered
after it, **through the same filter the live stream uses** — a replay must never show a connection
an event it would not have been shown live. When the buffer no longer reaches back that far, the
client is told with a marker rather than left to assume it saw everything.

Every stream opens with the `retry:` interval the service wants clients to reconnect at. The
buffer is in memory on purpose, so a resume never survives a restart of the service.

## Errors

Errors carry a **stable `code`** with parameters, not free text. The web interface translates
them into four languages; your own client can switch on the code.

Redaction is central: signed query parameters, `Authorization`, `Cookie` and secret-vault
references are removed where a failure is stored, in REST error bodies and in logs. Parameter
**names** survive so support output stays readable, and the redaction is idempotent so a value
passing several layers is not mangled further.

## Compatibility surfaces

Two non-`/api/v1` APIs exist for automation tools that were written against other download
clients — a SABnzbd-compatible API and a qBittorrent Web API v2 subset. They are kept strictly
apart from the native API. See
[Automation tool compatibility](automation-tool-compatibility).

## Stability

`/api/v1` changes only by addition: new routes, new optional request fields, new response
fields. A route stays until another replaces it. A release that has to break the API anyway — a
removed route or response field, a newly required request field or parameter, a narrowed set of
values, a changed type — names each break with its reason in `scripts/compat-breaks.toml` and in
its changelog; `scripts/compat-check.sh` refuses the release otherwise. Clients should ignore
response fields they do not know.

## After changing the API

If you build against a checkout: `scripts/api-contract.sh` regenerates both `web/openapi.json` and
the TypeScript types. Those files are generated — do not hand-edit them.

## Related pages

- [MCP server](mcp-server) — the same operations, for an AI assistant
- [Command line client](command-line-client)
- [Accounts, sessions and permissions](accounts-sessions-and-permissions)
- [Automation tool compatibility](automation-tool-compatibility)
