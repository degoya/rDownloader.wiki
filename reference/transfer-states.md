# Transfer states

Every row in the download list is in exactly one state. This page lists them all, with what each one means and
what ends it.

## The states

| State | Meaning | Ends when |
| --- | --- | --- |
| **Queued** | Waiting for a free slot | It is picked up, or you pause it |
| **Resolving** | A plugin turns the link into a download address | That works, fails, or needs a captcha |
| **Downloading** | Data is arriving | It finishes, fails, or you pause or cancel it |
| **Paused** | You stopped it | You start it again |
| **Mirror** | [A fallback](#mirror) for another link to the same file | The other link finishes, or gives up for good |
| **Retrying** | It failed or met a limit, and [waits for the next attempt](#retrying) | The wait is over, the obstacle is gone, or the attempts are used up |
| **Verifying** | A checksum is being checked, or a Usenet file waits for the PAR2 result of its set | The check passes or fails. You can cancel or remove a waiting file |
| **Repairing** | A PAR2 repair is running | The repair succeeds, or the repair data is unusable |
| **Extracting** | An archive is being unpacked | Unpacking finishes or fails |
| **Blocked** | Something outside this download stops it | [The reason](#why-a-row-is-blocked) goes away |
| **Failed** | It gave up | You reset or retry it, or an [automatic retry](#failed) starts |
| **Cancelled** | You cancelled it | You reset it |
| **Completed** | Done | You remove or reset it |
| **Seeding** | A finished torrent is sharing data | The ratio or time you set is reached, or you stop it |

### Mirror

A mirror is neither a failure nor an end. **If the link that was downloading fails for good, one of the mirrors takes
over**, so the package does not fail. If it finishes, the mirrors are done too. You can also start a mirror by
hand. It then becomes the active link, and the others wait behind it.

A Usenet **recovery volume** (a repair file) reads **Postponed** instead. When blocks are
missing, only as many volumes as the repair needs are downloaded.

### Retrying

The row shows *Next attempt at* with the time. A download also waits here when a hoster's limit is reached, when
the traffic of your account is used up, or when
[the target drive is missing](storage-categories-and-rules#when-a-drive-disappears). It continues as
soon as the traffic or the drive is back. After 48 waits in a row for a limit it gives up.

### Packages that are not unpacked

*Not unpacked* is not a state of a file. The files are **Completed**, but the package's archives wait for an unpack program.
See [Not unpacked](post-processing#not-unpacked).

### Failed

With **Retry failed downloads automatically** switched on, a download whose failure may pass goes back into the
queue by itself. The row shows when.

## The states of a job running at a provider

A [remote job](remote-jobs) runs at a provider and is not in the download list. It has its own states:

| State | Meaning |
| --- | --- |
| **Being handed over** | The job is on its way to the provider |
| **The provider is preparing it** | The provider accepted it but does not fetch yet |
| **Waiting for your selection** | It wants to know which files you want. Nothing happens until you answer |
| **Fetching at the provider** | It runs there, also while your computer is off |
| **Finished** | Done. The links go to the LinkGrabber |
| **Failed** | The provider gave up |
| **Deleted at the provider** | Removed from your account. The entry stays here as a record |

## Why a row is Blocked

The row always names the reason. The common ones:

| Reason | What to do |
| --- | --- |
| The service is switched off | Switch it on under **Settings → Services**. The download goes back into the queue |
| The storage folder has too little free space (`storage.capacity_blocked`) | Free some space, then release the folder. See [below](#too-little-free-space) |
| The hoster blocks your internet address | Wait until the hoster allows it again, or 15 minutes if it names no time |
| An external tool has an unsuitable version (`media.tool_incompatible`) | Update the tool, or use a [managed version](external-tools) |
| A video site wants its cookies (`media.ytdlp_cookies_required`) | [Hand over the cookies](media-downloads#when-a-site-wants-its-cookies), then resume |
| A signed download address has expired and cannot be renewed | This address cannot continue, and nothing can renew it. The partial file is kept |
| The server does not continue a form download (`POST`) | Restart it from the beginning yourself |
| The plugin version was withdrawn (`plugin.pinned_version_withdrawn`) | Resume it. It continues with the current version |

### Too little free space

The block stays until you release the storage folder, also after a restart. With automatic resume switched on, it
ends by itself when a waiting download fits again. All downloads blocked for this reason then continue. See
[Free space](storage-categories-and-rules#free-space).

## One failure worth recognising

A download from a provider that **encrypts its files**, such as MEGA, can fail at the final check. This is not a
network problem. The key in the link is wrong, and the file would be unreadable although its size is right. The
partial file is kept, and no finished file is created.

## Priorities

There are three: **High**, **Normal** (the default) and **Low**. Within one priority you set the order yourself.
You cannot move a package past the edge of its priority. Change the priority first.

## What the estimate covers

The remaining time is calculated from the current speed. It stays **blank** when the total size is unknown, the
download is paused or the speed is zero.

The time for the whole list leaves out what is not downloading right now: *Queued*, *Retrying*, *Verifying*,
*Repairing*, *Extracting*, *Blocked* and *Seeding*. The figure "remaining bytes" beside it does count them, and
says so.

## What survives a restart

All states on this page survive, and so do your order, the number of attempts left, the seeding time and a block
because of too little space.

A few things do not, for example a waiting captcha: the download goes back into the queue and asks again. The
full list is under
[What is not persisted](defaults-and-limits#what-is-not-persisted).

## Related pages

- [The download queue](download-queue)
- [Troubleshooting](troubleshooting)
- [Glossary](glossary)
