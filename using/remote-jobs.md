# Remote jobs

Most things rDownloader does happen on this machine. A **remote job** does not: you hand a
magnet, a `.torrent` or an `.nzb` to a provider account, the provider fetches it, and when it is
done the finished addresses come back here as ordinary links. The job keeps running while this machine is asleep, and the provider
keeps it in your account afterwards until somebody deletes it.

Open **Remote jobs** from the sidebar or with <kbd>5</kbd>. It sits beside **Subscriptions**
deliberately: a job running at somebody else's service is something to watch and answer, not a
setting.

## Which providers take a job

Six bundled plugins run jobs, one per provider. Each needs an account for its provider under
**Settings → Accounts** — see [Hosters and accounts](hosters-and-accounts) for setting each one
up.

| Provider | Takes | Picks files at the provider |
| --- | --- | --- |
| Real-Debrid | Magnet, `.torrent` | Yes — the job stops and asks |
| TorBox | Magnet, `.torrent`, `.nzb`, web link | No |
| Premiumize.me | Magnet, `.torrent`, `.nzb`, web link | No |
| Put.io | Magnet, `.torrent` | No |
| Offcloud | Magnet, web link | No |
| Seedr | Magnet, `.torrent` | No |

> **What has been tried against a real account.** Premiumize.me has: a magnet, an NZB, a
> `.torrent` upload and deleting a job at the provider were each confirmed on a live account in
> September 2026. The other five are built against their providers' published APIs and tested
> against recorded answers, but have **not yet been run against a live account**. If one of them
> misbehaves, the [diagnostic bundle](diagnostics-and-maintenance#the-diagnostic-bundle)
> is the most useful thing to send.

A few provider specifics worth knowing:

- **Put.io and Seedr** take a `.torrent` as the magnet it is equivalent to — same info hash, name
  and trackers — because their API takes one address. A torrent with no trackers and no peers
  reachable over DHT cannot start that way.
- **Seedr's API is a premium feature** by Seedr's own terms. A plan without it is refused with its
  own message.
- **Premiumize.me** counts a transfer that is *seeding* as finished: the files are there and will
  not change. It goes on seeding at Premiumize afterwards. Premiumize also names nothing that
  lets rDownloader recognise its own transfer after a crash, so the duplicate guard below is the
  local record alone.
- **TorBox** runs torrents, Usenet downloads and web downloads in one account; the kind of what
  you hand over decides which.

**Whether a provider already holds something shows before you hand it over.** TorBox answers for
torrents, Usenet and web downloads, Premiumize.me for magnets: the LinkGrabber asks one account per
provider before its online check, and a link the provider holds ready carries the **cached** chip,
naming the provider in its tooltip. Asking changes nothing in your account. See
[The LinkGrabber](linkgrabber#the-online-check).

The form under **Remote jobs** offers **only accounts whose provider has such a plugin
installed**, read from the installed plugins rather than from a list in the program. With no
fitting account it says so — *None of your accounts belong to a service with an installed
remote-job plugin* — instead of showing an empty picker. If a plugin is removed between the form
being drawn and the button being pressed, the job is still refused with *No installed plugin can
run remote jobs on this provider*.

## Why this is not just a download

A torrent handed to a debrid service is not a transfer that pauses and resumes. It is a request
somebody else carries out, over minutes or hours, that **outlives the call that started it** —
and that leaves something in your account whether or not this machine is still listening. Three
consequences run through the whole page:

- It has a vocabulary of its own, not the queue's states.
- It can stop and **ask you a question**, and nothing moves until you answer it.
- Ending it at the provider and removing it from this list are **two different actions**.

## Handing a job over

![The Remote jobs page on an installation without a provider account: the notice that no account belongs to a service with a remote-job plugin, and an empty job list](images/screenshots/16-remote-jobs.png)
*The page before an account with a remote-job service exists. With one, the form for the account, a magnet address and one or more `.torrent`/`.nzb` files appears in place of the notice.*

<!-- The demo installation has no real provider account, so the form itself is not in the picture. -->

**Hand a magnet to an account** takes the account and either a **Magnet address** or files:
**Or .torrent/.nzb files** picks one or several from disk, and files dropped anywhere on the page
land in the form too, not in the LinkGrabber. **Each file becomes a job of its own**, handed over
one after another. Every file has a row with its state in words — *Waiting*, *Being handed over*,
*Handed over*, *Already running*, *Failed* or *Not sent* — and **Remove the file** takes one back.
A file may be at most **16 MiB**; one that is larger or not a `.torrent` or `.nzb` is listed as
not sent, with the reason, and never read. Confirm with **Hand over**. A file the provider refuses
keeps its reason on its row, and the others go ahead regardless.

**A file keeps its name at the provider.** A job remembers the name of the file it was added
under and hands it over with the file, so two containers sent at once arrive as two transfers
with their own names — and their own folders at the provider — instead of being mixed up.
Premiumize.me and TorBox upload under that name, as when you add a file there by hand; a job
added without a file name uses the release name the container states plus a tag from its
content, never one fixed name.

Until the list of services and your accounts have both arrived, the form says *Reading which of
your accounts can take a job…* instead of showing an empty account picker.

An ordinary web link — for the providers that take one — is handed over through the
[REST API](rest-api) or the [MCP server](mcp-server); the form
takes a magnet or files.

> **The same content twice is one job, not two.** Before anything leaves this machine,
> rDownloader derives an identifier from the magnet or file itself — no request, no network —
> and refuses a second job for the same content on the same account. The answer is *This account
> is already running a job for that content. Nothing was sent a second time*, which is the guard
> reporting success, not a failure.
>
> This matters because a provider's "add magnet" call is typically **not** idempotent: it answers
> with a new identifier every time it is asked, so a repeat would leave a second torrent sitting
> in your account. Neither rDownloader nor the plugin can undo that afterwards, so the duplicate
> is prevented rather than cleaned up.

A crash between handing the job over and hearing back is the awkward case, and it is handled by
asking rather than guessing: on the next pass rDownloader asks the provider what it already holds
for that content before handing anything over again. **After two attempts with that check between
them it stops**, and says so: *After two attempts the provider named no job, so nothing more is
sent. Whether the attempts left anything in the account is worth a look before trying again.* A
third attempt against a call that is not idempotent would tell you nothing you could not find out
faster by opening your account.

## The states

| State | What it means |
| --- | --- |
| **Being handed over** | The job is on its way to the provider |
| **The provider is preparing it** | Accepted, not yet fetching — converting a magnet, unpacking, whatever the service does first |
| **Waiting for your selection** | It stopped and wants to know which entries you want. Nothing moves until you answer |
| **Fetching at the provider** | Running there, whether or not this machine is on |
| **Finished** | Done; the addresses went to the LinkGrabber |
| **Failed** | The provider gave up. Terminal — the row stays so you can see what happened |
| **Deleted at the provider** | Ended inside your account on a confirmed request. The entry stays here and records that it was |

The row also shows the account, what the provider calls the job (**Known there as**) and when it
started.

**rDownloader owns the clock, not the plugin.** A provider may suggest how long to wait before
being asked again, and that suggestion is taken as a suggestion: it is held between five seconds
and fifteen minutes, because a plugin that set its own poll interval could spend an account's
whole request budget. A job **waiting for your selection** is not polled at all, however long
nobody answers; answering it puts the row back on the clock.

## Choosing what you actually want

**Only Real-Debrid asks.** The other five providers fetch the whole of what they were given and
have no way to leave a file out, so their jobs never wait for a selection: when they finish,
every file arrives in the [LinkGrabber](linkgrabber) as one package, with its name, size and
folder, and **you pick there** — still before anything is fetched to this machine. Deleting the
unwanted files at the provider to fake a selection was considered and rejected: rDownloader does
not remove anything from your account on its own.

A Real-Debrid job can stop and offer its contents — *Entries the job offered* on the row opens the list.
Each entry shows where it sits inside the job as a path, its size where the provider stated one
and *Size not stated* where it did not, and a **Suggested** mark where the provider already
considers it picked.

> **Suggested is a default, not an answer.** A provider that preselects everything is showing you
> what it would do, not what you asked for.

Tick what you want and press **Send the selection**. Then:

- **At least one entry has to be picked.** An empty selection is refused — *Pick at least one
  entry* — rather than sent, because at one provider an empty list is an error and at another it
  silently means *all of them*, and neither is an answer anybody gave.
- **Only entries this job offered can be picked.** Anything else is dropped rather than
  forwarded.
- Entries are named by the **provider's own identifiers**, not by their position in the list, so
  a list that reorders itself cannot make your selection mean something different.

A job that stops to ask and then offers nothing to choose from is failed rather than parked: a
question with no options is not a question anybody can answer.

**A job you answered never goes back to waiting for your selection.** If the provider asks the
same question again after the selection was sent, it did not keep the answer, and the job is
ended as **Failed** with *The provider asked again after the choice was made* (code
`remote_job.choice_not_kept`) rather than asking you a second time. Of the bundled providers only
Real-Debrid asks at all, and it keeps the answer.

## What comes back

When the job finishes, the addresses it produced go to the [LinkGrabber](linkgrabber) as **one
batch**, labelled with the plugin's name, in **one package per job** — named after the file the
job was added under, where it came from a file.

- They are **addresses, not bytes.** They go through that provider's resolver and then down the
  ordinary resumable queue — with checkpoints, retries, bandwidth limits and post-processing
  exactly as a pasted link has them.
- Where a provider hands out download links that expire, what goes into the queue is the stable
  address of the file, and a fresh link is fetched for every attempt — so a download that waits
  an hour for its turn, or is paused for one, still works.
- They are treated as a pasted list would be: the online check runs, the blocklist applies, and
  the routing rules pick the category. There is no special intake source for them; the label says
  where they came from.
- Each address keeps the path it had inside the job, so the package structure survives.
- Only `http` and `https` addresses are taken, at most **500 of them**, and anything a plugin
  proposes that is not an address is dropped quietly — the person who pasted the magnet cannot
  fix somebody else's plugin.
- **A job that finishes with nothing is a failure, not a result**: *The remote job finished with
  nothing to download*. An empty answer has to say why, in a language somebody reads.

The row records the package it produced, and a finished job is never polled again.

## Ending a job

Two actions, and the difference is the point of this section.

### Remove from this list

*Remove this entry from the list? This removes the entry here and nothing else. Whatever the
provider holds stays in your account, untouched.*

This is local housekeeping. Afterwards the confirmation reports exactly that: *The entry was
removed. Nothing was deleted at the provider.*

### Delete at the provider

*Delete this job at the provider? This deletes the job inside your provider account. It happens
outside this machine and cannot be undone. The entry stays in this list afterwards and records
that it was deleted.*

This is the only action in the whole application that reaches into a provider account to remove
something, and it is fenced accordingly:

- It is **never** reached by any other path — not by deleting the local package, not by a job
  that failed, not by a cleanup sweep. What rDownloader did not put into your account on its own,
  it does not take out on its own.
- The dialog names the account it reaches, and the request itself has to carry the confirmation.
  A client that merely asks is refused: *Deleting a job at the provider has to be confirmed
  explicitly.*
- **The row is not deleted afterwards.** It stays in the list as *Deleted at the provider*, still
  naming the job the provider knew, so an account that lost a torrent can be shown which request
  removed it and when. The act is recorded rather than erased.
- Asking again is refused with *This remote job has already been deleted at the provider*.

Deleting the **account** a job runs on takes its rows with it — that is a local deletion and
touches nothing at the provider.

## What is not here

- **Picking files at the provider** is offered by Real-Debrid only. For the others, the selection
  happens in the LinkGrabber, as described above.
- **A `.ccf` container** is not handed to Premiumize: it carries no marker of its own and is
  refused rather than uploaded under a guessed name.
- **Nothing is scheduled.** A remote job starts because you started it.
- rDownloader never learns the credential behind the account, and the plugin never sees it
  either: it is handed a reference and the request is completed inside the application.

## Related pages

- [BitTorrent](torrents) — the engine that fetches a torrent on this machine instead
- [Hosters and accounts](hosters-and-accounts) — the provider accounts a job runs on
- [The LinkGrabber](linkgrabber) — where a finished job's addresses arrive
- [Transfer states](transfer-states) — the queue's own vocabulary, which is a
  different one
- [Glossary](glossary)
