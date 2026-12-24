# Indexers

An indexer is a search engine for Usenet or torrent releases. rDownloader can use one in two ways:

- **You search** from the LinkGrabber and take what you want.
- **A subscription searches for you** and shows you new releases as they appear.

rDownloader works with indexers that offer a Newznab interface (Usenet) or a Torznab interface (torrents).
Jackett, Prowlarr and NZBHydra offer one too, also in your own network.

## Set up an indexer

1. Open **Settings → Usenet → Indexers**.
2. Enter a **Name**, the **API address** and your **API key**. You find the last two in your account at the
   indexer.
3. Click **Add indexer**.
4. Click **Test**. A good answer tells you how many categories the indexer offers.

You enter each indexer only once. The search and your subscriptions both use it.

| Field | What to enter |
| --- | --- |
| **Name** | Your name for the indexer. The search and the subscription form show it |
| **API address** | For example `https://api.omgwtfnzbs.org/api`. For Jackett the Torznab feed, for example `http://jackett:9117/api/v2.0/indexers/all/results/torznab/` |
| **API key** | Stored encrypted and never shown again. Leave it empty when you edit the indexer to keep the stored key. If you change the server in the API address, enter the key again |
| **Default categories** | Used when a search names no category. **Load categories from the indexer** fills the list |
| **Search list style** | **Compact** (default) shows one line per hit. **Detailed** adds a small cover and details |
| **Enabled** | Only enabled indexers are searched. Subscriptions can use a disabled one too |

## Search from the LinkGrabber

1. Press <kbd>f</kbd> on any page, or click **Search indexers** in the [LinkGrabber](linkgrabber). The
   search opens at the bottom of the window.
2. Choose one indexer or **All indexers**, enter a search term and click **Search**.
3. Click the button at the end of a row to take that release. To take several, tick them and click **Add
   selected**.

The releases arrive in the LinkGrabber for review, like a file you imported yourself. The search stays open.
If you close it, it keeps your search and the hits.

Without an enabled indexer the search field is disabled, and a link leads you to the settings. An indexer
that you only entered in a subscription is not searched.

### Search options

| Option | What it does |
| --- | --- |
| Search term | Leave it empty for the newest releases, or use at least three characters. `!word` leaves out a word |
| **Categories** | Category numbers such as `5040`. Empty means the default categories of the indexer |
| **Search type** | **Free search**, **TV series** or **Film** |
| **Max. age (days)** | Only releases that are not older |
| **Hide passworded** | Leaves out releases the indexer marks as password protected |
| **Hits per page** | 50 to 500 |

**TV series** also takes a season, an episode and the ID of the series at TVDB, TVmaze or IMDb. **Film**
takes the ID at IMDb (`tt0133093` or only the digits) or TMDb. With an ID the search is exact. You enter the
ID yourself; rDownloader does not look it up.

You only see the types and IDs that your chosen indexers support. rDownloader asks them the first time you
open the search type. A search by type goes only to the indexers that support it. If none does, nothing is
sent and you are told so.

### The hits

- Click a column heading to sort by title, size, age or category.
- A lock marks a release that the indexer calls password protected.
- Point at a shortened name to read all of it.
- On a phone, move the table sideways. The button to take a release stays at the right edge.
- **Next page** asks for more.

The button on a row shows how it went: busy, then a check mark. A warning sign means that the release could
not be fetched. Click it again to retry.

With the **Detailed** style, each hit has a small cover and a line with the year, genre, IMDb score,
language, resolution and a short description, as far as the indexer sends them. Point at the line to read all
of it. A hit without a cover shows the rDownloader mark. When you search all indexers, each hit follows the
style of its own indexer. Not every indexer sends covers, so set the style where it helps.

To load no covers at all, switch off **Settings → Interface → Display → Show cover images**. This switch also
covers the hits of subscriptions.

If an indexer refuses, for example because of a wrong key or a reached limit, its name and the reason appear
above the table. The hits of the others are still shown.

**Every search and every page costs one request at each indexer.** Many indexers limit the requests per day.
rDownloader never searches while you type.

### Torrent hits

A hit from a Torznab indexer is marked **Torrent**. The arrow up shows how many people offer the complete
torrent (seeders), the arrow down how many are still loading it (leechers).

When you take it, rDownloader fetches the `.torrent` file or uses the magnet link, whichever the indexer
offers. It arrives as a package in the LinkGrabber. The [BitTorrent](torrents) service must be switched on.

## Subscribe to an indexer

1. Open **Subscriptions** and choose the **Type** **Indexer**.
2. Under **Take over a defined indexer**, choose one from your settings. The address, the default categories
   and the API key are filled in when you save.
3. Enter a **Search term (q)**, or leave it empty to follow whole categories.
4. Under **New items**, choose **Review first**. **Queue automatically** downloads every hit without asking.
5. Click **Create subscription**.

**The subscription keeps a copy.** If you change or delete the indexer later, the subscription does not
notice. Take the indexer over again, for example after a new key.

You can also enter an address and a key directly. A saved search copied from the indexer's website works: its
own settings are kept and win over the fields below. With a defined indexer chosen, the saved search must be
on the same server.

Everything that is the same for all subscriptions is on [Subscriptions](subscriptions): how often it checks,
the backlog, title filters and queueing a hit again.

### What the indexer is asked for

| Field | Sent as | What it does |
| --- | --- | --- |
| **Search term** | `q` | Empty, or at least three characters. `!word` leaves out a word |
| **Max. age in days** | `maxage` | Only releases posted within that many days |
| **Pre-time filter** | `pred` | `0`, `1` or `2`. Your indexer defines the meaning. *Not sent* by default |
| **Hide passworded releases** | `pw=2` | Leaves out password protected releases |
| **Categories to fetch** | `cat` | Only these categories. With none chosen, everything is fetched |

The two title filters of the subscription are never sent. rDownloader applies them itself to what the
indexer answers.

### Categories

**Test and load categories** asks the indexer for its categories, its search types and its limits. It also
tests the connection. You can do this before you save the subscription.

**Add category mapping** connects a category of the indexer with one of yours. A hit without a mapping gets
the category of the subscription. The original category is stored with each hit, so a mapping you add later
still works.

### Deciding on hits

![A subscription opened to its items: releases waiting for review, each in a card of its own with cover, IMDb rating, genre, language and size and the Queue and Dismiss actions, under the filter Waiting for review and Clear completed history](images/screenshots/15-subscriptions-hits.png)

Hits wait in two places: on the **Subscriptions** page when you unfold the subscription, and in the
LinkGrabber. There, a line under the list tells you if decisions are open. Click **Review**. The hits
open in a drawer, grouped by subscription.

- **Queue** takes a hit, **Dismiss** drops it.
- **Queue all** and **Dismiss all** decide a whole group, all its pages included. You are asked first. They
  also stand at the end of an open group. There is no button for all subscriptions at once.
- **Check all** looks for new hits in every indexer subscription that is switched on.

Dismissing deletes nothing. The hit is just not suggested again.

The row shows a small cover, the size, and the IMDb score, language and genre if the indexer sends them. The
arrow opens the rest: plot, season and episode, resolution, video and audio codec, and how often the release
was fetched. Unknown details are listed too.

**New hits do not move the list while you work in it.** An open group stays as it is. A small button in its
header counts what arrived in the meantime, for example *+3 new*. Click it to bring them in. Opening the
group again, **Queue all**, **Dismiss all** and closing the drawer do the same. A subscription with its first
hit joins folded at the bottom.

![The LinkGrabber's subscription drawer after a check of Creative Commons music: the line with what the check found and accepted, the alert about more hits — The list holds still while you work in it — with Show, and below it the group's hits in the order they had, each with size, Queue and Dismiss](images/screenshots/70-linkgrabber-indexer-drawer-held.png)

**Queue all** and **Dismiss all** decide exactly the hits the list last showed you, or the number on a folded
group. Newer hits wait for the next decision. A hit that somebody else decided meanwhile is not decided twice.

### Hand an NZB hit to a provider

TorBox and Premiumize.me can download an NZB for you. If you have such an account, each open NZB hit has a
**Hand to provider** menu. Choose the account. rDownloader fetches the NZB and gives the file to the provider,
never the address with your key. The finished files come back as a [remote job](remote-jobs), and the hit
counts as queued. If the indexer or the provider refuses, the hit stays and you see the reason.

To hide the menu, switch off **Settings → Interface → Display → Show the hand-over on indexer hits**.

### List or cards

![Indexer hits in the LinkGrabber's subscription drawer, shown as cards with a cover, size, IMDb rating and language](images/screenshots/10-linkgrabber-indexer-drawer-cards.png)

**View in the LinkGrabber** in the subscription's form decides how the drawer shows the hits: **List**
(default) or **Cards**. Both offer the same buttons and details.

A card shows the release name, the cover, the size and the details of the release, with a lock for a
protected archive. Without a cover you see a coloured tile with initials. **Details** opens everything else
below the cards. Turn the pages with the arrows, the arrow keys, a swipe or the dots. After ten pages a
counter such as *Page 3 of 40* replaces the dots. The cards stop at the last hit.

Two more options appear with **Cards**:

- **Autoplay** turns a page every six seconds and stops at the end. It is off by default. It waits while the
  pointer or the keyboard is in the cards, while details are open and while the browser tab is hidden. It
  never runs if your system asks for reduced motion. There is a pause button.
- **Card aspect ratio** is the shape of the picture: **1:1**, **2:3**, **3:2**, **16:9**, **4:3** or **2:1**
  (default). 1:1 suits music covers, 2:3 posters and 2:1 series banners. Covers are cropped, not stretched.

The three settings belong to the subscription. The settings backup and the subscriptions export contain them.

## How much a check reads

A check reads the newest results in steps of 100 until it meets a hit it already knows. Usually that is one
or two requests. The first check of a new subscription reads five pages, later ones at most **20 pages (2,000
results)**. Your title filters run on everything that was read.

A warning that a check *paged through 2000 indexer results without reaching one it already knew* means that
some hits may be missing. Choose fewer categories or a shorter interval.

Several subscriptions to the same indexer are checked one after another with a pause, also when you click
**Check now**.

If the indexer says that you asked too often, the check ends and waits: until the time the indexer names, or
an hour if it only says that a limit is reached. This does not count as a failure, and nothing is lost. The
next check starts from what the subscription already has.

An indexer that refuses the search is reported as a failure, not as "nothing new".

## Your API key

- The key is stored encrypted. It is hidden in every address that appears in a log, an error or the
  interface, and it never reaches your browser.
- It is sent only to the indexer's own server.
- If you paste an address that contains a key, the stored key takes its place.
- Details from the indexer are checked before they are saved. A value that contains your key is blacked out,
  and one that is named like a password or key is dropped. A cover is loaded only from a complete `http` or
  `https` address.

## Archive passwords from an indexer

Some indexers send the archive password with a hit. rDownloader tries it before the
[shared password list](post-processing#passwords). It reads the password from:

- the title, if it stands there in double braces like `{{password}}`. This works for torrent hits too.
- the password field of the hit, if the indexer writes a real password there.

If the indexer only says *that* there is a password, you see a lock.

## Related pages

- [Usenet and NZB](usenet)
- [Subscriptions](subscriptions)
- [BitTorrent](torrents)
- [The LinkGrabber](linkgrabber)
- [Remote jobs](remote-jobs)
