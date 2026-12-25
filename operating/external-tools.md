# External tools

For some jobs rDownloader uses other programs. Only the
[container image](docker-and-nas#external-tools-in-the-image) brings them. On every other system **you
install them yourself**.

| Tool | You need it for |
| --- | --- |
| `yt-dlp`, `ffmpeg` and `ffprobe` | [Video and audio downloads](media-downloads) |
| `gallery-dl` | [Image galleries](galleries) |
| `streamlink` and `ffmpeg` | [Livestream recording](livestreams) |
| `unrar` and `7z` | [Unpacking](post-processing) |
| `rclone` | Uploading finished packages and backups |
| `apprise` | [Apprise notifications](notifications#apprise) |

PAR2 repair is built in and needs no program.

<a id="checking-what-you-have"></a>

## Setting up the tools

1. Download the programs you need, or install them with your system's package manager.
2. If they are not installed in the system, put them into the vendor folder: a folder `vendor` beside the
   program or in the [data folder](diagnostics-and-maintenance#the-data-directory). In Docker it is
   `/config/vendor`.
3. Open **Settings → Tools → Status**. It shows for each tool where it was found, its version and whether it
   is new enough.

`rdownloader doctor` shows the same on the command line, and how to update a tool that is too old.

- **Always install `ffmpeg` and `ffprobe` together.** Without `ffprobe`, video and sound cannot be joined.
- **On Windows, `7z.exe` needs `7z.dll` beside it**, from the same version of 7-Zip. Without it no archive
  opens.

rDownloader can also [download some tools itself](#managed-tools).

## Where a tool is looked up

rDownloader takes the first one it finds:

1. the path you entered under **Settings → Tools → Paths** (*Custom paths*)
2. the version it [downloaded itself](#managed-tools), if you switched that on
3. the vendor directory you set on the same page
4. `vendor/` beside the program
5. `vendor/` in the data folder
6. `PATH`, the programs installed in the system

rDownloader does not use a `batch-file` from your own yt-dlp configuration. Paste such a list into the
[LinkGrabber](linkgrabber) instead.

<a id="the-floors"></a>
<a id="what-has-actually-been-verified"></a>

## The minimum versions

| Tool | Minimum | What stops with an older one |
| --- | --- | --- |
| `yt-dlp` | 2023.01.06 | Media downloads (`media_download`) |
| `ffmpeg`, `ffprobe` | 4.4 | Joining video and sound (`media_merge`), converting to MP3 (`audio_extraction`) |
| `gallery-dl` | 1.25.0 | Galleries (`gallery_download`) |
| `streamlink` | 8.2.0 | Recordings (`stream_recording`) |
| `unrar`, `rar` | 6.12 | [Unpacking RAR](#the-archive-tools-security-floor) |
| `7z` (7-Zip, p7zip) | 25.00 | [Unpacking](#the-archive-tools-security-floor) |

`rclone` and `apprise` have no minimum.

**Only the job that needs the tool stops.** Everything else keeps downloading. The job fails with
`media.tool_incompatible` and names the tool, its version, the minimum and what is blocked. How the versions
are tested is on the [support matrix](support-matrix#external-tools).

<a id="what-a-verdict-costs"></a>

### The four verdicts

| On the page | Means | Effect |
| --- | --- | --- |
| *Supported* (`supported`) | New enough | None |
| *Too old* (`too_old`) | Below the minimum | Blocks what needs it |
| *Known bad* (`known_bad`) | This version is known to be broken. There is none at the moment | Blocks what needs it |
| *Version unknown* (`unknown`) | The version could not be read | A warning only. `unrar` and 7-Zip can be [refused](#the-archive-tools-security-floor) |

A version that cannot be read is often a very new one, for example an FFmpeg built from the newest source.

### Overriding a rule

If a verdict is wrong for you, choose the tool under **Settings → Tools → Managed tools → Override
compatibility rules**. The warning stays, but nothing is blocked. Every skipped block is noted in the log.
This works only for tools with a rule, and never for `unrar` and `7z`.

## The archive tools' security floor

**Older versions of `unrar` and 7-Zip let an archive write files outside its folder.** A harmful archive could damage your system that way. rDownloader therefore does not start an `unrar` below **6.12**
(CVE-2022-30333) or a 7-Zip below **25.00** (CVE-2025-11001, CVE-2025-11002). All versions of p7zip are too
old.

Unpacking then fails with `extract.tool_outdated`, and the test of RAR files is skipped. You cannot switch
this off. Get a current version instead:

- `unrar`: enter its path at **External RAR tool** under **Settings → Tools → Paths**.
- 7-Zip: put it into the vendor folder.
- Or remove the old program from `PATH`.

**If the version cannot be read**, for example of a renamed program, rDownloader unpacks and writes a
warning to the log. To be on the safe side, switch on **Refuse archive tools of unknown version** under
**Settings → Post-processing → Unpacking**. It is off by default. When it is on, unpacking fails with `extract.tool_version_unknown`.

An `unrar` below 6.10 is refused in any case (`extract.tool_too_old`), because it lacks an option
rDownloader needs. The version is read from the first line the tool prints, for example
`UNRAR 7.01 freeware` or `7-Zip (z) 25.01 (x64)`.

<a id="what-the-manifest-covers"></a>
<a id="what-is-not-managed-and-why"></a>

## Managed tools

rDownloader can download some tools itself and keep them ready. This is **off by default**. Switch it on
under **Settings → Tools → Managed tools → Manage tools automatically**.

| Tool | For |
| --- | --- |
| `yt-dlp` | Linux and Windows, x86-64 and ARM64 |
| `ffmpeg`, `ffprobe` | Linux and Windows, x86-64 |

There is nothing for macOS. `gallery-dl` and `streamlink` are not offered because their projects publish no
suitable files. Install them yourself.

- Every download is checked against a **signed list** with its checksum before it is used.
- A new version works from the next job. A running download keeps the old one.
- **A path you entered yourself always goes first.**
- You can go back to an earlier version that is still there. The versions are in
  `<data>/tools/<name>/<version>/`.
- If a download does not contain the program for your system, it is refused with *… could not be installed*,
  and nothing changes.

FFmpeg comes from **BtbN**, a third party, because the FFmpeg project itself offers no finished programs.
Its download page points there.

The list is built into rDownloader and needs no network. You can enter another address for it in the
settings. It also contains the minimum versions, so they can be corrected without a new release. If the list
cannot be read, the built-in rules apply. The minimums for `unrar` and `7z` cannot be changed this way.

## When a tool is stopped

If you pause or cancel a download, a time limit ends or rDownloader stops, the tool is ended together with
everything it started. That also applies to your own scripts. Nothing keeps running in the background.

## Licences

The packages of rDownloader contain no tools. The licence texts of what rDownloader itself contains are in
`THIRD-PARTY-NOTICES.txt` in every package and under **Settings → About rDownloader → Licenses**. For the
tools in the container image, see [Docker and NAS](docker-and-nas#external-tools-in-the-image).

There, `unrar` is missing on purpose: 7-Zip unpacks RAR5 as well, and the free `unrar-free` cannot read it.

## Related pages

- [Video and audio downloads](media-downloads)
- [Image galleries](galleries)
- [Livestream recording](livestreams)
- [Post-processing](post-processing)
- [Diagnostics and maintenance](diagnostics-and-maintenance)
- [Docker and NAS](docker-and-nas)
- [Support matrix](support-matrix)
