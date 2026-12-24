# The download queue

The **Downloads** page is one list for everything rDownloader downloads: direct links, hosters, Usenet,
torrents, videos, galleries, live streams and files from remote servers. They all share the same priorities,
the same speed limit and the same post-processing.

The list survives a restart. A download that was interrupted goes on from where it stopped.

![A package opened in the download queue: its files, one of them expanded to its source address, target folder, size, rate, remaining time and authentication](images/screenshots/06-downloads-package-expanded.png)

## The usual steps

1. Queue links in the [LinkGrabber](linkgrabber), or press <kbd>a</kbd> on the Downloads page for a single
   link. Downloads start by themselves.
2. Press <kbd>p</kbd> to pause everything. Press it again to go on. This works on every page.
3. To download something sooner, set its priority to **High** or drag it up in the list.
4. When a package is finished, its files are in their folder. To copy the path of the folder, choose **Copy
   destination folder path** in the package's **⋯** menu.
5. Press <kbd>k</kbd> to remove finished packages from the list. The files stay on disk.

If something fails, see [When a download fails](#when-a-download-fails). Exact rules, limits and rare cases
are in the [Download queue reference](download-queue-reference).

## Packages and files

Files belong to **packages**. A package has one category, one priority, one archive password and one
post-processing level, and they apply to all its files. Each package gets a folder of its own:

```
<storage root>/<category path>/<package name>/
```

The row of a package shows how many files are finished, how many are active, errors, the speed and the time
left. For Usenet it shows the [connections at work](usenet#connections-at-work). Click the arrow to see the
files. A new package starts closed. To change that, switch off **Settings → Interface → Display → Show packages
closed in the Downloads**.

<a id="where-a-packages-name-comes-from"></a>
<a id="speed-time-remaining-and-statistics"></a>
The reference explains [where the name of a package comes from](download-queue-reference#where-the-name-of-a-package-comes-from)
and [how speed and time left are worked out](download-queue-reference#speed-and-time-left).

If a badge says *Extraction failed*, *Post-processing failed* or *Not unpacked*, click it. You see every step of the
[post-processing](post-processing) and the reason. *Not unpacked* means that the [unpack program is
missing](post-processing#not-unpacked). The archives are kept.

The **⋯** menu of a package has more, for example:

- **Edit package**: the name, the archive password, the post-processing level, a script and a
  [speed limit for this package](bandwidth-and-power#a-limit-for-one-package). **Rename the folder too** also
  renames the folder on disk.
- **Copy links** and **Open source page**.
- **Collisions and duplicates**: what happens when a file name is already taken. See
  [Name collisions and duplicates](storage-categories-and-rules#name-collisions-and-duplicates).
- **Hand to provider**: for a package from an NZB. TorBox or Premiumize.me then downloads it for you. See
  [Handing a package to a provider](download-queue-reference#handing-an-nzb-package-to-a-provider).

### States

Every row shows one state. These need a closer look:

- *Retrying*: something went wrong, and rDownloader tries again by itself.
- *Blocked*: something outside the download stops it, for example a full disk or a missing login. The row says what.
- *Failed*: rDownloader has given up. You can start the file again with [Reset](#reset).

The others are what they say, such as *Queued*, *Downloading*, *Paused* or *Completed*. All fourteen are
explained in [Transfer states](transfer-states).

A package that reads **Waiting for missing files** has some files, but others still wait or failed.
Post-processing starts only when every file is there, so nothing is unpacked with parts missing. Usenet is
the exception: there, missing parts may be repaired from recovery data.

## Controls

The buttons at the top are icons. Point at one to see its name and its key.

| Control | What it does |
| --- | --- |
| **Direct job** (<kbd>a</kbd>) | Adds one direct link or magnet without the LinkGrabber. You can also choose category, account, proxy and priority |
| **Start all** / **Pause all** (<kbd>p</kbd>) | Starts or pauses the whole queue |
| **Pause for a while** | The small menu beside it: 30 minutes, 1 hour, 3 hours, or until a time of day |
| **Reset failed** | Starts all failed or blocked files again. See [Reset](#reset) |
| **Clear list** | Removes packages. See [Housekeeping](#housekeeping) |

A timed pause ends by itself, also after a restart. Exactly the downloads it stopped go on. What you had
paused before stays paused. Click *Paused until …* to resume earlier.

The **bar at the bottom** of the window is there on every page:

- the total speed and the time left
- **max**: how many downloads run at once, from 1 to 32. Running downloads are never stopped by a lower
  number.
- the speed limit. Type a number of MiB/s and click **Limit**. The **×** removes it. It applies at once.

A package has its own start and pause button. For a single file, open its **⋯** menu: there you find **Pause**,
**Start**, **Cancel**, **Rename**, **Reset** and more.

If something is not possible, a message above the list tells you why. It stays until your next action or
until you close it.

### Stop after a certain file

Choose **Set stop mark here** in the menu of a file or a package. When it is done, the queue pauses. Downloads
that already run still finish. The queue then waits until you resume it. The menu entry **Remove stop mark**
takes the mark away. There is only one mark at a time. More in the
[reference](download-queue-reference#the-stop-mark).

## Priorities and ordering

There are three priorities: **High**, **Normal** and **Low**. A package without one takes the **Default
priority** of its category, or **Normal** if the category has none. A priority you choose yourself stays, also when you change the category.

Downloads run from top to bottom within a priority. To change the order, drag the handle at the left of a row,
or focus the handle and press <kbd>↑</kbd> or <kbd>↓</kbd>. This is not possible

- while a filter or a search is active or the view is sorted, because you would not see the whole order
- from one priority to another. Change the priority first

**Package by package** under **Settings → Queue & retries** finishes one package before it starts the next. It
is off by default. **If the first package has to wait, for example for a hoster's limit, the whole list waits
with it.** The details are in the [reference](download-queue-reference#order-and-waiting-files).

## Starting later

**Start not before…** in a package's menu holds the package until a day and time you choose. Files that
already run go on. The row shows an alarm clock. **Remove the start time** lifts it.

### Download windows

A download window says at which hours a package may download, week after week, for example only at night.

1. Choose **Download window…** in the package's menu.
2. Switch on **Own download window**.
3. Set the days and times. The suggestion is every day from 22:00 to 06:00. Click **Add time span** for more.

![The Download window dialog of a package: Own download window switched on with a night-time span on every day, past midnight into the next day, Add time span, and Ignore the schedule's pause switched off](images/screenshots/62-downloads-download-window.png)

Outside the window the package waits. Running downloads pause if they can be continued later; the others run
to their end.

- You can set a window for all packages of a [category](storage-categories-and-rules#categories). A package's
  own window replaces it completely.
- **Ignore the schedule's pause** lets the package download while the
  [bandwidth schedule](bandwidth-and-power#downloading-only-at-certain-times) pauses the others.
- A window never makes a package faster. The strictest speed limit applies.

The row shows a calendar clock. If the bandwidth schedule pauses the whole queue, the button at the top says
*Paused by schedule until …*. More in the [reference](download-queue-reference#download-windows-in-detail).

![The Downloads view while the schedule pauses downloads: Paused by schedule until the end of the window in the toolbar beside Switch profile, the same calendar clock on the transfer rail, and packages with a download-window icon](images/screenshots/65-downloads-schedule-pause.png)

## Housekeeping

Removing a package from the list is not the same as deleting its files. **Incomplete files in the
working folder are always deleted. Finished files stay on disk, except where this table says otherwise:**

| Action | Which packages | Finished files |
| --- | --- | --- |
| **Delete package** | The one you chose, even if it is running | Stay, unless you tick **Also delete finished files from disk** |
| **Remove completed packages** (<kbd>k</kbd>) | All files finished | Stay |
| **Delete failed packages + files** | A file or the post-processing failed, or a file is blocked or cancelled | **Are deleted too** |
| **Remove all stopped packages** | Everything that has stopped, finished or not | Stay |
| **Clear the entire list** | All, running ones too | Stay |

The last four are in the **Clear list** menu at the top. rDownloader asks first each time, and **deleted files
cannot be brought back**.

- **Delete failed packages + files** deletes every file of such a package, also the ones that arrived in
  full. If you want to keep those, switch off **Settings → Queue & retries → Delete failed packages + files** first.
  The question before deleting says which of the two applies.
- What unpacking created always stays when you delete a package.
- Unfinished torrents and the pieces of an unfinished video usually stay on disk too. **Delete package** and **Clear
  the entire list** have a box to delete them. **Delete failed packages + files** always deletes them.
- Packages with waiting, paused, running or seeding files stay in the list. Only **Delete package** and **Clear
  the entire list** remove them as well.
- A package that is being post-processed stays in the list until that has finished.
- A package that is [not unpacked](post-processing#not-unpacked) stays when you remove completed or failed packages.
- When you remove a finished file, its [mirrors](#mirrors) that nobody needs any more go with it. The question says how many.

Finished packages can also leave the list by themselves. Switch on **Settings → Queue & retries → Remove
finished packages**. The default is after 24 hours. Packages with errors are kept, and the files stay on disk.

What exactly is deleted is in the [reference](download-queue-reference#what-deleting-removes).

## When a download fails

Open the row to read the reason. Often you do not have to do anything, because rDownloader tries again.

<a id="when-a-download-is-refused-rather-than-finished"></a>
<a id="direct-http-downloads"></a>
Why rDownloader sometimes refuses a file instead of saving it, and how plain web links behave, is in the reference:
[When a download is refused](download-queue-reference#when-a-download-is-refused) and
[Direct HTTP downloads](download-queue-reference#direct-http-downloads).

### Retries

rDownloader tries a failed file up to **11** more times: five times within seconds, then after one, two and
four minutes, then every 30 minutes. The row says *Next attempt at …*. The files after it run in the
meantime. After the last attempt the file reads *Failed*.

When a file has made real progress, the count starts again: after 16 MiB or 5 % of the file, whichever is less.

- Waiting for a **hoster's limit** does not use up attempts.
- If a file is **gone** (*404* or *410*), rDownloader does not try again.
- If your **account's traffic is used up**, its files wait and go on by themselves. **Continue anyway** tries at
  once. By default only the downloads of this account wait.
- **Settings → Queue & retries → Retry failed downloads automatically** puts failed files back into the queue
  after some hours. It is off by default.

You can change the numbers under **Settings → Queue & retries**. All the rules are in the
[reference](download-queue-reference#retries-in-detail).

<a id="when-the-running-mirror-gives-up"></a>
### Mirrors

If a package has several links to the same file, rDownloader downloads one and keeps the others for later.
They read *Mirror*. If the running link fails at the hoster, the next one takes over. You can also start a
mirror by hand. More in the [reference](download-queue-reference#mirrors-in-detail).

If you cancel or remove the link that is loading, the next mirror takes over too. If you remove a file that is **finished**, its
waiting mirrors go with it, and nothing is downloaded again.

#### Metalink: one download, several sources

A Metalink file names several sources for one file. rDownloader can load parts from several of them at once.
See [Metalink](download-queue-reference#metalink) in the reference.

### Reset

> **Reset throws away what was downloaded so far** and starts again from zero.

**Reset** in the menu of a file starts it over. A running download has to be paused first. A file that was
already finished stays on disk, unless you tick **Delete finished files as well**.

If you keep it, your [collision rule](storage-categories-and-rules#when-a-file-name-is-taken) applies to the
new copy. By default the new file is stored beside the old one. **With *Overwrite* it replaces the old one.** With *Skip*, no
new file is written. The question names the rule and what it does.

To restart many files at once, use **Reset failed** at the top and choose *Failed*, *Blocked* or both. It takes
the files that the filter and the search show. Files you cancelled are left out.

<a id="reset-a-failed-package-completely"></a>
#### Reset a whole package

> **Reset the package completely deletes everything the package put on disk**, finished and unpacked files
> included. Move anything you want to keep first.

Files you put into the folder yourself stay, also in a folder that unpacking created. A message then names the folder that was kept.

It is in the menu of a failed package. The package then starts over as if it had just come from the
LinkGrabber. Its name, category, priority, password and mirrors stay. To keep what was unpacked, first switch
off **Settings → Queue & retries → Delete unpacked results on a package reset**. More in the
[reference](download-queue-reference#resetting-a-package-completely).

<a id="re-resolve-with-the-current-plugin"></a>
### Re-resolve after a plugin update

A download keeps the version of the hoster plugin it started with. If that version had a fault, update the
plugin and choose **Re-resolve** in the menu. The link is looked up again with the new version. What is already
on disk stays. See [Re-resolve](download-queue-reference#re-resolve) in the reference.

## Finding your way in a long list

This also applies to the [LinkGrabber](linkgrabber), which has the same row and the same bar.

### The row above the list

- **Select all**. Once something is ticked, it says how much: *4 packages · 11 files selected*.
- **Open all packages** or **Close all packages**.
- **Search** by file or package name.
- The filter: **All**, **Active**, **Waiting**, **Paused**, **Failed** (also blocked and cancelled), **Seeding**
  and **Completed**.
- **Export all packages** and **Show metadata**.

If a filter hides everything, **Reset filter** brings the list back.

### The selection bar

Tick files or packages to change several at once. To tick a range, hold <kbd>Shift</kbd> and tick a later box.
The bar that appears has category, priority and post-processing level, and then icons. Point at an icon to see
its name: **Start**, **Pause**, **Cancel**, **Show in list**, **Export**, **Extract**, **Rename**,
**Re-resolve**, **Reset**, **Delete packages** and **Remove**. The two red ones show how many entries they
touch. The **×** clears the selection.

Category, priority and level belong to whole packages. Tick all files of a package to change them. When you change the
selection, these three fields are empty again.

### Column widths

Drag the line at the left edge of a column heading to change its width. A double click resets it. The
**Columns** menu at the right end hides columns and has **Reset all column widths**. For the keyboard, see the
[reference](download-queue-reference#columns).

### Sorting the view

Click a column heading to sort the list by it. Click again to turn the order around, and a third time to go
back. **This changes only what you see. Downloads still run in queue order.**

## Export and import packages

You can save packages to a file and open it here or in another installation.

1. Choose **Export** in a package's menu or in the selection bar, or **Export all packages** above the list.
2. Choose a format. **rDownloader (`.rdlinks`)** keeps everything, NZBs included. **JDownloader
   (`.crawljob`)** keeps only addresses, package names and passwords.
3. For `.rdlinks`, enter a passphrase of at least 8 characters. **Without one, anybody can read the file,
   including the archive passwords.** A `.crawljob` cannot be encrypted.

To import, drop the file anywhere in the app. The packages arrive in the
[LinkGrabber](linkgrabber#link-containers). Accounts and cookies are never in the file. See the
[reference](download-queue-reference#export-formats) for the limits.

## How many things run at once

The number of downloads at the same time is 3 by default. Change it as **max** in the bar at the bottom or
under **Settings → Queue & retries**.

![Settings → General, titled Queue & retries: simultaneous downloads as a number field with minus and plus, the Package by package switch below it, then chunks per file, connections per host, retries per file and the retries after minutes](images/screenshots/23-settings-general.png)

If a row says *Waiting for a connection to …*, that hoster already has as many connections as you allow. The
file starts as soon as one is free. All numbers are in the
[reference](download-queue-reference#limits-and-defaults).

## Switching whole services off

Under **Settings → Services** you can switch off what you do not need: BitTorrent, Usenet, media downloads,
galleries, stream recordings and remote file transfer. All are on by default. When a service is off:

- new links for it are refused. A message says how many were left out
- entries already in the queue become *Blocked*

When you switch it on again, these entries return to the queue. Both happen at once, without a restart.

<a id="notifications"></a>
## Notifications in the browser

rDownloader can tell you when links arrive, when the queue is done and when a download fails. Allow it under
**Settings → Interface → This browser**. For e-mail, chat services and more, see
[Notifications](notifications).

## Related pages

- [Download queue reference](download-queue-reference)
- [The LinkGrabber](linkgrabber)
- [Transfer states](transfer-states)
- [Storage, categories and rules](storage-categories-and-rules)
- [Post-processing](post-processing)
- [Bandwidth and power](bandwidth-and-power)
- [Download history](download-history)
- [Statistics](statistics)
- [Defaults and limits](defaults-and-limits)
