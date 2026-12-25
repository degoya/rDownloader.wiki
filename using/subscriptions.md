# Subscriptions

A subscription watches a source for you, for example a channel, a podcast or an indexer. When something new
appears, rDownloader shows it to you or downloads it.

Open **Subscriptions** from the sidebar or press <kbd>4</kbd>.

![Subscriptions: the form for a new subscription on the left, and the subscriptions — indexer searches and a podcast feed — on the right](images/screenshots/14-subscriptions.png)

## Create a subscription

1. Choose the **Type**. It decides which other fields you see.
2. Enter a **Name** and the **Address** of the source.
3. Under **New items**, choose [what happens with new items](#two-modes). Choose **Review first** if you are
   unsure.
4. Set how often to look with **Check every (minutes)**.
5. Click **Create subscription**.

**Older items are not downloaded.** Everything that is there at the first check is only noted. If you want to
go through the old items, choose **On first check → Collect everything for review**. They then wait for you,
even if the subscription queues new items automatically.

## Change, copy or delete a subscription

- The pencil opens a subscription in the form. Saving changes only what you see there. A subscription that is switched off
  stays off, and [filters that the form does not show](#filters-only-programs-can-set) stay too.
- **Duplicate** makes a copy and opens it in the form. The copy is switched off, also after you save it. Switch it on on its row
  when it is ready.
- The switch on the row turns a subscription on or off and changes nothing else.
- **A stored key belongs to its server.** If you change the type or the server of the address, enter the key again, or save
  without it.
- **Deleting** a subscription removes all its items, also those still waiting for review, the records of its
  checks and its stored key.

## The seven kinds

| Type | What it follows |
| --- | --- |
| **Channel or playlist** | Channels, users and playlists on [video and audio sites](media-downloads) |
| **Gallery profile** | Profiles on [image sites](galleries) |
| **Feed or podcast** | [RSS, Atom and podcast feeds](#feeds) |
| **Indexer** | New Usenet or torrent releases. See [Indexers](indexers#subscribe-to-an-indexer) |
| **Release page** | [A series, category or tag page](#release-pages) that a site rule can read |
| **GitHub/GitLab releases** | [The files of new releases](#github-and-gitlab-releases) of a software project |
| **Own script** | [A script of yours](#your-own-script) that prints links |

## Two modes

- **Review first**: new items wait for your decision. Unfold the subscription to see them, then choose
  **Queue** or **Dismiss**. Hits of an indexer also wait [in the LinkGrabber](indexers#deciding-on-hits).
- **Queue automatically**: new items go straight to the download list. You cannot take this back for single
  items.

Items take the same way as links you paste. Your rules, categories and the online check apply.

You can give each subscription a **Category** and a **Priority**. **Category default** uses the priority of
the category and follows it when it changes. A priority you choose here stays with the packages, also if
their category changes later.

## Entries in your own network

Some sources list links to a device at home, or to the computer rDownloader runs on. The switch **Entries may
point into your own network** decides whether rDownloader loads them.

- **A new subscription:** with **By the address**, rDownloader decides when you save. It allows such entries for
  a script, and if the address of the subscription is in your network or on this computer. Otherwise it does
  not. You can also choose **Yes** or **No** yourself.
- **Subscriptions from before version 1.66** stay switched on, also when you restore them from an older backup or
  export file.
- **If you change the address later**, the switch stays as it is.

When it is off, rDownloader loads only entries that point to the internet, also when a link redirects. Other
entries stay in the LinkGrabber with a note. To load one, remove it from the LinkGrabber, switch this on and
[queue the entry again](#queueing-a-hit-again).

This also covers video pages, galleries and livestreams, which separate programs load (yt-dlp, gallery-dl,
streamlink).

> **A proxy in the configuration file of one of these programs** is used before rDownloader can check the
> connection. Set the proxy in rDownloader instead.

If entries are refused or fail although they are on the internet:

- **You use a proxy:** with the switch off, rDownloader asks it for a tunnel (`CONNECT`) for `http` links too. If
  the proxy allows tunnels only on port 443, allow port 80 as well, or switch this on.
- **Your DNS answers with placeholder addresses** from 198.18.0.0 to 198.19.255.255, as some VPN and filter
  programs do: every entry is refused then. Switch this on for these subscriptions.

<a id="filtering"></a>
<a id="regular-expressions"></a>

## Title filters

**Title must contain** and **Title must not contain** take words separated by commas. A word between slashes
is a regular expression, a search pattern for text:

```
/^S0\d/
```

The button beside the field opens an editor for such patterns.

Skipped items stay in the list with the reason. A source that does not name a value, such as a duration, is
not filtered by it.

### Filters only programs can set

Filters for the length, the publication date, the language and the lowest resolution are not in the form. You
can set them through the [REST API](rest-api).

They stay when you save the subscription in the form. The form lists them with their values: *Filters set through the API are active
and stay when you save*. To change or remove them, use the API again.

## Looking through what was found

Unfold a subscription to see its items, 50 per page. Choose between *Waiting for review*, *Queued*,
*Dismissed*, *Skipped* and all. Each has a count. **Recent checks** lists what each check found.

> **Clearing the history cannot be undone.** **Clear completed history** deletes the decided items and the check records of a
> subscription, after a question. Items that wait for review stay.

What happens to an item that the source still lists depends on the [mode](#two-modes). The question tells you which one applies:

- **Queue automatically**: it is not queued again, no matter whether it had been loaded, dismissed or skipped. To load it after all,
  add its link in the LinkGrabber.
- **Review first**: it may appear again and waits for your decision. Nothing is downloaded before that.

For this, rDownloader keeps a checksum of each cleared item and nothing else. It is deleted together with the subscription, or when
the source has no longer listed the item on 90 different days.

### Queueing a hit again

You can bring back an item you dismissed, one that was skipped, or one whose download is gone. Click **Queue
again** on its row. For several, tick them and click **Queue selected again**. <kbd>Shift</kbd> and a click
select a range, the box in the header selects the page.

The item goes to the LinkGrabber with the category of the subscription and counts as queued.

- An item without a link or NZB cannot be queued. The button tells you why.
- If the address is still in the LinkGrabber or the download list, you are asked once for all of them. They
  then arrive marked as duplicates.
- An item that could not be queued stays ticked. A line above the list says how many went and why the others
  did not.

The audit log records each of them. For AI assistants, the MCP tool is `requeue_subscription_items`.

## Every item exactly once

Each item is taken once. rDownloader recognises it by the number the source gives it, otherwise by its
address, otherwise by its title and date. A renamed item, a new order or a restart brings nothing twice.

An item counts as **queued** only when the LinkGrabber has it. If something goes wrong before that, it stays
in the review list, and you can queue it by hand.

**Old skipped and dismissed items are shortened** after 30 days. Title, link and details are removed. They
disappear from the list and its counts and cannot be queued again. rDownloader keeps just enough to recognise
them, so they do not come back as new. Open and queued items are never shortened. Change the time under
**Settings → System → Logs & retention → Keep skipped subscription entries whole**; `0` keeps everything. The
work is done by the [clean-up of the data
folder](diagnostics-and-maintenance#cleaning-up-the-data-folder).

If you **delete** a subscription, the marks for recognising old items go too. If you create it again, what the source still lists
counts as new. What clearing the history does is under [Looking through what was
found](#looking-through-what-was-found).

<a id="polling"></a>

## How often it checks

- The shortest interval is 5 minutes, for GitHub and GitLab 15 and for release pages 30.
- **Check now** in the row checks at once.
- If a source fails, only this subscription is affected. The error is shown on its row, and rDownloader tries
  again with growing pauses. A failed first check does not use up your choice under **On first check**.
- Channels, playlists and release pages: only the first 200 entries of the source are read. If there are
  more, the list says so.

## Release pages

This type watches a page that lists releases, for example a series, a category or a tag. You need a
[site rule](site-rules) that can read the release pages on it. If an episode is posted at several hosters, it
arrives as one row with mirrors.

**You get each episode once.** rDownloader recognises it by series, season and episode in its name, not by its
address. The same episode in another quality or from another group counts as already there. If you collect
versions, switch on **Keep every release**. Every further version then comes in too.

Quality and language are read from the name, but only from the usual terms. `Show.2160.mkv` does not count as
2160p.

## Feeds

Enter the address of the RSS, Atom or podcast feed. For a podcast, rDownloader loads the episode itself, not
the page about it. Season, episode, duration and date come along.

A feed that arrives incomplete counts as a failed check, not as an empty feed. For security, a feed that
declares its own XML entities is refused.

## GitHub and GitLab releases

This type downloads the files of each new release once. Enter the address as you see it in the browser:

```
https://github.com/owner/name
https://gitlab.com/group/subgroup/project
```

For a server of your own (GitHub Enterprise Server or a self-hosted GitLab), also choose the **Service**.
rDownloader then uses `<server>/api/v3` for GitHub and `<server>/api/v4` for GitLab.

### Which files

A release often has a file for every system. Choose what you need:

| Field | What it does |
| --- | --- |
| **Platforms** | Linux, Windows or macOS, read from the file name or its ending. With a choice, checksum files and files without a platform are left out |
| **Architectures** | The processor type, see below. Files that name none always count |
| **File name patterns** | Separated by commas, `*` and `?` stand for any characters: `*.AppImage`, `tool-*-linux-*`. Upper and lower case are the same |
| **Download pre-releases** | Off by default. On GitLab, tags such as `v2.0-rc1` or `v2.0-beta` count as pre-releases |
| **Download source archives** | The source code as `.zip` and `.tar.gz`. Off by default |

Platforms are recognised by words such as `linux`, `win64` and `darwin` or by `.exe`, `.msi`, `.dmg`, `.deb`,
`.rpm` and `.AppImage`. These names count for the processor types:

| Architecture | Also written as |
| --- | --- |
| `x86_64` | `amd64`, `x64` |
| `aarch64` | `arm64` |
| `x86` | `i686`, `win32` |
| `arm` | `armv7`, `armhf` |
| `s390x` | – |
| `ppc64le` | `ppc64el`, `powerpc64le` |
| `riscv64` | `riscv64gc` |

The title filters apply to the file names too. A file you do not want stays in the list as *Skipped* with the
reason *File does not match the platforms, architectures or name patterns*.

**Drafts are never downloaded**, on GitLab also no release whose date is still to come. A file that is added
to a release later is downloaded on its own. A file that is replaced on GitHub is downloaded again.

<a id="checksums"></a>

If the release names a SHA-256 checksum for a file, the download is checked against it. It can come from
GitHub itself, from a `SHA256SUMS` or `checksums.txt` list, or from a `<file>.sha256` beside the file.

### Private repositories and tokens

A public project needs nothing. For a private one, create an access token at the service and enter it under
**Token**. Give it only these rights:

| Service | Token |
| --- | --- |
| GitHub | A **fine-grained** personal access token for this repository with **Contents: read** |
| GitLab | A personal, group or project access token with **`read_api`** |

The token is stored encrypted. It is never shown again and appears in no log and no address.

A self-hosted GitLab may hand out the file itself. Then the download needs the token too: add an
[authentication profile](security-and-privacy#authentication-profiles) of type *Bearer* for its
host under **Settings → Accounts → Site logins**.

### Rate limits

GitHub allows 60 requests an hour without a token, counted per internet address, and 5,000 with one. A check
costs one request if nothing is new. When a limit is reached, the subscription waits until the time the
service names. This is noted once in the history and does not count as a failure.

rDownloader always asks by itself. It needs no public address and no webhook.

## Your own script

Use this for a source that no other type can read. rDownloader runs your script on a schedule and takes the
links it prints.

> **Do not put a password or token into the arguments.** They are stored as readable text in the database, in
> backups, in the audit log and in the API. Let the script read secrets from a file of its own.

1. Put the script into the **scripts folder**. It is the one for [post-processing](post-processing), normally
   `scripts/` next to the database. The file must be directly in it. Its name may have letters, digits, `.`,
   `_` and `-`.
2. Choose the **Type** **Own script** and pick your file under **Script**.
3. Enter **Arguments** if the script needs some.
4. Choose when it runs: **Check every (minutes)**, or **Schedule (cron)** with five fields in the service's
   local time. `0 6 * * *` means every day at 06:00.
5. Choose the mode, the category and the priority. Click **Create subscription**.

A subscription with a schedule waits for its first time. **Check now** runs it at once. The interval then only
decides how soon a failed run is tried again.

```sh
#!/bin/sh
# Prints today's links from a page; rDownloader takes each line that is one link.
curl -fsS https://example.org/today.txt | grep -Eo 'https://ddownload\.com/[A-Za-z0-9]+'
```

**Every line that is exactly one link is taken**: HTTP(S), magnet, FTP, SFTP or WebDAV. Other lines are
ignored. The script may print the same list every time, because known links are not taken again. Unlike the
other types, the first run is taken in full.

### How the script runs

- The file ending decides what runs it: `.sh` with `sh`, `.py` with Python, `.ps1` with PowerShell. `.bat`,
  `.cmd` and all other files are started directly. Those others must be executable.
- It starts in the scripts folder and has the same time limit as a post-processing script. No shell is in
  between.
- It gets the variables `RD_KIND` (`subscription`), `RD_SCRIPT_DIR`, `RD_SUBSCRIPTION_ID` and
  `RD_SUBSCRIPTION_NAME`.
- It may print at most 64 KiB. With more, the run fails and no list is taken.
- An exit code other than 0 is a failure. The history shows the code and the end of the error output.
- A script that is no longer in the folder is marked *no longer in the scripts folder*.

**Only the administrator** can create, change, switch or run such a subscription, because it starts a program
on your machine. MCP tools can only read it. Creating and changing are recorded in the audit log as *Script
subscription created or changed*. The subscriptions export leaves scripts out and an import skips them. The
full settings backup contains them.

### Arguments

Arguments are one line, split at spaces. `"…"` or `'…'` keep words together. Nothing else a shell does
happens: `$HOME`, `>`, `;` and `&` arrive as they are. The form shows each argument as the script will get it
and warns about an open quotation mark.

```text
--list "Morning releases" --since 1d
```

The script gets `--list`, `Morning releases`, `--since` and `1d`.

There can be 32 arguments with 1,024 characters each, without line breaks. For `.bat` and `.cmd` they are
adapted to Windows. If that is not safely possible, the script does not start
(`script.batch_arguments_refused`).

If your script already runs on its own schedule elsewhere, it can hand over links with
`rdownloader links add`. See [Command line client](command-line-client).

## Newznab and Torznab indexers

<a id="list-or-cards"></a>
<a id="a-defined-indexer"></a>
<a id="search-term-and-parameters"></a>
<a id="the-api-key"></a>
<a id="how-much-is-fetched"></a>
<a id="capability-discovery"></a>
<a id="categories"></a>
<a id="what-a-hit-shows"></a>
<a id="archive-passwords-from-a-hit"></a>

Everything about indexers is on [Indexers](indexers): [subscribing](indexers#subscribe-to-an-indexer),
[deciding on hits](indexers#deciding-on-hits), [list or cards](indexers#list-or-cards),
[how much a check reads](indexers#how-much-a-check-reads) and [your API key](indexers#your-api-key).

## Backing subscriptions up

**Export** and **Import** above the list save your subscriptions to a file and read them on another
installation. **The file contains no passwords or keys.** A subscription that
needs a key or token arrives switched off. Enter the key in the form, save, and switch the subscription on on its row.
Categories are matched by name, and a subscription whose name you already have is left as it is.

[Stream schedules](livestreams#backing-up-the-channel-list) and [automations](automation#backing-automations-up)
have the same buttons.

## Related pages

- [Indexers](indexers)
- [The LinkGrabber](linkgrabber)
- [Video and audio downloads](media-downloads)
- [Image galleries](galleries)
- [Site rules](site-rules)
- [Storage, categories and rules](storage-categories-and-rules)
