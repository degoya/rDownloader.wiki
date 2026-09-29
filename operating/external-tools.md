# External tools

rDownloader runs a handful of programs it does not ship. `yt-dlp`, `gallery-dl`, `streamlink`,
`ffmpeg` and `ffprobe` do the work for media, galleries and recordings; `unrar`, `7z` and `rclone`
do the work after it; `apprise` delivers [Apprise notifications](notifications#apprise).

Their versions move on their own schedule, which means an installation can be perfectly configured
and still fail because the binary on disk predates something rDownloader asks it to do. So the
versions are checked.

## Where a tool is looked up

In this order:

1. The **configured vendor directory** (**Settings → Tools**).
2. `vendor/` next to the executable.
3. `vendor/` inside the data directory.
4. `PATH`.

Dropping the binaries into one folder is enough — no system-wide installation, no per-tool paths.
**Settings → Tools** and `rdownloader doctor` show for each tool **where it was found**, which
version it reports and its verdict.

> `yt-dlp` needs `ffprobe` next to `ffmpeg` to merge video and audio. Installing one without the
> other is the most common half-working setup.

> **On Windows, `7z.exe` needs `7z.dll` beside it.** It loads every archive format from that DLL
> and opens no archive without it. The Windows package ships both, from the same official 7-Zip
> installer; a `7z.exe` you drop into the vendor folder yourself needs its `7z.dll` next to it.

The Linux and Windows packages carry the license texts of the tools they ship under
`vendor/licenses/`; **Settings → About rDownloader** lists them too.

The Docker image ships ffmpeg, yt-dlp, streamlink, gallery-dl, 7-Zip with its RAR codec, par2 and
Apprise at pinned versions, so RAR and RAR5 archives unpack there too. `unrar` stays out: 7-Zip
covers RAR5, and Debian's `unrar-free` cannot read it. A newer binary can still be dropped into
`/config/vendor`. The licences are listed on [Docker and NAS](docker-and-nas#external-tools-in-the-image).

## The four verdicts

A verdict is not a boolean, because the four answers call for different actions.

| Verdict | Meaning | Effect |
| --- | --- | --- |
| `supported` | At or above the floor and not on a known-bad list | Nothing |
| `too_old` | Below the floor this build is tested against | Blocks the named capabilities |
| `known_bad` | A specific release listed as broken | Blocks the named capabilities |
| `unknown` | The version could not be read, or no rule covers the tool | **Never blocks** |

`unknown` is the important one. *"We could not read the version"* is not evidence of a fault:
FFmpeg git builds print `N-113522-g8b0a3d5c`, which carries no number to compare, and a build like
that is usually **newer** than every release rather than older. Treating an unreadable version as
an old one would turn every unusual build into a broken installation — so it warns and gates
nothing.

## What a verdict costs

A rule names the capabilities it affects, and **only those** are blocked. Nothing here can refuse
work in general: a `yt-dlp` below the floor stops media downloads while HTTP transfers, the Usenet
queue, torrents and everything else keep running.

| Capability | What stops | Tools it depends on |
| --- | --- | --- |
| `media_download` | Probing and downloading media | `yt-dlp` |
| `media_merge` | Merging separate video and audio streams | `ffmpeg` **and** `ffprobe` |
| `audio_extraction` | Converting to MP3 | `ffmpeg` **and** `ffprobe` |
| `gallery_download` | Downloading an image gallery | `gallery-dl` |
| `stream_recording` | Recording a live stream | `streamlink` |

A blocked job fails with the stable code `media.tool_incompatible`, carrying the tool, the version,
the minimum and the capability as parameters — so the interface can say which capability was lost,
in your language.

## The floors

Each floor is the **oldest version this project tests against**, not a guess at where a tool broke.

| Tool | Minimum | Known bad | Capabilities gated |
| --- | --- | --- | --- |
| `yt-dlp` | 2023.01.06 | — | `media_download` |
| `gallery-dl` | 1.25.0 | — | `gallery_download` |
| `streamlink` | 5.5.0 | — | `stream_recording` |
| `ffmpeg` | 4.4 | — | `media_merge`, `audio_extraction` |
| `ffprobe` | 4.4 | — | `media_merge`, `audio_extraction` |

`rclone` and `apprise` carry no rule — no capability is derived from their version, and their
own failures are already reported by the tools themselves. `par2` is absent entirely: repair runs
in-process, with no binary to check.

**Nothing is shipped as known bad.** Withdrawing a specific release is a statement about the world
*after* this build was made, so it belongs in the signed manifest rather than frozen into a binary.
The mechanism is there and tested; the shipped list is empty on purpose.

Rules that cannot be read fall back to the ones compiled into the release.

### The archive tools' security floor

| Tool | Minimum | Why |
| --- | --- | --- |
| `unrar` (also the full `rar`) | **6.12** | Older versions let a link inside the archive write outside the destination (CVE-2022-30333) |
| `7z` (7-Zip, p7zip) | **25.00** | The same through symbolic links (CVE-2025-11001, CVE-2025-11002); p7zip 16.02, the last p7zip, is far below |

These two floors are about safety, not features, and they behave differently from the table
above:

- **A tool below the floor is not started.** The archive set fails with `extract.tool_outdated`,
  naming the tool, the version found and the minimum, and the RAR integrity test is skipped.
  **Settings → Tools** and `rdownloader doctor` show the tool as `too_old` with its floor.
- **Nothing lifts them.** They are part of the program: the signed manifest cannot change them
  and `tool_compatibility_overrides` cannot name either tool.
- **An unreadable version still extracts.** A renamed or wrapped binary whose version cannot be
  read is `unknown` like everywhere else here: extraction runs and a warning goes to the log.
- **The version is read from the banner.** Neither tool has a version flag; both are started
  without arguments and the first line they print (`UNRAR 7.01 freeware`,
  `7-Zip (z) 25.01 (x64)`) is read.

A tool below its floor is replaced, not configured around: point **External RAR tool** under
**Settings → Post-processing & delivery** at a current `unrar`, drop a current 7-Zip into the
vendor folder, or remove the old binary from `PATH`. An `unrar` older than **6.10** whose
version could not be read is still refused when it runs, with `extract.tool_too_old`, because it
does not know the `-op` switch the destination is passed in.

## Managed tools

**Optional, and off by default.** rDownloader can download, verify, activate and roll back
`yt-dlp`, `gallery-dl`, `streamlink`, `ffmpeg` and `ffprobe` itself. Switch it on under
**Settings → Tools → Manage tools automatically**.

How it works:

- Every build comes from a **signed manifest** with its SHA-256, checked before it is activated.
- It lands in `<data>/tools/<name>/<version>/`, and an `active.json` pointer says which version is
  current.
- **Activating one takes effect for the next job**; a download already running keeps the version
  it started with, held by a lease.
- **A tool path you configured yourself still wins** over anything managed.
- Rollback re-points at a version already in the store.
- **An install from an archive checks that the program is there** under the name this platform
  looks for — `ffmpeg.exe` on Windows, `ffmpeg` elsewhere. An archive that delivers it under
  another platform's name is refused — *… could not be installed*, naming the missing file — and nothing
  is activated.

### What the manifest covers

| Tool | Platforms |
| --- | --- |
| `yt-dlp` | Linux and Windows, x86-64 and ARM64 |
| `ffmpeg`, `ffprobe` | Linux and Windows, x86-64 |

The version of each is the one the signed manifest names; [`rdownloader doctor`](#checking-what-you-have)
shows the one in use.

**macOS has no managed versions at all.** The manifest carries no macOS entry, so every tool there
resolves through the vendor folders or `PATH`, exactly as it would with managing switched off.

FFmpeg comes from **BtbN's builds** — a third party, because the FFmpeg project publishes no
binaries itself. They are the builds FFmpeg's own download page points Windows and Linux users to,
are reproducible from a public workflow, and are pinned by hash to an **immutable dated release**
rather than to a `latest` tag that gets re-uploaded on every rebuild.

### What is not managed, and why

`gallery-dl` and `streamlink` are still managed tool *names* — the store would hold them — but the
manifest offers no build, so they resolve through the vendor folders and `PATH` exactly as before.

- **gallery-dl** publishes to PyPI, not as release assets. There is no per-platform binary to pin
  a hash against.
- **Streamlink** publishes no standalone Linux binary at all, and its Windows bundle is a
  2,471-entry ZIP carrying a complete Python runtime. Managing it needs structure-preserving
  extraction, which is separate work rather than a manifest entry.

Neither is a defect in the tools. Both are fully supported when installed by other means; only the
*managed* half is absent.

## Overriding a rule

The rule set travels in the same signed manifest as the builds, so a rule can be corrected without
a new release. The rule set in force degrades to the one compiled into the release on any error,
and the manifest URL is a setting: empty means the built-in manifest, which works with no network
at all.

When a verdict is wrong for your installation, **Settings → Tools → Override compatibility rules**
takes the tools whose verdict should be reported but not enforced. The warning stays, the badge
stays, and only the block goes. Every evaluation that skipped a block is written to the log, so an
override is visible afterwards and not only at the moment it was set. A tool with no rule behind it
is refused when the settings are saved, because storing it would look like it did something.

## Checking what you have

```bash
rdownloader doctor
```

names each tool, where it was found, its version, its verdict and the upgrade path when there is
one. The same information is on **Settings → Tools** and in a diagnostic bundle's
`system-checks.json`.

## What has actually been verified

Read the limits of the matrix above before treating a floor as a guarantee:

- Reading a tool's version — a release, a pre-release, a nightly, a distribution suffix, a git
  description, garbage and empty output — is tested on every platform CI builds.
- Starting a real process, its timeout and the cached answer, and an unsupported `yt-dlp` refusing
  a media probe with the capability named, are tested on Linux and macOS, not on Windows.
- **The Windows column is derived from how the lookup and the start are written**, not from a run
  against every listed build. Where no test covers it, treat it as the intended behaviour.
- The table of managed builds is checked against the signed manifest by a test, so the two cannot
  drift apart.
- Unpacking a downloaded build is tested against archives the tests build themselves, including
  a member path that tries to climb out of its folder, a member under the other platform's program
  name, and a corrupt or truncated archive.
- **No managed install has been run against the live download addresses.** Their hashes and sizes
  come from downloading each asset once and hashing it; the application doing that download itself
  is tested against a local server only.

## Related pages

- [Video and audio downloads](media-downloads)
- [Image galleries](galleries) · [Livestream recording](livestreams)
- [Post-processing](post-processing) — `unrar`, `7z`, `rclone`
- [Diagnostics and maintenance](diagnostics-and-maintenance)
- [Docker and NAS](docker-and-nas)
