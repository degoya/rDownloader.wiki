# Diagnostics and maintenance

This page has two parts:

- [Finding out what is wrong](#finding-out-what-is-wrong): status page, `rdownloader doctor`, logs, audit
  log and the file for a support request
- [The data folder and maintenance](#the-data-folder-and-maintenance): what lies where, cleaning up,
  clearing and resetting

You have a certain error in front of you? Start with [Troubleshooting](troubleshooting).

## Finding out what is wrong

1. Open **Settings → System → Status**. The checklist there names most wrong settings and links to the right
   page.
2. Run [`rdownloader doctor`](#rdownloader-doctor). It checks folders, tools and settings.
3. Look at the newest warnings in the [log](#the-log-viewer).
4. If you want to ask somebody for help, create a [diagnostic bundle](#the-diagnostic-bundle).

<a id="the-system-settings-page"></a>
<a id="the-readiness-card"></a>

### The status page

![Settings → System on its Status tab, beside Updates and Logs & retention: the state of HTTP, the capture agent and Usenet, the setup checklist, and the key runtime facts below](images/screenshots/49-settings-system.png)

**Settings → System** has three tabs:

- **Status**: the state of HTTP and hosters, the capture agent and Usenet, the checklist, and facts such as
  the version, the address and the port
- **Updates**: see [Updates](updates)
- **Logs & retention**: the log level, how long logs, audit log, download history and statistics are kept,
  whether imported NZB and `.torrent` files are kept (**Import history**), and
  [cleaning up](#cleaning-up-the-data-folder)

The checklist shows whether four things are done: the login, a storage destination, a category and the
setup. It also warns about a storage root that would not survive a new container, and about a tool that is
too old.

You pair a capture agent or the browser extension under **Settings → Clients & API**.

### `rdownloader doctor`

`rdownloader doctor` is a command that checks your installation and names what is wrong.

```bash
rdownloader doctor --database data/rdownloader.sqlite3 --downloads downloads
```

In Docker:

```bash
docker exec rdownloader rdownloader doctor
```

It checks:

- whether the folders can be written and the database opens
- which external tools were found, and whether they are new enough
- whether secure connections work (certificates)
- the settings for a reverse proxy
- whether rDownloader is running on this data folder
- whether the stored settings and credentials can be read. It counts credentials and never prints them

You can run it while rDownloader works. It does not touch the queue. What each check means is in the
[reference](operating-reference#what-the-doctor-checks).

#### `doctor site-rules`

```bash
rdownloader doctor site-rules                    # every switched-on rule
rdownloader doctor site-rules --rule debian-cd   # one of them, repeatable
```

This tries your [site rules](site-rules#what-the-check-found) against their test addresses. The
result is `ok`, `structural`, `blocked` or `dead`. **Settings → Site rules** shows the same as *Working*,
*Changed*, *Blocked* or *Dead*. The exit code is 1 as soon as one rule is not `ok`.

### When a stored setting stops the start

If an important stored setting cannot be read, rDownloader does not start. The message names the setting and
the command that resets it, for example:

```
the stored setting `max_retries` (…) cannot be used: …. To repair it, stop the service and remove
the value so it reads as its default, for example with the sqlite3 shell on the database file:
UPDATE settings SET value_json = json_remove(value_json, '$.max_retries') WHERE key = '…'
```

1. Stop rDownloader.
2. Run the command from **your** message on the database file.
3. Start rDownloader. The setting has its default value again.

Which settings can do this is in the [reference](operating-reference#settings-that-can-stop-the-start). Any
other setting that cannot be read takes its default, and the log warns about it. Open the settings and save
the value again.

### Health check

```bash
curl -fsS http://127.0.0.1:8710/api/v1/health
```

- `200` with `status: "ok"` and the version: everything works.
- `503` with `status: "unavailable"`: rDownloader can no longer write its database. **Nothing it does is
  saved any more.** Restart it and read the log for the reason.

The container image uses this address for its own health check.

### Logs

There are two. The **log** says what rDownloader did. The **audit log** says who asked it to.

#### The log viewer

![The Logs view on its Log tab, beside Diagnostic bundle: the card with the log level and Debug for a while — area, plugin, duration and Start debug — and the notice which area is on debug until when, with End now; below it a filter card for minimum level, component, code, correlation id and a search in messages, with Apply and Clear filters, above the service's recent records](images/screenshots/19-logs.png)

Open **Logs** in the sidebar. You can filter by level, component, code, correlation id and text. Click
**Apply** to filter and **Clear filters** to start again. The arrow of an entry shows more details.

<a id="tracing-a-single-piece-of-work"></a>

**Following one download:** every task has an id that stays the same from adding to unpacking. Copy it from
the audit log (*trace id*) into the filter *correlation id*, and you see only this task.

**Secrets are removed before anything is saved**: passwords, tokens, cookies and similar fields. See
[Redaction](security-and-privacy#redaction).

Logging never slows a download. If there is too much at once, entries are left out, and the page says how
many.

<a id="the-services-own-log-output"></a>

#### The log level

The log level decides how much is recorded: **Error**, **Warning**, **Info** (the default) or **Debug**. You
set it at the top of the *Logs* page or under **Settings → System → Logs & retention**. It works at once,
without a restart.

To look for an error, use **Debug for a while**:

1. Choose an area on the *Logs* page, for example plugins, Usenet or the LinkGrabber.
2. Choose 15, 30 or 60 minutes and click **Start debug**.
3. Repeat what went wrong. **End now** stops it early.

Then the old level is back by itself, even if rDownloader was restarted in between. Secrets stay hidden here
too.

If the environment variable `RUST_LOG` is set, it decides. The page shows its value, and you cannot change
the level there. See [The log output and RUST_LOG](operating-reference#the-log-output-and-rust_log).

#### The audit log

![The Audit log: a filter card for action, outcome, actor, channel, target type, target id and trace id, with Apply, Clear filters and Export, above records of sign-ins, a settings change and a created token, each row opening behind the chevron](images/screenshots/20-audit-log.png)

Open **Audit log** in the sidebar. It shows who did what, from where, and how it ended: sign-ins, tokens,
settings, plugins and repositories, deleted downloads and storage, restored backups.

- Filter by action, outcome, actor, channel, target and trace id. **Export** saves what the filter shows.
- The **channel** says how something came in: web interface or REST, an assistant over MCP, browser
  extension or desktop agent, a SABnzbd or qBittorrent client, or rDownloader itself.
- Passwords, tokens and signed links never appear here.

No single entry can be changed or deleted. Old entries go after the time you set, and you can only
[clear the whole log](#clearing-logs-audit-records-and-statistics). The audit log does not protect against
somebody who can open the database file itself.

### The diagnostic bundle

The diagnostic bundle is a ZIP file for a support request. **It stays on your machine.** rDownloader never
uploads it.

1. Open **Logs** and the tab **Diagnostic bundle**.
2. Click **Preview contents**. You see every file, what is in it and what was removed.
3. Untick what the recipient should not get.
4. Click **Create bundle**. The file is saved as `diagnostics/rdownloader-diagnostics-<UTC>.zip` in the data
   folder.

If something changed since the preview, you are asked to look at it again.

**These are never in it:**

- the content and the names of downloaded files, package names and folders
- names of subscriptions and news servers, Usenet message ids
- passwords, tokens, API keys, cookies, certificates, and full addresses that contain sign-in data
- titles, texts and addresses of notifications

A title that is written as plain words in an error message can remain. So look at the preview before you
pass the file on. Every file in the bundle is described in the
[reference](operating-reference#what-is-in-the-diagnostic-bundle).

### About rDownloader

**Settings → About rDownloader** shows the version, **Commit**, **Built**, **Plugin contract** and
**Platform**. Quote these in a bug report. The page also has the addresses of the project, the author
(Alexander Herling / DEGOYA.digital), and the tab **Licenses** with everything rDownloader contains.

## The data folder and maintenance

### The data directory

Everything rDownloader needs is in one folder. In Docker it is `/config`. Where it is on your system is
under [Where the data lives](installation#installed-or-portable-where-the-data-lives).

```
data/
  rdownloader.sqlite3     the database
  secrets/                the encrypted credentials
  plugins/                installed plugins
  plugin-cache/           compiled plugins, made again when missing
  plugin-repositories/    the last checked list of each plugin repository
  torrents/               uploaded .torrent files
  torrent-session/        the state of the torrents
  tools/<name>/<version>/ tools rDownloader downloaded itself
  scripts/                your scripts
  passwords.txt           the archive password list
  vendor/                 helper programs you placed there
  diagnostics/            diagnostic bundles
  pre-migration/          database copies from before a new version changed the database
  pre-update/             the backup before each update rDownloader installed itself
  update/                 an update being installed
  local-control.json      while rDownloader runs: the key for `rdownloader stop`
```

What you should back up is under [Backup and restore](backup-and-restore#copying-the-data-folder-yourself).

**Only one rDownloader may use a data folder.** A second one stops with *another rDownloader service already
runs on …*. Some network shares cannot lock files. rDownloader then starts with a warning, and you have to
make sure yourself that only one runs.

### Cleaning up the data folder

rDownloader cleans up by itself, ten minutes after every start and then once a day. To do it now:

1. Open **Settings → System → Logs & retention** and go to **Update backups, plugin cache and database**.
   The card shows how big each part is and how much of it can go.
2. Click **Clean up now** and confirm.

![The card Update backups, plugin cache and database: the space before updates, before database upgrades and in the plugin cache, the stored events, the subscription archive and the database file, each with what is removable, Clean up now, and the fields Keep the newest copy and Keep skipped subscription entries whole](images/screenshots/68-settings-system-cleanup.png)

Downloads, settings and open subscription entries are not touched. This is what goes:

| Part | What is removed |
| --- | --- |
| **Before updates**, **Before database upgrades** | Older copies, once the last update has proved itself. The newest one goes after the time in **Keep the newest copy** |
| **Plugin cache** | Compiled code of plugins that are no longer installed, and the least used part above 256 MiB |
| **Subscription archive** | Title, link and details of old skipped or dismissed entries. They still do not come back |
| **Database file** | Free space inside the file goes back to the disk |

Two times can be set, each up to 3,650 days. `0` means keep for good:

- **Keep the newest copy**: 14 days
- **Keep skipped subscription entries whole**: 30 days. See
  [Subscriptions](subscriptions#every-item-exactly-once)

As long as the last update has not proved itself, or if it failed, all copies stay. The details, and what a
very old database needs, are in the [reference](operating-reference#cleaning-up-in-detail).

### Clearing logs, audit records and statistics

To start with an empty log, click **Clear** under **Settings → System → Logs & retention**. The log, the
audit log and the statistics each have their own button, with the number of entries beside it.

> **What you clear is gone for good.** Clearing the statistics also removes the all-time totals, and the
> counters for Prometheus start at zero. Tell your monitoring first.

You are asked first, and **Clear for good** does it. Downloads, queue, accounts, categories and settings
stay. The emptied audit log starts with an entry that says who cleared it, when, and how many entries went.

The notification history has its own **Clear** under
[**Settings → Notifications → History**](notifications#history). Over REST and MCP, clearing needs
the administration permission and an explicit confirmation.

<a id="restarting-and-what-survives-it"></a>

### After a restart

Downloads continue where they were, and so do unpacking, seeding and jobs at a provider. The queue, the
priorities and your sign-in stay. A storage root that is blocked for lack of space stays blocked.

A few things are lost on purpose. They are listed under
[What is not persisted](defaults-and-limits#what-is-not-persisted). How to restart is under
[Restarting when needed](updates#restarting-when-needed).

### Upgrading

See [Updates](updates). To do it by hand, [back up](backup-and-restore) first, stop rDownloader, replace the
program and start it again. **The first start changes the database, and that cannot be undone.**

That start also installs newer versions of the bundled plugins. A plugin version that the new rDownloader
cannot load is removed as soon as there is one that works.

### Resetting

The button at the top of **Settings → System** puts every setting back to its default. Accounts, servers,
storage roots, categories, rules, subscriptions, the queue and its history, files and the audit log stay.

> **To start completely fresh**, stop rDownloader and delete the data folder. That destroys the queue, the
> history, your credentials and the installed plugins.

## Related pages

- [Troubleshooting](troubleshooting)
- [Operating reference](operating-reference)
- [External tools](external-tools)
- [Backup and restore](backup-and-restore)
- [Defaults and limits](defaults-and-limits)
- [Security and privacy](security-and-privacy)
