# Backup and restore

A backup protects your queue, your settings and your sign-in data. **No backup here contains your
downloaded files.** Save those separately.

## Which backup do I need?

| You want to | Use |
| --- | --- |
| Be safe from a broken disk or a mistake | The [full backup](#back-up-in-five-steps), on a schedule |
| Move to another computer or system | The [full backup](#moving-to-another-machine-or-system) |
| Take over settings, accounts and subscriptions, without the queue | The [settings bundle](#the-settings-bundle) |
| Give single subscriptions, channels or automations to another installation | A [bundle for one area](#per-area-bundles) |

## Back up in five steps

> **Write the passphrase down somewhere safe.** Without it nobody can open the backup, and a lost
> passphrase cannot be recovered.

1. Open **Settings → Backup & restore → Full backup**.
2. Under **Passphrase**, enter a passphrase of at least 8 characters and click **Set up passphrase**.
3. Under **Destinations**, click **Add destination**. Choose **Folder or NAS** and enter a folder,
   preferably on another disk or machine. rDownloader must be allowed to write there. In Docker, first add a
   [volume](docker-and-nas#volumes), for example `- /volume1/backup/rdownloader:/backups`, and enter
   `/backups` here. The user from `PUID` needs write access to the folder.
4. Under **Schedule**, switch on **Schedule on** and enter when it should run. `0 3 * * *` means every night
   at three. Click **Save schedule**.
5. Click **Back up now** and look under **History** whether it succeeded.

Downloads keep running meanwhile. A backup that fails never stops or slows a download.

Then save by hand what is [not in the backup](#what-it-does-not-contain), your downloaded files for example.

## What it does not contain

Keep a copy of these yourself:

- **plugins you installed from a file**. The backup knows which plugin versions ran, but does not hold the
  plugins themselves
- **helper programs** you placed in `data/vendor/`, and rclone's own configuration
- **downloaded files**, finished and unfinished. Of an unfinished one the backup only knows how far it got

**These sign-in data are not in it either:**

- notification targets
- FTP, SFTP and WebDAV logins
- object storage profiles
- sign-ins at a provider
- the second factor of your login

If you restore on the same machine, they are found again as long as the secret store there
(`data/secrets/`) is intact. On another machine you enter them again.

## What it contains

One encrypted file, `rdownloader-backup-<installation>-<time>.rdbackup`, with:

- the **database**: the queue and its history, the LinkGrabber, packages, post-processing, configuration
- your **settings**, and the credentials of accounts, proxies, Usenet servers, indexers, subscriptions and
  authentication profiles
- the archive passwords you set on single packages, and the **archive password list** (`data/passwords.txt`, or the file
  you set)
- **your own scripts** (`data/scripts/`, or the folder you set) for post-processing, automations and script subscriptions
- the **torrent session** and the stored `.torrent` files
- which **plugins** you trust: confirmed signing keys, withdrawn versions, plugin repositories with their
  withdrawn keys and installs, and which plugin version runs
- the list of **unfinished transfers** with how far each got

All parts show the same moment, even while downloads run. A list inside names every part with its size and
checksum.

**Some scripts may be left out.** The backup is written all the same, and **History** and the preview of a restore say
what is missing. Save these yourself:

- links inside the scripts folder. They are not followed
- the whole scripts folder, if it holds more than 2,000 files or 256 MiB, or if the data folder lies in it
- the password list, if it is larger than 16 MiB

## The full backup in detail

### The passphrase

rDownloader makes a key from the passphrase and keeps only the key. So scheduled backups run without you.
The passphrase itself is stored nowhere, and **a restore always asks for it**.

- **Without a passphrase no full backup is written.** There is no unencrypted one.
- **Verify with passphrase** at a destination shows whether you still know it. It opens the newest backup
  just as a restore would and writes nothing. Do this now and then.
- **To change it**, enter the current one first. The new one applies to future backups. Older backups still
  open only with their old passphrase, so keep that one too.

The page shows a short fingerprint of the key. Encryption is XChaCha20-Poly1305 with an Argon2id key. A
file that was changed or cut off is refused.

<a id="the-scheduled-full-backup"></a>

### Schedule

**Schedule (cron)** takes five fields: minute, hour, day, month, weekday. The time follows the **Time zone**
you choose beside it.

- You can switch the schedule on once there is a passphrase and a destination.
- If rDownloader was off when a backup was due, it runs once at the next start, not once per missed night.
- When the clocks change, a time that does not exist runs right after the gap. One that exists twice runs
  once.
- Only one backup runs at a time.

**Verification schedule (cron)** checks the newest backup at every destination, for example `0 5 * * 0` for
Sunday morning at five. Leave it empty to switch it off.

### Destinations

Every destination gets its own copy.

| Type | What you enter |
| --- | --- |
| **Folder or NAS** | A full path on the machine running rDownloader, with write access. A mounted NAS share works too |
| **Object storage** | One of your [object storage profiles](object-storage) (S3, Azure Blob, Google Cloud Storage) and `<bucket>/<folder>`. Without a bucket, the profile's own is used |
| **rclone remote** | `name:path` from your rclone configuration. This also covers **WebDAV**, SFTP and cloud drives |

- rDownloader checks each copy: the checksum in a folder, the size at an rclone remote. An interrupted
  upload to object storage continues where it stopped.
- A backup never replaces another file, and it gets its name only when it is complete. If an rclone remote has the backup but
  did not confirm it, the next attempt recognises it by name, size and checksum.
- Uploads keep to the upload limit of your bandwidth settings.
- rclone is used from the path in the settings, the vendor folder or `PATH`. Passwords stay in the storage
  profile or in rclone's configuration.
- If you remove a destination, the backups there stay.

**If a destination cannot be reached**, rDownloader tries three times. The other destinations still get their
copy, and the history names the one that failed. A backup counts as succeeded when at least one
destination has it.

### Retention

By default every backup is kept. Per destination you can set:

- **Keep newest**: how many backups stay
- **Keep days**: how many days a backup stays

If you set both, a backup stays as long as one of them wants it. **Preview** shows what would be kept and
removed, and deletes nothing.

The newest backup always stays, and old ones go only after the new one has arrived. **rDownloader only ever
deletes backups this installation wrote there itself.** Files of others, backups of another installation
and files you renamed are never touched.

### Verification

**Verify newest** reads the newest backup at a destination back. It compares size and checksum, then opens
the file and checks every part. The result is listed under **Verifications**.

- It uses the stored key. That proves the file is whole, not that you still know the passphrase. For that,
  use **Verify with passphrase**.
- A backup with an earlier passphrase is only compared, not opened. The result says so.

### History

**History** lists every backup: whether it is running, succeeded, failed or was interrupted, scheduled or
manual, its name and size, how many old ones were removed, and per destination why it failed. Failures are
also in the log and the [audit log](diagnostics-and-maintenance#the-audit-log).

A backup that was cut off because rDownloader stopped is marked *Interrupted* at the next start, and its
remains are removed.

## Restoring a full backup

> **A restore replaces the whole installation**: queue, settings, credentials, torrents, plugin trust, and
> also your password, passkeys and API tokens. If the backup holds scripts or the archive password list, they replace yours,
> and yours are [kept beside them](#scripts-and-the-password-list-after-a-restore). Downloaded files and installed plugins
> stay as they are.

> **Scripts are programs that rDownloader runs. Only restore a backup you trust.** The preview says how many scripts it
> brings.

You need the passphrase the backup was **made with**. The switch happens only at the next start.

1. Open **Settings → Backup & restore → Restore** and click **Restore from a backup …**.
2. Choose the backup: from the history, by uploading an `.rdbackup` file, or by its path on the machine.
   Enter its passphrase.
3. Click **Show contents**. You see when it was made, by which version and what is in it. Nothing changes
   yet. If a newer version made it, update rDownloader first. Version 1.64 and earlier cannot open a backup made by 1.65
   or later. Older backups can still be opened.
4. Under **Storage roots**, enter the new folder of each storage root. Leave the field empty if the folder is
   the same.
5. Click **Test restore**. rDownloader tries everything in a copy and deletes it again. An *Error* stops the
   restore. A *Note* tells you what to do afterwards, see [The notes](#the-notes-of-the-test-restore).
6. Confirm, enter your **administrator password** and click **Restore at the next start**.
7. Restart rDownloader. Until then, **Discard restore** cancels everything.

If the login is switched off, no password is asked for. An API token alone can never start a restore.

### What happens at the next start

rDownloader moves the current state to `data/restore-previous/` and puts the restored one in its place. The
old state is deleted once the restored installation has started once.

If the restored state does not start, the next start **puts the old one back** by itself. The failed one is
kept in `data/restore-failed/`, and the page shows the reason until you dismiss it.

### Scripts and the password list after a restore

They always go into the data folder, as `scripts` and `passwords.txt`. If a setting named another place, it is emptied,
and that place is not touched.

- What was in the data folder before is kept beside them, as `scripts-before-restore-<time>` and
  `passwords-before-restore-<time>.txt`.
- If the scripts folder cannot be moved, for example because it is a volume of its own, it stays. The restored scripts
  are then in `scripts-from-backup-<time>`. Copy them over yourself.
- A backup without scripts or without a password list leaves yours alone.

The test restore tells you beforehand which of these applies.

### Moving to another machine or system

This also works between Windows, Linux, macOS and Docker.

> **Keep the old machine's `data` folder until everything is done.** Some sign-in data, and scripts the backup
> [left out](#what-it-contains), are only there.

1. Install rDownloader on the new machine and finish the setup.
2. [Restore the backup](#restoring-a-full-backup) there. Upload the file or copy it to the machine first.
3. In step 4, enter the new folder for every storage root. Windows paths are understood on Linux too:
   `D:\Downloads` → `/srv/downloads` turns `D:\Downloads\Movies\Film` into `/srv/downloads/Movies/Film`.
4. After the restart, copy your **downloaded files** into the new folders.
5. Install the plugins the new machine does not have. If the backup was made with version 1.64 or earlier, or if it left
   something out, copy your **scripts** and the **archive password list** from the old `data` folder.
6. Enter again what the notes named.
7. Check your watched folders. One that lies outside every storage root keeps its old path and has to be
   changed.

The backup schedule goes on if the backup was made with its current key. Otherwise it is switched off
until you set up a passphrase.

### The notes of the test restore

| Note about | What it means |
| --- | --- |
| Paths from another system | You gave them no new folder, so they will not be found here |
| Storage roots that do not exist yet | They are created when first used |
| Credentials without a value in the backup | The account asks for them again |
| Secrets this machine cannot open | Set up again: notification targets, remote logins, object storage profiles, sign-ins at a provider |
| The second factor | On another machine, sign in with a **recovery code** and set it up again |
| Missing `.torrent` files, unfinished downloads whose folder is missing | These start over |
| Scripts and the password list | [Where they go, and what is kept](#scripts-and-the-password-list-after-a-restore) |

### Limits and checks

- An upload may have any size. The data folder needs as much free space as the backup is large, plus 1 GiB.
  This applies to the upload and again to the test and the restore, also for a backup from the history or a
  path. Otherwise it stops with *not enough free space*.
- A backup chosen from the history has to be exactly the file that was written then. If it was changed or
  swapped, it is refused.
- The database has to be undamaged and may contain nothing foreign. Watched folders and package folders must
  not lie in rDownloader's own folders, and no path may leave its storage root (`..`).
- Everything stored below a storage root moves with it: package folders, watched folders, unfinished
  downloads and torrent folders.
- Forms such as `D:/Downloads`, `\\nas\media` and `\\?\D:\Downloads` are recognised as well. Upper and lower
  case do not matter in Windows paths.
- A wrong passphrase is recorded in the audit log.

## The settings bundle

The settings bundle is one JSON file with your settings, accounts and subscriptions.
[Some areas are not in it](#exporting). It is under **Settings → Backup & restore → Configuration**.

![Settings → Backup & restore on its Configuration tab, beside Full backup and Restore: exporting the settings, optionally with credentials under a passphrase, and importing a bundle](images/screenshots/48-settings-backup.png)

<a id="with-or-without-secrets"></a>

### Exporting

1. Decide about **Include credentials**. If you leave it off, the file holds no passwords and no API keys,
   and you enter them again after importing.
2. If you switch it on, enter a passphrase of at least 8 characters. The credentials are encrypted with it.
3. Click **Download backup**.

<a id="what-it-contains-1"></a>

The file contains the values from the settings pages, storage roots, categories, routing rules, watched
folders, stream channels, subscriptions, proxies, accounts, Usenet servers, authentication profiles and
indexers, plus the version and the date.

**It does not contain:**

- automations, LinkFilter rules, site rules and the schedules of stream channels, which have
  [files of their own](#per-area-bundles)
- notification targets and their rules
- logins for FTP, SFTP and WebDAV servers, and object storage profiles
- bandwidth profiles and their weekly schedule
- API tokens and paired devices
- the queue and its history, downloaded files, the audit log and the stored log
- your scripts, the archive password list and installed plugins

To keep the settings in this list as well, use the [full backup](#back-up-in-five-steps).

The key of your second factor (TOTP) is never in it, with or without credentials.

<a id="restoring"></a>

### Importing

> **An import replaces your settings.** What the file does not name is removed, including its stored
> sign-in data. **A file without credentials also deletes the stored credentials of the entries it does name.** Pause
> active downloads first.

1. Choose the file and enter the passphrase if it has one.
2. Click **Import and replace**. Before you confirm, rDownloader says which stored credentials it will delete, for example
   those of *3 accounts*. If you do not want that, cancel and export the file again with **Include credentials**.
3. Enter your administrator password. An API token cannot do this.

rDownloader checks the file first and then replaces everything in one step. If something goes wrong, nothing
has changed. Afterwards you see what was imported.

- Accounts, channels and subscriptions that the file names again keep what belongs to them: sign-ins, remote
  jobs, recording schedules, and what a subscription has already seen.
- If a package, a link, a subscription, a watched folder, a stream channel or a rule had a category that is gone after the
  import, it has none.
- Exactly one storage root is the default one. If the file names none or several, that is repaired.
- Watched folders inside rDownloader's own folders are refused, just like storage roots there.

## Per-area bundles

You can export a single area and import it elsewhere:

| Area | Where |
| --- | --- |
| Subscriptions, stream channels with their schedules, automations | In their own view: **Subscriptions**, **Streams**, **Automation** |
| [Site rules](site-rules) | **Settings → Site rules** |
| [Categories and routing rules](storage-categories-and-rules#exporting-and-importing) | **Settings → Storage & rules** |
| [LinkFilter rules](linkgrabber#linkfilter-rules) | **Settings → LinkGrabber → LinkFilter** |

An import **adds** to what is there and replaces nothing of the same name. Only site rules can replace
existing ones, and they show you which before anything is stored. These files hold **no credentials**.

- A subscription that needs an API key or a token arrives **switched off**. Enter the key, then switch it on.
- A script subscription is left out, because it starts a program on the machine. The settings bundle
  contains it.
- An automation whose category, target or channel does not exist under the same name is left out completely.

<a id="duplicating-a-subscription"></a>

You can also duplicate a subscription as a start for a similar one. The copy is switched off and has no API
key.

<a id="what-to-back-up-on-disk"></a>

## Copying the data folder yourself

You can also copy the whole data folder. In Docker, that is `/config`.

1. **Stop rDownloader first.** A copy of a running database can be damaged.
2. Copy the folder.

> **The copy alone may not open your credentials on another machine or under another user account.** Their
> master key is in the operating system's keyring, or in a private file on Linux and macOS. rDownloader then
> warns at the start, `rdownloader doctor` counts the affected ones, and using one fails with
> `secret.unreadable`. Enter them again, or use a full backup with its passphrase.

These are the important parts:

| Path | What it holds |
| --- | --- |
| `data/rdownloader.sqlite3` | The database: queue, packages, configuration, history |
| `data/secrets/` | The encrypted credentials |
| `data/plugins/` | Installed plugins |
| `data/torrents/`, `data/torrent-session/` | `.torrent` files and the torrent session |
| `data/passwords.txt` | The archive password list |
| `data/scripts/` | Your scripts |
| `data/vendor/` | Helper programs you placed there |

You can leave these out: `data/tools/`, `data/plugin-cache/`, `data/plugin-repositories/`,
`data/pre-migration/`, `data/pre-update/` and `data/diagnostics/`. What every folder is for is under
[The data directory](diagnostics-and-maintenance#the-data-directory).

## Before an upgrade

**Back up before you replace the program by hand.** The first start of a new version changes the database,
and that cannot be undone. If rDownloader installs the update itself, it
[writes a backup first](updates#the-backup-before-an-update).

That first start also copies the database to `data/pre-migration/` before it changes anything. The three
newest copies are kept, and [cleaned up](diagnostics-and-maintenance#cleaning-up-the-data-folder) once the
update has proved itself. The copy is not encrypted, just like the database itself. Your credentials are in
neither of them.

**If the change of the database fails**, rDownloader puts the copy back and stops with `db.migration_failed`.
Nothing else has changed. You can:

- **go back** and start the version you had before, or
- **stay** and report the error with a [diagnostic bundle](diagnostics-and-maintenance#the-diagnostic-bundle).
  Every start tries again.

If the message says the database *could not be put back*, do it by hand:

1. Stop rDownloader.
2. In `data/`, delete `rdownloader.sqlite3-wal` and `rdownloader.sqlite3-shm`.
3. Replace `rdownloader.sqlite3` with the copy the message names.
4. Start the previous version.

## Related pages

- [Installation](installation)
- [Updates](updates)
- [Security and privacy](security-and-privacy)
- [Subscriptions](subscriptions)
- [Automation](automation)
- [Diagnostics and maintenance](diagnostics-and-maintenance)
