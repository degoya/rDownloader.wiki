# Operating reference

Details and exact rules for [Updates](updates) and
[Diagnostics and maintenance](diagnostics-and-maintenance). You do not need them for everyday use.

## Updates

### What the update check trusts

The list of releases is signed with rDownloader's update key, which is built into the program. rDownloader
refuses a list that was altered, belongs to the other channel, is out of date or is older than one it has
already seen. It never offers a version older than the one running, and never a beta on the Stable channel.

A downloaded update is kept only if its size and SHA-256 are exactly what the signed list says.

### The steps of an update

With the portable archive and the Windows installer, **Install and restart** does this. The dialog and the
sidebar show each step. Before the first one, rDownloader checks that there is enough free space for the new version, the
copies of the database and the way back. If two of these folders are on the same disk, they count together. If a disk does
not say how much is free, the update goes on.

1. **Downloading** into `update/download` in the data folder. A file that **Download** already fetched is
   only checked again.
2. **Writing the backup.** If the new version needs newer plugins, they are fetched from the plugin
   repository now. The new version installs them at its first start, or falls back to the plugins it brings
   along.
3. **Stopping.** The queue is saved. This takes a minute at most. After two minutes the updater ends the
   process.
4. **Installing.** With the portable archive the old program files are kept in the folder `.previous` beside
   the new ones. The Windows installer runs silently.
5. **Starting** the new version and waiting until it answers as that version. If it is silent for 90 seconds, or takes more
   than 20 minutes in all, the previous version comes back. The longer wait works for updates from version 1.65 on.

The page shows the result of the last update until a later version is installed.

### The backup before an update in detail

The files are in `data/pre-update/` with the portable archive and in
`%LOCALAPPDATA%\rDownloader\data\pre-update\` with the Windows installer.

- **The copy of the database** is called `rdownloader-<old>-to-<new>-<time>.sqlite3`. It gets this name only
  after a check that it is whole and fits the running version.
- **The encrypted full backup** is opened again and read to its end. If the new version changes the
  database, the update needs it. Otherwise a failure is only noted in the log and the audit log, and the
  copy is enough.

The three newest of each stay until the update has [proved itself](#cleaning-up-in-detail). Your scheduled
backups are separate.

### Going back by hand

You need this only if an update ends with `update.rollback_failed`. The previous version then could not be
put back completely.

1. [Stop rDownloader](installation#stopping-the-service), or end the process.
2. Put the old program back:
   - **Portable archive:** in the program folder, move the files of the new version into a folder of their
     own. Move everything from `.previous` back to where it came from. Delete the folder
     `.update-<version>`.
   - **Windows installer:** install the previous version from its release page. If Windows refuses,
     uninstall the new one first. Your data stays.
3. In the data folder, delete `rdownloader.sqlite3-wal` and `rdownloader.sqlite3-shm`. Replace
   `rdownloader.sqlite3` with the newest `pre-update/rdownloader-<old>-to-<new>-….sqlite3`.
4. Delete `update/journal.json` in the data folder.
5. Start the previous version.

### Update and restart codes

If the check itself fails, nothing changes, and the next check tries again.

| Code | What it means | What to do |
| --- | --- | --- |
| `update.not_configured` | This build has no update key, for example one from source | Update by hand |
| `update.not_published` | Nothing has been published on this channel yet | Nothing, or change the channel |
| `update.fetch_failed` | GitHub could not be reached | Check the network or proxy |
| `update.untrusted`, `update.bad_signature` | The list is not signed by rDownloader or was altered | If it keeps happening, something between you and GitHub changes the file |
| `update.malformed`, `update.too_large`, `update.invalid`, `update.revoked` | The list is unreadable, too large, wrong or withdrawn | Wait for the next check or release |
| `update.wrong_channel`, `update.stale` | The list belongs to the other channel or is out of date | Wait for the next release |
| `update.schema_version_unsupported` | This version does not know the format of the list | Update once by hand |
| `update.download_failed`, `update.size_mismatch`, `update.digest_mismatch` | The download broke off or is not the announced file. It was deleted | Try again. If it is wrong again, something alters the download |
| `update.transfers_active` | Downloads are running | Confirm with **Install anyway** |
| `update.install_dir_not_writable` | The program folder cannot be written | Fix the permissions |
| `update.not_enough_space` | There is not enough free space. The message names the folder, how much it needs and how much is free. Nothing changed | Free space there |
| `update.space_ran_out` | The space became too small during the update. The installed version keeps running | Free space |
| `update.install_unsupported` | This installation does not update itself | Use the command in the dialog |
| `update.backup_failed` | The backup before the update failed. The message names the step and the cause | Fix the cause, usually free space or the backup passphrase |
| `update.updater_failed`, `update.updater_did_not_start`, `update.service_did_not_stop`, `update.journal_invalid` | The update could not take over. Nothing changed | Try again, or update by hand |
| `update.unpack_failed`, `update.switch_failed` | The files could not be unpacked or replaced. The previous version is back | Try again, or update by hand |
| `update.installer_failed` | The Windows installer failed. The previous version stays | See `update\msiexec-install.log` in the data folder |
| `update.new_version_exited`, `update.health_timeout`, `update.not_confirmed`, `update.start_failed` | The new version did not start properly. The previous one runs again | Report it with a [diagnostic bundle](diagnostics-and-maintenance#the-diagnostic-bundle) |
| `update.msi_rollback_unavailable` | The new version did not start, and there was [no previous installer](updates#when-the-new-version-does-not-start) | Install the previous version from its release page if you need it |
| `update.interrupted` | The update was interrupted before it changed anything | Nothing |
| `update.rollback_failed` | The previous version could not be put back completely | [Go back by hand](#going-back-by-hand) |
| `restart.transfers_active` | Downloads are running | Confirm with **Restart anyway** |
| `restart.update_running` | An update is being installed | Nothing. It restarts rDownloader itself |
| `restart.already_restarting` | A restart has already begun | Wait for the page to reload |
| `restart.relaunch_failed` | rDownloader could not start its own restart and keeps running | Try again, or stop it and start it by hand |

**Updating from 1.8.0 on Windows:** `update.unpack_failed` with *remove …\.previous* and *access denied*
means that an old capture agent still runs. End `rdownloader-capture.exe` in Task Manager, click **Install
and restart** again and then start the agent.

### How rDownloader restarts itself

On Linux, an update of a service that systemd runs works outside the systemd unit and starts the new version through it. If
systemd allows neither this nor a unit with `KillMode=process`, the update is refused before anything stops.

Outside a container and systemd, a small helper stops rDownloader, starts the same program with the same
options in the same folder, and waits until it answers as the same version. While an update is being
installed there is no separate restart.

What waits for a restart is kept in memory only. Besides installed, updated, removed and switched plugins,
these count: a version you chose, rolled back or put under test, a revoked signing key and a withdrawn
package. A plugin that fails to load at every start does not count.

## Diagnosis

### What the doctor checks

| Check | What it looks at |
| --- | --- |
| Paths | Whether the folders of the database and the downloads can be written |
| SQLite | Whether the database opens and can be brought to this version |
| External tools | Where each was found, its version, its [verdict](external-tools#the-four-verdicts), and how to update it |
| TLS / CA certificates | Whether the system can verify a server |
| Reverse proxy | External URL, trusted proxies and cookies, with a warning if only half of it is set |
| Service | `service: running` with process and address, `running (starting, or not answering yet)` or `not running` |
| Stored settings | `settings: a start refuses them: …` with the command that repairs it |
| Stored credentials | `vault: 12 stored credentials, all readable`, or how many cannot be read, and what to do |

- **Without certificates** rDownloader starts, but every secure connection fails. Install the package
  `ca-certificates`. A certificate authority of your own, entered under **Settings → Network → Proxies &
  TLS**, works without it.
- **If the version of `unrar` or `7z` cannot be read**, you get a warning, because its minimum version
  cannot be checked then. Enter the path of the program itself, not of a wrapper.
- **The doctor sees no requests.** It prints the trusted range you set, not the address requests really come
  from. That is in the proxy's log or in `docker network inspect`.
- **A newer doctor beside an older running service** stops with *the doctor does not migrate beside a
  running service*. Stop the service first, or use the doctor of the running version.

While no service runs, the doctor locks the data folder with the file `serve.lock`, so that none starts
beside it.

### Settings that can stop the start

Only values the queue needs do this: parallel files, chunks and connections, the NNTP limits, the speed
limits, retries and the automatic retry, the global proxy, your own certificate authority, the pause during
post-processing, and the switches of the services. The doctor reports the same without starting anything.

### The log output and RUST_LOG

The same lines also go to the console. The start scripts of the portable archive write them to `logs/`. On
Linux and macOS they add to the file, on Windows every start begins a new one. In Docker, use
`docker logs -f rdownloader`.

The variable `RUST_LOG` replaces the log level for the whole run:

```bash
RUST_LOG=info rdownloader serve …          # info everywhere
RUST_LOG=rd_api=debug rdownloader serve …  # one component louder
RUST_LOG=debug rdownloader serve …         # everything
```

The level `trace` is never stored.

- **Plugins** may write 50 lines per call. The rest is counted in one warning, *… n more lines suppressed*.
  Lines below the level do not count.
- **A refused MCP token** is logged with the first eight characters of its SHA-256, never with the token. A
  client that keeps trying with the same token is logged once, then at most every ten minutes with a count.
- **A warning means that you should do or know something.** Normal Usenet cases, such as a segment no server
  has, are only in *Debug*. A file with missing segments gets a warning only if there is nothing to repair
  it. A damaged set beyond repair, and a server where pipelining was given up, warn once.
- **OpenTelemetry** can send traces to a server of yours. It is off by default. Set the address and the
  timeout under **Settings → System → Logs & retention**.
- **Over MCP** the log level is `get_log_level`, `set_log_level`, `start_log_debug` and `stop_log_debug`.

Changed times for keeping logs apply within a minute, without a restart. All values are in
[Defaults and limits](defaults-and-limits#logs-audit-and-statistics).

### What is in the diagnostic bundle

| File | Contents |
| --- | --- |
| `manifest.json` | Format, time, version, every file with size and checksum, what you unticked, what was removed, what is excluded |
| `versions.json` | Version, operating system, processor type, installed plugins |
| `configuration.json` | Your settings. Credentials and certificates are replaced, addresses and headers are cleaned |
| `system-checks.json` | Tools with place, version and verdict, and the settings for a reverse proxy |
| `doctor.txt` | The same as the text of `rdownloader doctor` |
| `recent-errors.json` | The newest 200 warnings and errors, and 100 records about the remaining traffic of accounts |
| `notifications.json` | Targets and rules without addresses and texts, the deliveries of 7 days counted, the newest 50 deliveries |
| `queue.json` | Packages by state and step, the newest 50 changes of state, downloads by state and error |

- In `recent-errors.json` only ids, codes, states and numbers keep their value. Every other field reads
  `[removed]`. File and host names, paths, addresses and message ids are taken out of the messages.
- The traffic records hold the account id, package id, the stage and the bytes left and used. The file also
  says how many records are stored, which log level applies, whether debug is on for a while and whether
  `RUST_LOG` is set.
- The preview is in your language, `manifest.json` always in English.
- To compare two bundles of the same installation, compare their manifests.

## Cleaning up in detail

- **When an update has proved itself:** if rDownloader installed it, once the new version has answered as
  itself. If you installed it another way, once the new version runs.
- **Then** only the newest copy and the newest encrypted backup stay, until they are older than **Keep the
  newest copy**. This also applies to the copy in `pre-migration/`.
- **Plugin cache:** code that an older version of the plugin engine made goes too. A plugin whose code was
  removed is compiled again when it is next loaded.
- **Subscription archive:** a shortened entry leaves the archive and its counts. The subscription still
  recognises it, so it does not come back. Entries that are open or queued are never touched.
- **Stored events** are kept for 30 days. Progress is not stored at all.
- The clean-up is in the audit log as *Data folder cleaned up*.
- **REST and MCP:** `GET /api/v1/system/cleanup` shows what would go, and `POST` with `"confirmed": true`
  does it. The MCP tools are `get_cleanup_preview` and `clean_up_data_directory`, which asks you first. All
  need `api:admin`.

**A database made by a version before 1.24** cannot give free space back until it has been written anew
once. The card then says so, and **Clean up now** does it. The automatic clean-up never does.

- Nothing may be downloading, verifying, unpacking or recording. Otherwise you get
  `system.cleanup_rewrite_busy`.
- The data folder needs free space of twice the size of the database file plus 1 GiB. Otherwise you get
  `system.cleanup_rewrite_no_space`.

The rest of the clean-up runs either way.

## Plugins after an upgrade

If a plugin has no version that the new rDownloader can load, or if an old version cannot be removed, the
log has one warning per plugin. Update the plugin from its
[repository](installing-and-trust#the-catalogue-and-updates).

## Related pages

- [Updates](updates)
- [Diagnostics and maintenance](diagnostics-and-maintenance)
- [Troubleshooting](troubleshooting)
- [Defaults and limits](defaults-and-limits)
