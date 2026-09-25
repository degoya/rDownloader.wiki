# Video and audio downloads

Media pages are resolved and downloaded through the external tools `yt-dlp`, `ffmpeg` and
`ffprobe`. Around fifty sites are preconfigured — YouTube, Vimeo, Twitch, SoundCloud, TikTok,
Instagram, Facebook, X/Twitter, Reddit, ARD Mediathek, ZDF, Arte, ORF, SRF, BBC, France.tv, Rai,
RTVE, Archive.org and others — and the host list is editable under **Settings → Media**.

The tools are not bundled with the native builds. Install them, or let rDownloader manage them:
see [External tools](external-tools). The Docker image already contains them.

> **Without `ffmpeg` and `ffprobe`**, only formats that already carry both video and audio are
> offered at all, and a page with nothing progressive says so before anything is queued — instead
> of failing halfway through a merge.

## Adding a media link

Paste the page address into the [LinkGrabber](linkgrabber). The link is analysed with `yt-dlp`
and appears with its title, duration, uploader and thumbnail. Playlists expand into individual
LinkGrabber entries.

Two quick choices sit on the row:

- **Media variant** — Best quality, 2160p, 1440p, 1080p, 720p, 480p.
- **Switch to MP3 audio** — audio only, converted to MP3.

For anything finer, open **Advanced format selection**.

**Pages that name no codecs offer a quality too.** Some sites — dumpert.nl, arte.tv — report their
formats without saying which codecs they carry. From 0.8.0 on such a page was queued without a
selection and failed with *Media download has no variant selection*, and arte.tv lost its audio
tracks the same way. Since 1.2.0 a format whose codecs are unknown counts as one carrying both, a
page on which no quality resolves offers **Best** again, handing the choice to `yt-dlp`, and
playlist entries have a selection again as well. Where there is still nothing to choose, the
selector says why — *This page offers nothing to choose from*, because the page reported no
downloadable format or offers video without a single audio track — and such a link is refused
when you queue it rather than becoming a download that can only fail.

## The format selector

Per link, filter on:

| Criterion | Values |
| --- | --- |
| Container | as the page offers |
| Video codec | |
| Audio codec | |
| HDR mode | SDR, HDR10, HDR10+, HLG, Dolby Vision |
| Frame rate | |
| Bitrate | |
| Audio language | |

The estimated size and the resulting format update live. The presets above are expressed in the
same vocabulary, so a preset and a hand-built selection follow exactly the same path.

**A combination that matches nothing is explained, not just refused.** The selector shows how many
formats each criterion would keep on its own, which distinguishes "this page has no HDR" from "it
has AV1 and HDR, but never in the same format".

A selection is either:

- **preferred** — criteria are dropped in a fixed order until something matches, and the
  relaxations are named; or
- **required** — the download fails with a stable error instead of quietly substituting something
  else.

### Why the choice survives the site changing

What is stored is the **selection criteria**, never the extractor's volatile format id. The
criteria are re-resolved at download time. The expression handed to `yt-dlp` pins the chosen ids
first, expresses the same choice semantically second, and keeps a merge-free last resort third —
so a rotated format id degrades to an equivalent format instead of failing.

## Audio tracks and subtitles

Multiple audio tracks per file, selected by language, where the container permits them.

Subtitles can be a **separate file**, **embedded** in the container, or **both**, optionally
converted to SRT, VTT or ASS.

**Manual and auto-generated tracks are kept apart throughout.** Auto-generated ones are off by
default and are never implied: a speech-recognition guess embedded in a file is indistinguishable
from an authored translation once it is in there.

Container limits and missing languages are reported as warnings **before** queueing, not
discovered afterwards.

## Embedding metadata

Cover image, chapter markers, tag metadata and the description with its source URL can each be
embedded individually.

**A source URL carrying a signature or token is never written into the file.** The signature is
the credential, and the file goes on to be shared and uploaded.

### SponsorBlock

SponsorBlock segments can be **marked as chapters** or **removed**. Both are off by default and
limited to sponsor segments unless you choose more categories.

Removing re-encodes the file, and the interface says so. Marking leaves the media untouched.

## Private and age-restricted pages

An approved browser session can be attached per link, before it is queued. The safeguards:

- Only cookies within **the profile's scope** are written to the cookie file for `yt-dlp`, by
  the same rule every other download follows: a row for a public suffix such as `.com` is left
  out, a row for a parent domain is written for the profile's own host, and subdomains receive a
  cookie only when the profile includes them. Rows for other domains that shared the browser jar
  are dropped rather than forwarded. See
  [Where a cookie may go](security-and-privacy#where-a-cookie-may-go).
- The cookie file is created **owner-only**, carries no site name, and is removed when the
  download ends — whether it succeeded, failed or was cancelled.
- A pinned profile that is disabled, expired or scoped to another site **fails the download**
  instead of silently fetching the public version of the page.

See [Security and privacy](security-and-privacy).

## HLS and DASH manifests

Direct `.m3u8` (HLS) and `.mpd` (MPEG-DASH) addresses are media sources too. They are recognised
**from the document**, not the file extension, so a signed CDN address served as `text/plain` is
still understood.

- Master variants, alternate audio languages and subtitles feed the ordinary format selector.
- A **live** manifest is routed to the [recorder](livestreams) rather than the file downloader.
- Relative segment paths resolve against the address the manifest actually came from.
- A manifest's credentials are not sent on to a CDN on another origin.
- **DRM-protected streams are detected and refused with a stated reason.** Ordinary AES-128
  encryption is not DRM and works.

## Output templates

Arrange files with a template, globally under **Settings → Media** or per link, with a live
preview evaluated against the real metadata through the same evaluator the download uses:

```
{uploader}/{upload_year}/{title}
```

The grammar is closed and unrelated to `yt-dlp`'s own `-o` syntax. Only an allowlisted field set
is available:

`title` · `uploader` · `upload_date` · `upload_year` · `extractor` · `id` · `resolution` · `ext`

Unknown fields are refused while you type, and the template is expanded to a literal path before
anything reaches the tool. Absolute paths, drive letters and `..` are refused both before and
after expansion, and every segment passes the shared name sanitiser — so reserved device names and
path-length limits are handled in exactly one place.

## Settings

![Settings → Media, galleries & streams: the yt-dlp and ffmpeg paths with what was found, the default variant, the output template and the list of media hosts](images/screenshots/39-settings-media.png)

**Settings → Media**:

| Setting | Default |
| --- | --- |
| Paths to `yt-dlp` and `ffmpeg` | Empty = the vendor folder, then `PATH`; the folder itself is set under **Settings → Tools** |
| Default variant or full default criteria | Best quality |
| Parallel media jobs | 2 (1–8) |
| Probe timeout | 60 seconds (5–600) |
| Host list | ~50 presets, editable |
| Output template | — |

File names and paths are sanitised for the current platform and shortened to the permitted path
lengths.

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

## Switching media downloads off

**Settings → Services → Media downloads**. Matching links are refused at intake and anything queued moves to
*Blocked*.

## Related pages

- [The LinkGrabber](linkgrabber)
- [Livestream recording](livestreams)
- [Image galleries](galleries)
- [Subscriptions](subscriptions) — channels and playlists on a schedule
- [External tools](external-tools) — installing and version-checking yt-dlp and ffmpeg
