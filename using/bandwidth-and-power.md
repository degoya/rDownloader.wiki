# Bandwidth and power

Here you decide how fast rDownloader may load, when it may load, and what your computer does when everything
is done.

## Set a speed limit

1. Find the field with the speedometer icon in the bar at the bottom of the window.
2. Enter a number in MiB/s and press <kbd>Enter</kbd>.

To remove the limit, empty the field and press <kbd>Enter</kbd>. On a phone, the same **Download limit** is under **Settings → Bandwidth →
Status & limits**. The limit stays until you change it.

## Download only at night

This example loads from 22:00 to 06:00 and pauses during the day.

1. Open **Settings → Bandwidth → Profiles**. Create a profile, for example *Daytime*, and switch on **Pause
   downloads**.
2. Open the **Schedule** tab. Check the **Timezone**.
3. Click **Add window** and choose the profile, all weekdays and 06:00 to 22:00.
4. Save.

Outside the window nothing holds the downloads back. To load slowly during the day instead, give the profile a
**Download limit** and leave **Pause downloads** off.

What happens to running downloads is described [below](#downloading-only-at-certain-times).

## Where the settings are

- **Settings → Bandwidth**: the limits, profiles and the schedule.
- **Settings → Unattended operation**: quiet hours, what happens when everything is done, battery and metered
  connections.

## Bandwidth profiles

![Settings → Bandwidth on its Status & limits tab, beside Profiles and Schedule: no profile active at this hour, the profile select at No limits beside Holds and Switch, the strictest limit set by hand, the next switch of the schedule, what a limit cannot fully reach, and below it the download and upload limits set by hand](images/screenshots/31-settings-bandwidth.png)

A profile is a set of limits with a name. The schedule decides when it applies. A profile can hold:

- a **Download limit** and an **Upload limit**
- **Parallel files**: how many files load at the same time
- a **Daily budget** and a **Monthly budget**, see [Traffic budgets](#traffic-budgets)
- **Scope limits**, see below
- **Pause downloads**

The list shows the limits of each profile. **Duplicate** copies a profile and opens the copy.

**The strictest limit always wins.** This is true for all limits on this page: your own limit, the one of the
profile, scope limits and the limit of a package. The **Status & limits** tab tells you which one is in force
right now. Your own limit stays when the profile changes.

### Scoped limits

Under **Scope limits** you can limit a single protocol, host, provider account or category, for example only
Usenet.

### A limit for one package

Use this to let a big package load slowly in the background.

1. In **Downloads**, open **Edit package** on the package.
2. Enter **Speed limit for this package** in MiB/s. Empty means no limit of its own.

It applies at once and survives a restart. Other packages are not affected. A package with a torrent cannot
have its own limit, so the field is disabled there.

Programs use `GET` and `PUT /api/v1/packages/{id}/speed-limit`, or the MCP tools `get_package_speed_limit` and
`set_package_speed_limit`. The torrent capabilities say `per_torrent_limits: false`.

### Uploads

Uploads have their own limit and do not count towards a download limit. Set it in the profile, or by hand
under **Settings → Bandwidth → Status & limits → Upload limit**. The stricter one wins. Both are unlimited at
first.

It applies to sharing torrents, to [object storage](object-storage#uploading-finished-packages) and to
[uploads after a download](post-processing#upload).

### What a limit cannot reach

| What | How exactly the limit works |
| --- | --- |
| HTTP, Usenet | Exactly |
| Torrents | Together, for all torrents. The upload limit of the torrent settings applies too |
| Uploads to object storage and through plugins | On average over the upload. A change of profile applies at once |
| Uploads with rclone | The limit at the start applies to the whole run (`--bwlimit`) |
| Video and audio (`yt-dlp`), galleries (`gallery-dl`) | One limit for the whole job (`--limit-rate`) |
| **Livestream recordings** (`streamlink`) | **Not at all.** A live stream cannot be slowed down |

Programs find this in `GET /api/v1/bandwidth/capabilities`.

## The schedule

The schedule has time windows. Each one names a profile, weekdays and a start and end. A window may run past
midnight.

- The times are local times in the **Timezone** you choose. The default is the time zone from the
  [setup assistant](first-run#step-1--password), normally that of your browser. Summer time
  neither skips a switch nor doubles it.
- **Outside every window** is the profile for the rest of the time.
- If two windows overlap, the higher **Priority** wins, and after that the later start.
- **Duplicate** adds a copy of a window below it.

### Switching a profile by hand

You can put another profile in front of the schedule for a while:

1. Open **Settings → Bandwidth → Status & limits**.
2. Choose the **Profile**, or **No limits**.
3. Choose under **Holds** how long: **Until the schedule's next change**, **For 1 hour**, **For 3 hours** or
   **Until I switch back**.
4. Click **Switch**.

**Back to the schedule** ends it early. The card shows which profile is active and why. Your choice survives a
restart. It ends if you delete the profile. *Next change* means the one planned when you switched, even if you
edit the schedule afterwards. A budget of the profile counts meanwhile.

The [capture agent](capture-agent#game-mode) can switch a profile while you play a game or use
another full-screen program. Afterwards it goes back to the schedule. It never ends a switch you made.

### Downloading only at certain times

![A bandwidth profile in its editor on the Profiles tab: Daytime — downloads paused with its limits and budgets empty and Pause downloads switched on, beside the list of the other profiles](images/screenshots/64-settings-bandwidth-pause-downloads.png)

While a profile with **Pause downloads** is active, no download starts. What is already running depends on
whether it can continue later:

| What | What happens |
| --- | --- |
| Downloads that can continue: most HTTP, Usenet, FTP, SFTP, WebDAV, object storage, torrents | They pause and go on afterwards |
| Downloads that would start over: video, audio, galleries, transfers by plugins, HTTP without a known size or from servers that cannot continue | They run to the end |
| Livestream recordings | They start and run as usual |
| Sharing torrents, post-processing, uploads | They go on |

The schedule only resumes what it paused itself. What you paused by hand stays paused.

Meanwhile *Paused by schedule until 22:00* appears in the bar at the bottom and in **Downloads**. Point at it
to see the profile. **Switch profile** leads to the settings.

![Settings → Bandwidth on its Status & limits tab while the schedule pauses downloads: the active profile Daytime — downloads paused, chosen by the schedule, its next switch, and the notice that downloads are paused until then, with how to download now anyway](images/screenshots/66-settings-bandwidth-paused.png)

**To download now anyway**, you have two ways:

- For everything: [switch by hand](#switching-a-profile-by-hand) to **No limits** or another profile.
- For one package: choose **Ignore the schedule's pause** in its [download
  window](download-queue#download-windows).

An [automation](automation#at-a-time) with **Pause queue** and **Start queue** can also pause at fixed times.
It works like **Pause all**: it stops *every* download, also those that then start over, and knows no exception
for a package. The profile is usually the better way.

For programs, the profile field is `pause_downloads`. `GET /api/v1/queue/pause` shows the pause as
`schedule_pause`. Over MCP it is in `list_bandwidth_profiles`, `get_bandwidth_status` and `get_queue_pause`.

### A window for one package or category

A package can have its own times: choose **Download window…** in its menu. For all packages of a category, set
it in the [category editor](storage-categories-and-rules#categories). Outside these times the package waits.
Details are in [Download windows](download-queue#download-windows).

A window can ignore the pause of the schedule, but never a speed limit.

## Traffic budgets

A budget is an amount of data per day or per month. When it is used up, **no new downloads start**. Running
ones finish. At the next day or month it starts again. A restart does not reset it.

**A budget belongs to its profile.** It counts from the moment the profile is active, and only while it is. If
another profile takes over, that one's budget applies. Without a profile there is no budget.

You get the notification [`budget_exhausted`](notifications#the-budget_exhausted-event) once for each profile
and period.

## Quiet hours

![Settings → Unattended operation: quiet hours with a night-time window on every day, deferring repair, unpacking and uploads, grouping notifications until the window ends, then what happens when the queue is empty](images/screenshots/32-settings-unattended.png)

During quiet hours your computer does less. Set them under **Settings → Unattended operation**. You can hold
back:

- repair, unpacking and uploads
- notifications. They arrive at the end as one summary per target. The browser tab and the capture agent are
  silent too. See [Notifications](notifications#delivery-and-retries).

**Downloads go on.** Work that is already running is finished.

## When the queue drains

> **Downloads you paused by hand do not hold this back.** If only they are left, the list counts as empty and the
> countdown starts, even though the downloads are not finished. The settings and the countdown say how many files are
> paused. Torrents that are only sharing do not hold it back either.

Files that the [schedule](#downloading-only-at-certain-times) or a [download window](download-queue#download-windows) has
paused still count as open. They hold it back until they are finished.

> **Standby and shut down affect the whole computer**, also other programs and people using it. They only run
> if you switch on **Allow power actions on this machine**.

Under **Settings → Unattended operation → When the queue is empty** you choose what happens when nothing is
waiting, loading, being unpacked or uploaded any more: **Do nothing**, **Run a script**, **Standby** or **Shut
down**. It happens once each time the list has run empty.

Before standby or shut down, a countdown of 10 to 3,600 seconds runs. You can cancel it in the interface or with
`POST /api/v1/power/cancel`. New work or taking back the permission cancels it too.

The script comes from the folder for [post-processing scripts](post-processing) and follows the same rules.

## Battery, metered connections and staying awake

These switches are under **Settings → Unattended operation**:

- **Pause on battery** and **Pause on metered connections** hold the downloads and tell you why. Both are off
  by default. Only while one is on does rDownloader ask your system, at most every 30 seconds.
- **Keep the machine awake** prevents standby while something is loading, being repaired or unpacked. It does
  not while the list only waits, for example for the schedule. If rDownloader stops, your computer can sleep
  again.
- **Keep the display awake too** is a separate switch.
- If the system refuses this or ends it, the status says *The machine cannot be kept awake: the system refused or ended it*.

If your system cannot report something, you see that, and the switch has no effect.

## Reconnect

A new internet address can help when free downloads are stuck. This is described on
[Hosters and accounts](hosters-and-accounts#reconnect).

## Related pages

- [The download queue](download-queue)
- [Post-processing](post-processing)
- [Hosters and accounts](hosters-and-accounts)
- [BitTorrent](torrents)
- [Desktop capture agent](capture-agent#game-mode)
- [Defaults and limits](defaults-and-limits)
