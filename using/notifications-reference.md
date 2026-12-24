# Notifications reference

This page is for looking things up: events, placeholders, message formats, limits and error messages. To set
up notifications, start with [Notifications](notifications).

## Limits at a glance

| What | Value |
| --- | --- |
| Name of a target | 1 to 100 characters |
| Own title | 200 characters as you write it, 250 once the placeholders are filled |
| Own text | 2,000 characters. Once filled, also at most 4,000 bytes |
| Delivery attempts | 6 |
| Entries shown in the history | 50 |
| Stored answer of a target | 500 characters |
| Telegram message | 3,800 characters. The rest is cut, because Telegram refuses more than 4,096 |
| Run time of Apprise | 60 seconds |
| Path mapping | 4,096 characters over several lines |
| Library section | One line of 256 characters |

## The fields of a target

| Field | What it is |
| --- | --- |
| **Name** | Your name for the target. Rules show it |
| **Kind** | Webhook, E-mail (SMTP), Apprise or Plugin destination. **Browser push** is created by the first browser that turns push on |
| **URL**, **SMTP host**, **Service** or **Destination** | The address. The label depends on the kind. Always required, except for Browser push |
| **Signing secret**, **Password**, **Apprise target URL** or **Token** | The secret. The label depends on the kind |
| **Plugin** | Only for Plugin destination: which plugin delivers. The kind is offered once such a plugin is installed |
| **Enabled** | A target that is switched off keeps its waiting deliveries until you switch it on again |

A test can fail with a reason such as `Discord answered 404` or `Resolver HTTP header is not allowed`.

## All events

Each event comes once, when something changes. If a rule has no ticked events, it sends every event except
those marked *only if ticked*.

### Downloads and the queue

| Event | Code | Severity | When it comes |
| --- | --- | --- | --- |
| *Package finished* | `package_completed` | info | A package has finished. Once, not again for later steps |
| *Package failed* | `package_failed` | error | Every file of a package has failed. Names the number of failed files. Also comes, with a text of its own, when a package is [not unpacked](post-processing#not-unpacked) |
| *Storage out of space* | `storage_blocked` | warning | A storage root has less free space than its threshold and takes no new work. Names the root and its folder. No message when there is space again |
| *Traffic budget used up* | `budget_exhausted` | warning | [See below](#traffic-budget-used-up) |
| *Captcha waiting* | `captcha_waiting` | warning | *A captcha is waiting*: the first one starts to wait. *Captcha not answered in time*: the last one ran out. Nothing is sent for the ones between |
| *Power action pending* | `power_pending` | warning | A countdown to standby or shutdown starts or is cancelled |
| *Usenet download beyond repair* | `usenet_job_hopeless` | error | [See below](#usenet-download-beyond-repair) |
| *Stop mark reached* | `stop_mark_reached` | info | [See below](#stop-mark-reached) |
| *Queue paused* | `queue_paused` | info | The queue pauses. *Only if ticked* |
| *Queue resumed* | `queue_resumed` | info | The pause ends, for whatever reason. *Only if ticked* |
| *Queue finished* | `queue_finished` | info | Nothing waits, downloads or is post-processed any more. *Only if ticked* |

The three queue events have no category. Each comes once per change. A second pause on top of the first adds
nothing. A used-up traffic budget sends *Traffic budget used up* instead of *Queue paused*.

### Activity

| Event | Code | When it comes | Category |
| --- | --- | --- | --- |
| *Download started* | `download_started` | A download begins to transfer. Going on after a pause or a retry does not count. *Only if ticked* | The package's |
| *Links added* | `links_added` | Links arrive in the [LinkGrabber](linkgrabber). Says how many and from where. *Only if ticked* | None |
| *Stream recorded* | `stream_recorded` | A [livestream recording](livestreams) has finished | The package's |
| *Subscription found new items* | `subscription_matched` | A [subscription](subscriptions) accepted new items | The subscription's |

All four have the severity info.

**Many starts or links arrive as one message.** rDownloader collects them per event and category until
nothing new has come for ten seconds, but for one minute at most. The message gives the total and the first
names.

### Operational events

These come from the background. They have **no category**, so a rule for one category never sends them.

| Event | Code | Severity | When it comes | Once per |
| --- | --- | --- | --- | --- |
| *Scheduled backup failed* | `backup_failed` | error | A scheduled [full backup](backup-and-restore) failed or reached only some destinations | backup |
| *Backup verification failed* | `backup_verify_failed` | error | A scheduled check found an archive changed, unreadable or missing | check |
| *rDownloader update available* | `update_available` | info | The [update check](updates) found a newer version, or its [automatic install](updates#installing-updates-automatically) begins | version |
| *rDownloader update installed* | `update_installed` | info | A newer version is running | version |
| *rDownloader update failed* | `update_failed` | error | An update did not go ahead or was taken back | version |
| *rDownloader restarts* | `service_restarting` | info | rDownloader [restarts to apply](updates#restarting-when-needed) a plugin change, by **Restart now**, from the tray or by itself. Arrives after the restart at the latest | restart |
| *Plugin update available* | `plugin_update_available` | info | An update waits for you, because it is set to manual or [claims more](installing-and-trust#updates-that-claim-more). Names what is new. Also comes when a bundled plugin was updated to a version that claims more | plugin and version |
| *Automatic plugin update failed* | `plugin_update_failed` | error | An automatic update could not be fetched or installed. The old version keeps running | plugin and version |
| *Account expiring* | `account_expiring` | warning | The premium time ends within seven days or has ended | account and end date |
| *Account no longer signs in* | `account_invalid` | error | The account was refused, or its sign-in token cannot be renewed. Also when a [Usenet server](usenet#when-something-goes-wrong) refuses the login; it names the server, never the login | account and day |
| *Usenet server quota used up* | `usenet_quota_reached` | warning | A Usenet server used up its [quota](usenet#traffic-and-quota-per-server). It then serves as a backup only or pauses, as you set it | limit reached |

- Each of these reaches a rule once, even after a restart or after you cleared the history.
- A backup or check that you start yourself sends nothing. Neither does a plugin update that installs itself
  without a problem.
- **rDownloader learns about an expiring account only when the account is checked.** Click **Test** under
  **Settings → Accounts**. It does not sign in by itself, because the hoster may ask for a captcha. Accounts
  that use a token, such as debrid services, report a failed renewal by themselves.

### Traffic budget used up

`budget_exhausted` comes when the active [bandwidth profile](bandwidth-and-power#traffic-budgets) has used
up its daily or monthly budget. It comes once per profile and period. Another profile, the next day or the
next month can send it again. So does a restart while the budget is used up. The budget counts from the
moment you switch the profile on.

### Usenet download beyond repair

`usenet_job_hopeless` comes when a Usenet download is stopped because
[more is missing than can be repaired](usenet#a-download-that-cannot-be-repaired-stops-early). The text
names the missing and the available blocks. The event has the category of the package. The package also
fails, so *Package failed* comes too.

### Stop mark reached

`stop_mark_reached` comes when the queue pauses at its [stop mark](download-queue#controls): the marked file
is done, or nothing of the marked package waits or runs any more. The text names the file or package. The
event has the category of the package and comes once per mark.

## Placeholders

These are for [Own title and Own text](notifications#own-wording).

| Placeholder | Holds | Example |
| --- | --- | --- |
| `{event}` | The event's code, such as package_completed | package_completed |
| `{severity}` | info, warning or error | info |
| `{time}` | When it happened, HH:MM in the service's time zone | 14:32 |
| `{date}` | The day it happened, YYYY-MM-DD in the service's time zone | 2026-10-13 |
| `{title}` | The built-in title | Package finished: Holiday photos |
| `{message}` | The built-in text | Holiday photos (completed) |
| `{budget_used}` | Traffic of the active budget used so far, empty without one | 12.5 GiB |
| `{budget_left}` | Traffic of the active budget left | 37.5 GiB |
| `{budget_limit}` | The active budget's limit | 50.0 GiB |
| `{budget_period}` | The active budget's period, daily or monthly | monthly |
| `{package}` | The package's name | Holiday photos |
| `{file}` | The file's name | IMG_2048.jpg |
| `{category}` | The category's name | Pictures |
| `{state}` | The package's state, such as completed, failed or not_unpacked | completed |
| `{size}` | The size, such as 1.4 GiB | 1.4 GiB |
| `{path}` | The folder on disk | /downloads/Pictures/Holiday photos |
| `{error}` | What went wrong | The server refused the request (403) |
| `{storage_target}` | The storage root or backup destination | Downloads |
| `{version}` | The version | 1.28.0 |
| `{plugin}` | The plugin's name | Example Hoster |
| `{account}` | The account's label and provider, never its user name. For a Usenet server, its name | Main (example.com) |
| `{reason}` | Why the queue paused: manual, automation, schedule, stop_mark or game_mode | schedule |
| `{count}` | How many times the event happened in the burst: imports or starts | 3 |
| `{items}` | Links or downloads in the burst altogether | 12 |
| `{names}` | The burst's first names: the files started, the rest as and N more, or the links' sources | clipboard, browser extension |

Every event fills `{event}`, `{severity}`, `{time}`, `{date}`, `{title}`, `{message}`, `{budget_used}`, `{budget_left}`, `{budget_limit}`, `{budget_period}`.

| Event | Also fills |
| --- | --- |
| `package_completed` | `{package}`, `{category}`, `{state}`, `{size}`, `{path}` |
| `package_failed` | `{package}`, `{category}`, `{state}`, `{size}`, `{error}` |
| `storage_blocked` | `{storage_target}`, `{path}` |
| `budget_exhausted` | (nothing more) |
| `captcha_waiting` | (nothing more) |
| `power_pending` | (nothing more) |
| `backup_failed` | `{error}` |
| `backup_verify_failed` | `{storage_target}`, `{error}` |
| `update_available` | `{version}` |
| `plugin_update_available` | `{plugin}`, `{version}` |
| `plugin_update_failed` | `{plugin}`, `{version}`, `{error}` |
| `update_installed` | `{version}` |
| `update_failed` | `{version}`, `{error}` |
| `service_restarting` | (nothing more) |
| `account_expiring` | `{account}` |
| `account_invalid` | `{account}`, `{error}` |
| `usenet_job_hopeless` | `{package}`, `{category}` |
| `usenet_quota_reached` | (nothing more) |
| `stop_mark_reached` | `{package}`, `{file}`, `{category}` |
| `download_started` | `{count}`, `{items}`, `{names}`, `{file}`, `{package}`, `{category}` |
| `links_added` | `{count}`, `{items}`, `{names}` |
| `stream_recorded` | `{file}`, `{package}`, `{category}`, `{size}` |
| `subscription_matched` | `{category}` |
| `queue_paused` | `{reason}` |
| `queue_resumed` | (nothing more) |
| `queue_finished` | (nothing more) |

`download_started` and `links_added` arrive in bursts, one notification each, worded when the burst closes. A burst of one start also fills `{file}`, `{package}` and `{category}`; a burst of several leaves them empty.

Rules for own wording:

- A click on a placeholder inserts it at the cursor of the field you used last. Selected text is replaced.
- A placeholder that an event does not fill stays empty. If the whole title or text comes out empty, the
  built-in one is sent.
- To write a brace, double it: `{{` and `}}`. Plugin targets then show the opening one
  [as `❴`](#braces-and-secrets).
- There are no conditions and no loops. No placeholder contains a secret.
- The budget placeholders belong to the active [bandwidth profile](bandwidth-and-power#traffic-budgets).
  With a daily and a monthly budget, the one with less left counts.
- The text is filled once, when the notification is queued. A retry sends the same words.
- Line breaks in names become spaces.
- In a webhook, your wording fills only `title` and `body`.
- The summary after quiet hours keeps its own text.
- Error codes, the words of an error and your own wording are not translated when you choose another
  [language](notifications#language-of-the-notifications). A notification that is already waiting keeps its
  words.

Over the API and MCP, the fields are `title_template` and `body_template`. The list of placeholders is at
`GET /api/v1/notifications/placeholders` and in the tool `list_notification_placeholders`.

### Shortened addresses

If a name or an error in a message contains the address of a download, it is sent shortened: scheme, host and file name, without
login, path, parameters and fragment. This holds for every target, webhooks included. Text you write yourself is sent as you wrote
it.

## When a delivery is retried

The waits are about 1, 2, 4, 8 and 16 minutes, each up to 10 % shorter or longer. After the sixth failed
attempt the delivery is **Failed**.

| Target | Tried again | Failed at once |
| --- | --- | --- |
| Webhook | 5xx, 408, 429, no connection | Other 4xx answers, a [refused address](#allowed-addresses) |
| E-mail | Everything else | A permanent refusal by the server (5xx) |
| Plugins (ntfy, Telegram, Discord, Plex, Jellyfin, Emby) | 429, 5xx, no network, and errors the plugin cannot judge | Any other refusal, such as a rejected token, a wrong chat id or a deleted Discord webhook |
| Apprise | **Every error**, because a wrong token and an outage look the same | – |

A target whose plugin is no longer installed fails at once. A slow target delays neither other targets nor
your downloads. The same event is sent at most once per rule, even across a restart.

**After quiet hours**, each target gets one summary: *While it was quiet: N notifications*. It names the
first five and how many more there are. It has the severity of the most serious one, so a rule or a browser
that would let that one through lets the summary through.

## Clearing the history

Both buttons need the administration area. The audit log records them with the number of removed entries.

- **Clear** opens *Clear the notification history?*, then **Clear for good**. Deliveries that are **Queued**
  or **Retrying** stay. So do targets, rules, logs and statistics.
- **Discard pending** appears only while deliveries are **Queued** or **Retrying**. It opens *Discard the
  pending notifications?*, then **Discard for good**. A delivery that is being sent at that moment still
  goes out, but its result is not recorded.

The answer of a target is shortened to 500 characters, and secrets are blacked out before it is stored. The
row also shows the HTTP status, if there was one.

## Allowed addresses

| Address | Plugin targets (ntfy, Plex, Jellyfin, Emby) | Webhook |
| --- | --- | --- |
| On the internet | Only `https` | `http` or `https` |
| In your own network | `http` or `https` | `http` or `https` |
| This computer, such as `http://localhost:2586` | Yes | Yes |
| rDownloader's own ports (web interface, API, Click'n'Load) | Refused when you save | Refused when a message is sent |
| Link-local addresses (`169.254.…`, `fe80:…`) | Refused when you save | Refused when a message is sent |

Your own network means a private address, `localhost`, a name that ends in `.lan` or `.local`, or a name
without a dot, such as `http://ntfy:2586` in a Docker network. If you enter a name, the address behind it is
checked too.

**Outside your own network, a token would travel readable over `http`.** rDownloader therefore refuses such
an address when you save it: *A notification destination outside your own network needs https*.

**You can save a webhook with a refused address.** Only the test or the first message fails, and the history
names the reason.

A plugin target reaches only the one host in its address. The token goes nowhere else, and a redirect to
another host is not followed. A webhook follows no redirect at all.

## Message formats

### ntfy

The title becomes ntfy's title. The code of the event, such as `package_completed`, becomes its tag. A bare
topic name as **Destination** means ntfy.sh; `https://ntfy.sh/my-downloads-x7q2` works too. The token is
sent as `Authorization: Bearer <token>`.

| Setting | Default |
| --- | --- |
| **Priority for info messages** | 2 |
| **Priority for warnings** | 3 |
| **Priority for errors** | 4 |
| **Fixed priority** | *Not set*. If set, it applies to every message instead of the three above |

The scale runs from *1 – min (silent)* to *5 – max (overrides do-not-disturb)*.

### Telegram

The title is bold and the text is on the next line. An error starts with ⛔, a warning with ⚠. The message
uses Telegram's HTML mode. `<`, `>` and `&` in names are made safe, so a name cannot change the formatting.

- `This destination has no usable chat id`: the **Destination** is not a number or an `@name`. Nothing was
  sent.
- `This destination has no bot token stored`: the **Token** is missing.

### Discord

The message is a card with title, text, the code of the event in the footer and a coloured stripe: red for
errors, amber for warnings, blue for the rest. Formatting in names is switched off, so a package called
`@everyone` alerts nobody. Long text is cut to what Discord accepts.

### E-mail

The subject is the title, and the mail holds the text as plain text. An empty **Port** means 587 for
STARTTLS, 465 for implicit TLS and 25 for none. Username and password are sent only if both are stored.

### Push messages

Each message is encrypted for one browser and signed with a key of your installation. The key is made on
first use and kept in the vault. You need no account with anyone. The browser's own push service only
carries the message.

The first browser creates the target **Browser push** and a rule of the same name. No event is ticked in
this rule, so it leaves out the five events marked *only if ticked* under [All events](#all-events). A
device receives an event only if the rule sends it **and** the device wants it. Further browsers join this
target.

A browser that no longer accepts messages is removed by itself. To remove a lost device, use
[MCP](mcp-server) (`delete_web_push_subscription`) or the REST API.

## Apprise in detail

- rDownloader looks for `apprise` like for its other tools. See
  [Where a tool is looked up](external-tools#where-a-tool-is-looked-up). A changed vendor
  folder applies without a restart. `rdownloader doctor` also shows path and version. The Docker image
  contains a fixed version.
- Apprise is started once for each message. After 60 seconds it is stopped, and the delivery counts as
  failed. It also stops when rDownloader stops.
- The target URL is passed in the environment variable `APPRISE_URLS`, never as an argument. Other users of
  the computer could read an argument.
- `apprise is not installed or not configured` means that it was not found. Otherwise you see what Apprise
  printed, with the target URL masked.
- **Every error is tried again.** A wrong URL becomes **Failed** only after the sixth attempt. If you are
  unsure, try the URL with the `apprise` command first.
- A target can use another `apprise` program: `config.executable`, only over the API and MCP. **To set or
  change this path, you need the administration area (`api:admin`).** A path that no administrator saved is
  never started, and the delivery fails with that reason.

## Webhook format

Each delivery is a `POST` with `Content-Type: application/json`:

```json
{
  "event": "package_completed",
  "title": "Package finished: Holiday 2026",
  "body": "Holiday 2026 (completed)",
  "idempotency_key": "<rule id>:<event id>",
  "version": 1,
  "occurred_at": "2026-11-25T14:32:07Z",
  "package_id": "<package id>",
  "download_id": null
}
```

| Field | What it holds |
| --- | --- |
| `event` | The code from [All events](#all-events). A test sends `test` with the title `rDownloader test` |
| `idempotency_key` | The same for every attempt of one delivery |
| `version` | The version of this format. It goes up when a field is removed or changes its meaning, not when one is added |
| `occurred_at` | When the event happened. It stays the same on a retry. A summary gives the time of its first notification. In a message from an [automation](automation) it is the moment of sending, so it differs on a retry |
| `package_id`, `download_id` | The ids in the [REST API](rest-api). `null` if the event has none |

| Header | When | What it holds |
| --- | --- | --- |
| `X-RDownloader-Timestamp` | Always | The time of this attempt, in seconds since 1970 |
| `X-RDownloader-Idempotency-Key` | Always | The same for every attempt, so the receiver can drop a repeat |
| `X-RDownloader-Signature` | With a signing secret | `sha256=<hex>`: HMAC-SHA256 over the exact bytes of the body |
| `X-RDownloader-Timed-Signature` | With a signing secret | `t=<seconds>,v1=<hex>`: HMAC-SHA256 over `<seconds>.<body>` |

The secret itself is never sent. Any 2xx answer counts as delivered. Of a failed answer, only the first 8
KiB are read.

### Checking the signature

**Check the signature over the raw body, before you parse it.** JSON that was written again does not match.
In Python:

```python
import hashlib, hmac

def is_genuine(raw_body: bytes, header: str, secret: str) -> bool:
    expected = "sha256=" + hmac.new(secret.encode(), raw_body, hashlib.sha256).hexdigest()
    return hmac.compare_digest(expected, header)
```

An attacker could record a message and send it again. To refuse that, check the timed signature and its age.
Five minutes leave room for clocks that differ:

```python
import hashlib, hmac, time

def is_fresh(raw_body: bytes, header: str, secret: str, tolerance: int = 300) -> bool:
    parts = dict(part.split("=", 1) for part in header.split(","))
    signed = parts["t"].encode() + b"." + raw_body
    expected = hmac.new(secret.encode(), signed, hashlib.sha256).hexdigest()
    return hmac.compare_digest(expected, parts["v1"]) and abs(time.time() - int(parts["t"])) <= tolerance
```

The time is that of the attempt. A retry half an hour later has a new time and is not refused.

## Media servers

Plex, Jellyfin and Emby act only on *Package finished*. Every other event counts as delivered and does
nothing.

If the server is behind a reverse proxy with a path, such as `https://media.example.org/jellyfin`, enter the
whole address. A destination that is not an address is refused when you save.

### Plex without a token

Plex can let a network in without a sign-in. Then leave **Token** empty:

1. In Plex Web, open **Settings → Network → Show Advanced → List of IP addresses and networks that are
   allowed without auth**.
2. Enter your network, such as `192.168.1.0/24`. For a Docker network it is `172.16.0.0/12`. The
   `plexinc/pms-docker` image takes it as `ALLOWED_NETWORKS`.
3. As **Destination**, use the server's **IP address**, such as `http://192.168.1.20:32400`. With a name
   such as `http://plex:32400`, Plex treats the request as coming from outside and answers 401. In Docker,
   use the IP address of the Plex container.

Such a server **ignores the token**. A wrong token goes unnoticed, and the scan runs anyway.

### Scan only the new folder

A large library takes a while to scan. With these fields of the target, the server looks only at the new
package:

- **Path mapping** (all three): rDownloader's path, `=`, and the path the media server sees for the same
  folder. For example `/downloads=/data/movies`. Write one line per folder. The longest path that fits
  counts.
- **Library section** (Plex only): the number of the Plex library. Plex Web shows it as `source=<number>` in
  the address of the library. **Without it, Plex still scans every library.**

If no line fits a package, the whole library is scanned. Jellyfin and Emby scan the folder that holds the
new one. Plex scans only the new folder in that section. A text that is too long or contains control
characters is refused when you save.

![The Edit target form for the Plex destination Plex (demo): the plugin Plex, the library section, and Path mapping with a line per folder, the download folder on the left and Plex's folder on the right of the equals sign, above Enabled and Save](images/screenshots/71-settings-notifications-path-mapping.png)

### When the library does not update

Look at **Settings → Notifications → History**:

| You see | What it means | What to do |
| --- | --- | --- |
| **Delivered**, but the film is missing | The folder belongs to no library | Put the download folder inside a library folder |
| **Delivered**, but every library is scanned | No line of the **Path mapping** fits, or a Plex target has no **Library section** | [Add them](#scan-only-the-new-folder) |
| **Failed**, `Jellyfin answered 401` (or `Emby`, `Plex`) | The key is wrong or deleted. For Plex, also a name instead of an IP address without a token | Create a new key and enter it |
| **Retrying**, `No route to host`, `Connection refused` or a timeout | The server cannot be reached | Check the address and whether the server runs |
| **Failed**, *This destination has no API key stored* | The key is missing | Edit the target and enter it |

![Settings → Notifications → History: the deliveries for a test package — most of them Delivered, one Failed with Jellyfin answering that it was unauthorized, one Retrying with a No route to host error](images/screenshots/55-notification-deliveries-media.png)

### Docker example

```yaml
services:
  rdownloader:
    image: ghcr.io/degoya/rdownloader:latest
    volumes:
      - ./config:/config
      - /srv/media/movies:/downloads
  jellyfin:
    image: jellyfin/jellyfin:latest
    volumes:
      - ./jellyfin-config:/config
      - /srv/media/movies:/data/movies
```

In Jellyfin, the *Movies* library points at `/data/movies`. The target's destination is
`http://jellyfin:8096`, because containers of one compose project find each other by name. With the path
mapping `/downloads=/data/movies`, Jellyfin scans only the new film's folder. Emby works the same way.

If you download into another [storage root](storage-categories-and-rules), mount that folder into both
containers.

rDownloader gives each package a folder of its own, such as *Film Name (2026)/*. That is the layout the
three servers expect for films. This is how a film looks when the server has recognised it:

![Jellyfin's page for Big Buck Bunny: the Big Buck Bunny logo over a still of the film, its year and length, the plot summary, the English subtitles that came with the torrent, director Sacha Goedegebure and the studio Blender Foundation](images/screenshots/57-jellyfin-big-buck-bunny.png)

## Tab, push, agent and extension

Nothing is announced twice:

- With several tabs open, only one of them shows a message.
- What push already sends to this browser is not repeated by a tab.
- While the [capture agent](capture-agent) is connected, it alone announces the links that
  arrive.
- What the [browser extension](browser-extension) hands over is announced only by the
  extension. That covers its context menu, its popup, Click'n'Load and files.

A tab reports failed downloads once per package, with the number of failed files. It reports the finished
queue only when nothing waits any more, and at most once in ten minutes. A pause does not count as finished.

Quiet hours also hold back the messages of the tab and the agent.

## Braces and secrets

**In plugin targets, every `{` in the title and the text is shown as `❴`.** So is `%7B`, which is another
way to write it. A package called `Holiday {2026}` arrives as `Holiday ❴2026}`.

The reason: a plugin writes a mark such as `{{secret}}` where the token belongs, and rDownloader fills it
in. Names of packages, files and feeds come from other people. A release called `Release {{secret}}` could
otherwise publish your token in the chat. The destination is used exactly as you entered it.

A plugin never sees its token. rDownloader fills it in on the way out, only for the hosts the plugin is
allowed to reach or the one host in the destination.

Secrets are never returned by the API. See [Backup and restore](backup-and-restore) for backups
without secrets.
