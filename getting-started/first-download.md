# Your first download

This page follows one link from pasting it to the finished file. You need a finished
[setup assistant](first-run) with at least one folder for downloads.

There are two ways to add a link.

## The short way — a direct link

Use this for a link that you know and do not need to check, such as the address of a file or a magnet link.
A magnet link starts with `magnet:` and stands for a torrent.

1. Open **Downloads** and click **Direct job** at the top.
2. Paste the link and click **Enqueue**.

The download starts right away and goes into the default category.

## The normal way — through the LinkGrabber

![The Add links dialog: example addresses pasted in with surrounding text, a package name and an empty archive password field](images/screenshots/09-linkgrabber-add-links.png)

In the **LinkGrabber** you check links before anything is downloaded.

1. Open **LinkGrabber** in the sidebar and click **Add links**.
2. Paste one or more links, or any text with links in it. The package name and the archive password are optional.
3. Click **Add to LinkGrabber**. The links appear as a package. The parts of a multi-part archive end up together.
4. Wait for the online check. *online* means that the file is there. Only a link that is *not resolvable* cannot be
   queued, because it leads to a web page and not to a file.
5. Change the **Category** or the **Priority** if you like. The category decides which folder the files go to.
6. Click the arrow icon (**Enqueue**) on the package, or **Enqueue all** for the whole list. With **Add paused** the
   downloads wait until you start them.

*No account – will try a free/direct download* is normal if you have no account at that hoster. See
[Hosters and accounts](hosters-and-accounts).

If a release page offers the same file at several hosters, you see one row with several mirrors. This and all other
results of the online check are explained on [The LinkGrabber](linkgrabber#the-online-check).

## Watching it run

Your package is now under **Downloads**. Each file shows its state, progress, speed and the time left. A package
also shows how many of its files are finished.

- **Start all** or **Pause all** at the top controls everything. Packages and files have buttons of their own.
- The filter above the list shows only some downloads, for example the active or the failed ones.
- The bar at the bottom shows the total speed. There you also set the speed limit: type a number in
  MiB/s and press <kbd>Enter</kbd> or click **Limit**. The cross beside it removes the limit.

What *Queued*, *Verifying*, *Extracting* and the other states mean is on
[Transfer states](transfer-states).

## Where the file lands

```
<storage root>/<category path>/<package name>/<file name>
```

Every package gets its own folder. Click the destination in the package row to copy the full path.

Some packages need another step after the last file, for example repairing or unpacking. The package shows its
progress. See [Post-processing](post-processing).

## When something goes wrong

**A link is offline.** The file is gone. Delete the link, or look for another source.

**A download failed.** rDownloader tries again by itself, 11 times by default. If the package has a mirror of the
file, the mirror takes over. After the last attempt the download is *Failed*, and the row shows the reason.

**A hoster's limit is reached.** rDownloader waits and continues by itself. The row shows *Next attempt at* with the
time: after an hour if the hoster names none, after 15 minutes for an IP block. This does not use up any attempts.
After 48 waits in a row rDownloader gives up. More on [retries and limits](download-queue#retries).

**Failed downloads should come back later.** Switch on **Settings → Queue & retries → Retry failed downloads
automatically**. This helps with limits, IP blocks, unreachable servers and files that were reported offline. By
default rDownloader tries every 6 hours, for 3 rounds. You can set 1 to 24 hours and any number of rounds up to 100,
where `0` means no limit. Each round has a full set of attempts. A deleted link, a refused account, a wrong checksum or a rejected captcha does not come
back by itself.

**A captcha is waiting.** You solve pictures in rDownloader itself. For reCAPTCHA, hCaptcha and Turnstile you need
the [browser extension](browser-extension) or a solver service. See
[Hosters and accounts](hosters-and-accounts).

**You want to start over.** Use **Reset** on the row or for a selection. **This deletes what was downloaded so far of
an unfinished file**. The download and the steps after it start from the beginning. A finished file stays, unless you choose in the
question to delete it.

**Nothing starts at all.** Look at the reason in the row. Then check under **Settings → Services** whether the service is
switched on, and under **Settings → System → Status** whether the setup is complete. More help is on
[Troubleshooting](troubleshooting).

## Getting links in without pasting

| What you want | Page |
| --- | --- |
| Click'n'Load buttons, the clipboard, a double click on an `.nzb` file | [Desktop capture agent](capture-agent) |
| A menu entry in the browser, or taking over the browser's downloads | [Browser extension](browser-extension) |
| A folder that you put `.nzb`, `.torrent` or container files into | [Watched folders](hotfolders) |
| Channels, playlists, feeds, indexers and release pages, checked regularly | [Subscriptions](subscriptions) |
| A script or another computer | [Command line client](command-line-client), [REST API](rest-api) |

## Related pages

- [The LinkGrabber](linkgrabber)
- [The download queue](download-queue)
- [Storage, categories and rules](storage-categories-and-rules)
- [Transfer states](transfer-states)
