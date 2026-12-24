# Notifications

rDownloader can tell you when a download has finished, has failed or needs you. The message goes to your
phone, your mailbox, a chat or a program of your own. The service sends it itself, so it arrives even when
no browser is open.

You need two things, both under **Settings → Notifications → Targets & rules**:

- a **target**: where the message goes
- a **rule**: which events are sent there

<a id="targets"></a>

## Set up your first notification

First decide where the messages should go:

| You want messages in | Use |
| --- | --- |
| This browser, or the installed app on your phone | [Push to this device](#push-to-this-device) |
| The ntfy app on your phone | [ntfy](#ntfy) |
| A Telegram chat, group or channel | [Telegram](#telegram) |
| A Discord channel | [Discord](#discord) |
| Your mailbox | [E-mail (SMTP)](#e-mail-smtp) |
| Slack, Matrix, Gotify, Pushover, Home Assistant and many more | [Apprise](#apprise) |
| Your own program or an automation tool | [Webhook](#webhook) |
| No message, but a fresh library in your media server | [Plex, Jellyfin and Emby](#plex-jellyfin-and-emby) |

If you open rDownloader over `https`, [push to this device](#push-to-this-device) is a good start. It
creates the target and the rule for you. For everything else:

1. For ntfy, Telegram, Discord or a media server, [install the plugin](#install-the-plugin) first.
2. Under **New target**, enter a **Name** of your choice. Fill in the other fields as described for your
   service below. Click **Create target**.
3. Click **Test** on the row of the new target. A test message should arrive.
4. Under **New rule**, enter a **Name**, choose the **Target** and click **Create rule**.

**A target without a rule receives nothing but tests** and what an [automation](automation) sends. A new rule sends all events except five that you
tick yourself. See [Rules](#rules).

![Settings → Notifications & webhooks on its Targets & rules tab, beside History: the Edit target form for the plugin destination Phone push (demo) with its ntfy address, and the list of demo targets, among them the Plex server Plex (demo), each with Test, Duplicate, edit and delete](images/screenshots/44-settings-notifications.png)

Limits, message formats and all events are in the [notifications reference](notifications-reference).

## Install the plugin

This is needed only for ntfy, Telegram, Discord, Plex, Jellyfin and Emby. Their plugins come with
rDownloader but are not installed. Choose them in the setup assistant under *Your services*, or later:

1. Open **Settings → Plugins → Catalogue** and install the plugin.
2. Restart rDownloader. Until then, the page says *Restart to apply*.

**Kind** now offers **Plugin destination** under **New target**. Without an installed plugin, this choice is
missing.

## Push to this device

Push messages arrive while the browser is running, even with no rDownloader tab open. It works best with the
installed app on a phone or desktop. A click opens the matching page.

1. Open rDownloader over **`https`**, or as `localhost` on the same computer. Over plain `http` the switch
   stays off. See [Reverse proxy](reverse-proxy).
2. Go to **Settings → Interface → This browser**. In the card *This browser only*, switch on **Push on this
   device**.
3. Allow notifications when the browser asks.
4. Under **Events**, choose what this device should receive. If you choose nothing, it receives everything
   that the rule **Browser push** sends. The text there also names the five events that need one more step.

Repeat this in every browser that should receive messages. The first one creates the target **Browser push**
and a rule of the same name. You cannot create this target by hand.

**Five events do not arrive at first**, even if you choose them on the device: *Download started*, *Links
added*, *Queue paused*, *Queue resumed* and *Queue finished*. To get them, edit the rule **Browser push**
under **Settings → Notifications → Targets & rules** and tick them there. Tick every other event you want as
well, because the rule then sends only what is ticked.

If you lose a device, [remove it](notifications-reference#push-messages).

## ntfy

You need the [plugin](#install-the-plugin) for this.

> On ntfy.sh, **anyone who knows the name of your topic can read your messages.** Choose a name that nobody
> can guess.

1. Install the ntfy app on your phone, or open ntfy.sh or your own ntfy server in a browser. Subscribe to a
   topic.
2. In rDownloader, under **New target**, fill in:
   - **Name:** your own name for it, such as `ntfy`
   - **Kind:** Plugin destination
   - **Plugin:** ntfy
   - **Destination:** the name of the topic, such as `my-downloads-x7q2`. For your own server, the full
     address, such as `https://ntfy.example.org/downloads`
   - **Token:** empty for a public topic. For a protected one, an ntfy access token (`tk_…`)
3. Click **Create target**, then **Test**.

You can change how loud the messages are. See [ntfy priorities](notifications-reference#ntfy). Outside your
own network, the address must start with `https`. See
[Allowed addresses](notifications-reference#allowed-addresses).

## Telegram

You need the [plugin](#install-the-plugin) for this.

1. **Create a bot.** In Telegram, open a chat with **@BotFather** and send `/newbot`. Answer its two
   questions: a display name, and a username that ends in `bot`. You get the **bot token**, which looks like
   `123456789:AAH…`.
2. **Find the chat id.** A bot cannot write to anyone first.
   - *For yourself:* send your new bot any message. Then open this address in a browser, with your own token
     after `bot`:

     ```text
     https://api.telegram.org/bot123456789:AAH…/getUpdates
     ```

     Look for `"chat":{"id":123456789,…}`. The number is your chat id. If the page shows no number, send the
     bot another message and reload the page.
   - *For a group:* add the bot to the group and write a message there that mentions it (`@yourbot hello`).
     Open the same address. The id of a group is **negative**. That of a supergroup starts with `-100`.
   - *For a public channel:* make the bot an administrator. The id is the channel's `@username`.
3. In rDownloader, under **New target**, fill in:
   - **Name:** your own name for it, such as `Telegram`
   - **Kind:** Plugin destination
   - **Plugin:** Telegram
   - **Destination:** the chat id: `123456789`, `-1001234567890` or `@channelname`
   - **Token:** the bot token
4. Click **Create target**, then **Test**.

## Discord

You need the [plugin](#install-the-plugin) for this.

1. In Discord, open the settings of the channel (**Edit Channel**) → **Integrations** → **Webhooks** → **New
   Webhook**. You need the *Manage Webhooks* permission on that server.
2. Click **Copy Webhook URL**. It looks like `https://discord.com/api/webhooks/123456789012345678/AbCdEf…`.
3. In rDownloader, under **New target**, fill in:
   - **Name:** your own name for it, such as `Discord`
   - **Kind:** Plugin destination
   - **Plugin:** Discord
   - **Token:** **only the part after `/api/webhooks/`**, here `123456789012345678/AbCdEf…`. Discord rejects
     the full address.
   - **Destination:** any text, such as `#downloads`. The field is required, but the webhook alone decides
     which channel gets the message.
4. Click **Create target**, then **Test**.

If the test answers 401 or 404, the webhook was deleted or the token is wrong. Create a new webhook and
enter its last part as **Token**.

## E-mail (SMTP)

1. Under **New target**, enter a **Name** and choose **Kind:** E-mail (SMTP).
2. **SMTP host:** the name of the mail server, such as `smtp.example.org`. No `smtp://` and no port.
3. **Password:** the password of the mail account, or the app password your provider gives you.
4. **Sender:** the address the mail comes from. Most servers accept only your own.
5. **Recipients:** one or more addresses, separated by commas.
6. **Username:** the name of the mail account. rDownloader signs in only if both username and password are
   stored.
7. **Encryption:** keep **STARTTLS** unless your provider says **Implicit TLS**. **None sends everything
   unencrypted, your password included.** Use it only for a mail server in your own network.
8. **Port:** leave it empty for the [usual one](notifications-reference#e-mail).
9. Click **Create target**, then **Test**.

## Apprise

[Apprise](https://github.com/caronc/apprise) is a separate program that can talk to very many services:
Telegram, Discord, Slack, Matrix, ntfy, Gotify, Pushover, Home Assistant and more.

1. **Install Apprise.** The [Docker image](docker-and-nas) already contains it. On Windows and
   Linux, install it yourself. It is a Python program: `pip install apprise`. **Settings → Tools → Status**
   shows whether rDownloader found it.
2. **Write the Apprise URL** for your service as Apprise's own documentation describes. For Telegram it is
   `tgram://<bot token>/<chat id>`.
3. Under **New target**, enter a **Name** and choose **Kind:** Apprise. Then fill in:
   - **Apprise target URL:** the URL from step 2
   - **Service:** a name for the list, such as `Telegram`. It is only shown.
4. Click **Create target**, then **Test**.

What happens when Apprise fails is in the [reference](notifications-reference#apprise-in-detail).

## Webhook

A webhook sends signed JSON to a program of yours.

1. Under **New target**, enter a **Name** and choose **Kind:** Webhook.
2. **URL:** the `http://` or `https://` address of the receiver. Anything else is refused when you save.
3. **Signing secret:** optional. A random text that the receiver knows too. With it, the receiver can check
   that a message really comes from rDownloader.
4. Click **Create target**, then **Test**.

For the fields, the headers and how to check the signature, see
[Webhook format](notifications-reference#webhook-format).

## Testing

Click **Test** on the row of a target. It sends *rDownloader test – This is a test notification from
rDownloader.* at once and shows the result:

- *Test notification delivered to “Name”.*
- *“Name” did not accept the test: …* with the reason

A test needs no rule. It also works during quiet hours and for a target that is switched off. It does not
appear in the history.

## Rules

A rule decides which events go to which target. You can narrow it down by:

- **Category**: only packages of one category. Events without a category are then left out.
- **Minimum severity**: **Info and above**, **Warning and above** or **Errors only**
- **Events**: only those you tick

If you tick nothing under **Events**, the rule sends every event **except** these five. Tick them if you
want them:

- *Download started* and *Links added*
- *Queue paused*, *Queue resumed* and *Queue finished*

Each event is sent at most once per rule. **Duplicate** copies a rule or a target. The copy of a target has
no secret, so enter it again.

<a id="the-usenet_job_hopeless-event"></a>
<a id="the-stop_mark_reached-event"></a>
<a id="activity-events"></a>
<a id="queue-events"></a>

All events are listed in the [reference](notifications-reference#all-events).

### Language of the notifications

**Settings → Notifications → Targets & rules → Language of the notifications** sets the language for all
targets, the test message and the summary after quiet hours: English (the default), German, Spanish or
French. It applies from the next notification on.

### Own wording

In the form of a rule, **Own title** and **Own text** replace the built-in text. Words in braces are filled
in for you:

```text
{package} finished at {time}
```

This arrives as *Holiday photos finished at 14:32*.

- Click a placeholder under the fields to insert it. The preview shows the result with sample data.
- An empty field sends the built-in text.
- A misspelled placeholder is refused when you save.

![A notification rule in its own words: the events above, Own title filled with the package and time placeholders, Own text left empty, the placeholders the chosen events fill, and the preview with sample data above Save](images/screenshots/76-settings-notifications-rule-wording.png)

All placeholders and limits are in the [reference](notifications-reference#placeholders).

## Plex, Jellyfin and Emby

These [plugins](#install-the-plugin) send no message. They ask your media server to look for new files when
a package is finished.

**The download folder must be inside a library folder of the media server.** Otherwise the server never
finds the film.

<a id="get-the-credential"></a>

### Get the key

- **Jellyfin:** sign in as an administrator. Open **Dashboard → Advanced → API Keys → New API Key** (the
  **+** button in older versions). Enter `rDownloader` as the app name, click **Create** and copy the key.
- **Emby:** open the server's settings with the gear icon. Go to **Advanced → Api Keys → New Api Key**,
  enter `rDownloader` as the app name and copy the key.
- **Plex:** **treat this token like a password; it is your sign-in for that server.** In Plex Web, open any
  item, choose **⋯ → Get Info**, then **View XML**. Copy the value after `X-Plex-Token=` at the end of the
  address. [Plex also works without a token](notifications-reference#plex-without-a-token) in your own
  network.

![Jellyfin's dashboard, page API Keys: a New API Key button above the table of keys, the key issued to the app rDownloader with its date and a delete button](images/screenshots/53-jellyfin-api-key.png)

<a id="create-the-target-and-the-rule"></a>

### Connect the server

1. Under **New target**, fill in:
   - **Name:** your own name for it, such as `Jellyfin`
   - **Kind:** Plugin destination
   - **Plugin:** Plex, Jellyfin or Emby
   - **Destination:** the address of the server, such as `http://192.168.1.20:32400` for Plex or
     `http://jellyfin:8096`
   - **Token:** the key from above

   Outside your own network, the address must start with `https`. See
   [Allowed addresses](notifications-reference#allowed-addresses).
2. Click **Create target**, then **Test**. For these plugins, the test starts a real scan. *Test
   notification delivered to “Jellyfin”.* means that address and key are right.
3. Add a rule with this target and the event **Package finished**. The plugins react to nothing else. Each
   server needs a rule of its own.

![Settings → Notifications, New target: kind Plugin destination, name Jellyfin, the Jellyfin server's address, the token field filled and masked, plugin Jellyfin; beside it the targets Emby, Jellyfin and Plex](images/screenshots/54-notification-target-jellyfin.png)

New films now appear in the library within seconds. If the package is named like the film, such as *Big Buck
Bunny (2008)*, the server also finds the poster and the description.

![Jellyfin's home page: the Movies library with Big Buck Bunny as its picture, and under Recently Added in Movies the film Big Buck Bunny, downloaded by rDownloader as a torrent a moment before](images/screenshots/56-jellyfin-library-new-item.png)

<a id="scan-only-the-new-folder"></a>

By default the server scans everything. To make it
[scan only the new folder](notifications-reference#scan-only-the-new-folder), add a **Path mapping**.

<a id="when-it-does-not-work"></a>

The film does not show up? See
[When the library does not update](notifications-reference#when-the-library-does-not-update).

### Media server in Docker

If both programs run in containers, **mount the same host folder into both**. The path inside may differ. A
complete example is in the [reference](notifications-reference#docker-example).

## Quiet hours

During [quiet hours](bandwidth-and-power#quiet-hours), notifications wait. Nothing is lost. When quiet hours
end, each target gets **one summary**. A single waiting notification arrives as usual.

## History

**Settings → Notifications → History** shows the latest 50 deliveries, newest first. Each row shows its
state, the title of the message, the target, the time, the number of attempts and, if something went wrong,
the reason.

| State | What it means |
| --- | --- |
| **Queued** | Waiting to be sent |
| **Delivered** | The target accepted it |
| **Retrying** | It failed and will be tried again |
| **Failed** | rDownloader has given up |

If **Retrying** shows the same reason every time, a setting is wrong. Correct the target. The next attempt
uses the new settings.

Two buttons tidy up. Both ask first and say how many entries are affected:

- **Clear** removes finished deliveries. Waiting ones stay.
- **Discard pending** deletes the waiting ones. **They are never sent.**

Details are in the [reference](notifications-reference#clearing-the-history).

## Delivery and retries

A failed delivery is tried again after about 1, 2, 4, 8 and 16 minutes. After the sixth failed attempt,
about half an hour after the first, it is **Failed**. An error that waiting cannot fix, such as a wrong
token, is **Failed** at once in most cases. See
[When a delivery is retried](notifications-reference#when-a-delivery-is-retried).

During [quiet hours](#quiet-hours), deliveries wait and are then summed up.

## Browser notifications

An open rDownloader tab can also show notifications itself: when links arrive, when the queue has finished
and when downloads fail. They are separate from the targets on this page. Switch on **Settings → Interface →
This browser → Browser notifications**. See
[How the notifications work together](notifications-reference#tab-push-agent-and-extension).

## Operational events

Backups, updates, plugins, accounts and Usenet quotas can notify you too, for example when a scheduled
backup fails. A rule without ticked events and without a category sends them. See the
[list of operational events](notifications-reference#operational-events).

### The `budget_exhausted` event

*Traffic budget used up* comes once when the active [bandwidth profile](bandwidth-and-power#traffic-budgets)
has used up its daily or monthly traffic. See
[Traffic budget used up](notifications-reference#traffic-budget-used-up).

## Braces in notification text

You may see `❴` instead of `{` in a message from ntfy, Telegram or Discord. That is intended and protects
your token. See [Braces and secrets](notifications-reference#braces-and-secrets).

<a id="secrets"></a>

## Your passwords and tokens

They are kept in the encrypted vault. They are never shown again, never written to a log and never put into
a backup exported without secrets. When you edit a target, the field is empty. Leave it empty to keep the
stored value.

A stored value belongs to its address. If you change the kind of the target, the plugin, the mail server with its port or
encryption, or the server in a plugin's address, enter it again. The signing secret of a webhook stays when you change
the URL.

Addresses of downloads appear shortened in every message, without logins and parameters. See
[Shortened addresses](notifications-reference#shortened-addresses).

## Related pages

- [Notifications reference](notifications-reference)
- [Automation](automation): when you want an action, not a message
- [Bandwidth and power](bandwidth-and-power): quiet hours
- [The download queue](download-queue)
- [Bundled plugins](bundled-plugins)
- [External tools](external-tools)
- [Backup and restore](backup-and-restore)
- [Updates](updates)
- [Security and privacy](security-and-privacy)
