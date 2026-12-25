# Video and audio downloads

rDownloader downloads videos and music from about fifty sites, for example YouTube, Vimeo, Twitch,
SoundCloud, TikTok, Instagram, Facebook, X, Reddit, Archive.org, BBC and the media libraries of ARD, ZDF,
Arte, ORF, SRF, France.tv, Rai and RTVE. You can add more sites.

It uses the programs `yt-dlp`, `ffmpeg` and `ffprobe` for this. The Docker image contains them. Otherwise
install them, or let rDownloader do it: see [External tools](external-tools).

> **Without `ffmpeg` and `ffprobe`** you only get formats that already hold picture and sound together. If a
> page has none, it tells you before you queue anything. The quality you choose is the upper limit here too. If
> the page has no such format up to it, you get the best one it has.

## Download a video, a song or a playlist

1. Copy the address of the page and paste it into the [LinkGrabber](linkgrabber).
2. Wait until title, length and picture appear.
3. Choose the quality under **Media variant**: Best, 2160p, 1440p, 1080p, 720p or 480p. *Best* is preset.
4. Queue the link.

**Only the sound:** click **Switch to MP3 audio** on the row. If the page offers the sound on its own, only that
is downloaded. For M4A, Opus or FLAC, unfold the row and use
[Audio format](#choosing-a-format-exactly).

**A whole playlist or channel:** paste its address. You get one link per video, together in one package with
the name of the playlist. To follow a playlist or channel, use a [subscription](subscriptions).

## Adding a media link

The name of a link is the title of the video. If a site gives no real title, the first line of the post is
used, or the name of the uploader.

**A playlist brings at most 200 videos.** With more, the package shows the badge **first 200 only**. This limit
cannot be raised. Paste the addresses of the missing videos yourself. Private and deleted videos of a YouTube
playlist are left out. A single video that cannot be read does not stop the others.

A playlist without a title is named after the channel. The [rules for package
names](post-processing#tidy-package-names) apply.

If a check fails, the row shows the message of `yt-dlp`.

Some pages do not say which formats they have. Choose **Best** there, and `yt-dlp` decides. If a page has
video without any sound track, **Best** downloads it without sound. *This page offers nothing to choose from*
tells you the reason. A link with nothing to download is refused when you queue it.

<a id="the-format-selector"></a>

## Choosing a format exactly

Unfold the row of a link to open the format selector. You can choose:

- the container (file type), the video codec and the audio codec
- the **Dynamic range**: SDR, HDR10, HDR10+, HLG or Dolby Vision
- the highest resolution, frame rate and bitrate
- the audio language

The expected size and the resulting format change as you choose. Click **Use this format** to save.

If nothing fits, the selector shows how many formats each of your choices leaves on its own. So you see
whether a page has no HDR at all, or only not together with AV1. rDownloader then drops choices one by one, in
a fixed order, until a format fits, and names what it dropped. If you would rather have the download fail,
mark the selection as required through the [REST API](rest-api).

<a id="why-the-choice-survives-the-site-changing"></a>

Your choice is saved, not the number of a format at the site. If the site changes its formats, you get the
one that fits best.

**Audio format** saves only the sound as **MP3**, **M4A**, **Opus** or **FLAC**. **Keep the video** is the
normal setting. This needs `ffmpeg`.

### Only a section of a video

Under **Only a section**, enter **From** and **To** as seconds, `m:ss` or `h:mm:ss`, for example `90`, `1:30`
or `1:02:03`. Leave a field empty for the beginning or the end. The section may start a moment early, because
the video is not converted. This needs `ffmpeg`.

### Audio tracks and subtitles

You can add more audio tracks by language, if the file type allows it. Subtitles come as a **Separate file**,
**Embedded** or **Both**. You can have them converted to SRT, VTT or ASS.

Automatic subtitles often have mistakes. You only get them if you switch on **Also use auto-generated
subtitles**.

If a language is missing or the file type cannot hold your choice, you are told before you queue.

### Embedding metadata

You can put each of these into the file: the cover image, chapters, title, uploader and date, and the
description with its source address.

If the source address contains a signature or token, it is not written into the file, because it works like a
password.

### SponsorBlock

SponsorBlock is a public database of advertising inside videos. You can have these parts **marked as
chapters** or **removed**. Both are off by default. Only *Sponsor* is chosen at first, and you can add more
categories. Marking leaves the video as it is. Removing converts the file again.

### Pauses between requests

Some sites block you if you ask too fast. Then set pauses under **Settings → Media → Media**:

- **Pause between requests** waits between the requests while a page is read.
- **Pause before each download** waits before a download starts.

Both take 0 to 600 seconds. `0` means no pause and is the default. For a single link, tick **Own pauses for
this link** in the format selector. The first look at a new link in the LinkGrabber never waits.

## Private and age-restricted pages

Some videos are only shown to signed-in visitors. A site knows you by its cookies, small files that your
browser keeps. You can give rDownloader the cookies of a site.

> Cookies work like your password for that site. Share only the site you need. How they are protected is
> [below](#how-your-cookies-are-protected).

### Give rDownloader a site's cookies

There are two ways:

- **With the browser extension.** Open the site, sign in, right-click the page and choose **Share session for
  this site with rDownloader**. The session arrives switched off. Approve it in rDownloader. See
  [Sharing a site's session](browser-extension#sharing-a-sites-session).
- **By hand.** Add the cookies as a browser session under **Settings → Accounts → Site logins**. See
  [Authentication profiles](security-and-privacy#authentication-profiles).

Then check the link again or resume the download. rDownloader picks the approved session for the site by
itself.

You can choose another one for a single link: under **Browser session** in the format selector, or under
**Authentication** in the details of a download. **Automatic (by domain)** is the normal setting. **None**
sends no cookies.

<a id="when-a-site-shows-a-video-only-when-you-are-signed-in"></a>

### When a site wants its cookies

A download may go to *Blocked* with one of these messages. Both mean that the site needs your cookies.
rDownloader does not try again by itself, because that would not help.

| Message | Example |
| --- | --- |
| **The site refuses yt-dlp without its cookies (HTTP 412)** | Bilibili checks for robots this way |
| **This video on facebook is only shown to a signed-in session** | Facebook shows a reel only to signed-in visitors |

[Give rDownloader the cookies](#give-rdownloader-a-sites-cookies). If you already did, they have probably
expired: share the session again. If **Authentication** is set to **None** or to another session, change that
first.

### How your cookies are protected

- `yt-dlp` gets only the cookies that belong to the site of the session. See
  [Where a cookie may go](security-and-privacy#where-a-cookie-may-go).
- They are in a file only the service can read. Its name does not tell the site. It is deleted when the
  download ends, also after a failure.
- If you picked a session that is switched off, expired or meant for another site, the download fails. It does
  not quietly load the public version of the page.
- The online check uses the same session as the download. A session that is switched off or expired is never
  picked automatically.

<a id="output-templates"></a>

## Folders and file names

An output template sorts files into folders. Set it for all links under **Settings → Media → Media**, or for
one link in the format selector. A preview shows the result.

```
{uploader}/{upload_year}/{title}
```

You can use `title`, `uploader`, `upload_date`, `upload_year`, `extractor`, `id`, `resolution` and `ext`.
`extractor` is the name of the site in `yt-dlp`.

Other fields are refused while you type, and so are full paths, drive letters and `..`. The templates of
`yt-dlp` itself (`-o`) do not work here. Names are adapted to your system and shortened if they are too long.

<a id="hls-and-dash-manifests"></a>

## Streams by their address

You can also paste the address of a stream (HLS `.m3u8` or MPEG-DASH `.mpd`). rDownloader recognises it by its
content, not by the ending. Qualities, languages and subtitles appear in the format selector.

- A live stream goes to the [recorder](livestreams).
- **Streams with copy protection (DRM) are refused**, with the reason. Ordinary AES-128 encryption works.
- Your sign-in data for the stream is not sent on to another server.

## Settings

![Settings → Media, galleries & streams: yt-dlp and ffmpeg with the version and place each was found and a link to Tools › Custom paths, the default variant, the output template and the list of media hosts](images/screenshots/39-settings-media.png)

You find these under **Settings → Media → Media**:

| Setting | Default |
| --- | --- |
| **Default variant** | Best |
| **Output template** | Empty |
| **Media hosts** | About 50 sites. Add your own here. **Add default hosts** brings back missing ones |
| **Parallel media downloads** | 2 (1–8) |
| **Probe timeout** | 60 seconds (5–600) |
| **Pause between requests** | 0 seconds (0–600) |
| **Pause before each download** | 0 seconds (0–600) |

Through the REST API you can also set a complete format choice as the default.

<a id="which-version-of-the-tool-you-have-matters"></a>

Where the programs are is set under **Settings → Tools → Paths**. **Settings → Tools → Status** shows their
versions and what does not work with an old one. See [External tools](external-tools).

## Switching media downloads off

Switch off **Settings → Services → Media downloads**. New links are then refused, and queued ones move to
*Blocked*. See [Switching whole services off](download-queue#switching-whole-services-off).

## Related pages

- [The LinkGrabber](linkgrabber)
- [Livestream recording](livestreams)
- [Image galleries](galleries)
- [Subscriptions](subscriptions)
- [External tools](external-tools)
