# Bandwidth and power

Beyond the single speed limit in the Downloads toolbar, rDownloader has scoped bandwidth limits,
traffic budgets, a weekly schedule, quiet hours, and actions that run when the queue drains.

It sits on two settings pages:

- **Settings → Bandwidth** — profiles, scoped limits, traffic budgets and the weekly schedule.
- **Settings → Unattended operation** — quiet hours, what happens once the queue is empty, and
  pausing on battery or a metered connection. Unlike the bandwidth page, it has the save bar those
  fields always needed.

The reconnect script is neither: it lives under **Settings → Network**.

## Bandwidth profiles

![Settings → Bandwidth & budgets: the active profile with its strictest limit, next switch and traffic today and this month, what a limit cannot reach, and three bandwidth profiles](images/screenshots/31-settings-bandwidth.png)

A profile bundles:

- a global **download rate**,
- an optional **upload rate**,
- a **parallelism cap**,
- **traffic budgets**.

Profiles are reusable, and a weekly schedule decides when each one applies. Each profile's line in
the list names its monthly and daily budget, its parallel-file cap and its upload limit, so a
profile with only a budget does not read as *Unlimited*.

### Scoped limits

On top of the global rate, limits can be set **per protocol, host, provider account and category**.

A transfer passes through every bucket that applies to it, so **the strictest applicable limit
wins by construction** — not by a comparison somebody has to keep correct. The status names which
limit it was.

The speed limit you set by hand in the Downloads toolbar is a limit of its own: it survives every
profile switch, and whichever of the two is stricter takes effect.

### Uploads

Uploads have a limit of their own; they never count against a download limit. Two values set it:

- the active profile's **Upload limit**,
- the **Upload limit** set by hand under **Settings → General**, which survives every profile
  switch.

The stricter of the two wins; both are unlimited by default. The limit applies to every upload:
torrent seeding, [object storage](object-storage#uploading-finished-packages) uploads, the
[rclone step and upload destination plugins](post-processing#upload). The status card shows the
**Strictest upload limit** beside the download one.

Object storage uploads and upload destination plugins follow a profile switch while they run;
object storage holds a part back until the limit has released it, so the rate holds on average
across the upload. rclone is given the rate in force when it starts and keeps it for that run; a
switch reaches its next run.

### What a limit cannot reach

Stated rather than silently ignored:

| Transport | Enforcement |
| --- | --- |
| HTTP, Usenet | Paced in-band |
| Torrent | The session takes the stricter of profile and setting; seeding the stricter of the upload limit and the torrent setting |
| Object storage uploads, upload destination plugins | Paced in-band, following a profile switch |
| rclone upload | Given `--bwlimit` for the whole run |
| `yt-dlp`, `gallery-dl` | Given `--limit-rate` for the whole job |
| `streamlink` | **Unenforceable** — reported as such in `GET /api/v1/bandwidth/capabilities` |

## The schedule

Windows are **local times in a configurable IANA time zone** and may wrap past midnight.

**Duplicate** on a window adds a copy right below it, stored with the schedule; **Duplicate** on a
profile makes a copy and opens it in the form.

Overlaps resolve by an explicit priority, then by the later start. Everything is evaluated from a
UTC instant into local time, so a daylight-saving change neither skips a switch nor invents a
second one.

The time zone is picked from a searchable list fed by the browser's own zone data, not typed as
free text where a typo would produce a schedule that silently never fires. The default is
`Europe/Berlin`.

## Traffic budgets

**Daily** and **monthly** budgets, counted per local calendar period — so a restart resumes the
same period rather than starting a new one.

An exhausted budget **holds back new starts only**. Transfers already running finish.

**A budget belongs to its profile.** Only the profile that is active right now counts: when a
profile whose budget is used up stops being active — its time window ends, or it is removed from
the schedule — new transfers start again at once, because without a profile no budget applies.
Switching to another profile measures that profile's own budget.

A budget running out raises the [`budget_exhausted`](notifications#the-budget_exhausted-event)
notification event, once per profile and period.

## Quiet hours

![Settings → Unattended operation: quiet hours, what happens when the queue is empty, and pausing on battery or a metered connection](images/screenshots/32-settings-unattended.png)

**Settings → Unattended operation.** Quiet hours postpone only the configured work: **PAR2
repair, unpacking, uploads and notification grouping**. They never touch downloads.

A job already running is not interrupted; only the next one waits.

## When the queue drains

**Settings → Unattended operation.** A **queue completion action** runs exactly once per drained
cycle of work — after post-processing has finished too, not merely after the last byte:

- run a configured **script**,
- **standby**,
- **shutdown**.

Standby and shutdown need an **explicit local approval** and then count down visibly. The countdown
is cancellable — from the interface, or with `POST /api/v1/power/cancel` — and adding new work or
withdrawing the approval calls it off by itself.

A completion script reuses the [post-processing sandbox](post-processing) unchanged.

## Battery, metered connections and staying awake

**Settings → Unattended operation.** Battery and metered operation **can hold the queue**, with a
visible reason. What a platform cannot report is declared unavailable in the power capability
matrix rather than guessed.

**The machine can be kept awake while it is actually working.** Standby is held off while a
download, a repair or an unpack is running — deliberately **not** while the queue is merely
waiting, since a queue held back by a bandwidth schedule or an IP block is no reason to keep a
machine running for hours. The display is a separate switch.

The hold runs through a helper process on every platform, so the machine is released even if the
service is killed outright.

## Reconnect

For hosters that limit anonymous downloads per IP address. What a new address takes is specific to
your router, so this runs **a script you write**, in the same sandbox post-processing scripts run
in. Configure it under **Settings → Network**.

Behaviour:

- It acts **only while free downloads are actually waiting on such a limit** — never on a premium
  download, which is not subject to it.
- It keeps its distance from the previous attempt.
- By default it waits until nothing is transferring, rather than interrupting a live transfer.
- It runs only inside the times you allow.
- Afterwards the address limits are forgotten and the waiting downloads are queued again.

**Off by default.** The address checks that confirm the change are the one part of this feature
that talks to somebody outside your machine, and which addresses are asked is configurable.

## Related pages

- [The download queue](download-queue) — the global speed limit
- [Post-processing](post-processing) — what quiet hours postpone
- [Hosters and accounts](hosters-and-accounts) — why reconnect exists
- [BitTorrent](torrents) — the torrent session's own limits
- [Defaults and limits](defaults-and-limits)
