# Download queue reference

This page is for looking things up: limits, exact rules and rare cases. To learn how to use the queue, start
with [The download queue](download-queue).

## Limits and defaults

| Setting | Default | Range | Where |
| --- | --- | --- | --- |
| Simultaneous downloads | 3 | 1–32 | **Settings → Queue & retries**, or **max** in the bar at the bottom |
| Chunks per file | 4 | | **Settings → Queue & retries** |
| Connections per host | 6 | 0–32, 0 = no limit | **Settings → Queue & retries** |
| Package by package | off | | **Settings → Queue & retries** |
| Retries per file | 11 | 0–100 | **Settings → Queue & retries** |
| Retries after minutes | 3 | 0–10 | **Settings → Queue & retries** |
| Long wait between retries | 30 minutes | 1–1440 | **Settings → Queue & retries** |
| Retry failed downloads automatically | off, then every 6 hours, 3 rounds | 1–24 hours, 0–100 rounds, 0 = no limit | **Settings → Queue & retries** |
| Remove finished packages | off, then after 24 hours | 1–720 hours | **Settings → Queue & retries** |
| NNTP connections per server | 0 = as many as the servers allow | | **Settings → Usenet** |
| Usenet files at once | 0 = automatic, 2 to 8 | | **Settings → Usenet** |
| Parallel media downloads | 2 | 1–8 | **Settings → Media → Media** |
| Parallel gallery jobs | 2 | 1–8 | **Settings → Media → Galleries** |
| Parallel recordings | 2 | 1–8 | **Settings → Media → Streams** |
| Time spans in one download window | | up to 28 | **Download window…** in the package menu |
| Links and NZBs in one export file | | 2,000, and 48 MiB | |

A change applies to the next download, without a restart. All Usenet files together take one place of
**Simultaneous downloads**.

A higher number of simultaneous downloads starts more within half a second. A lower number stops none of the
running ones.

### Connections per host

**This number is shared by all running downloads of one hoster.** Every chunk of every file counts. It keeps
hosters from slowing you down or refusing you. `www.example.com` and `example.com` count as one.

If a hoster has no connection free, its next file stays *Queued* with the note *Waiting for a connection to …*.
It takes no place, so a file from another host can run instead.

Many hosters and debrid services deliver the file from another server. Such files count against that server
once they run. They can therefore run side by side.

The speed is limited separately. See [Bandwidth and power](bandwidth-and-power).

## The list in detail

### Columns

The column headings appear from a window width of 560 pixels. The columns are name, state, progress, size, and
category and account.

- With the keyboard: tab to the left edge of a column. <kbd>←</kbd> makes it wider, <kbd>→</kbd> narrower, 8
  pixels at a time, or 32 with <kbd>Shift</kbd>. <kbd>Enter</kbd> resets it.
- The name always keeps at least 200 pixels. In a narrow window, the columns you widened shrink first.
- Widths, hidden columns and sorting are saved in this browser. The LinkGrabber has its own widths.
- While the view is sorted, the drag handles are hidden. **Back to queue order** above the list ends the
  sorting.

### Opened and closed packages

A package you opened or closed stays that way in this browser. **Show in list** opens the package of the
selected file. **Open all packages** and **Close all packages** are in every package menu too. They act on the
packages that the filter and the search show.

### Search, filter and selection

- The search ignores capitals. If the name of a package matches, all its files are shown.
- The search field has no key. <kbd>f</kbd> opens the indexer search in the LinkGrabber.
- **Waiting** includes files that wait for a retry. **Failed** includes blocked and cancelled files.
- Filter and search are part of the address, for example `/downloads?filter=failed&q=ubuntu`. You can bookmark
  it, and a reload keeps it.
- If only some files of one package are ticked, the label reads *3 files in 1 package selected*. A package
  counts as soon as one of its files is ticked.
- In a narrow window the selection bar shows only the number of files. The tooltip has both numbers.
- **Reset** and **Delete packages** appear in the bar only if the selection holds something they can act on.

### Shortcuts in the tooltips

Tooltips and menus show the keys you set yourself. If shortcuts are switched off, they show none. See
[Keyboard and accessibility](keyboard-and-accessibility).

### Messages

A message that something was refused stays above the list until your next action or until you close it. This
happens, for example, if another link to the same file is already downloading. A yellow notice about a refused
drag stays until you close it. Results of an action are short notices in the corner that go away.

### Information from plugins

A [metadata enricher](overview#metadata-enrichers) can find the title, series, season, episode,
year, rating, genre and runtime. They appear under the package name. **Show metadata** above the list hides
them in this browser. Nothing is deleted.

### Free downloads and test versions

If a hoster plugin has a version under test, the file menu offers **Test with …**. It starts this one download
with that version. See
[Versions: running, under test, previous](installing-and-trust#versions-running-under-test-previous).

### Handing an NZB package to a provider

**Hand to provider** in the menu of a package lists your accounts that take NZB files, at TorBox or
Premiumize.me. The provider loads the NZB itself. The finished files come back into the
LinkGrabber as links, like every [remote job](remote-jobs).

This helps if your own Usenet servers no longer have the articles. It works in every state of the package.

The package stays in the list with a *Handed to …* badge that opens **Remote jobs**. The badge goes when you
forget or discard the job. The entry is missing if you have no such account, or if **Settings → Interface →
Display → Show the hand-over in the Downloads** is off.

### Where the name of a package comes from

A single link may first be named after its hoster. When the real file name is known, the package takes that
name. This happens before the folder is created. A name you gave stays.

**Edit package** changes the name in the list. Files on disk move only if you also switch on **Rename the
folder too**. This is refused if a folder of that name exists, or while a file of the package is
downloading.

### Speed and time left

The service measures the speed. The web interface, the tray icon, MCP and automations therefore show the same
number. A chart shows the last two minutes.

The time left is missing if the size is unknown, the download is paused or nothing is arriving. Files that wait,
are checked, repaired, unpacked or seeded do not count towards it. *Remaining* counts them and says so.

The **Statistics** row on the page shows active, waiting, completed and failed files, the amount loaded and
left, the time left and the free space of each storage root. For figures over a longer time, see
[Statistics](statistics).

## Order and waiting files

- **Short retries keep their place.** A file that is tried again within ten seconds stays ahead of the files
  after it. With a longer wait, the files after it run in the meantime. Afterwards it is ahead again.
- **Package by package**: a download starts only if no package above it has a file waiting. Paused, failed and
  finished files do not count as waiting. Neither does a package that waits for its download window or for the
  schedule. Recordings and Usenet files that share one place run as before. Switching it on stops nothing that
  is running.
- Pausing or resuming many files is one step. It takes about as long for a thousand files as for ten.

### Timed pauses

New links wait during a timed pause, too. If the end passes while rDownloader is not running, the queue goes on
at the next start. A time of day that has already passed means tomorrow.

### The stop mark

- For a file, the queue pauses when it is finished or has failed for good. For a package, it pauses when none of
  its files waits or runs any more.
- The pause has no end. The button reads *Stopped at the stop mark*.
- A new mark replaces the old one. It moves along when you change the order and disappears when you remove its
  file or package. It survives a restart.
- The row shows a stop sign. The bar at the bottom names the mark, and its **×** removes it.
- A file or package that is already done cannot be marked.
- A [notification](notifications) can tell you: *Stop mark reached*.

### Download windows in detail

- The times are read in the time zone of the [bandwidth schedule](bandwidth-and-power#the-schedule). A span can
  go past midnight.
- If **Own download window** is off, the dialog tells you whether the category's window or only the bandwidth
  schedule applies.
- A window without time spans, but with **Ignore the schedule's pause**, lets the package download at any time.
- The calendar clock in the row turns to a warning colour while the window is closed. Its tooltip names the
  times.

A start time that has passed no longer holds anything.

## Retries in detail

These are the steps after a passing error, with the default settings:

| Attempts | Wait before each |
| --- | --- |
| 1 to 5 | Seconds |
| 6 to 8 (**Retries after minutes**) | One, two and four minutes |
| 9 to 11 | 30 minutes (**Long wait between retries**) |

If a server says when to come back (`Retry-After`), rDownloader keeps to it, for up to one day. **Retries per
file** set to 0 switches all automatic retries off, also those after a hoster's limit.

**The count starts again after real progress**: once 16 MiB or 5 % of the file, whichever is less, are newly saved on the
disk. Bytes that are loaded a second time do not count. A source that always breaks at the same place therefore still ends as
*Failed*.

**When a connection breaks**, what arrived is saved. This applies to HTTP, FTP, SFTP and object storage.

- The next attempt goes on there if the server confirms that the file is the same, by its `ETag`, `Last-Modified` or date, or if a
  checksum of the file is known.
- Otherwise, or if the server cannot continue downloads, the download starts from zero by itself.
- Progress from one of the regular save points is not thrown away like that. The download then waits for you.
- If the checksum is wrong after such a continuation, the partial file is deleted, and the next attempt starts from zero.

**A server that goes silent** is given up after two minutes without an answer or without the next piece. What
arrived is kept and the next attempt goes on from there.

### Hoster limits

Waiting for a daily limit, a rate limit or a blocked IP address uses up no attempts. If the hoster names no
time, rDownloader waits an hour for a rate limit. Most plugins for debrid services and hoster APIs wait 60
seconds after HTTP 429. See [When a provider is busy](hosters-and-accounts#when-a-provider-is-busy).

After 48 such waits in a row the download fails with *The hoster’s limit was still in place after 48 waits*.

If a multihoster is at its limit for a hoster, the next account that covers this hoster takes over at once. If
all are at their limit, the file waits with *Every account for … is at its limit, continues from …*. See
[Which account a link goes to](hosters-and-accounts#which-account-a-link-goes-to).

### When an account's traffic is used up

Some hosters give an account a fixed amount of traffic. If it is used up, the files wait as *Retrying*. The
account is not marked as invalid. **Settings → Queue & retries → When an account's traffic is used up** decides
what else waits. You can set it for each account:

| Setting | What waits |
| --- | --- |
| **Do nothing – only the affected files wait** | Only the files that ran into the limit. The account's other files are still tried |
| **Hold this account's downloads** (default) | All files of this account. Everything else goes on |
| **Pause the whole queue** | Nothing new starts. Running files finish |

rDownloader checks the account every 15 minutes. It goes on when there is traffic again, or when the hoster's
wait ends. For DDownload that is an hour: its limit counts the last 24 hours, so traffic comes back little by
little. **Test** in the accounts list checks at once.

The Downloads page, the accounts list and the tray icon name the account and the next check. **Continue
anyway** or starting the queue lifts the wait. A pause you set yourself is never lifted.

### Errors that are not tried again

- **The file is gone** (`404`, `410`): the download fails at once.
- **Blocked for legal reasons** (`451`): counts as offline and is tried again.
- **Sign-in refused** (`401`, `403`): shown as a problem with the account, or as an HTTP error if no account
  was used.

**Retry failed downloads automatically** takes up files that failed because of a limit, a blocked IP address, an
unreachable server or because they were reported offline. It does not take up deleted links, refused accounts or
wrong checksums. Each round starts with all attempts again.

If you start a failed file by hand or reset it, it also gets all attempts again.

## Mirrors in detail

**When links count as the same file.** The name must come from the source itself or from the online check. A
guessed name is not enough. Sizes may differ a little. Parts of an archive, Usenet files and torrent files are
never mirrors.

**Which one runs first.** A link with an account goes before one without.

**When the next one takes over.** The cause must lie at the hoster: offline, gone, a limit, a refused sign-in or
a web page instead of the file. What the first link had loaded is thrown away, so that a file never mixes two
sources. Its row says what happened and who took over.

**When it does not.** If your disk is full or the folder cannot be written to, another mirror would not help. A
short server error is tried again on the same mirror.

**When you cancel or remove one.** If the link was not finished, the next mirror takes over.

**When you remove the finished file.** The mirrors that wait, failed, were cancelled or were given up leave the list with it. The
question says how many. A mirror that is running, queued or paused stays. Removing a waiting mirror starts neither a download nor
the post-processing again.

Each mirror is tried once per attempt, also after a restart. If all fail, you see the reason of the mirror you
chose. You can switch mirrors off under **Settings → LinkGrabber → General → Recognise mirrors**.

How a group is formed is on [LinkGrabber reference](linkgrabber-reference#mirror-groups-in-detail).

## Metalink

A Metalink file (`.meta4` or `.metalink`) describes one download with several sources. They are used in the order
the file gives.

- **With a checksum** for the file or its pieces, the chunks come from several sources at once. Without one, a
  single source is used and the others wait.
- **If a source fails**, the next one goes on from the last confirmed byte if there is a checksum. Without one, it starts from
  zero. The failed source is asked again after 30 seconds, then after longer and longer waits of up to 30 minutes.
- **If a piece has the wrong checksum**, its source is excluded. The file finishes only when another source has
  delivered that piece. A source with another file size is excluded too.
- **Sources on this machine** are never used, nor are link-local addresses and addresses of cloud metadata
  services. **Sources in your own network** are used only if you added the Metalink file yourself.
- **FTP and SFTP** sources work like HTTP ones, with the login you saved for their host. An FTP server cannot
  redirect the connection to another address.

The order, waits and exclusions survive a restart.

Open the row to see the **Sources**, with priority, amount delivered and failures. Their states are *Ready*,
*Waiting* with the next time, *Excluded* with the reason, and *Not used yet*.

## What deleting removes

- **Incomplete files** in the working folder go every time you remove something.
- **Also delete finished files from disk** deletes only the package's own files, and only inside its folder. If a
  file was skipped because its name was taken, the existing file stays. For a finished torrent, the files of
  its file list go, and subfolders that become empty. Unpacked files stay.
- **Remove selected files** and **Remove from list** take single files out. Finished files stay on disk.
- **Clear the entire list** cancels running and waiting downloads and stops seeding first. It says how many
  packages go and how many are active. **Also delete partially downloaded files** is off. Ticked, it also
  deletes unfinished torrent data and the pieces a media download leaves beside its file.
- The package folder is removed only if it is empty.

**Remove completed packages** leaves a package in the list if its post-processing failed or if it is not unpacked. The notice
after clearing says how many packages were removed.

**Remove finished packages** by time also takes packages with errors if you switch off **Keep packages with
errors**. Packages that are seeding, being post-processed or not unpacked always stay. Renaming a package or changing its
priority does not restart the time.

## Resetting

**Reset** clears partial data, progress, attempts, the error and the package's post-processing steps. It works
for every kind of download and for every state except a running one.

**Reset failed** at the top takes the files the filter and the search show. **Reset failed and blocked files** in a
package's menu takes those of this package. Both ask first and name the files.

### Resetting a package completely

The entry **Reset the package completely** is there if a file failed or is blocked, or if post-processing
failed.

**This is deleted:** partial and finished files, the files put together from Usenet, and the files that unpacking created.
Folders that unpacking created go if they are then empty, and so does the package folder.

**This stays:**

- files of others in the same folder
- files you put into the folder later, also into one that unpacking created. The message afterwards names the folders that were kept
- files that unpacking only replaced. The old content is not restored
- unpacked files that rDownloader cannot tell apart, for example after you changed the category
- the name, folder, category, priority, password, login, mirrors and the NZB

All files are then queued again, and hoster links are looked up anew. The question names the package and the
number of files.

rDownloader refuses, before it deletes anything, if a file is running or seeding, if the package is being
post-processed, or if a Usenet package no longer has its NZB.

**Delete unpacked results on a package reset** is on by default. If it is off, only the downloads are deleted.

## Re-resolve

A download keeps the plugin version that first looked it up. An update therefore never changes a download that is
running. **Re-resolve** gives it the version installed now. It is in the selection bar and in the menu of a file or
a package.

![A package opened in the download queue after Re-resolve from its menu: each of its files says Resolving now in the state column, while the files of another package above keep downloading](images/screenshots/69-downloads-resolving-now.png)

- Name, size and online state are looked up at once, without starting the download. The rows read *Resolving now*.
  A notice counts the result, such as *3 resolved, 1 failed*.
- A running file is paused briefly and then goes on. A finished file is left alone.
- **Hoster links without an account are skipped**, because looking them up would need the captcha and the waiting
  time. The notice counts them as *skipped (no account)*. They are looked up when they start.
- A link that cannot be looked up now stays as it is and is tried at its next start. A link that is gone says so.
- A plain direct link is checked with a request to its server.

What is on disk stays. If size and `ETag`, the server's mark for a version, are the same, the file goes on where it
stopped. If not, it becomes *Blocked*, so that two files are never mixed. **Reset** then starts it from zero. The
[audit log](security-and-privacy) records the change.

## Export formats

| Format | What it holds | Encrypted |
| --- | --- | --- |
| **rDownloader (`.rdlinks`)** | Addresses, package and file names, archive password, category name, sizes, checksums, mirror groups, NZBs | If you set a passphrase |
| **JDownloader (`.crawljob`)** | Addresses, package name, archive password | No |

- Finished, running and failed files are exported alike.
- **Never in the file:** plugins and their versions, accounts, cookies and tokens. A login or key inside an address,
  such as an indexer's `apikey`, is left out.
- After the import, every link is looked up again with the plugins installed there. This is also a way to move old
  links to a new plugin version.
- For Usenet downloads and indexer results, the `.rdlinks` file holds the NZB itself. A `.crawljob` holds none.
- The message after the export says how many entries were left out. It names every NZB it could not get, and why.

## When a download is refused

rDownloader would rather stop than give you a wrong file. The row names the reason:

- **The size does not match.** The server offers another size than the hoster announced, by more than one percent.
- **A web page came instead of the file.** The row quotes what the hoster wrote.
- **The file on the server changed.** rDownloader checks this before it goes on. The partial file is kept.
- **The server ignored the request for a part.** The file is tried again, and this host gets a single connection until
  the next restart.

## Direct HTTP downloads

- Each file is loaded in several chunks if the server allows it.
- rDownloader notes the size, `ETag` and `Last-Modified`. It uses them to check that it can go on with the same file.
- A file appears in its folder only when it is complete.
- Checksums from the source are checked: MD5, SHA-1, SHA-256 and CRC32. **Compute SHA-256** in the settings adds one for
  files without.
- A file that the server sends as compressed with gzip, such as a `.gz`, is saved exactly as it is.
- **Addresses that expire** are renewed before a download goes on, through the hoster's plugin or by asking the original
  address once more. No JavaScript is run. If this fails, the download is *Blocked* and the partial file is kept.
- **Downloads taken over from a web form** are sent again as the same `POST` with the same browser name, and never in
  parallel chunks, because the site could carry out the action twice. If the server cannot continue one, it is *Blocked*.
  You can start it again from the beginning yourself.

## REST API and MCP

| Task | REST API | MCP tool |
| --- | --- | --- |
| Start time of a package | `PUT /api/v1/packages/{id}/start-after` | `set_package_start_after` |
| Download window | `GET` or `PUT /api/v1/packages/{id}/download-window` | `get_package_download_window`, `set_package_download_window` |
| Sources of a Metalink download | `GET /api/v1/downloads/{id}/sources` | `get_download_sources` |
| Reset many files | The bulk action with ids, or with `filter: { states, package_id }` | `control_downloads` with `states` and `package_id` |
| Reset a package | `POST /api/v1/packages/{id}/reset` | `reset_package` |
| Re-resolve | `check_now` looks the links up at once | `reresolve_downloads` |
| Delete packages | `POST /api/v1/packages/delete` | `delete_packages`. With `delete_files` it asks before it deletes files |

Reading a download window also tells you the window of the category, and whether the window or the schedule holds the
package right now. Re-resolving answers with the result of each file. See [REST API](rest-api) and
[MCP server](mcp-server).

## Related pages

- [The download queue](download-queue)
- [Transfer states](transfer-states)
- [Hosters and accounts](hosters-and-accounts)
- [Storage, categories and rules](storage-categories-and-rules)
- [Defaults and limits](defaults-and-limits)
