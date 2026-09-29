# Post-processing

Post-processing is everything that happens after the last byte arrives: verifying the payload,
repairing it, unpacking it, cleaning up, running your script and uploading the result. It is
modelled on SABnzbd's, and where it deliberately departs, this page says so.

Global settings are under **Settings → Post-processing**; almost every one of them can be
overridden per category and per package.

## Levels

![Settings → Post-processing & delivery: default level, recursive unpacking, SFV and PAR2 options, scripts directory and timeout, the external RAR tool and the rclone upload](images/screenshots/33-settings-postprocess.png)

Four levels, each including the previous one:

| Level | Does |
| --- | --- |
| `None` | Nothing |
| `+Repair` | PAR2 verification and repair |
| `+Unpack` | …and extraction |
| `+Delete` | …and deletion of the source archives |

The level is resolved by inheritance: **package → category → global default**. The global default
is `+Unpack`.

## The pipeline, in order

1. **PAR2 repair** — see [Usenet and NZB](usenet); recovery volumes are fetched only when a repair
   needs them, unless **Download all PAR2 volumes** is on
2. **SFV verification**
3. **RAR integrity test**
4. **Extraction**
5. **Archive deletion**
6. **PAR2 deletion**
7. **Cleanup**
8. **User script**
9. **Upload** — to an rclone remote, a plugin destination or an object storage bucket

Every step is persisted with its own history, and an interrupted pipeline resumes after a restart
rather than starting over. Each step records a stable reason rather than a sentence, so what went
wrong is shown in the language of the interface; the tool's own words travel beside it as detail.

## Verification

### PAR2

For Usenet packages. A main index that cannot be parsed sends verification on to the next member
of the same set — every `.vol` volume carries the same file descriptions — before the package is
treated as unrepairable. (SABnzbd calls this `promote_par2`.)

PAR2 files are detected by **content**, not only by extension.

**A PAR2 set repairs only inside its own package.** The file names in a set come from whoever
posted it. A set that names an absolute path or a `../` outside the package folder is treated as
unreadable: it repairs nothing and writes nothing — the rule ZIP members and SFV entries follow too.

### SFV

Any `.sfv` index found in the package is CRC32-verified **before** extraction, for every package
kind, not only Usenet. Enabled by default, switchable globally and inheritable or overridable per
category.

A differing checksum or a missing listed file fails the step, skips extraction and cleanup, and
fails the package. The step history names the affected files.

### RAR integrity test

`unrar t` or `7z t`, run **only** when neither a PAR2 set nor an `.sfv` index answered whether the
payload arrived intact. (SABnzbd's `try_rar_check`.)

A missing tool, or an archive whose password is not yet known, is recorded as **skipped** rather
than as damage.

### What a failed verification blocks

**"Post-process only verified packages"** (SABnzbd's `safe_postproc`) is **on by default** and
overridable per category. It is the single place where a failed PAR2, SFV or RAR check decides
whether unpacking, cleanup and plugin steps run at all. Switched off, they run anyway.

**"Post-process anyway"** is a per-package action that runs the pipeline once despite a failed
verification, without changing the setting. It is the answer to a damaged recovery set sitting
beside perfectly intact archives, a combination that would otherwise lock a package away.

The failed step stays on the record either way, and a user script still receives status `3`.

## Extraction

Supported: **ZIP** (including ZipCrypto and AES), **7z** and **RAR**, plus multi-part RAR, 7z and
split-ZIP sets.

Extraction runs through a **staging area**; completed contents are then moved into the package
directory. Live progress is reported for ZIP, 7z, `unrar` and external 7-Zip.

### Passwords

Attempted in this order:

1. A password announced with an [indexer hit](subscriptions) — from the SABnzbd `{{secret}}`
   marker in the title, or from an indexer that writes a real password where Newznab specifies a
   `0`/`1`/`2` flag.
2. The **package password**, set in the LinkGrabber or the import dialog.
3. The configurable **password list** (`data/passwords.txt` by default).
4. `{{password}}` in the NZB file name.

The Newznab flag stays a flag: stored as a password it would make every unpack start with a wrong
one. The `{{secret}}` marker never reaches the package name, so the password does not stand in
plain text in the LinkGrabber and the queue. A package password survives its own leading or
trailing whitespace: the trimmed form is tried as a second candidate, and the password list is the
one place that trims.

### When unpacking fails

**A failure says what failed.** The verdict follows the unpacker's exit code, not a search for the
word "password" in its output, so a checksum error, a truncated volume and a rejected command line
are not all reported as "wrong password". Where the exit code genuinely cannot decide,
the message says **"wrong password or damaged data"** rather than picking one, and damaged data
stops the pointless retry through the rest of the password list.

A destination that refuses the file has its own reason too, which is not a password problem and no
further password will change it.

Two smaller things worth knowing if an archive opens by hand but not in the service:

- The service sets its own character encoding explicitly before either unpacker starts. A
  service started without one runs under a locale in which the same password bytes become
  different characters — which is exactly the shape of "it works when I unpack it myself".
- The configured `unrar` executable is checked against the tool actually selected before anything
  runs, because unrar's own syntax sent to 7-Zip makes `-p-` mean *the password is a hyphen* and
  produces a wrong-password verdict for a correct password.
- **On Windows, 7-Zip cannot receive a password containing a `"`.** Such a password is not tried:
  that attempt fails with *The password contains a quotation mark (")* and the next candidate
  is tried. Every other character reaches 7-Zip exactly as written, never as extra switches.

**Every run of `unrar` or `7z` is written to the log** with the tool, its arguments and its exit
code, so a failure can be read back exactly as it was called. The password appears as `-p***`,
never in clear.

**An `unrar` older than 6.12 or a 7-Zip older than 25.00 is not started.** Both let a link inside
the archive write outside the destination before rDownloader can look at the result, so the set
fails with `extract.tool_outdated`, naming the tool, its version and the minimum. Nothing lifts
this floor; replace the tool — see [External tools](external-tools#the-archive-tools-security-floor).

**RAR archives unpack under Windows into a folder whose path contains a space.** The destination
travels as `unrar`'s `-op` switch. A password containing `"` also reaches `unrar` under Windows
exactly as typed.

**Every unpacked file must have exactly one name.** A hard link inside the extraction folder to a
file outside it would look like a file of the package while naming, say, a key in the home
directory; such an unpack fails before anything is moved into the package folder. This check runs
on Linux and macOS; Windows does not report the number of names a file has.

Long release names do not push a Windows path past its limit before extraction has contributed
anything, and an archive bomb is stopped **while** it unpacks rather than after the disk is
already full.

### Safety limits

| Limit | Default |
| --- | --- |
| Maximum archive entries | 20,000 |
| Maximum extracted size | 100 GiB |

### Recursive extraction

Archives found **inside** extracted archives can be unpacked too, capped at three additional
passes. **Disabled by default**, configurable globally and per category.

Successfully extracted inner archives are always removed. Recursive extraction is **disabled for
torrent packages**, to protect payloads that may still be seeding.

### A folder per archive

By default everything an archive holds is unpacked straight into the package folder. With
**Unpack into subfolders** on, under **Settings → Post-processing & delivery**, every archive set
is unpacked into a folder of its own inside the package folder instead, named after the archive
without its volume and extension suffix:

| Archive | Folder |
| --- | --- |
| `Film.part1.rar`, `Film.part2.rar` | `Film/` |
| `Extras.zip` | `Extras/` |
| `x.7z.001`, `x.7z.002` | `x/` |

- **Off by default.** A category overrides it with **Subfolder per archive** — *Inherit*, *On* or
  *Off*.
- **The archives stay where they are**, in the package folder; only what they hold goes into the
  new folder. Deleting them afterwards is still the `+Delete` level's decision.
- **An archive found inside one** is unpacked, with recursive extraction on, inside the folder its
  outer archive went into — never beside it in the package folder.
- **A file in the way** — a file or a symbolic link already carrying the folder's name — moves the
  name on to `Film (1)`, `Film (2)` and so on. A **folder** of that name is used as it is, so a
  second run, after a crash or a manual extraction, merges into the folder the first run chose.
- The name follows the same rules as a package folder: it cannot leave the package folder, and it is
  shortened where needed to leave room for what the archive holds.

A user script still receives the package folder as its final directory. Every upload route and
every plugin step sees the files inside these folders — see [Upload](#upload).

## Deleting the PAR2 recovery set

Optional, **off by default**, switchable globally and per category. It runs **after unpacking**,
not after the repair — deliberately: PAR2 verification comes first, so discarding the data at
repair time would leave a package whose extraction then failed with nothing to repair from.

A "set" is the main index plus its volume siblings, matched on the shared stem, so a second
release in the same folder keeps its own.

## Cleanup

A configurable list of file extensions to remove, plus optional removal of small **sample** files
(threshold 300 MiB by default). Both are inheritable per category.

## User scripts

Scripts live in the scripts directory — `scripts/` next to the database by default, configurable
in Settings. **Only scripts from this directory can be selected.**

They are executed **without a shell**:

- **Unix** — executable files, `.sh`, `.py`
- **Windows** — `.bat`, `.cmd`, `.ps1`, `.py`, `.exe`

A `.bat` or `.cmd` script is started as itself, so every argument is escaped for `cmd.exe`; an
argument that cannot be escaped safely — a package name, say — is not handed over altered — the step fails with
`script.batch_arguments_refused` and the script does not start.

### Arguments (SABnzbd-compatible, positional)

| # | Value |
| --- | --- |
| 1 | Final directory of the package |
| 2 | Original package name |
| 3 | Clean package name |
| 4 | *(empty)* |
| 5 | Category |
| 6 | *(empty)* |
| 7 | Status — `0` ok, `1` download failed, `2` unpack failed, `3` verification failed |

### Environment variables

| rDownloader | SABnzbd alias | Content |
| --- | --- | --- |
| `RD_FINAL_DIR` | `SAB_COMPLETE_DIR` | Final directory of the package |
| `RD_PACKAGE_NAME` | `SAB_FILENAME` | Package name |
| `RD_CLEAN_NAME` | `SAB_FINAL_NAME` | Clean package name |
| `RD_CATEGORY` | `SAB_CAT` | Category |
| `RD_STATUS` | `SAB_PP_STATUS` | Status code, as above |
| `RD_PACKAGE_ID` | `SAB_NZO_ID` | Package id |
| `RD_KIND` | — | Package kind (HTTP, Usenet, …) |
| `RD_SCRIPT_DIR` | `SAB_SCRIPT_DIR` | Scripts directory |

### What a script inherits

A script does **not** inherit the service's environment. It starts from an empty one plus:

- `PATH`, `HOME`, `TMPDIR`, `TZ`, `LANG` and every `LC_*` variable;
- on Windows also `USERPROFILE`, `SystemRoot`, `windir`, `SystemDrive`, `ComSpec`, `PATHEXT`,
  `TEMP`, `TMP`, `APPDATA` and `LOCALAPPDATA`;
- the `RD_*` and `SAB_*` variables in the table above, set by rDownloader for this run.

Nothing else passes — not a credential the service was started with, not a variable a container
runtime injected. The same applies to every program post-processing starts: the archive tools,
ffmpeg and rclone, which additionally keeps its own `RCLONE_*` variables, `XDG_CONFIG_HOME`,
`XDG_CACHE_HOME` and the proxy variables (`HTTP_PROXY`, `HTTPS_PROXY`, `NO_PROXY`, `ALL_PROXY`).

A script that needs anything else — `PYTHONPATH`, a virtual environment, an API key for a
notification — sets it itself: read it from a file in the scripts directory, or start the real
program through a small wrapper script that exports what it needs.

### Timeout, output and exit status

- The timeout is configurable; the default is **3,600 seconds**. A script that exceeds it is
  terminated.
- `stdout` and `stderr` are captured and stored in the package's step history.
- A non-zero exit status marks the script step as failed, but the package still completes —
  unless an earlier repair or unpack step already failed.

The same sandbox is reused by the [reconnect script and the queue-completion
script](bandwidth-and-power).

## Upload

An optional final step through `rclone`, using either `copy` or `move`, configured globally or per
category.

Uploading through a **storage plugin** is the other route: the bundled `webdav-storage` plugin
uploads a finished package to a WebDAV destination, verifying each file before the local copy is
deleted. See [Bundled plugins](bundled-plugins).

An **object storage profile** is the third: `object-storage:<profile-id>/<bucket>/<prefix>` sends
the package to an S3-compatible bucket, an Azure container or a Google Cloud Storage bucket in
parts that continue after a restart. *Use an object storage profile* next to the upload target
fills it in. See [Object storage](object-storage).

**Every route uploads the whole package, folders included.** rclone copies the package folder; a
storage plugin and object storage are given every file in it, folders walked, under its path
relative to the package, so `Film/film.mkv` arrives as `<prefix>/<package>/Film/film.mkv` and the
WebDAV destination creates the folders it needs. Symbolic links are not followed. Under **Move**,
each file is deleted only once the destination has confirmed it, and a folder only once that has
emptied it; the package folder itself stays.

Every route keeps the [upload limit](bandwidth-and-power#uploads). Storage plugins and object
storage follow a bandwidth profile switch while they upload; rclone is given the rate in force when
it starts as `--bwlimit` and keeps it for that run.

A failed upload fails the package.

## Plugin steps

Post-processing plugins add steps of their own. Three are bundled: SHA-256 and MD5 sidecar
verification, and a file-name tidier that replaces spaces with dots. Enable them under
**Settings → Post-processing**.

A step sees every file of the package, including those inside a [folder per
archive](#a-folder-per-archive), and a file it renames keeps its folder: the tidier renames
`Film/My Film.mkv` to `Film/My.Film.mkv`, never the folder.

## Controls

- The **post-processing queue** is visible in the Downloads view, with live progress per package.
- **Manual extraction** of completed packages and archives is available at any time.
- **Downloads can be paused while post-processing runs** — on by default
  (`pause_during_postprocess`), so a repair is not competing with the queue for disk throughput.
- [Quiet hours](bandwidth-and-power) postpone repair, unpacking and uploads without touching
  downloads.

## Category overrides

Per category you can override: post-processing level, script, cleanup list, SFV verification,
"post-process only verified packages", PAR2 deletion, recursive extraction, a folder per archive
(**Subfolder per archive**) and upload target.

## Related pages

- [The download queue](download-queue)
- [Storage, categories and rules](storage-categories-and-rules)
- [Usenet and NZB](usenet) — where PAR2 matters most
- [Bandwidth and power](bandwidth-and-power) — quiet hours
- [External tools](external-tools) — `unrar`, `7z`, `par2`, `rclone`
