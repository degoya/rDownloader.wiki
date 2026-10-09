# Notifications

rDownloader delivers notifications **server-side**, with a persistent history — so a finished
download reaches you with the browser closed. Configure it under **Settings → Notifications**,
which has three parts: **targets** and **rules** on the tab **Targets & rules**, and the
**history** on the tab **History**.

This is separate from the browser notifications the web interface raises for itself (links
arrived, queue finished, download failed); those need only a permission under
**Settings → Interface**.

## Targets

![Settings → Notifications & webhooks: the form for a new webhook target and two demo targets](images/screenshots/44-settings-notifications.png)

A target is a destination. The **New target** form asks for:

| Field | What it is |
| --- | --- |
| **Name** | Your label, 1 to 100 characters. Rules name their target by it |
| **Kind** | **Webhook**, **E-mail (SMTP)**, **Apprise** or **Plugin destination** |
| The address field | Its label follows the kind: **URL**, **SMTP host**, **Service** or **Destination**. Always required |
| The secret field | Its label follows the kind: **Signing secret**, **Password**, **Apprise target URL** or **Token** |
| **Plugin** | Only for **Plugin destination**: which installed notifier delivers |
| **Enabled** | A switched-off target keeps its queued deliveries until it is switched on again |

**Plugin destination** is offered only while at least one notifier plugin is installed. Three are
bundled — Discord, Telegram and ntfy — so an ordinary installation has it. A notifier installed
while the service runs may need a restart of the service before a target can use it.

**The secret goes straight into the encrypted vault.** When you edit a target the secret field
starts empty; leave it empty to keep the stored one.

**Duplicate** copies a target under a free name and opens the copy in the form — **without its
secret**, which you enter again. Rules can be duplicated the same way.

The setup guides below go through each kind:

- [Discord](#discord)
- [Telegram](#telegram)
- [ntfy](#ntfy)
- [Webhook](#webhook)
- [E-mail (SMTP)](#e-mail-smtp)
- [Apprise](#apprise)

Then [add a rule](#rules) — **a target without a rule receives nothing but tests.**

## Discord

The **Discord** plugin posts to a channel through a Discord webhook. Tried against a real Discord
server.

1. In Discord, open the channel's settings (**Edit Channel**) → **Integrations** → **Webhooks** →
   **New Webhook**. Give it a name if you like, then press **Copy Webhook URL**. Creating a
   webhook needs the *Manage Webhooks* permission on that server.
2. The copied URL looks like
   `https://discord.com/api/webhooks/123456789012345678/AbCdEf…`. You need only **the part after
   `/api/webhooks/`**: `123456789012345678/AbCdEf…` — the webhook id, a slash, the webhook token.
3. In rDownloader, **Settings → Notifications → Targets & rules → New target**:
   - **Kind:** Plugin destination
   - **Plugin:** Discord
   - **Token:** the `<id>/<token>` part from step 2 — **not the full URL**. The plugin puts it
     behind `https://discord.com/api/webhooks/` itself; a full URL there produces an address
     Discord rejects.
   - **Destination:** anything, for example `#downloads`. The field is required, but the Discord
     plugin does not use it — the webhook alone decides which channel receives the message.
4. **Create target**, then [send a test](#testing).

The message arrives as an embed: the title, the text below it, the event name in the footer, and a
coloured stripe — red for errors, amber for warnings, blue for everything else. Discord markdown
in a package name is neutralised, so a release called `@everyone` mentions nobody. Long text is
cut to what Discord accepts.

If Discord answers 401 or 404, the webhook was deleted or the token is wrong: create a new one
and paste its tail into **Token**.

## Telegram

The **Telegram** plugin sends through a bot you create, to a chat you name. It needs two values:
the bot token (secret) and the chat id (not secret).

1. **Create the bot.** In Telegram, open a chat with **@BotFather**, send `/newbot`, and answer
   its two questions — a display name and a username ending in `bot`. BotFather replies with the
   bot token, which looks like `123456789:AAH…`.
2. **Find the chat id.** A bot cannot write to anyone first, so:
   - *To yourself:* open a chat with your new bot and send it any message. Then open
     `https://api.telegram.org/bot<token>/getUpdates` in a browser, with your token in place of
     `<token>`. In the answer, `"chat":{"id":123456789,…}` is your chat id.
   - *To a group:* add the bot to the group and write a message there — mentioning the bot
     (`@yourbot hello`) makes sure it sees it. The group's id in `getUpdates` is **negative**;
     a supergroup's starts with `-100`.
   - *To a public channel:* make the bot an administrator of the channel and use the channel's
     `@username`.
3. In rDownloader, **Settings → Notifications → Targets & rules → New target**:
   - **Kind:** Plugin destination
   - **Plugin:** Telegram
   - **Destination:** the chat id — `123456789`, `-1001234567890` or `@channelname`
   - **Token:** the bot token from step 1
4. **Create target**, then [send a test](#testing).

The **Destination** must be one of those three shapes. Anything else — a space, a slash, a name
without `@` — is not sent at all; the reason reads `This destination has no usable chat id`.
A target without a token fails with `This destination has no bot token stored`.

The message uses Telegram's **HTML parse mode**: the title in bold, the text on the next line,
⛔ in front of an error and ⚠ in front of a warning. `<`, `>` and `&` in a file name are escaped,
so a name cannot turn into markup. Text beyond 3,800 characters is cut off; Telegram refuses
anything over 4,096.

## ntfy

The **ntfy** plugin publishes to a topic on **ntfy.sh** or on an ntfy server of your own.

1. Install the ntfy app on your phone (or open ntfy.sh or your own server in a browser) and
   subscribe to a topic. On ntfy.sh anyone who knows a topic's name can read it, so pick a name
   nobody would guess.
2. In rDownloader, **Settings → Notifications → Targets & rules → New target**:
   - **Kind:** Plugin destination
   - **Plugin:** ntfy
   - **Destination:** a bare topic name, `my-downloads-x7q2`, which means ntfy.sh; or the full
     address of the topic, `https://ntfy.sh/my-downloads-x7q2` or, on your own server,
     `https://ntfy.example.org/downloads`
   - **Token:** leave empty for a public topic. For a reserved or protected topic, an ntfy
     **access token** (`tk_…`); it is sent as `Authorization: Bearer <token>`.
   - **Priority for info messages / warnings / errors:** the ntfy priority each kind of message
     is sent with, from **1 – min** (silent) to **5 – max** (overrides do-not-disturb on the
     phone). Left alone, they are **2**, **3** and **4**.
   - **Fixed priority:** one priority for every message of this target, whatever its severity.
     Leave it at *Not set* to use the three above.
3. **Create target**, then [send a test](#testing).

**Each delivery reaches exactly the one host its destination names**, and the token goes nowhere
else: a redirect from that server to another host is not followed.

**`https` is required** — except inside your own network, where `http://` is accepted: a private
address, `localhost`, a name ending in `.lan` or `.local`, or a single-label service
name such as `http://ntfy:2586` from a Docker network. A server on this machine works
(`http://localhost:2586`), but not on one of rDownloader's own ports — its web interface and API,
or Click'n'Load — and a link-local address never does; both are refused when the target is
saved. Anywhere else the token would cross the
internet readable, so such a destination is refused — already when the target is saved, with
*A notification destination outside your own network needs https*.

The message title becomes ntfy's title and the event name, `package_completed` for example, its
tag. A 429 or a 5xx answer is retried; any other refusal fails at once.

## Webhook

Signed JSON over HTTP, for your own receiver or an automation tool.

1. **Settings → Notifications → Targets & rules → New target**, **Kind:** Webhook.
2. **URL:** the `http://` or `https://` address to post to. Anything else is refused on save.
3. **Signing secret:** a random string you also give the receiver. Optional — without one the
   request carries no signature header.
4. **Create target**, then [send a test](#testing).

The address keeps to the rule for an address you entered yourself: a receiver on your own network
or on this machine is fine, a link-local address and rDownloader's own ports are refused, and the
name is resolved through the same guard. A webhook follows no redirect, and of a failed answer only
the first 8 KiB are read. A refused address is not retried.

Each delivery is a `POST` with `Content-Type: application/json` and this body:

```json
{
  "event": "package_completed",
  "title": "Package finished: Holiday 2026",
  "body": "Holiday 2026 (completed)",
  "idempotency_key": "<rule id>:<event id>"
}
```

The events are `package_completed`, `package_failed`, `storage_blocked`, `budget_exhausted`,
`captcha_waiting`, `power_pending`, `usenet_job_hopeless` and `stop_mark_reached`, and the [operational events](#operational-events)
`backup_failed`, `backup_verify_failed`, `update_available`, `plugin_update_available`,
`plugin_update_failed`, `account_expiring`, `account_invalid` and `usenet_quota_reached`. A test sends `"event": "test"` with the title `rDownloader test`.

Two headers come with it:

- `X-RDownloader-Signature: sha256=<hex>` — HMAC-SHA256 over **the exact bytes of the body**,
  keyed with the signing secret. The secret itself never travels.
- `X-RDownloader-Idempotency-Key` — the same for every attempt of one delivery, so a receiver can
  drop a repeat.

**Verify the signature over the raw body, before parsing it** — re-serialised JSON will not match.
In Python:

```python
import hashlib, hmac

def is_genuine(raw_body: bytes, header: str, secret: str) -> bool:
    expected = "sha256=" + hmac.new(secret.encode(), raw_body, hashlib.sha256).hexdigest()
    return hmac.compare_digest(expected, header)
```

Any 2xx answer counts as delivered. 5xx, 408, 429 and a connection that fails are retried; any
other 4xx means the request itself is wrong and fails at once.

## E-mail (SMTP)

Mail through a server you have an account on.

1. **Settings → Notifications → Targets & rules → New target**, **Kind:** E-mail (SMTP).
2. **SMTP host:** the mail server's host name, `smtp.example.org` — no `smtp://`, no port.
3. **Password:** the account's password (or the app password your provider issues for this).
4. **Sender:** the address the mail comes from. Most servers accept only the account's own.
5. **Recipients:** one or more addresses, comma-separated.
6. **Username:** the account name. Credentials are sent only when both a username and a password
   are stored.
7. **Encryption:** **STARTTLS** (the default), **Implicit TLS** or **None**.
8. **Port:** empty picks 587 for STARTTLS, 465 for implicit TLS and 25 for none.
9. **Create target**, then [send a test](#testing).

The subject is the message title and the mail body its text, as plain text. **None** sends
everything, password included, unencrypted — only for a relay on your own network. A permanent
refusal from the server (a 5xx reply) fails at once; anything else is retried.

## Apprise

[Apprise](https://github.com/caronc/apprise) is a separate command line program that speaks to a
long list of services — Telegram, Discord, Slack, Matrix, ntfy (including self-hosted servers),
Gotify, Pushover, Home Assistant and more. rDownloader hands it one message at a time.

1. **Have Apprise installed.** The [Docker image](docker-and-nas) ships it, at a
   pinned version, so there is nothing to do. The Windows and Linux packages leave it to you: it is
   a Python program, and `pip install apprise` is the usual way. rDownloader looks for `apprise`
   like every other helper — see
   [Where a tool is looked up](external-tools#where-a-tool-is-looked-up) — and a
   changed vendor folder applies without a restart. **Settings → Tools** and `rdownloader doctor`
   show whether it was found, with its path and version.
2. **Write the Apprise URL** for your service, following Apprise's own documentation — for
   Telegram, for example, `tgram://<bot token>/<chat id>`. Try it once by hand with the `apprise`
   command if you are unsure.
3. **Settings → Notifications → Targets & rules → New target**, **Kind:** Apprise:
   - **Apprise target URL:** the URL from step 2. It carries the service's token, so it goes into
     the vault.
   - **Service:** a label for the list, `Telegram` for example. It is shown and not used.
4. **Create target**, then [send a test](#testing).

The target URL is handed to `apprise` **in its environment**, as `APPRISE_URLS`, never as a
command line argument, where any user on the machine could read it in the process list.
An `apprise` run that has not finished after 60 seconds is stopped and counts as a failed
delivery, and a running one is stopped with the service.

A target can name its own `apprise` program instead (`config.executable`, over the API and MCP
only). Setting or changing that path needs the administration area (`api:admin`), and a path only
ever runs once an administrator saved the target with it; a delivery to a target whose path no
administrator saved fails with that reason instead of starting the program.

If Apprise is missing, the reason reads `apprise is not installed or not configured`. When it
runs but fails, the reason is what Apprise printed — on its error output and on its normal output,
where it reports most errors — with the target URL masked.
**Every Apprise failure is retried** — a wrong token and an outage look the same — so a wrong URL
reaches **Failed** only after the sixth attempt.

## Testing

Every target row has a **Send a test** button (the paper-plane icon). It sends
`rDownloader test` — *This is a test notification from rDownloader.* — straight away and shows
what came back:

- *Test notification delivered to "Name".*, or
- *"Name" did not accept the test: …* with the reason — the service's answer, the HTTP status or
  the error, such as `Discord answered 404` or `Resolver HTTP header is not allowed`.

A test needs no rule, ignores quiet hours, also works on a switched-off target, and is **not**
written to the delivery history.

## Braces in notification text

**Every `{` in a notification's text is shown as `❴`** (and so is `%7B`, its percent-encoded
form), in the title and the body alike. A package called `Holiday {2026}` arrives as
`Holiday ❴2026}`.

The reason is the token: a plugin destination's token is filled into a placeholder such as
`{{secret}}` on the way out (see [Secrets](#secrets)). Package names, file names and feed titles
are chosen by somebody else, so without this a release named `Release {{secret}}` would publish
your bot, access or webhook token in the chat, topic or channel. The destination itself is used
exactly as you entered it.

## Rules

A rule routes events to a target, filtered by:

- **event**,
- **category**,
- **minimum severity**.

**One event produces at most one delivery per rule**, even across a restart.

### The `budget_exhausted` event

Raised when the active [bandwidth profile](bandwidth-and-power#traffic-budgets) uses up its daily
or monthly traffic budget — **once per profile and period**. Another profile using up its own
budget raises it again, and so does the next day or month. After a restart inside a used-up period
it is raised once more.

### The `usenet_job_hopeless` event

Raised, with severity **error**, when a Usenet download is stopped because more PAR2 blocks are
missing than its recovery volumes can repair ([Usenet](usenet#a-download-that-cannot-be-repaired-stops-early)).
It belongs to the package's category, and its text names the missing and the available blocks.
The package also ends failed, so a rule that asks for `package_failed` hears about it too.

### The `stop_mark_reached` event

Raised, with severity **info**, when the queue pauses at its [stop mark](download-queue#controls):
the marked file is done, or no file of the marked package waits or runs any more. It belongs to the
marked package's category, and its text names the file or package. Once per mark.

### Operational events

Eight events come from what rDownloader does in the background rather than from the queue. They
belong to **no category**, so a rule restricted to one never receives them.

| Event | Severity | Raised when | Sent once per |
| --- | --- | --- | --- |
| `backup_failed` | error | a **scheduled** [full backup](backup-and-restore) fails, or reaches only some of its destinations | backup run |
| `backup_verify_failed` | error | a **scheduled** verification finds an archive changed, unreadable or gone | verification |
| `update_available` | info | the [update check](updates) finds a newer rDownloader | version |
| `plugin_update_available` | info | the plugin repository refresh finds an update that waits for you — set to manual, or asking for new permissions | plugin and version |
| `plugin_update_failed` | error | a plugin set to update automatically could not fetch or install its update; the installed version keeps running | plugin and version |
| `account_expiring` | warning | an account check reports the premium ending within **seven days**, or already ended | account and end date |
| `account_invalid` | error | an account check refuses the account, or renewing its sign-in token fails for good | account and day |
| `usenet_quota_reached` | warning | a Usenet server used up its [quota](usenet#traffic-and-quota-per-server); it then serves as a backup only or pauses, as set | crossing of the limit |

The checks behind them repeat — the update check and the plugin repository refresh run on their
own intervals — but **each notice reaches a rule once**, even after a restart or after you cleared the
history. A backup or verification you start by hand does not notify: you see its outcome yourself. An
update a plugin installs automatically does not notify either — only one that fails.

**Account expiry is only known when an account is checked**: **Test** under
**Settings → Accounts** reads the premium end the hoster reports. rDownloader does not sign in to
your hosters on its own to find out, because a hoster's sign-in may ask for a captcha. Accounts
that sign in with a token (debrid services) report a failed renewal by themselves.

## Delivery and retries

- A failed attempt that can succeed later is retried after about **1, 2, 4, 8 and 16 minutes**
  (each ±10 %). After the **sixth** failed attempt the delivery is **Failed** — roughly half an
  hour after the first.
- A non-retryable answer from a webhook or a mail server fails at once.
- **A plugin destination's permanent failure** — a rejected Telegram token, a wrong chat id, a
  deleted Discord webhook — is **Failed** with that reason on the first attempt. A temporary one —
  429, a 5xx answer, no network — or one the plugin could not classify is retried as above. A
  target whose plugin is no longer installed fails at once.
- A hanging endpoint delays neither the other targets nor any transfer.
- [Quiet hours](bandwidth-and-power) **group** deliveries instead of dropping them.

## History

**Settings → Notifications → History.** **Delivery history** lists the latest 50 deliveries, newest first. Each row shows:

- the state — **Queued**, **Delivered**, **Retrying** or **Failed**,
- the title, the time of the last change and the number of attempts,
- the HTTP status, where there was one,
- **the reason**: what the target answered, or the error, below the title.

A delivery stuck on **Retrying** with the same reason each time is a configuration problem, not
an outage — fix the target and the next attempt uses the new settings. What a target answers is
**truncated to 500 characters and redacted** before it is stored, so no secret ends up here.

**Clear** beside the list heading empties the history. Its dialog, *Clear the notification
history?*, first says how many finished deliveries will go; **Clear for good** removes them.
Deliveries still **Queued** or **Retrying** stay, and so do the targets, the rules, the logs and the
statistics.

**Discard pending** appears beside it while deliveries are still **Queued** or **Retrying** — for
example after a target was unreachable for a while. Its dialog, *Discard the pending
notifications?*, says how many will never be sent; **Discard for good** deletes exactly those. A
delivery being sent at that very moment still goes out, but its result is not recorded.

Both need the administration area and are recorded in the audit log with the number removed.

## Secrets

Every target secret lives in the encrypted vault as a reference. It is never returned by the API,
never written to a log, and never placed in a backup exported without secrets. See
[Backup and restore](backup-and-restore).

A plugin never sees its token either: the stored value is filled in on the way out, only for the
hosts the plugin's manifest allows or the one host its destination names. See also
[Braces in notification text](#braces-in-notification-text).

## Related pages

- [Automation](automation) — when a notification is not enough and you want an action
- [Bandwidth and power](bandwidth-and-power) — quiet hours
- [The download queue](download-queue) — the browser-side notifications
- [Bundled plugins](bundled-plugins) — the three notifier plugins
- [External tools](external-tools) — where rDownloader looks for a program
- [Backup and restore](backup-and-restore) — the scheduled backup behind `backup_failed`
- [Updates](updates) — the update check behind `update_available`
- [Security and privacy](security-and-privacy)
