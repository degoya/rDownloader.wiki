# Livestream recording

rDownloader can record livestreams, for example from Twitch or YouTube Live. You record once, or you watch a
channel and every broadcast is recorded by itself.

Open **Streams** from the sidebar or press <kbd>3</kbd>. Recordings never hold up other downloads.

Recording needs the program `streamlink` in version **8.2 or later**. The Docker image contains it. For other
installations see [External tools](external-tools).

## Record now

1. Enter the **Channel URL**.
2. Click **Record now**.

It is recorded once. The channel is not saved.

## Channels

![Stream recording: the form for a new watched channel with address, name, quality, category, splitting, conversion and the monitor switch](images/screenshots/12-streams.png)

To record a channel whenever it is live:

1. Enter the **Channel URL** and, if you like, a **Name**. The name is used for the files.
2. Choose the **Quality**, for example `best`, `1080p` or `720p`, and the **Category**.
3. Leave **Monitor** on and click **Create channel**.

Through the [REST API](rest-api) a channel can also have any other quality name `streamlink`
knows, up to 50 characters.

Each channel is recorded only once at a time. File names contain the time. The row shows when the channel was
last live. After repeated errors, rDownloader asks less often. *Last probe failed* means that asking did not
work, for example because `streamlink` does not know the site.

If a channel is only for people who are signed in, set up a [site
login](media-downloads#private-and-age-restricted-pages) for the site. It is used for watching, recording and
the preview picture. `streamlink` gets the cookies in a private file that is deleted afterwards, never on its
command line, where other programs could read them.

## Settings

These defaults are under **Settings → Media → Streams**:

| Setting | Default |
| --- | --- |
| **Channel poll interval**: how often channels are checked | 120 seconds (60–3600) |
| **Concurrent recordings** | 2 (1–8) |
| **Default quality** | `best` |

The path to `streamlink` is under **Settings → Tools → Paths**. If it is empty, rDownloader looks in the [usual
places](external-tools#where-a-tool-is-looked-up).

## Scheduling

![Stream recording: the New schedule form with channel, name, weekdays, the start time as hour and minute fields, time zone, length and how early to start and how long to keep watching, beside a schedule with its next planned dates](images/screenshots/13-streams-channels.png)

Without a schedule, a channel is watched all the time. With one, it is watched only in its time windows. A
schedule repeats every week. **Record now** always works. A schedule for a single event can only be made through
the [REST API](rest-api). If you open one in the form, it says *Records once, at …* and stays that way when you
save. If you pick weekdays, it becomes a weekly one.

1. Choose the **Channel**, a **Name** and the **Weekdays**.
2. Set **Starts at** and **Length (minutes)**.
3. If the broadcast may start early or run over, fill in **Start watching early** and **Keep watching after**.
4. Click **Create schedule**.

**Duplicate** makes a copy and opens it. Deleting a schedule or a channel asks first and keeps the recordings
you have.

If a window ends and the channel was never live, the schedule says **Missed**. This is also the case if
rDownloader was off.

### Replay

Some sites let you watch a running broadcast from its start. With **Record from the beginning**, rDownloader uses
this where the site offers it. The recording tells you whether it worked.

### Time zones

A window keeps its local time when the clocks change. If an hour is repeated, there is only one recording. If
the hour is skipped, there is none. A restart never leads to a second recording of the same broadcast.

## How a recording survives a bad connection

A recording is made of several files, called segments. If the connection breaks, the next segment starts, and
nothing recorded so far is lost. The same happens after a crash. The gaps are remembered.

You set the pause before the next try under **Wait before reconnecting (seconds)**. After some tries rDownloader
stops, because a broadcast that has ended looks like a broken connection.

### When a recording does not begin

The download shows the reason from `streamlink`:

- **The channel is not live:** it is tried again every few minutes.
- **streamlink has no plugin for this URL:** this address cannot be recorded. Check it.
- **streamlink failed:** followed by the program's own message, without addresses.

### Splitting

Under **Split long recordings** you choose **Every N minutes** or **Every N MiB**. The files are numbered in
order. Only a broken connection counts as a gap, not such a cut.

### Joining

Under **Convert when finished** you choose **MKV** or **MP4**. The segments are then joined into one file without
loss of quality. After a restart this goes on. The segments are deleted only when the finished file is safely on the drive.

## Sidecars

Under **Save beside the recording** you can also save **Metadata** and a **Thumbnail**. They get the name of the
recording. If the site does not offer one, you see why. Subtitles and live chat cannot be saved.

## Backing up the channel list

**Export** and **Import** save your channels to a file and read them on another installation. Categories are
matched by name. The file contains no sign-in data.

## Which version of the tool you have matters

**Settings → Tools → Status** shows whether your version of `streamlink` fits. More under [The four
verdicts](external-tools#the-four-verdicts) and [Managed
tools](external-tools#managed-tools).

## Switching recordings off

Use **Settings → Services → Stream recordings**. See [Switching whole services
off](download-queue#switching-whole-services-off).

## Related pages

- [Video and audio downloads](media-downloads)
- [The download queue](download-queue)
- [Post-processing](post-processing)
- [External tools](external-tools)
