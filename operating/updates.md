# Updates

rDownloader tells you when a new version is out: **Update available** appears in the sidebar. Click it to
see what is new and how to update.

Plugins update separately, see
[The catalogue and updates](installing-and-trust#the-catalogue-and-updates).

## How to update

It depends on how you installed rDownloader. **Settings → System → Updates** shows it after *Installed as*.

> **An older version should not run on a database that a newer one has used.** So have a backup before you
> update. The portable archive and the Windows installer write one by themselves. In all other cases, make a
> [full backup](backup-and-restore#back-up-in-five-steps) first.

<a id="before-you-update-to-166"></a>
### Before you update to version 1.66

> - **New subscriptions to public addresses no longer load entries from your own network** unless you
>   [allow it](subscriptions#entries-in-your-own-network). Your existing subscriptions work as before. A script
>   that creates subscriptions must send `allow_local_network: true` if its entries are in your own network.
>   For video pages, galleries and livestreams, rDownloader checks only the first address.
> - **API tokens need `api:admin` for the event `reconnect.changed`**, until now `api:config`.
> - **Moving a torrent that is being checked or added answers `409 torrent.move_busy`**, until now
>   `400 torrent.move_failed`. A script can try again shortly.

<a id="before-you-update-to-165"></a>
### Before you update to version 1.65

> - **Version 1.64 and earlier cannot open a full backup made by 1.65.** Make a full backup before you update, and keep
>   it as long as you may want to go back. Version 1.65 opens older backups.
> - **API tokens without *Control the queue* (`api:queue`) see
>   [shortened download addresses](rest-api#shortened-addresses).** If a script needs the whole address,
>   give its token this permission.

<a id="the-notice"></a>
<a id="install-and-restart"></a>

### Portable archive and Windows installer

1. Click **Update available** in the sidebar.
2. Click **Install and restart** and confirm.
3. Wait about a minute. The dialog follows the restart and ends with *Updated to …*.
4. Click **Reload the page**.

Running downloads are saved and continue afterwards. If the new version does not start, the previous one
comes back by itself. The only exception is the
[first update of the Windows installer](#when-the-new-version-does-not-start).

<a id="download-and-install"></a>

**Download** in the dialog fetches the new version in the background first. **Install and restart** then
uses that file. **Download manually** saves the file through your browser instead.

### Container (Docker, NAS)

> **First check that `/config`, `/downloads` and every other download folder have a volume.** What lies only
> in the old container is lost with it. If a line is missing, copy the files out first, for example with
> `docker cp rdownloader:/downloads ./saved-downloads`. See [Volumes](docker-and-nas#volumes).

1. Load the new image: `docker pull ghcr.io/degoya/rdownloader:latest`, or `docker compose pull`.
2. Create the container again: `docker compose up -d -t 70`. rDownloader needs up to 60 seconds to save
   everything, and Docker otherwise ends it after 10.

If you started it with `docker run`, load the image, remove the old container and then enter your
`docker run` command again:

```bash
docker stop -t 70 rdownloader
docker rm rdownloader
```

On the Beta channel, the dialog shows the beta's own tag. For a Synology NAS, see
[Updates on a Synology](synology#5-updates).

### Package managers

rDownloader shows you the command, with a **Copy** button. It does not run it for you, because that needs
administrator rights.

| Installed as | Command |
| --- | --- |
| Debian package | `sudo apt update && sudo apt install --only-upgrade rdownloader` |
| RPM package | `sudo dnf upgrade --refresh rdownloader` |
| Homebrew | `brew upgrade rdownloader` |
| Scoop | `scoop update rdownloader` |
| winget | `winget upgrade degoya.rDownloader` |

The [apt and dnf repository](installation#apt-and-dnf-repository) has no betas. A beta,
or a package you installed from a file, is updated from a file too. Click **Download the package**, then run
`sudo apt install ./<file>.deb` or `sudo dnf install ./<file>.rpm`.

### Anything else

With a build of your own, **Download** gets the new version. Stop rDownloader, replace the program files and
start it again.

## The update check

You find it under **Settings → System → Updates**.

| Setting | What it does | Default |
| --- | --- | --- |
| **Check automatically** | Looks for a new version on GitHub | On |
| **Channel** | **Stable** gets releases only. **Beta** also gets test versions | Stable |
| **Check every** | Hours between two checks, 1 to 168 | 24 |

**Check now** checks at once. The first automatic check runs a few minutes after the start.

GitHub sees your IP address and `rDownloader/<version>`. Nothing else about your installation is sent. The
list of versions is signed, and rDownloader installs nothing that is not in it. See
[What the update check trusts](operating-reference#what-the-update-check-trusts).

With Homebrew, Scoop and winget there are no betas. rDownloader then always reads the Stable channel.

**What's new** opens the dialog with the main points, **Full changes** and a link to the **Release page**.

## Installing updates automatically

**Install updates automatically** installs a new version without you, with the same backup and the same way
back as **Install and restart**. It is **off by default**. You can use it only with the portable archive and
the Windows installer. In all other cases it is greyed out.

rDownloader waits until **nothing has downloaded, post-processed or recorded for five minutes**. A seeding
torrent does not hold it back; it continues after the restart.

To allow it only at certain times, switch on **Install and restart only within a time window** and set
**From** and **Until**, for example 03:00 to 06:00. The times follow the time zone under **Settings →
Bandwidth**.

If an update cannot begin, for example because there is not enough space, rDownloader tries again after an hour. The log
notes each reason once. A version that failed once is not tried again by itself. You can get a
[notification](notifications#operational-events) about the start and the result
(`update_available`, `update_installed`, `update_failed`).

A capture agent on the same machine follows this setting too. An agent installed on its own has
[its own switch](capture-agent#keeping-it-up-to-date).

## When the new version does not start

rDownloader **goes back by itself** if the new version ends at once, is silent for 90 seconds or
answers as another version. With a large database the first start can take longer. rDownloader waits up to 20 minutes, as
long as the new version reports progress. It puts the previous program and the database from before the update back. The
dialog then says *… did not start properly, so … runs again.* Only the download progress of the last seconds
is lost, and it is downloaded again.

If the update is interrupted, for example by a power cut, the next start finishes it or takes it back.

> **The first update after you installed with the Windows installer cannot be taken back by itself.**
> rDownloader does not have the previous installer yet. The dialog says so before you confirm. If that
> update fails, the new version stays (`update.msi_rollback_unavailable`). Install the previous version from
> its release page if you need it. Every later update can be taken back.

<a id="going-back-by-hand"></a>

If going back fails as well, follow [Going back by hand](operating-reference#going-back-by-hand).

## The backup before an update

When rDownloader installs an update itself, it first writes into the folder `pre-update` in the data folder:

- **a copy of the database**
- **an encrypted full backup**, if you have set up a [backup passphrase](backup-and-restore#the-passphrase)

If a needed backup fails, **the update does not start** (`update.backup_failed`), and the installed version
keeps running.

Old copies are removed once the update has proved itself. How long they stay is set with
[**Keep the newest copy**](diagnostics-and-maintenance#cleaning-up-the-data-folder). What exactly is checked
and kept is in the [reference](operating-reference#the-backup-before-an-update-in-detail).

**With a package manager, a container or an update by hand, this backup is not written.** Only the
[copy at the first start](backup-and-restore#before-an-upgrade) of the new version is made then.

## Restarting when needed

Some changes work only after a restart of rDownloader, so that no plugin changes under a running download.
These are mostly plugins that you installed, updated, switched on or off, or removed.

rDownloader then shows **Restart pending** in the sidebar. Click it. The page lists what is waiting, and
**Restart now** restarts. The same button is under **Settings → Plugins** and at the end of the setup
wizard.

![Settings → System → Updates with a restart pending: the notice listing ntfy switched off, that rDownloader starts itself again, and Restart now, above the update settings with Install updates automatically and Restart automatically when needed; Restart pending also shows in the sidebar](images/screenshots/67-settings-system-restart.png)

If downloads are running, you are asked first (**Restart anyway**). They are saved and continue afterwards.
The page reloads by itself when rDownloader answers again. After five minutes without an answer it tells you
to start rDownloader by hand.

### How it comes back

The notice says which case applies to you.

| rDownloader runs | After **Restart now** |
| --- | --- |
| As a portable archive, from the Windows installer, started by hand or at login | It starts itself again |
| In a container | The container's restart policy starts it. **Without one it stays stopped**: `docker start rdownloader` |
| On Linux with `rdownloader autostart install` | systemd starts it. [Run the command again](installation-reference#start-at-login-in-detail) if you set it up before version 1.65 |
| Under systemd in another way | systemd starts it. A unit of your own needs `Restart=on-failure` |
| In a way it cannot repeat (rare) | It stays stopped. The notice says so beforehand, and you start it yourself |

For containers, see [Docker and NAS](docker-and-nas#restarting-from-the-interface).

In a container and under systemd, rDownloader ends with **exit code 75** for such a restart. When you stop
it yourself, it ends with 0 and stays stopped.

Every restart is in the [audit log](diagnostics-and-maintenance#the-audit-log). You can also get a
[notification](notifications#operational-events) (`service_restarting`).

### Restarting automatically

**Restart automatically when needed** does a pending restart for you. It is **off by default** and works
with every kind of installation. It waits for the same five quiet minutes as the automatic update, and for
the time window if you set one. Together with
[automatic plugin updates](installing-and-trust#the-catalogue-and-updates), updated plugins then
start working without you.

<a id="from-the-capture-agent-and-an-assistant"></a>

### From other programs

- The [capture agent](capture-agent#restarting-the-server) shows *restart pending*. With the
  right **May install server updates** it also offers **Restart server**.
- An assistant uses the MCP tools `get_restart_status` and `restart_service`.
- The REST address is `GET` and `POST /api/v1/system/restart`.

## The capture agent and open pages

**Open pages:** a browser tab that was open during the update shows *New version available — reload*. Click
**Reload**. It never reloads by itself, so nothing you are typing is lost.

**The capture agent** on your PC restarts by itself within half a minute after its program was replaced. Its
icon disappears for a moment. **Settings → System → Updates** shows the version of every running agent, or
*before 1.9* for an old one. If **Restart the capture agent** still stands there after a minute:

- quit the agent from its tray icon or in Task Manager and start it again
- on Linux, run `systemctl --user restart rdownloader-capture`

This happens with an agent older than 1.8.1 or one that another user of the computer started.

An agent that was installed without rDownloader
[updates itself](capture-agent#keeping-it-up-to-date). With the right **May install server
updates**, an agent can also [install the server's
update](capture-agent#installing-the-servers-update).

## Troubleshooting

If an update is refused or fails, the dialog names the reason in your language, together with a code. As a
rule, nothing has changed then, and you can try again.

- **Not enough space or no write access:** the update needs a writable program folder with about twice the size of the
  download free. The data folder needs room for the download and for up to three copies of the database. rDownloader
  checks this before the first step. The message names the folder, how much it needs and how much is free.
- **Downloads are running:** confirm with **Install anyway**. They are saved and continue.
- **The dialog has waited six minutes without an answer:** end rDownloader if it still runs, and start it
  again.

Every code is listed in the [reference](operating-reference#update-and-restart-codes).

## Related pages

- [Operating reference](operating-reference)
- [Installation](installation)
- [Backup and restore](backup-and-restore)
- [Troubleshooting](troubleshooting)
- [Support matrix](support-matrix)
