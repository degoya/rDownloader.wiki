# Remote jobs

A remote job is a download that runs at a provider, not on your computer. You hand a torrent or an NZB to your
account at a provider such as Real-Debrid. The provider loads it, even while your computer is off. When it is
done, the finished files come into your LinkGrabber as ordinary links.

Open **Remote jobs** from the sidebar or press <kbd>5</kbd>.

<a id="why-this-is-not-just-a-download"></a>

> **What a job loaded stays in your account at the provider** until somebody deletes it there.
> [Ending a job](#ending-a-job) explains how to delete it, and how that differs from removing it from the list
> here.

## Hand over a magnet or a file

You need an account at one of the [six providers](#which-providers-take-a-job) under **Settings → Accounts**.

1. Open **Remote jobs** and choose the **Account**.
2. Paste a **Magnet address**, or click **Or .torrent/.nzb files** and choose one or more files. You can also
   drop files on the page.
3. Click **Hand over**.
4. Real-Debrid may ask which files you want. [Choose them](#choosing-what-you-actually-want). Until then
   nothing happens.
5. When the job is finished, its files are in the [LinkGrabber](linkgrabber). Queue them there.

![The Remote jobs page on an installation without a provider account: the notice that no account belongs to a service with a remote-job plugin, and an empty job list](images/screenshots/16-remote-jobs.png)
*Without a suitable account you see this notice. With one, the form appears in its place.*

## Which providers take a job

| Provider | Takes | You choose files at the provider |
| --- | --- | --- |
| Real-Debrid | Magnet, `.torrent` | Yes, the job stops and asks |
| TorBox | Magnet, `.torrent`, `.nzb`, web link | No |
| Premiumize.me | Magnet, `.torrent`, `.nzb`, web link | No |
| Put.io | Magnet, `.torrent` | No |
| Offcloud | Magnet, web link | No |
| Seedr | Magnet, `.torrent` | No |

How to set up an account is on [Hosters and accounts](hosters-and-accounts). Each provider also needs its
plugin. The form lists only accounts that fit. Without one it says *None of your accounts belong to a service
with an installed remote-job plugin*. If the plugin is removed meanwhile, the job is refused with *No
installed plugin can run remote jobs on this provider*.

So far only Premiumize.me has been tested with a real account. The other five follow the published
descriptions of the providers. If one does not work as expected, please send the [diagnostic
bundle](diagnostics-and-maintenance#the-diagnostic-bundle).

## Handing a job over

There are several ways. All of them end up in the same list.

| What you have | Where to hand it over |
| --- | --- |
| A magnet or files on your computer | The form on this page |
| An NZB in the LinkGrabber | **Hand to provider** on its row, or in the selection bar |
| A package in the LinkGrabber | **Hand over to remote provider** in its menu |
| A web link | Its package in the LinkGrabber. The form does not take web links |
| An NZB hit of an indexer subscription | [**Hand to provider**](indexers#hand-an-nzb-hit-to-a-provider) on the hit |
| Another program | The [REST API](rest-api) or the [MCP server](mcp-server) |

### Files in the form

Each file becomes its own job. They are handed over one after another, and each row shows the state:
*Waiting*, *Being handed over*, *Handed over*, *Already running*, *Failed* or *Not sent*. **Remove the file**
takes one out. If one fails, its row says why and the others go on.

A file may have up to **16 MiB**. A larger file, or one that is not a `.torrent` or `.nzb`, is not sent.

The files keep their names at the provider. A file without a name gets the release name inside it and a short
mark.

### An NZB from the LinkGrabber

**Hand to provider** lists your accounts that take NZB files: TorBox and Premiumize.me. The provider gets the
same release, with its name and password.

The NZB stays in the LinkGrabber with a badge such as *Handed to TorBox*. The badge leads here. If you queue
the NZB anyway, it is loaded on your computer too. The badge goes away when you remove the job from the list.

### A whole package

Each magnet, web address and `.torrent` in the package becomes a job. A message says how many went. What
cannot go stays, with the reason:

- An address that contains a sign-in or a secret stays here.
- An NZB link goes as a file, so your indexer key stays here.

You decide under **Settings → LinkGrabber → General** whether the links leave the LinkGrabber afterwards. More
in [What is handed to a remote provider](linkgrabber-reference#what-is-handed-to-a-remote-provider).

### If something was already handed over

> **The same content runs only once per account.** If you hand it over again, you see *This account is already
> running a job for that content. Nothing was sent a second time*. This is a protection, not an error.

If rDownloader crashes while handing over, it first asks the provider whether the job arrived. After two
attempts it stops and says *After two attempts the provider named no job, so nothing more is sent*. **Look into
your account at the provider before you try again**, so that nothing is there twice.

The **cached** chip in the LinkGrabber shows that a provider already has a file. See [Cached
links](linkgrabber-reference#cached-links).

## The states

| State | What it means |
| --- | --- |
| **Being handed over** | On its way to the provider |
| **The provider is preparing it** | Accepted, but not loading yet |
| **Waiting for your selection** | [Choose files](#choosing-what-you-actually-want). Nothing happens until you do |
| **Fetching at the provider** | Loading there, also while your computer is off |
| **Finished** | The links are in the LinkGrabber |
| **Failed** | The provider gave up. The row stays so that you can see why |
| **Deleted at the provider** | You deleted it in your account. The row stays as a record |

A row has the name of the file, the magnet or the link. Beside it you see the kind (**Torrent**, **NZB**,
**Magnet**, **Link** or **File**) and the account. Below are the **Identifier** of the content, the name of the
job at the provider (**Known there as**) and the start time. Click the identifier to select it for copying. It
also serves as the name if there is no other.

rDownloader asks for the progress every five seconds to fifteen minutes, as the provider suggests. It does not ask
for a job that waits for your selection. After your choice it goes on.

## Choosing what you actually want

**Only Real-Debrid asks.** The other five load everything. You then choose in the
[LinkGrabber](linkgrabber), before anything is loaded to your computer. rDownloader never deletes files in
your account to leave some out.

If a Real-Debrid job waits for you:

1. Open **Entries the job offered** on its row. You see each file with its folder and size.
2. Tick what you want. **Suggested** marks what the provider would take. That need not be what you want.
3. Click **Send the selection**. At least one entry must be ticked.

You choose once. If the provider asks again, the job ends as **Failed** with *The provider asked again after
the choice was made* (`remote_job.choice_not_kept`). A job that asks but offers nothing fails too.

## What comes back

The links of a job arrive together, in one package with the name of the job. They work like links you paste:
the online check, the blocklist and your rules apply. Folders are kept. Retries, speed limits and
post-processing work as usual.

- Links at a provider often expire. rDownloader gets a fresh one for each attempt, so you can pause or wait.
- At most **500** links per job are taken, and only `http` and `https`.
- A job without any result counts as failed: *The remote job finished with nothing to download*.

The row links to the package: **Package “…” in the LinkGrabber**. When the package has moved on, the link leads
to the download list.

## Ending a job

<a id="remove-from-this-list"></a>
<a id="delete-at-the-provider"></a>

> **Deleting at the provider cannot be undone.** It deletes the job in your account there. Removing it from
> the list only changes what you see here.

| Action | Here | At the provider |
| --- | --- | --- |
| **Remove from this list** | The row is gone | Everything stays |
| **Delete at the provider** | The row stays as *Deleted at the provider* | The job is deleted |
| **Clear the list here only** | The rows are gone | Everything stays |
| **Discard at the provider and clear** | The rows are gone | The jobs are deleted |

Nothing else deletes anything in your account: not removing the package, not a failed job, not a clean-up. If
you delete the *account* in rDownloader, its rows go too, but nothing happens at the provider.

### One job

- **Remove from this list** asks first and then confirms that nothing was deleted at the provider.
- **Delete at the provider** asks first. **Check the question before you confirm:** it names the job and the account.
  The row stays, so that you can see later what was deleted and when. A second try is refused with *This remote job has already been deleted at the
  provider*.

### Clearing the whole list

> **Clear list** works on the jobs you see. Check the filters first.

1. Choose a provider and a state above the list, if you want only some jobs. If none matches, **Reset filter**
   appears and shows all again. The filters are kept in the page's address, so you can bookmark them.
2. Click **Clear list** and choose one of the two ways. **Discard at the provider and clear** is the red one.
3. Read the question. It names the number of jobs and the providers. Confirm.

Running jobs always stay: *Being handed over*, *The provider is preparing it* and *Fetching at the provider*.
The question tells you how many. If a provider cannot delete a job, it stays in the list with the reason, and
the others are cleared. A job that does not exist at the provider only loses its row.

Each clearing is recorded in the audit log as *Remote jobs list cleared*.

### For programs

Over the REST API, clearing is `POST /api/v1/remote-jobs/clear` with `confirmed: true` and optionally
`at_provider`, `provider` and `states`. Deleting a single job also needs an explicit confirmation. An AI
assistant can use `clear_remote_jobs`. It asks you first and only clears the list here. Deleting at the
provider is never possible over MCP.

<a id="what-is-not-here"></a>

## Details by provider

- **Private trackers:** a link to a `.torrent` is handed over as an address. It can contain your personal key
  (passkey) for the tracker, and the provider sees it. The tracker address inside a `.torrent` file can
  contain it too.
- **Size of a `.torrent`:** up to 8 MiB can be handed over, at Premiumize.me up to 4 MiB. Premiumize.me
  accounts are not offered for larger ones.
- **Put.io and Seedr** get a `.torrent` as a magnet link with the same content, name and trackers. A torrent
  without trackers that no other peer knows cannot start this way.
- **Seedr** allows this only with a paid plan. Otherwise you see Seedr's message.
- **Premiumize.me:** a job that is only sharing (seeding) counts as finished. It goes on sharing there. After a
  crash, rDownloader cannot ask Premiumize.me whether a job arrived. Only the check for the same content
  protects you from a second one. `.ccf` containers are refused.
- **TorBox** has separate areas for torrents, Usenet and web links. rDownloader chooses the right one.
  If all your slots at TorBox are taken, TorBox puts the job into its own queue. You see **The provider is
  preparing it**, and rDownloader goes on when TorBox starts the job.
  If that queue is full as well, the job stays at **Being handed over** and shows the reason. rDownloader tries again
  by itself, usually every 15 minutes. If there is still no room a day after you added it, the job fails. Remove
  the row and hand the content over again later.
  If TorBox reports a job as failed, missing or expired, the job ends with a message. If TorBox refuses a job because
  your account already holds the same content, rDownloader follows the job that is there. **Deleting it at the provider**
  then removes that job too. If the job that is there has failed or expired, you see an error instead.

rDownloader never starts a remote job by itself. The plugins never see your sign-in data.

## Related pages

- [Hosters and accounts](hosters-and-accounts)
- [The LinkGrabber](linkgrabber)
- [BitTorrent](torrents)
- [Usenet and NZB](usenet)
- [Transfer states](transfer-states)
- [Glossary](glossary)
