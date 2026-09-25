# Image galleries

Complete image galleries are downloaded through the external tool `gallery-dl`. One queue entry
represents an entire gallery, and its files are stored in a subdirectory of the package
destination.

`gallery-dl` is not bundled with the native builds — install it, or place it in the vendor folder.
The Docker image contains it. See [External tools](external-tools).

## Adding a gallery

Paste the gallery address into the [LinkGrabber](linkgrabber). It is recognised by the host list
and queued as a single entry.

Presets ship for **Pixiv, DeviantArt, ArtStation, Flickr, Danbooru, Gelbooru, e621, Rule34,
Kemono, Fanbox, Redgifs and Imgbox**. The host list is editable under **Settings → Media**, so
any site `gallery-dl` supports can be added.

## How it behaves

- The whole gallery is one queue row, with one progress figure — not one row per image.
- **Repeated runs skip files that already exist**, which makes a retry cheap: only what is
  missing is fetched.
- Files land under the package destination, in their own subdirectory.

## Authenticated galleries

Sites that need a login use `gallery-dl`'s own configuration file. rDownloader does not manage
those credentials — write a `gallery-dl` config as that tool documents it, and the runner picks it
up.

This is deliberately different from [media downloads](media-downloads), where cookie profiles are
managed inside rDownloader.

## Settings

**Settings → Media → Gallery**:

| Setting | Default |
| --- | --- |
| Path to `gallery-dl` | Empty = the vendor folder, then `PATH`; the folder itself is set under **Settings → Tools** |
| Host list | 12 presets, editable |
| Parallel gallery jobs | 2 (1–8) |

## Galleries on a schedule

A supported gallery profile can be a [subscription](subscriptions): rDownloader polls it and new
items enter the LinkGrabber through the ordinary intake, so routing rules, categories and review
still apply.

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

## Switching galleries off

**Settings → Services → Galleries**. Matching links are refused at intake and anything queued moves
to *Blocked*.

## Related pages

- [The LinkGrabber](linkgrabber)
- [Video and audio downloads](media-downloads)
- [Subscriptions](subscriptions)
- [External tools](external-tools)
