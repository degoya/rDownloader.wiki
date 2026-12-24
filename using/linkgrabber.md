# The LinkGrabber

The LinkGrabber is where new links wait for your OK. rDownloader sorts them into packages and checks whether
the files are still there. Nothing reaches the download list until you say so, unless you asked for an
[automatic hand-over](linkgrabber-reference#hand-overs-that-download-straight-away).

Open it from the sidebar or press <kbd>2</kbd>. The keys on this page work once you have
[switched the shortcuts on](keyboard-and-accessibility). They are off by default.

![The LinkGrabber with its icon bar, the row above the list, a ticked package of online links and the selection bar](images/screenshots/08-linkgrabber.png)

## Download something in four steps

1. Click **Add links** or press <kbd>a</kbd>.
2. Paste your links and click **Add to LinkGrabber**. Text with links in it works too.
3. Wait until the links read *online*. Change the category or the name of the package if you like.
4. Click **Enqueue all** or press <kbd>e</kbd>. The button is greyed out while links are being checked.

The files now appear in [Downloads](download-queue). You can also stop halfway: the links and packages in
the LinkGrabber are saved and survive a restart.

Limits, exact rules and rare cases are in the [LinkGrabber reference](linkgrabber-reference).

## Adding links by hand

![The Add links dialog: example addresses pasted in with surrounding text, a package name and an empty archive password field](images/screenshots/09-linkgrabber-add-links.png)

**Add links** has three fields:

- **Links**: one or many HTTP(S) links, or any text that contains links. Up to 10,000 at once.
- **Package name (optional)**: leave it empty, and the name comes from the file names.
- **Archive password (optional)**: saved with the package and used for unpacking. You can read it as you
  type.

The parts of a multi-part archive end up in one package by themselves.

rDownloader tells you how many links it left out. There are two reasons: the site is on your
[blocklist](#the-domain-blocklist), or its [service is switched off](download-queue).

Two things protect passwords in links. The part of an address after a `#` is dropped, and a link that cannot
be read is reported by its position only. See
[Passwords in addresses](linkgrabber-reference#passwords-in-addresses).

## What arrives here

Links do not have to be pasted. They also come from:

- the **clipboard** and **Click'n'Load 2**, through the
  [desktop capture agent](capture-agent)
- the [browser extension](browser-extension)
- **files you drop** anywhere in the app: NZB, torrent, link lists and [link containers](#link-containers)
- [watched folders](hotfolders)
- [subscriptions](subscriptions)
- [remote jobs](remote-jobs) that a provider has finished
- other programs, through the [REST API](rest-api), the
  [MCP server](mcp-server) or the [command line](command-line-client)

What each route accepts is in the [reference](linkgrabber-reference#intake-routes).

## The online check

rDownloader checks every new link by itself. **Check links** repeats the check. These are the results:

| State | What it means | Can it be queued? |
| --- | --- | --- |
| *checking…* | The check is still running | Not yet |
| *online* | The file is there | Yes |
| *offline* | The file is gone | Yes, with its package |
| *unknown* | Nobody could say. The download will show it | Yes |
| *check failed* | The check itself went wrong, for example because an account cannot sign in. This says nothing about the file | Yes |
| *already in the list* | The same address is in the LinkGrabber or in Downloads, finished or not | Yes, after a question |
| *not resolvable* | The address leads to a web page, not to a file | No |
| *being added*, *added* | The link is on its way to the download list, or already there | – |

**Enqueue all** skips a package if none of its links is likely to download: all are *offline*, *check
failed*, or *unknown* with the note *No check source for this hoster (account missing)*. You can still queue
such a package from its own row.

<a id="cached-links"></a>

Point at a badge to see the reason. A **cached** chip means that a provider says it already holds the file.
That is a [measurement, not a promise](linkgrabber-reference#cached-links).

<a id="nothing-that-is-a-web-page-becomes-a-file"></a>
<a id="when-no-resolver-is-installed-for-a-host"></a>

How the check works in detail is in the [reference](linkgrabber-reference#how-links-are-checked).

### Who checks a hoster link

A hoster is a site that stores files. A multihoster is a service that downloads from many hosters with one
account.

rDownloader asks one after the other and stops at the first clear answer:

1. your own account at the hoster
2. your multihoster accounts that support this hoster, in the order of the accounts list
3. the hoster itself, without any account

If nobody can tell, the link is *unknown*.

**In step 3 the hoster sees your IP address**, the address of your internet connection. It does not learn
which accounts you have, and it gets no sign-in data. If you do not want this, switch off **Settings →
LinkGrabber → General → Check links at the hoster without an account**. Links that only the hoster could
check then stay *unknown* until you download them. The switch is on by default.

The check never changes which account downloads the file. Which hosters can be asked, and how often, is in
the [reference](linkgrabber-reference#checking-at-the-hoster-without-an-account).

## Reviewing before you queue

Change these on the package row:

- **Category**: decides the folder the files go to. See
  [Storage, categories and rules](storage-categories-and-rules).
- **Priority**: High, Normal or Low.
- **Name**: click it. The **Edit package** dialog opens with the name selected, so you can type or paste a
  new one. It also holds the archive password, the [post-processing](post-processing) level and a script.

Other things you can do:

- **Rename a link**: click its name.
- **Make a new package**: tick some links and choose **To new package**. You can also drag links from one
  package to another.
- **Copy addresses**: **Copy link** in a link's menu, or **Copy links** on the package row. The package
  button also copies links that a filter hides. On a row with mirrors, the menu says **Copy links** and
  copies all of them.
- **Open source page** in a link's menu opens the page the link came from, where it is known.
- **Select a range**: tick a box, hold <kbd>Shift</kbd> and tick a later one.
  <kbd>Shift</kbd>+<kbd>Space</kbd> on a focused box does the same.

<a id="packaging"></a>

How packages are formed and named is in the [reference](linkgrabber-reference#how-packages-are-formed).

### The row above the list and the selection bar

Two controls above the list help you find links:

- the state filter, for example to show only *offline* links
- **Filters**, with the preferred quality and language, the hoster, the sort order and more

To change several entries at once, tick them. The **selection bar** appears. Set category, priority and
post-processing for all of them there, or use its icons. The most important ones are **Download**, **To new
package** and **Remove**. Point at an icon to see its name.

Every button is described in the [reference](linkgrabber-reference#the-row-above-the-list).

### Hiding hosters

The chips above the list show every hoster with its number of links. Click one to hide that hoster's links,
and click again to show them. **Hide links of …** in a link's menu does the same. While something is hidden,
a line says how many links from how many hosters that are. **Show all** brings everything back.

**Hidden links stay in the LinkGrabber. They are neither queued nor checked.** Your choice is saved on the
server and survives a restart.

## Queueing

The buttons at the top are icons. Point at one to see its name and key.

> **Delete all** clears the whole LinkGrabber. It asks first. What is already in Downloads stays.

| Button | Key | What it does |
| --- | --- | --- |
| **Enqueue all** | <kbd>e</kbd> | Sends the packages to the download list, with [few exceptions](#the-online-check) |
| **Add paused** | <kbd>w</kbd> | The same, but nothing starts yet |
| **Delete all** | <kbd>r</kbd> | Clears the LinkGrabber |

To queue one package, use the arrow icon (**Enqueue**) on its row. The pause icon beside it adds the package
paused.

Once switched on, the keys work on this page whenever you are not in a text field. **Enqueue all** and **Add paused** ask
first if the list holds duplicates. Press the same key again to say yes, or <kbd>x</kbd> or <kbd>Esc</kbd>
to cancel.

**What a filter hides stays behind.** With a filter set or a hoster hidden, only the links you can see are
queued, also from a selection. The others wait in their package for later. Mirrors are the exception: they
always [go along as a fallback](#mirror-groups--one-release-not-five).

Some routes can start downloads without this step, for example **Download with rDownloader** in the browser
extension. Only links that can probably be downloaded are queued then. See
[Hand-overs that download straight away](linkgrabber-reference#hand-overs-that-download-straight-away).

## Searching an indexer

An indexer is a search engine for Usenet or torrent releases.

1. Click **Search indexers** or press <kbd>f</kbd>. The search opens at the bottom of the window.
2. Search by term, or by ID as a TV series or film. Click **Search**. The hits come as a table. Click a
   column heading to sort it, and use **Next page** for more.
3. Tick the releases you want and click **Add selected**.

They arrive in the list for review. The search stays open so that you can take more. If you close it, it
keeps your search and the hits.

You need at least one Newznab or Torznab indexer under **Settings → Usenet → Indexers**. Without one, the
search field is disabled and a link leads you there. More in
[Usenet and NZB](indexers).

## Mirror groups — one release, not five

A release page often offers the same file at several hosters. rDownloader shows these links as one row with
a badge such as *5 mirrors*. It downloads one of them and keeps the others as a fallback in case the first
one fails.

<a id="choosing-which-mirror-runs"></a>

You do not have to do anything. If you want to choose:

- **Prefer a quality** and **Prefer a language** under **Filters** pick the matching mirror. They stay set
  for later packages.
- **Use this mirror** picks one by hand. Open the row with its arrow to find it. **Undo my mirror choice**
  in the link's menu takes it back.

*Possible mirrors* means that only the file names match. If the files are not the same, choose **Ungroup
these links** in the menu.

*No mirror available* means that every mirror looks offline. You can still queue the group.

<a id="how-a-group-is-formed"></a>
<a id="a-file-with-several-sources"></a>

The exact rules, and files with several sources, are in the
[reference](linkgrabber-reference#mirror-groups-in-detail).

## Release pages and site rules

A **site rule** teaches rDownloader to read a release page. Paste the address of the page, and you get a
package named after the release with only its download links. A page with several releases gives you one
package for each. The package keeps the release title after the online check.

rDownloader brings thirteen rules, for example for Linux images, Blender, free software, the Internet
Archive and paste services. **They are switched off** until you switch them on. How to do that, and how to
import or write rules, is on [Site rules](site-rules).

### Choose before fetching

Some rules show you a list of releases first, for example for a page with many episodes:

1. Paste the page as usual. **Choose before fetching** appears above the list and shows the releases.
2. Tick single releases or a whole season. You can filter by season, episode, resolution and language.
   **Pick all … shown** takes what the filters leave.
3. Click **Fetch links**. Where the page asks for a captcha, solve one for each release, in the captcha
   window or in the browser extension. **Stop** ends the round.
4. Each release arrives as its own package.

If the page needs no captcha, **Take all** fetches every open release in one click. A release whose captcha
you did not solve can be picked again.

More details are in the [reference](linkgrabber-reference#choose-before-fetching-in-detail).

## LinkFilter rules

LinkFilter rules sort new links for you. They can hide info files, put a series into its own package or
delete links you never want.

> **A *Delete* rule deletes links without asking**, when they arrive and again after their online check.

1. Open **Settings → LinkGrabber → LinkFilter**.
2. Under **New rule**, enter a **Name** and fill in one or more **Conditions**. All of them must match. With
   none filled in, the rule matches every link.
3. Choose an **Action**: **Hide**, **Accept**, **Sort into** or **Delete**.
4. Click **Create rule**.

**The first rule in the list that matches decides.** Use the arrows to change the order.

To use the rules on links that are already in the list, click **Apply LinkFilter** under **Filters**. You
are asked before anything is deleted this way.

Hidden links are kept. **Show hidden** under **Filters** displays them with a *Hidden* badge, and **Show
again** in a link's menu brings one back. If you queue the package, a hidden link stays behind unless you
selected it.

Rules never touch the download list. All conditions and actions are in the
[reference](linkgrabber-reference#linkfilter-conditions-and-actions).

## Link containers

A link container is a file with a list of links in it. rDownloader reads `.dlc`, `.ccf`, `.rsdf`, `.txt`,
`.rdlinks` and `.crawljob`. Drop the file anywhere in the app, or press <kbd>n</kbd> and choose it. You get
a package to review.

**DLC and CCF are off by default**, because only an online service can unlock them. Before you switch them
on: the key of the container is sent to that service. The links themselves never leave your installation.
The switch is **Settings → LinkGrabber → Containers → Allow DLC import**.

To save packages yourself, choose **Export** in the selection bar or in a package's menu. See
[Export and import packages](download-queue#export-and-import-packages).

A container you upload yourself may contain links into your home network. One that arrives through the browser extension,
the capture agent, an API token or an assistant may only contain links to the public internet. A link to the machine
rDownloader runs on is marked and not requested.

One container holds up to 2,000 links. All formats and their details are in the
[reference](linkgrabber-reference#container-formats).

## NZB and torrent imports

Press <kbd>n</kbd>, click **Import** or drop the file anywhere in the app.

- An **NZB** shows its files, whether it holds a password and whether you imported it before. Up to 64 MiB.
- A **torrent** shows its name, its total size and its files. You can choose which files you want. Up to 16
  MiB. A magnet link can load its file list first, without starting the download.

**NZB history** lists every NZB you imported. Delete an entry there to import the same file again.

TorBox and Premiumize.me can download an NZB for you: choose **Hand to provider** on its row. See
[Handing over an NZB](linkgrabber-reference#handing-over-an-nzb).

<a id="indexer-hits-awaiting-review"></a>

More on [Usenet and NZB](usenet) and [BitTorrent](torrents). Hits from a
[subscription](subscriptions#two-modes) that wait for your decision are in a drawer under the list. There
you queue or dismiss them per subscription.

## Handing a package to a remote provider

Some providers, such as Real-Debrid, TorBox and Premiumize.me, can fetch a package on their side. The
finished files come back into the LinkGrabber as links.

1. Right-click the package, or open its **⋯** menu.
2. Choose **Hand over to remote provider** and then the account. The entry appears only if you have an
   account that can do this.

A message tells you how many links went and why others stayed. Links that were handed over leave the
LinkGrabber. To keep them, switch off **Settings → LinkGrabber → General → Remove links from the LinkGrabber
after the hand-over**.

An address that contains a login, a key or a token is never handed over. What else stays behind is in the
[reference](linkgrabber-reference#what-is-handed-to-a-remote-provider). For the jobs themselves, see
[Remote jobs](remote-jobs).

<a id="captured-browser-downloads"></a>

## Downloads that need your approval

A download taken over from the browser may have to send credentials, for example form data or a signed
address. **rDownloader asks you first.** The dialog **Approve this download** shows what goes where. See
[Captured browser downloads](linkgrabber-reference#captured-browser-downloads).

## Recognising what a file really is

A link may turn out to be a torrent or an NZB, even if its address does not say so. rDownloader looks at the
first bytes and names a torrent link after the torrent. See
[Files recognised by their content](linkgrabber-reference#files-recognised-by-their-content).

## The domain blocklist

The blocklist is a text file with sites you never want links from. Set its path under **Settings →
LinkGrabber → Blocklist**. Write one host per line. Its subdomains are blocked too. Lines that start with
`#` are comments.

The other tabs of this page are listed in the
[reference](linkgrabber-reference#settings-for-the-linkgrabber).

## Related pages

- [LinkGrabber reference](linkgrabber-reference)
- [Your first download](first-download)
- [The download queue](download-queue)
- [Hosters and accounts](hosters-and-accounts)
- [Watched folders](hotfolders)
- [Subscriptions](subscriptions)
- [Site rules](site-rules)
- [Storage, categories and rules](storage-categories-and-rules)
