# Usenet and NZB

Usenet is a network of servers that keep files in many small pieces, called articles. An NZB is a small file
that lists the articles of one download. rDownloader reads the NZB, fetches the pieces, puts them together,
repairs them if needed and unpacks the result. You need no other program.

You need an account at a Usenet provider.

## From server to finished download

1. Open **Settings → Usenet** and enter your provider's **Host**, **Port**, **Username** and **Password**.
   Keep **TLS enabled** on if your provider supports it, so that the connection is encrypted.
2. Set **Provider connections** to the number your provider allows. Click **Create NNTP server**.
3. Click **Test** on the new row. It checks the whole way up to the sign-in.
4. Drop an `.nzb` file anywhere in the app. It appears in the [LinkGrabber](linkgrabber).
5. Queue it. Repair and unpacking follow by themselves.

No NZB yet? [Indexers](indexers) shows how to search for releases or follow them.

## Setting up servers

![Settings → Usenet on its Servers tab, beside Indexers: the form for a new NNTP server, its provider connections a number field with minus and plus, beside a server chain of demo servers in fallback order, the first one switched on and showing how many of its connections are busy while a Usenet download runs](images/screenshots/37-settings-usenet.png)

NNTP is the protocol Usenet servers speak. You can enter several servers. rDownloader asks the first one. If
an article is missing there, it asks the next. Use the arrows to change the order.

- The password is stored encrypted. It belongs to this server: if you change **Host**, **Port** or **TLS enabled**, enter it
  again.
- **Provider connections** is the most this provider allows you. All running Usenet files share it.
- **SOCKS5 proxy** sends the connection through one of your proxy profiles.
- A server can be switched off without deleting it.
- **Deleting a server cannot be undone.** Its password, its quota and its traffic figures are deleted too. To keep
  the figures, switch it off instead.
- **Duplicate** copies a server and opens the copy. Enter the password again, it is not copied.
- While something downloads, each row shows how many connections are in use, for example *8 busy*.

If you use a certificate authority of your own under **Settings → Network → Proxies & TLS**, it applies here
and to the test too.

### Taking servers over from SABnzbd or NZBGet

1. Click **Import servers…** under **Settings → Usenet**.
2. Choose your `sabnzbd.ini`, a SABnzbd backup (`.zip`) or your `nzbget.conf`. The file is only read, and
   nothing of it is kept.
3. Tick the servers you want. **Test the new servers afterwards** is optional.
4. Click **Take over selected**.

The list shows the order of the servers, whether a password comes along, and a quota. It never shows the
password.

| Status | Meaning |
| --- | --- |
| *Ready* | Can be taken over |
| *Already here* | You have a server with this host, port and user |
| *Incomplete, no host* | The address is missing |
| *Refused* | The reason is shown |

*Not taken over* lists settings that rDownloader does not have. A quota is taken over with **Pause the
server**. The certificate check stays on, even if the other program had relaxed it.

The setup assistant offers the [same import](first-run#step-6--accounts).

### Traffic and quota per server

Each server row shows how much it delivered today, in the last 30 days and in total. The day starts at
midnight UTC. [Statistics](statistics#traffic-per-usenet-server) lists the same for all servers.

A block account is an account with a fixed volume that you buy once, not a subscription. For such a server, set a
quota. Click **Set quota**:

| Field | What it does |
| --- | --- |
| **Volume** | How much the server may deliver, in GiB |
| **When used up** | **Use only as backup** asks it only for articles the other servers lack, so the rest of a block account lasts longer. **Pause the server** does not ask it at all |
| **Reset on (optional)** | On this day the count starts again at zero, once. Set the next day afterwards |

The bar under the row fills up. **Reset usage** starts the count again now, for example after you bought more
volume. **Remove quota** removes it.

- The count starts when you set the quota. Clearing the statistics does not change it.
- It is rDownloader's own count. Your provider's remaining volume cannot be asked for.
- It counts what the server sent. That is a few per cent more than the finished files, and an article fetched
  twice counts twice. Providers count the same way.
- The quota is checked every ten seconds. A file that is already loading finishes. So a server can go a
  little past its volume.
- When it is used up, you get one [`usenet_quota_reached`](notifications#operational-events) notification.
- More volume, **Reset usage** or the reset day brings the server back at once.

If every enabled server is paused, Usenet downloads do not fail. They wait with *Every enabled Usenet server
is paused because its quota is used up* and try again every 15 minutes.

## Indexers

Setting up an indexer, all its fields and the test are on [Indexers](indexers#set-up-an-indexer).

### Searching indexers from the LinkGrabber

Press <kbd>f</kbd> to search. Everything about the search is on
[Indexers](indexers#search-from-the-linkgrabber).

## Importing an NZB

You can bring in an NZB in these ways:

- Click **Import** in the LinkGrabber or press <kbd>n</kbd>.
- Drag the file anywhere into the app.
- Double-click the file, if the [capture agent](capture-agent) has set up the file type.
- Put it into a [watched folder](hotfolders).
- Send it through the [REST API](rest-api) or the MCP tool `import_nzb`.

A file may have up to **64 MiB**. Sent as base64 in JSON, the limit is 48 MiB.

The import dialog asks for the package name, category, priority and archive password. It lists the files and
their pieces, and tells you whether a password was found and whether you imported this NZB before. The NZB
then waits in the [LinkGrabber](linkgrabber) with your other links.

**A password inside the NZB is used for unpacking.** A password you enter for the package, or one in the file
name in double braces like `{{password}}`, goes first.

A TorBox or Premiumize.me account can download an NZB for you. See [Remote jobs](remote-jobs#handing-a-job-over).

### NZB history

Every imported NZB is listed with its status, size and date. This is how rDownloader recognises a file you
import twice. **To import it again, delete its entry.**

An NZB that cannot be read gets an entry too. The LinkGrabber shows a row with the file name and a *failed*
badge. The badge opens the reason, the files and the steps. Delete the row to import the file again.

If you switch off **Settings → System → Logs & retention → Keep import history**, an entry disappears when its
download is finished. Duplicates are then no longer recognised.

## Controls and statistics

Usenet packages are in **Downloads** with everything else and carry the mark **Usenet**. Priorities, speed
limits, bulk actions and statistics work as usual. You can look at the pieces from the package header.

### Connections at work

![A Usenet package opened in the download queue while it downloads: in its header the connections icon with the connections busy for its files instead of the active files, each running file with its own connections, and the next file of the package waiting in the queue](images/screenshots/72-downloads-usenet-connections.png)

The header of a Usenet package shows how many connections are busy, not how many files are running. Open the
package to see the number for each file. A connection that two files share counts half for each.

Point at the number for details, for example *10 connections: 2 files at once, 5 each* and *All 10
connections the servers allow are busy*. In that case your servers cannot do more. While the package is
verified or repaired, you see the number of active files instead.

<a id="how-the-download-works"></a>

### Connections and files at once

![Settings → Usenet below the server chain: NNTP connections per server left at using every connection the servers allow, the hint how the files running right now share them, and Usenet files at once](images/screenshots/73-settings-usenet-nntp-connections.png)

You can usually leave both settings at 0. They are under **Settings → Usenet**, below the servers.

- **NNTP connections per server**: `0` uses every connection your servers allow. A lower number limits all
  running Usenet files together. The line below tells you whether the number has an effect and how the files
  share the connections right now.
- **Usenet files at once**: `0` chooses between two and eight files, fewer if they are large. You can set 1
  to 8 yourself. All Usenet files together take only one place of **Simultaneous downloads**.

<a id="par2-and-post-processing"></a>

## Repair with PAR2

PAR2 files hold repair data. With them, rDownloader can restore missing or damaged parts. It recognises them
by name and by content, so renamed files work too. If you rename a file yourself, it is judged again.

What happens after the repair is on [Post-processing](post-processing): the levels, other checks, unpacking,
cleanup and scripts.

### A file with missing segments waits for its PAR2

A file with missing pieces does not fail at once. It waits in *Verifying* until the rest of the package has
arrived. If there is repair data, it is repaired. If not, it fails. You can cancel, remove or delete a waiting
file as usual, and it survives a restart.

### Recovery volumes are fetched only when they are needed

Most of the repair data is in extra files, the recovery volumes. They are **Postponed**: rDownloader fetches
them only if something is damaged, and then only as many as needed, the smallest first. If all of them are not
enough, you see how many blocks are needed and how many there are. The small main PAR2 file is always fetched.

To always fetch everything, switch on **Settings → Post-processing → Repair & cleanup → Download all PAR2
volumes**. It is off by default.

A recovery volume that no server has any more is not an error. A missing file of the download itself still
fails the package, and you are notified.

### A download that cannot be repaired stops early

If more is missing than all recovery volumes can repair, rDownloader stops the download. This saves volume on
a block account. The package ends as **failed** with a reason such as *Beyond repair: PAR2 blocks missing: 9,
at most available for repair: 1*. What was downloaded stays on disk. If you retry a file, the package goes back
into the queue.

Only articles that **every** server refused count as missing. If it is not certain that the repair will fail,
the download goes on, and the repair decides at the end. That is the case with disguised file names, with
recovery volumes that do not tell their size, or without any.

To switch this off, use **Settings → Post-processing → Repair & cleanup → Abort hopeless Usenet downloads**. A
[notification](notifications) or an [automation](automation) can react to it with the event
`usenet_job_hopeless`.

<a id="resume"></a>
<a id="a-server-that-cannot-answer-costs-nothing"></a>

## When something goes wrong

- **After a restart or a crash**, the pieces on disk are checked and only the missing ones are fetched. At
  most the last few articles are lost. A finished file is checked completely before it is accepted.
- **Every article is checked** with a checksum, and so is the finished file.
- **A server that has a problem** is asked again up to three times over a new connection, with growing pauses.
  If no server delivers, the file goes back into the queue and keeps what it has. Only a clear "I do not have
  this article" counts as missing.
- **A server that does not answer** is given up after 30 seconds, and the next one is tried. **Test** then
  says *NNTP connection timed out*.
- **A server that refuses your login** is left alone for five minutes, so that the provider does not block your account. After
  that, one connection tries again. Your other servers step in meanwhile. If none of them has the file, it waits with *The Usenet
  server refused the login* and the name of the server. Check the user name and password under **Settings → Usenet**. When you
  save the server, these downloads go on at once. You also get the notification *Account no longer signs in*.
- **Connections that rested** for a minute are replaced before they are used.
- **An article that claims an impossible file size** is refused (`usenet.declared_size_implausible`).
- **Too little disk space** to fill the gaps of missing articles: the file waits and is tried again
  (`usenet.gap_fill_no_space`).
- **A file name that is already taken** sends the whole package to its own folder, `Package (1)`. See
  [When a file name is taken](storage-categories-and-rules#when-a-file-name-is-taken).

Many posts have disguised file names. rDownloader finds the real name in the article and in its subject line.
If the articles of a file disagree, the name in the NZB decides, and the log says so once.

## Switching Usenet off

Switch off **Settings → Services → Usenet**. New NZB links are then refused, and queued downloads move to
*Blocked*. When you switch it on again, they return to the queue. See
[Switching whole services off](download-queue#switching-whole-services-off).

## Related pages

- [Indexers](indexers)
- [The LinkGrabber](linkgrabber)
- [The download queue](download-queue)
- [Post-processing](post-processing)
- [Watched folders](hotfolders)
- [Subscriptions](subscriptions)
- [Desktop capture agent](capture-agent)
