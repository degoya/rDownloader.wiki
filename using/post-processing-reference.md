# Post-processing reference

This page is for looking things up: exact rules, limits, script variables and templates. To learn how it works, start with
[Post-processing](post-processing).

## The order of the steps

1. Repair with PAR2, only for Usenet. See [Usenet and NZB](usenet)
2. SFV verification
3. RAR test
4. Unpacking. If chosen, the archives are deleted after it
5. Deleting the PAR2 files, if chosen
6. Cleanup
7. Joining the parts of a recorded livestream, if the channel asks for it
8. Dissolving a folder named like the package
9. Malware scan
10. Plugin steps
11. Your script
12. Upload
13. Sorting

Each step is remembered. After a restart, unfinished packages go on, and a script or upload that had already finished does not
run again. Archives that were still to be deleted are deleted then, unless the setting, an archive or an unpacked file has changed
meanwhile. A package that has finished or failed is not started again.

A step that was not reached is shown as skipped: *Not run: post-processing ended without this step*.

If the service crashes three times in a row during the same package, for example through a power cut, the package is marked
failed. Its step says so. Start it by hand to try again. A normal stop or restart does not count.

Messages appear in the language of the interface. The program's own output is shown beside them.

## Limits and defaults

| Setting | Default |
| --- | --- |
| **Default level** | **+Unpack** |
| **Maximum files** in an archive | 20,000 |
| **Maximum unpacked size** | 100 GiB |
| **Cleanup extensions** | `nfo`, `sfv`, `srr`, `url`, `nzb` |
| **Ignore samples** | on |
| **Sample size limit** | 300 MiB |
| **Script timeout** | 3,600 seconds, from 10 to 86,400 |
| **Upload mode** | **Copy** |
| **Largest scanned file** | 25 MiB |
| **Timeout per exchange** with `clamd` | 120 seconds, from 5 to 3,600 |

An archive that grows beyond the limits is stopped while it unpacks, before the disk is full.

## Verification

### PAR2

PAR2 files belong to many Usenet packages and can repair damaged files.

- Recovery files are loaded only when they are needed, unless **Download all PAR2 volumes** is on.
- A download that cannot be repaired is stopped early, unless **Abort hopeless Usenet downloads** is off.
- PAR2 files are found by their content, not only by their ending. If the main file cannot be read, another one of the set is
  used. A damaged recovery block is left out.
- **A set repairs only inside its own package.** If it names a path outside, it counts as unreadable and writes nothing. The same
  applies to files in ZIP and 7z archives and to SFV lists. On Windows, names with a `:`, with a dot or space at the end, or
  such as `CON` or `NUL` are refused too.

### SFV

An `.sfv` file lists checksums. It is checked before unpacking, for every kind of package. This is on at first. A category can
change it. If a file is wrong or missing, the step names it, nothing is unpacked or cleaned up, and the package fails. An
`.sfv` file larger than 4 MiB is refused and fails the step too.

### RAR test

`unrar` or 7-Zip tests RAR archives, but only if neither PAR2 nor SFV has checked them. If the tool is missing or the password is
not known yet, the step is *skipped*. That does not mean damage.

### After a failed check

**Post-process only verified packages** is on at first. Then nothing is unpacked, cleaned up or given to plugin steps after a
failed check. In a category, this setting is called **Stop on a failed check**.

> **Switched off, the later steps also delete files after a failed check**: the cleanup runs, and at the level **+Delete** the archives are
> deleted once they are unpacked. **Post-process anyway** does the same.

**Post-process anyway** runs everything once, for example if only the recovery files are damaged. The failed step stays visible,
and your script still gets the status `3`.

The script and the upload run after a failed check in any case. Only a malware finding stops them.

## Unpacking in detail

Supported are ZIP (also with ZipCrypto and AES), 7z and RAR, and sets of several parts of all three.

rDownloader unpacks into a hidden folder first and then moves the content into the package folder. A folder that is already there
is kept and filled up if the archive has a folder of that name too. **A file of the same name that was there before is replaced**, with
the exceptions below.

### Names that are taken

In these cases nothing is replaced. The new file or folder gets the next free name instead, `a (1).zip` for `a.zip` or
`Extras (1)` for `Extras`:

- The name belongs to an archive of the package, to one of its parts or to a PAR2 file. The archive itself counts too.
- Another archive of the package brought a file of this name. If both are the same, one file is enough.
- A file of this name belongs to another package that uses the same folder.
- The archive brings a file and a folder has the name, or the other way round.

The step then says how many were renamed and names the first ones. If you unpack the same archive again, no further copies appear.

### Before archives are deleted

Before archives, PAR2 files or the parts of a recording are deleted, rDownloader makes sure that the files made from them are written
to the drive. If that fails, the originals stay, and the step shows
*The new files could not be written to the drive safely, so what they were made from is kept*. Where nothing is deleted, nothing is
checked.

### The Extract action

**Extract** always unpacks again and does the same. It raises the level to at least **+Unpack** for this run, so the cleanup, your script
and the upload run as well.

### Passwords in detail

- A password from an indexer comes from `{{secret}}` in the title or from the indexer's own password field.
- The marker `{{password}}` can be in the name of an NZB, a link, a folder, a torrent, an indexer hit or a package you name. It is
  removed from the name, so nobody sees it in the lists. A password you enter for the package wins over it.
- A package password is tried exactly as typed first, then without spaces at both ends. Entries of the password list are always
  used without them.
- The password list may have 4 MiB at most. To choose another file, you need the administration permission (`api:admin`).

### When unpacking fails

| Message or problem | What it means |
| --- | --- |
| *wrong password or damaged data* | The program cannot tell which of the two it is |
| Damaged data, a cut-off part | No other password is tried, because none would help |
| The destination refuses the file | The message has its own reason. No password changes that |
| *The password contains a quotation mark (")* | 7-Zip on Windows cannot take such a password. The next one is tried. `unrar` can take it |
| `extract.no_tool` | No unpack program was found, or the one you set is gone. The package is [not unpacked](post-processing#not-unpacked) |
| `extract.tool_outdated` | `unrar` is older than 6.12 or 7-Zip older than 25.00. Install a newer one |
| `extract.tool_version_unknown` | The version cannot be read, and you chose to refuse such programs |

- **Old programs are never started**, because an archive could use them to write outside the folder. You cannot switch this off.
  See [External tools](external-tools#the-archive-tools-security-floor).
- If the version cannot be read, the program is used with a warning. With **Refuse archive tools of unknown version**, it is
  refused, and the RAR test is skipped.
- **External RAR tool** and **Tool type** must fit together. rDownloader checks this first, because 7-Zip would report a correct
  password as wrong.
- An archive that creates a link to another file is refused before anything reaches the package folder.
- Every start of `unrar` or 7-Zip is in the log, with its options and its result. The password appears as `-p***`.
- **`unrar` gets the password in a way that other programs cannot see.** The log then shows `-p<stdin>`. 7-Zip gets it on its
  command line, where other programs on the computer can see it while it runs. On Windows this also applies to `unrar` if the
  password has special characters.

### Archives inside archives

**Recursive unpacking** makes at most three more rounds. The limits apply to each archive. Sample archives are not unpacked.

- Only archives that came out of the package's own are opened. Any other archive in the folder stays as it is.
- Without a folder per archive, an inner archive is unpacked into the folder it lies in.

### A folder per archive in detail

| Archive | Folder |
| --- | --- |
| `Film.part1.rar`, `Film.part2.rar` | `Film/` |
| `Extras.zip` | `Extras/` |
| `x.7z.001`, `x.7z.002` | `x/` |

- An archive inside an archive is unpacked in the folder of the outer one.
- Two archives of the same name, also if only upper and lower case differ, get `Film/` and `Film (1)/`, in the same order every
  time.
- If a file or link already has the name of the folder, the next free name is used. A folder that is already there is filled up.
- The folder never leaves the package folder. Long names are shortened.
- Your script still gets the package folder. Uploads and plugin steps see the files in the new folders.
- In a category, the setting is called **Subfolder per archive**.

### Dissolving a folder in detail

- It runs after unpacking and cleanup and before the malware scan and all later steps. A package that failed keeps its folders.
  A package without archives is treated too.
- The package folder must contain only that one folder. Its name must be the same as that of the package folder. Upper and lower
  case do not matter.
- Only one level is removed: `Release/Release/Release/` becomes `Release/Release/`.
- With a folder per archive, the same happens inside each of these folders. The archive's own folder stays.
- A torrent that is still being shared stays as it is.
- If a name is already taken one level up, everything stays where it is, and you see a warning. If the service stops in between,
  the next start finishes the move.
- If another package has files in the folder, it is not dissolved.

### Unpacking while downloading in detail

- It works for Usenet packages with RAR archives of several parts, such as `Film.part1.rar` or `Film.rar` with `Film.r00`. It needs
  `unrar`. With 7-Zip, the archive is unpacked after the download.
- It starts when the first part is complete and waits for each further part. If there is not enough space, it does not start.
- The content waits in a hidden folder. It is moved to the package folder only after the usual checks and only if nothing had to be
  repaired. The step then says *Unpacked while downloading*.
- A missing or damaged part, a pause, a restart or a crash ends the attempt. The hidden folder is deleted, and the archive is
  unpacked after the download as usual.
- Only the package's own password is tried. The password list comes after the download.

## Cleanup in detail

- The cleanup looks four folder levels deep. With a folder per archive, it goes one level further.
- *Sample* must be a word of its own in the file name: `film-sample.mkv` is a sample, `resample.mkv` is not.
- Archives that are samples are not unpacked.
- Links are never followed. A folder that still contains anything stays, and so does the package folder.
- `.nfo` files stay if the category sorts series and films, whatever the list says.
- **Working folders** of rDownloader, `.rdownloader*` and `.rd-x*`, are never touched.
- **PAR2 files:** only the recovery files that belong to the same name are deleted. A second release in the same folder keeps its
  own.

## Several packages in one folder

Two packages can have the same folder, for example two of the same name in one category. rDownloader also notices this if one of them
names the folder through a link, or if one folder lies inside the other. Then:

- The cleanup and the sorting take only what the package itself downloaded or unpacked. What cannot be told apart stays.
- Plugin steps are not given the files of the other package.
- Unpacked files do not replace those of the other package.
- The folder is not dissolved.
- An upload with **Move** only copies: *Uploaded, the local files stay: the package "…" may also have files in this folder*. The
  finished files of the other package are uploaded as well.

> **The malware scan and your own script see the whole folder**, with the files of the other package. A script that deletes or moves
> files can hit those too.

## Script arguments

Your script gets these seven arguments in this order. They are the same as in SABnzbd, so scripts for it work here too.

| Number | Value |
| --- | --- |
| 1 | Folder of the package |
| 2 | Original name of the package |
| 3 | Cleaned-up name of the package |
| 4 | Empty |
| 5 | Category |
| 6 | Empty |
| 7 | Status: `0` all is well, `1` download failed, `2` unpacking failed or no unpack program, `3` check failed |

The same values are in these environment variables:

| rDownloader | SABnzbd | Value |
| --- | --- | --- |
| `RD_FINAL_DIR` | `SAB_COMPLETE_DIR` | Folder of the package |
| `RD_PACKAGE_NAME` | `SAB_FILENAME` | Name of the package |
| `RD_CLEAN_NAME` | `SAB_FINAL_NAME` | Cleaned-up name |
| `RD_CATEGORY` | `SAB_CAT` | Category |
| `RD_STATUS` | `SAB_PP_STATUS` | Status, as above |
| `RD_PACKAGE_ID` | `SAB_NZO_ID` | ID of the package |
| `RD_KIND` | none | Kind of package, such as HTTP or Usenet |
| `RD_SCRIPT_DIR` | `SAB_SCRIPT_DIR` | Scripts folder |

### How a script runs

- Only scripts from the scripts folder can be chosen. They are started directly, without a shell.
- If the script takes longer than the **Script timeout**, it is stopped together with every program it started.
- Its output is kept with the step. If it ends with an error, the step is marked failed, but the package is not.
- **On Windows**, a `.bat` or `.cmd` script does not start if a value, such as the package name, cannot be passed on safely. The step
  then fails with `script.batch_arguments_refused`.
- An AI assistant connected through [MCP](mcp-server) cannot choose a script unless you switch on **AI assistants
  (MCP) may set scripts**. This applies to packages, categories and automations, and to the script for an empty queue and the reconnect
  script. It is off at first, and no assistant can switch it on.

The [reconnect](hosters-and-accounts#reconnect) script and the script for an
[empty queue](bandwidth-and-power) run in the same way.

### What a script inherits

A script does not get the environment of the service, so no password in it can leak. It gets only:

- `PATH`, `HOME`, `TMPDIR`, `TZ`, `LANG` and all `LC_*` variables
- on Windows also `USERPROFILE`, `SystemRoot`, `windir`, `SystemDrive`, `ComSpec`, `PATHEXT`, `TEMP`, `TMP`, `APPDATA` and
  `LOCALAPPDATA`
- the `RD_*` and `SAB_*` variables above

If your script needs more, such as `PYTHONPATH` or an API key, let it read that from a file in the scripts folder. You can also
write a small script that sets the values and starts the real program.

The same applies to the unpackers, ffmpeg and rclone. rclone also gets its `RCLONE_*` variables, `XDG_CONFIG_HOME`,
`XDG_CACHE_HOME` and the proxy variables `HTTP_PROXY`, `HTTPS_PROXY`, `NO_PROXY` and `ALL_PROXY`.

If you installed the deb or rpm package, `sudo` does not work in a script. See
[Security and privacy](security-and-privacy#file-system).

## Upload in detail

| Upload target | Where it goes |
| --- | --- |
| `remote:path` | To a target that you set up in rclone |
| `plugin:<plugin>/<destination>` | To a destination of a [plugin](bundled-plugins), such as WebDAV |
| `object-storage:<profile-id>/<bucket>/<prefix>` | To an [object storage](object-storage) such as S3, Azure or Google Cloud Storage. It continues after a restart |

The buttons below the field fill in the last two.

- **Folders are kept.** `Film/film.mkv` arrives as `<target>/<package>/Film/film.mkv`. Links are not followed. The WebDAV
  plugin names the package's folder by the ID of the package instead of its name.
- **With Move**, a plugin destination or object storage must confirm a file before it is deleted here. With rclone, the package is copied
  first. After that, rclone moves the listed files, which deletes them here. Folders go when they are empty. The package folder itself
  stays.
- **What Move never deletes and no upload takes along:** unfinished files (`.part`) and the working folders `.rdownloader*` and
  `.rd-x*`.
- Torrents are always copied.
- All three keep the [upload limit](bandwidth-and-power#uploads). If the limit changes during an upload, rclone keeps the old one
  until it has finished.
- If rclone moves nothing for 30 minutes, it is stopped, and the upload fails. rclone also stops with the service.
- The list of steps shows an rclone target without its connection details.

### When Move only copies

The upload runs as usual, but the local files stay. The step says why:

- Another package [uses the same folder](#several-packages-in-one-folder).
- A check of the package failed.
- The package could not be unpacked, or no unpack program was found.
- A plugin step failed, for example a checksum step.

### The folder at the destination

This applies to rclone and object storage.

- Each package gets a folder of its own. If the name is taken, no matter by whom and in which spelling, the package goes into
  `Name (2)`, `Name (3)` and so on. The step names the folder.
- If you repeat an upload, or it was interrupted, it goes on in the same folder. This also holds after a restart or if you rename the
  package.
- A folder that rDownloader has no record of counts as somebody else's. This includes folders uploaded with version 1.64 or earlier.
- **The destination must allow listing its folders.** Otherwise nothing is sent, and the step says *Nothing uploaded: the destination
  does not say which folders it already has*. Check the rights of the login.

### WebDAV and other plugin destinations

- **WebDAV takes files up to 60 MiB.** If a file is larger, the upload fails before anything of this file is sent. Files of the package
  that came before it may already be at the destination. Your local files stay.
- **For larger files, use rclone.** Set the server up in rclone as a WebDAV remote and enter that as the upload target, such as
  `remote:path`.
- The sign-in uses the user name and password stored for the server, matched by host and port. Without a stored login, none is sent.
- Store the login under **Settings → FTP, SFTP, WebDAV & S3 → FTP, SFTP & WebDAV** with the protocol **WebDAV**. If the address has
  another port than 443, enter it: an `http://` address without a port uses 80. A WebDAV login has no **Test** button. A **site
  login** is used for downloads only.
- The stored login must be switched on and meant for the protocol of the destination. If the server has only others, the step fails and
  names the login.
- WebDAV confirms a file only if the server names exactly its size. If the server names none, the local file stays, also with **Move**.

## Malware scan in detail

- **The address** is `host:port`, such as `clamav:3310`, or `unix:/run/clamav/clamd.ctl` for a socket on the same machine. A socket does
  not work on Windows. Only an administrator can change it, because every file goes there.
- **Test clamd** shows the version and the date of the virus list. It scans nothing. Only an administrator can test an address that is
  not saved. For others, the reason for a failure is only in the log.
- **Larger files**: raise **Largest scanned file** and also `StreamMaxLength` in `clamd.conf`. The step says how many files were left
  out.
- The scan sees all files after unpacking and cleanup, and `clamd` also looks into archives. Only the content of the files is sent, no
  names and no paths, and only to this address.
- If something is found, the step names the file and the virus. You get a notification *Malware found*, and the audit log records
  **Malware detected**. Nothing is deleted or moved.
- A scan that did not run is never shown as clean. After a restart, the scan runs again.
- A category can switch the scan on or off.

## Plugin steps in detail

- The steps run in the order in which you switch them on. A category can choose others, or none.
- They see all files of the package, also in folders. The step that tidies file names never renames a folder.
- The checksum steps read each `.md5` or `.sha256` file and check the files beside it, of any size.
- A listed file that post-processing removed on purpose is passed over. If another one is missing, the step ends with a warning. A
  wrong checksum fails it, and so does a list of which no file is there.
- If a step fails, the package counts as failed. The upload still runs, but [Move only copies](#when-move-only-copies).

## Package names in detail

| Rule | Example |
| --- | --- |
| **Remove bracket tags** | `Big Buck Bunny [1080p] (x264)` becomes `Big Buck Bunny` |
| **Spaces → dots** | `Big Buck Bunny` becomes `Big.Buck.Bunny` |
| **Collapse separators** | `Big..Buck_-_Bunny` becomes `Big.Buck.Bunny` |
| **Lowercase** | `Big.Buck.Bunny` becomes `big.buck.bunny` |

- **Only names that rDownloader found itself are changed**: from links, NZB files, torrents and magnets, hot folders, and downloads
  that Sonarr or Radarr send.
- Names stay as they are if you typed them, or if a request or the browser extension brought them. This also applies when you rename a
  package.
- The LinkGrabber shows the new name before you add the package. Point at it to see the original.
- In a category, each switch can be *Inherit*, *On* or *Off*. The category of the finished package counts. Rules that look at the name
  see the original.
- If nothing would be left of a name, it stays as it was.

### Regex rules in detail

A rule has a pattern to find and a text that replaces every match. `$1`, `$2` insert the groups of the pattern, `${name}` a named group.
An empty text removes the match. Example: `_` replaced with `.` turns `Sintel_Directors_Cut_Update_v1.0.2_EXAMPLE` into
`Sintel.Directors.Cut.Update.v1.0.2.EXAMPLE`.

- You can have ten rules. Pattern and text may have 200 characters each.
- **Edit** opens the same editor as for the [routing rules](storage-categories-and-rules). It shows the result for example names.
- Backreferences and lookaround do not work. A wrong rule is refused when you save, with its number.
- A category can have its own list. It then replaces the general one, and an empty list means no rules.

## Sorting templates

| Kind | Recognised from | Example of a template |
| --- | --- | --- |
| **Series** | `S01E02`, `1x02`, and several episodes such as `S01E01E02`, `S01E01-E02`, `S01E01-02` | `{show}/Season {season:00}/{show} - S{season:00}E{episode:00} - {title}` |
| **Dated episodes** | `2024.03.15`, `2024-03-15` | `{show}/{year}/{show} - {date} - {title}` |
| **Films** | A title followed by its year, `Film.2010` or `Film (2010)` | `{movie} ({year})/{movie} ({year})` |

A field is written in braces. `/` separates folders. The last part is the name of the file without its ending.

| Kind | Fields |
| --- | --- |
| **Series** | `show`, `season`, `episode`, `title`, `year`, `resolution`, `source` |
| **Dated episodes** | `show`, `date`, `year`, `month`, `day`, `title`, `resolution`, `source` |
| **Films** | `movie`, `year`, `resolution`, `source` |

A colon changes how a field looks: `{season:00}` always has two digits, `:lower` and `:upper` change the letters, `:dots` turns spaces
into dots. A field without a value is left out together with the brackets around it. A file with several episodes gets the first and
the last, such as `S01E16-E17`.

### What the sorting does

- It runs last, after the script and the upload, and only if the package finished without errors. Torrents are not sorted.
- Files stay below the folder of the category. Paths that lead out of it are refused, and links to other places are not followed.
- **Subtitles and the NFO** go with their video: `Show.S01E01.en.srt` becomes `<new name>.en.srt`. The cleanup leaves `.nfo` files where
  a category sorts.
- In a package with one video, all of them go with it. If the name of that video cannot be read, the name of the package is used.
- Samples and files that are not recognised stay in the package. If everything was moved, the empty package folder is removed.

**If the name is already taken**, the [collision rule](storage-categories-and-rules#name-collisions-and-duplicates) decides:

| Rule | What happens |
| --- | --- |
| Rename | The new file gets a name such as `name (1)` |
| Skip, Ask | The new file stays in the package |
| Compare | If both are the same, the new file is deleted. Otherwise it is renamed |
| Overwrite | The old file is replaced. The audit log records it |

Only the names are used. No service on the internet is asked. Anime with continuous numbers, whole seasons without episode numbers and
films without a year are not recognised.

## What a category can change

A category can have its own choice for:

- the level, the script, the plugin steps and the upload target
- the cleanup list, SFV verification, **Stop on a failed check** and deleting PAR2 files
- recursive unpacking, a subfolder per archive, dissolving a folder and unpacking while downloading
- the malware scan and tidying package names

The templates for series and films exist only in categories. **Ignore samples** exists only in the settings.

## Related pages

- [Post-processing](post-processing)
- [Storage, categories and rules](storage-categories-and-rules)
- [Usenet and NZB](usenet)
- [External tools](external-tools)
- [Docker and NAS](docker-and-nas)
