# Automation

An automation does something for you when something happens: **when** a package fails, **then** send me a
message. Open **Automation** from the sidebar or press <kbd>6</kbd>.

## Example: a message when a package fails

You need a [notification target](notifications), for example ntfy or Telegram.

1. Click **New automation** and enter a **Name**.
2. Choose the **Trigger** **Package failed**.
3. Leave the **Condition** at **Always**.
4. Add the action **Notify**. Choose your **Notification target** and write the **Message**.
5. Try it: choose a package under **Dry run** and click **Evaluate**. This changes nothing.
6. Switch on **Enabled** and save.

![Automation: the Create automation card with New automation beside the list card of automations, each with its trigger, version and last run — some started by an event, others at a set time — most switched on, one off](images/screenshots/17-automation.png)

### More ideas

| What you want | Trigger | Condition | Action |
| --- | --- | --- | --- |
| Big downloads in their own category | Package finished | Size in bytes, greater than 10000000000 | Move to category |
| Pause every day at six in the morning | At a time, `0 6 * * *` | Always | Pause queue |
| Go on at ten in the evening. You need this one too, or the queue stays paused | At a time, `0 22 * * *` | Always | Start queue |
| A message when everything is done | Queue finished | Always | Notify |
| A script after each unpacking | Unpacking finished | Always | Run script |

**Duplicate** copies an automation, switched off, and opens the copy.

## Triggers

| Trigger | When it runs |
| --- | --- |
| **Links arrived** | Something came into the LinkGrabber |
| **Download resolved** | The real address of a file was found |
| **Download started** | A download starts |
| **Download finished** | A file is loaded. Once per file, not again after unpacking |
| **Download failed** | A download failed |
| **Package finished** | A package is finished |
| **Package failed** | A package failed, or it is [not unpacked](post-processing#not-unpacked) |
| **Unpacking finished** | Unpacking is done |
| **Script finished** | A script has ended |
| **Upload finished** | An upload is done |
| **Storage threshold** | A storage place [is running out of space](#storage-threshold-blocked-and-released) |
| **Subscription item** | A subscription accepted an item |
| **Usenet download beyond repair** | A Usenet download was [stopped because it cannot be repaired](usenet#a-download-that-cannot-be-repaired-stops-early) |
| **Queue paused** | The whole queue was [paused](#queue-triggers) |
| **Queue resumed** | That pause ended |
| **Queue finished** | Nothing waits, loads or is processed any more |
| **At a time** | At [a time you set](#at-a-time) |

### Package triggers run once per outcome

**Package finished** and **Package failed** run once for each real change. Moving or renaming a package runs
nothing. If the package was restarted or removed in the meantime, the automation still runs.

For a package that is *not unpacked*, the state in a condition is `not_unpacked` and the failure code `extract.no_tool`.

### Storage threshold: blocked and released

![The automation editor for a storage rule: the trigger Storage threshold with its note on blocked and released, the conditions Storage change equals released and Storage target equals Media library, and the action that notifies Home Assistant](images/screenshots/74-automation-storage-threshold.png)

A storage root is *blocked* when its free space falls below the reserve. It is *released* when there is room
again. **Without a condition, the automation runs only when a root is blocked.**

- To run when there is room again, add the condition **Storage change** equals `released`.
- To watch only one root, add **Storage target** equals that root. You choose it from a list. **Download
  directory** stands for the normal download folder, even if one of your roots has a similar name.

If two roots run out at the same time, the automation runs twice.

### Queue triggers

**Queue paused** runs for every pause of the whole queue. To react to one cause only, add the condition
**Source** equals `manual` (by hand), `automation`, `schedule`, `stop_mark` or `game_mode`.

Each of the three queue triggers runs once per change. They belong to no package, so package actions are not
offered.

### At a time

- **Every few minutes** counts from midnight, 1 to 1440 minutes. `60` runs on the hour, `1440` once a day at
  midnight.
- **Cron expression** has five fields: minute, hour, day, month, weekday. `0 6 * * 1-5` means at six on
  weekdays.

The times are in the time zone of the service. **A missed time is not made up for.** If rDownloader was off
for more than two minutes at that time, the run is left out. No time runs twice. There is no package, so
package actions are not offered.

To download only at night, a bandwidth profile is usually better than **Pause queue** and **Start queue**. It
lets downloads finish that cannot be continued, and it can make exceptions. See [Downloading only at certain
times](bandwidth-and-power#downloading-only-at-certain-times).

## Conditions

A condition compares a field with a value. You can use the source, domain, file extension, name, category,
state, failure code, size and kind. For storage there are also the storage change and the storage target.
[Routing rules](storage-categories-and-rules#routing-rules) use the same terms.

Combine conditions with **All of**, **Any of** and **Not**, inside each other up to six levels deep. The editor offers
only comparisons that fit the field, and it tells you at once if something is wrong.

## Actions

An automation can have up to ten actions.

| Action | What it does |
| --- | --- |
| **Notify** | Sends a **Message** of 1 to 500 characters to a [notification target](notifications) of any kind |
| **Call webhook** | Sends the event itself to a [webhook](notifications#webhook), e-mail or Apprise target |
| **Run script** | Runs a script from the folder for [post-processing scripts](post-processing) |
| **Move to category** | [Moves the package and its files](#move-to-category) |
| **Pause package**, **Resume package** | Pauses or resumes the package |
| **Set priority** | Low, Normal or High |
| **Extract package** | Unpacks the package |
| **Pause queue** | Pauses everything, like **Pause all**, until **Start queue** or you end it |
| **Start queue** | Ends a pause of the whole queue |
| **Add links** | Adds up to 50 links, one per line, to the **LinkGrabber** or straight to the **Downloads** |

Actions for a package need a trigger that belongs to a package.

- **Notify** also reaches plugin destinations such as ntfy or Telegram, and **Browser push**. Push goes to every browser that switched
  it on, whatever events that browser chose. After **Package finished**, a media server is told the folder of the package.
- **Call webhook** offers only the targets that fit. Another one is refused when you save
  (`automation.target_not_supported`), and an import leaves such an automation out.

> **An action can run twice.** If rDownloader is interrupted in the middle, it repeats the action, so that
> nothing is lost. A webhook may then arrive twice. The receiver can recognise it by the idempotency key, an
> ID that stays the same. Write scripts so that a second run does no harm.

### Move to category

The files move into the folder of the category. If the package is still being unpacked or processed, the move
waits until that is done. Categories that are hidden from the selection work too. See [Moving a package to
another category](storage-categories-and-rules#moving-a-package-to-another-category).

### Add links

In the LinkGrabber, your rules and the online check apply. Straight to the downloads, only HTTP(S) links work,
and each becomes its own package.

Links into your home network are allowed, but **never links to the computer rDownloader runs on**. The
LinkGrabber marks such a link and does not check it, the downloads refuse it.

You cannot combine **Links arrived** with **Add links** to the LinkGrabber, because the automation would start
itself again and again.

For security, an action never contains a file path or a password. It only chooses from what you have set up.

## The editor

### Dry run

The dry run tests the form as it is, saved or not, with a real package. It tells you whether the trigger and
the condition match, which actions would run, and for a schedule when it runs next. **It changes nothing.** Use
it before you switch an automation on.

## Versioning and runs

Every time you save, a new version is made. A run that has already started keeps the version it started with.

- The clock button opens the **Version history**, with date, trigger, condition and actions. What changed is
  marked.
- **Restore** brings back an older version as a new one. Name and switch stay as they are.
- **Reset versions** at the bottom deletes all older versions and their runs. **You cannot undo this.** The
  question tells you how many there are. It is refused while a run of an older version is not finished.

<a id="at-least-once-deliberately"></a>
<a id="isolation"></a>

The same event starts an automation at most once. After a restart, an interrupted run goes on. If an action
fails, it is tried again with growing pauses. If it still fails, you see that in the list of runs. The download
itself is never affected.

## Backing automations up

**Export** and **Import** above the list save your automations to a file and read them on another
installation. Categories and targets are matched by name. The file contains no passwords.

## Related pages

- [Notifications](notifications)
- [Storage, categories and rules](storage-categories-and-rules)
- [Post-processing](post-processing)
- [The download queue](download-queue)
- [Bandwidth and power](bandwidth-and-power)
