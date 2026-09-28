# Diagnostics and maintenance

Where to look when you want to know what the service thinks its own state is: the readiness card,
`rdownloader doctor`, the log viewer, the audit log, the diagnostic bundle, and the data directory.

## The System settings page

![Settings → System: the state of HTTP, the capture agent and Usenet, the setup checklist, and the key runtime facts](images/screenshots/49-settings-system.png)

**Settings → System** — *System overview*, the last page in the **Administration** group — is the
status page. It carries:

- **Status cards** — HTTP and hosters, capture-agent pairing, Usenet.
- **The readiness checklist** — see below.
- **Facts** — version, the web UI address and the configured port, the capture agent's
  `127.0.0.1:9666`, the hotfolder interval, the NZB intake. What the service is now comes before
  how long it keeps things.
- **Log retention**, a way straight into the log viewer, and **Clear** for the service log.
- **Audit retention**, the OpenTelemetry export switch beside it, and **Clear** for the audit log.
- **Statistics retention**, and **Clear** for the transfer statistics.
- **Global settings reset.**

Each settings page lists one setting per row, in reading order.

Pairing a capture agent, and the list of agents already paired, moved to **Settings → Desktop
client**.

### The readiness card

It states whether setup is finished, showing four things as settled or outstanding, each with a
way to the place that fixes it:

1. The login.
2. A storage destination.
3. A category.
4. The setup having been completed.

**Deliberately not** the steps the wizard lets you skip — that would turn a correctly set up
system into a page of warnings.

It also flags a storage root that will not survive the container, and a tool version that blocks a
capability.

## `rdownloader doctor`

```bash
rdownloader doctor --database data/rdownloader.sqlite3 --downloads downloads
```

Checks:

- **Paths** — the database and downloads directories, and whether they are writable.
- **SQLite** — that the database opens and migrates.
- **External tools** — `yt-dlp`, `ffmpeg`, `ffprobe`, `gallery-dl`, `streamlink`, `unrar`, `7z`,
  `rclone`, `apprise`: where each was found, which version it reports, its verdict, and — when there is
  something to do — the upgrade path.
- **The reverse-proxy contract** — the resolved external URL, trusted proxies and cookie setting,
  with warnings about the half-configured combinations that produce a working service which
  misbehaves later.
- **Cross-build tooling**, when relevant, naming what is missing concretely.

The tool and reverse-proxy sections are the same checks the diagnostic bundle carries, from the
same place — so what you read here and what a supporter reads in the bundle cannot disagree.

In Docker:

```bash
docker exec rdownloader rdownloader doctor
```

> `doctor` observes no request. It prints the *configured* trusted range, not the address requests
> actually arrive from — that is in the proxy's access log or `docker network inspect`.

### `doctor site-rules`

```bash
rdownloader doctor site-rules
```

Asks every site rule about its own probe address and reports what it found, so a rule that has
aged out from under a redesigned page says so instead of quietly matching nothing.

## Health check

```bash
curl -fsS http://127.0.0.1:8710/api/v1/health
```

The container image uses this as its health check, with a start period long enough for the plugin
installation.

## Logs

Two things share the word, and they answer different questions. **Logs** is what the service did;
the **audit log** is who asked it to.

### The log viewer

![The Logs view: filters for level, component, code, correlation id and text above the service's recent records](images/screenshots/19-logs.png)

*Logs* in the sidebar. Every event the service lets through its log filter is also written to the
database and shown here. The filter bar sits above the list: minimum level, component prefix,
exact code, exact correlation id, and a case-insensitive search in messages. Each row shows time,
level, component, code, correlation id and message; a record with further fields opens them behind
the chevron. The list says when it is a full page and offers the page behind it, and it states the
retention in force.

**Redaction happens before storage, not before display.** Every message and every field value goes
through the redaction rules while the record is still being made, and a field whose *name* says it
holds a credential — `password`, `token`, `api_key`, `authorization`, `cookie`, the signed-URL
parameter names — is replaced whole. Nothing downstream re-reads a log file, so there is no second
copy carrying what the viewer does not show.

**Logging never blocks a download.** Records go to the sink through a bounded channel; when the
sink is behind, the record is dropped and counted, and the thread that logged goes on. The viewer
shows the drop count above the list.

Retention is two settings under **Settings → System**, swept once a minute, applied without a
restart. To start from an empty log instead — before a test run, say — see
[Clearing logs, audit records and statistics](#clearing-logs-audit-records-and-statistics).

### The audit log

![The Audit log: filters for action, outcome, actor and target above records of sign-ins, created tokens and settings changes](images/screenshots/20-audit-log.png)

*Audit log* in the sidebar: who did what, from where, and how it ended — sign-ins and refusals,
tokens created, revoked and rescoped, settings changed and reset, plugins installed and removed,
plugin repositories added, changed and removed, every plugin version choice, signing keys revoked
and packages withdrawn, downloads, packages, categories and storage roots
deleted, backups restored.

**Records are appended and never edited.** There is no route that changes or deletes a single
record, and the database refuses an update to that table outright. The whole log can be emptied
from the settings, and that act writes itself into the emptied log as its first entry — see
[below](#clearing-logs-audit-records-and-statistics). Deleting a download leaves its record behind,
and restoring a configuration backup does not touch the log. It is a record of what happened, not
a protection against somebody with access to the file itself.

Filter by action, outcome, actor kind, target and trace id; export what the filter matched. No
password, token or signed link ever reaches this list.

### The service's own log output

Structured logging through `tracing`, controlled with `RUST_LOG` — the same filter governs stderr
and the store:

```bash
RUST_LOG=info rdownloader serve …          # the default
RUST_LOG=rd_api=debug rdownloader serve …  # one crate louder
RUST_LOG=debug rdownloader serve …         # everything
```

The portable launchers write below `logs/` — appended by the Unix launchers, rewritten on each
start by the Windows one. In Docker: `docker logs -f rdownloader`.

A refused MCP token is logged with the **first eight characters of its SHA-256 digest**, so the
line can be matched against the token list without the token itself ever appearing.

### Tracing a single piece of work

A trace id is put on every request and on every queued job, and travels with it through the API,
the scheduler, the resolver and post-processing. Paste it from the audit log into the log viewer's
correlation filter and you read one piece of work end to end.

Traces can additionally be exported over OpenTelemetry — **off by default**, switched on under
**Settings → System** with an endpoint and a timeout.

## The diagnostic bundle

At the foot of the *Logs* page. An archive for a support request, written **on this machine only**
— there is no upload, and none is planned — under
`<data directory>/diagnostics/rdownloader-diagnostics-<UTC>.zip`.

It is created in two steps, and the second cannot skip the first.

1. **Preview contents** shows the inventory: every file the archive would hold, what it contains,
   how many items are in it right now, what was redacted in it, and what no bundle ever contains.
   Untick what the recipient should not get.
2. **Create bundle** sends your approval together with the preview you saw. If the inventory has
   changed since, the server refuses and you look at it again — a client that never drew the
   preview cannot approve one.

| File | Contents |
| --- | --- |
| `manifest.json` | Format version, creation time, application version, every file with its size and checksum, the entries you unticked, the redactions applied, and what is excluded by rule |
| `versions.json` | Application version, operating system and architecture, installed plugins with their versions |
| `configuration.json` | The settings document with every credential-named field replaced, certificate material replaced by a marker, and every string passed through the URL and header redaction |
| `system-checks.json` | Tool locations, versions and compatibility verdicts, and the reverse-proxy contract, as structured checks |
| `doctor.txt` | The same checks rendered exactly as `rdownloader doctor` prints them |
| `recent-errors.json` | The newest 200 records at warning level and above, and how many records the store holds |

**Never included, whatever the settings hold:** file contents and file names of downloads, full
URLs with credential-bearing query values, and secrets of any kind — passwords, tokens, API keys,
cookies, certificates, vault references.

Two bundles taken from the same installation, with the same selection, are comparable: the archive
is a function of the state and the clock, so the manifests can be diffed.

The preview speaks the interface language throughout — every file description, redaction note and
exclusion line, not only the frame around them. `manifest.json` inside the archive stays in
English and carries a description per entry, for the support engineer who opens the zip without
the application. The language you read the preview in does not change the bundle.

## The data directory

```
data/
  rdownloader.sqlite3     the database
  secrets/                the encrypted secret store
  plugins/                installed plugin versions
  tools/<name>/<version>/ managed external tools
  scripts/                post-processing user scripts
  diagnostics/            diagnostic bundles you created
  passwords.txt           the archive password list
  vendor/                 helper binaries, searched before PATH
```

In Docker this is `/config`.

## Restarting and what survives it

Everything that matters is persisted. After a restart:

- the queue, packages, priorities and manual ordering are as they were;
- interrupted transfers resume from their last checkpoint;
- interrupted post-processing resumes at its step;
- torrent seeding resumes, and seed time keeps counting;
- a job running at a provider is picked up where it stood;
- sessions are still valid;
- a storage root blocked on free space stays blocked.

Three things are deliberately **not** persisted, because they are live negotiations:

- **A waiting captcha.** The download behind it returns to the queue and is resolved again,
  raising a fresh challenge.
- **An active IP block.** The first free link of that hoster is tried once more and re-arms the
  block if the hoster still refuses.
- **The event stream's replay buffer.** A browser or an agent that reconnects within the buffer is
  handed what it missed; after a restart there is nothing to replay, and the client is told that
  rather than being left to assume it saw everything.

## Upgrading

Stop the service, replace the binaries, start it again. Migrations run on the first start of the
new version. Bundled plugins newer than the installed ones are installed automatically.

Back up `data/` first — see [Backup and restore](backup-and-restore). There is no in-app updater
for the application — plugins update from their [repositories](installing-and-trust#updates)
— and migrations are not designed to be undone.

## About rDownloader

**Settings → About rDownloader**, under *Administration*, names the running build — **Version**,
**Commit**, **Built**, **Plugin contract** and **Platform** — the build a bug report should quote.
Below it are the project's addresses (source code, website, the handbook, the changelog and private
vulnerability reporting), the author, and the licenses of what the packages ship: rDownloader
itself, the bundled helper tools, and every Rust crate and web package that ends up in a shipped
package — the crates linked into the Linux, Windows and macOS binaries and into the plugins, not
the ones only used while building — summarised by license and listed in full with **Show all**,
filterable by name or license. An address that is
not public yet reads *not yet published*.

The page is behind the sign-in (`api:read`); the public health check names only the version. The
Linux and Windows packages carry the helper tools' license texts under `vendor/licenses/`.

## Clearing logs, audit records and statistics

Retention governs how old records age out; it does not give you a fresh start. For that,
**Settings → System** has a **Clear** button in each of the three cards — the service log, the
audit log and the transfer statistics — each with the number of records currently stored beside
it.

- **Three actions, and deliberately no fourth that does all of them.** Keeping the statistics
  while clearing the log is the usual wish, and a single "reset everything" cannot say that.
- **The count comes before the question.** The dialog (*Clear the service log?*, *Clear the audit
  log?*, *Clear the transfer statistics?*) says how many records will go and what stays: the other
  two stores, the downloads, the packages and the settings. **Clear for good** then reports how
  many records were removed.
- **Clearing the audit log is itself audited.** The first entry of the emptied log records the
  moment, the account that cleared it and how many records went, written in the same step as the
  delete. An empty audit log with nothing saying why would have lost exactly the trace that
  explains where it starts.
- **Clearing the statistics removes the all-time totals too**, and the Prometheus counters built
  on them start again from zero. Tell your monitoring before you do it.

The notification delivery history has a **Clear** of its own, at the list in
**Settings → Notifications** — see [Notifications](notifications#history).

Each clear is also a REST call and an MCP tool, and needs the administration area. The request
has to carry an explicit confirmation — a client that drew no dialog clears nothing. Nothing on
disk is touched: downloaded files, the queue, accounts and categories stay as they are.

## Resetting

**Settings → System** offers a global settings reset. It clears the configuration; it does not
delete downloaded files, and it does not clear the audit log.

To start completely fresh, stop the service and remove the data directory — that destroys the
queue, the history, the credentials and the installed plugins.

## Related pages

- [Troubleshooting](troubleshooting) — symptom-first
- [External tools](external-tools)
- [Backup and restore](backup-and-restore)
- [Defaults and limits](defaults-and-limits)
- [Reverse proxy](reverse-proxy)
- [Security and privacy](security-and-privacy) — what redaction covers
