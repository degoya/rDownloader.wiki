# Livestream recording

rDownloader records livestreams through the external tool `streamlink`, writing `.ts` segments.
Recordings use their own runner slots and never block ordinary downloads.

The **Streams** view (sidebar, or <kbd>3</kbd>) holds the channel list. Settings are under
**Settings → Media → Stream**.

`streamlink` is not bundled with the native builds — see
[External tools](external-tools). The Docker image contains it.

## Record now

The quickest route: give a URL and record it immediately, one time. No channel entry is created.

## Channels

![Stream recording: the form for a new watched channel with address, name, quality, category, splitting, conversion and the monitor switch](images/screenshots/12-streams.png)

A channel is a persistent entry with:

- the stream **URL**,
- a **display name**,
- a **quality** — `best`, `1080p`, `720p`, or a custom Streamlink selector,
- a destination **category**,
- an **enabled** state.

An enabled channel is monitored automatically and recording starts as soon as it goes live. At
most one recording per channel runs at a time. The row shows the error status and the timestamp of
the last live detection, and probing backs off after repeated failures.

Package and file names are timestamped.

## Scheduling

![Two watched channels and the schedule form: channel, weekdays, start time, length, time zone and how early to start watching](images/screenshots/13-streams-channels.png)

A channel can carry **recurring weekly windows** or a **one-off event time**, each with a
configurable **pre-roll** and **post-roll** for broadcasts that start early or overrun.

- A channel **with** a schedule is watched only inside its windows.
- A channel **without** one is polled continuously.
- **Record now** works alongside either.

### Time zones done properly

Windows are stored against an **IANA time zone name**, not a UTC offset, so a weekly slot keeps
its local time across daylight saving. The two awkward hours are decided explicitly rather than
left to chance:

- The repeated hour when clocks go back yields **one** occurrence.
- The skipped hour when clocks go forward yields **none** — not a shifted one.

Each occurrence is planned once, enforced by a unique key, so restarts and repeated planning
passes cannot produce a second recording of one broadcast.

A window that closed without the channel going live — including while the service was stopped —
is recorded as a **missed recording**, which is visible, rather than as nothing at all.

### Replay

Where the provider exposes a replay window, recording can start from the beginning of the stream
rather than from the moment you noticed it. What is stored afterwards is whether replay was
**actually used**, not merely requested.

## How a recording survives a bad connection

A recording is a **sequence of segments**, not one long file:

- A dropped connection ends one segment; the recording continues in the next. Bytes already
  written are never discarded, so a two-hour recording does not cost two hours when the network
  hiccups at minute 118.
- The segment history is persisted after every segment, so a crash leaves an accurate record of
  where the gaps are.
- Reconnects are **bounded** — a stream that has genuinely ended looks exactly like one that
  dropped, so rDownloader stops trying rather than spinning forever.

### Splitting

Long recordings can be split by **elapsed time** or by **size**. A deliberate split and a
disconnect produce the same file boundary but are recorded differently: only a disconnect counts
as a **gap**. Segment names are zero-padded so they sort in recording order.

### Joining

Completed recordings can be joined into **MKV** or **MP4** as a persistent post-processing step,
using a stream copy rather than a re-encode. It resumes after a restart, and the segments are
removed only once the container exists and is non-empty.

## Sidecars

Metadata and thumbnail sidecars are named after the recording.

A sidecar that was requested but is unavailable records **why**. Subtitles and live chat are
reported as unsupported: streamlink passes the muxed stream through, and chat needs a
per-provider client.

## VOD fallback

Optionally, when a recording covered far less than its scheduled window, rDownloader can fall back
to the provider's VOD. An **unscheduled** recording never triggers this — there is no expected
length to fall short of.

## Settings

**Settings → Media → Stream**:

| Setting | Default |
| --- | --- |
| Path to `streamlink` | Empty = the vendor folder, then `PATH`; the folder itself is set under **Settings → Tools** |
| Check interval | 120 seconds (60–3600) |
| Parallel recordings | 2 (1–8) |
| Quality | `best` |

## Backing up the channel list

The Streams view can export its channels to a file and read them back on another installation.
The file references categories by name and carries no credentials.

## Which version of the tool you have matters

The tools are checked, not merely found. **Settings → Tools** shows what each one reported and
one of four verdicts — *Supported*, *Too old*, *Known bad* or *Version unknown* — together with
the version it needs and, where a tool is behind, **which capabilities that blocks**. Only the
named capabilities are blocked; everything else keeps downloading. The rules travel in the same
signed manifest the managed versions do, and a rule can be overridden per tool if you disagree,
which is written to the log.

rDownloader can also **manage the versions itself**: it downloads, verifies and activates yt-dlp,
gallery-dl, Streamlink, ffmpeg and ffprobe, every version coming from a signed manifest and
confirmed by its checksum before it is activated. This is **off unless you switch it on** —
downloading executables is not something to start unasked — and an explicitly configured path
still wins. A running job keeps the version it started with, so activating another one takes
effect for the next job, and a version in use is never removed. Rolling back is one button.

See [External tools](external-tools).

## Switching recordings off

**Settings → Services → Stream recordings**. Matching links are refused at intake and anything queued
moves to *Blocked*.

## Related pages

- [Video and audio downloads](media-downloads) — a live HLS manifest is routed here
- [The download queue](download-queue)
- [Post-processing](post-processing) — joining segments
- [External tools](external-tools)
