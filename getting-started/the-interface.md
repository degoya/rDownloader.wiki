# The interface

This page is a map of rDownloader: what each view is for, and which page explains it.

Use the **sidebar** on the left to change between the views. **Settings** is the last entry. If you do not know where
something is, press <kbd>Ctrl</kbd>+<kbd>K</kbd> and [search for it](#search).

![The Downloads view: the sidebar with the views and Settings on the left, the running version at its foot; at the top the icon bar with Direct job, Pause all, the timer menu, Reset failed and Clear list; in the middle the row with Select all, the search and the filter above the packages with state, progress, sizes and categories, some of them with a download-window icon beside the name, and the queue status card below; at the bottom the status bar with the total rate, the time left, the running downloads with their max field, and the speed limit](images/screenshots/05-downloads.png)

## The nine views

| View | What it is for | Page |
| --- | --- | --- |
| **Downloads** | The list of your downloads, with their state, progress and speed | [The download queue](download-queue) |
| **LinkGrabber** | Collect and check links before anything downloads | [The LinkGrabber](linkgrabber) |
| **Streams** | Livestream channels and when to record them | [Livestream recording](livestreams) |
| **Subscriptions** | Channels, playlists, galleries, feeds, indexers and release pages that are checked regularly | [Subscriptions](subscriptions) |
| **Remote jobs** | A magnet, `.torrent` or `.nzb` that one of your providers downloads for you | [Remote jobs](remote-jobs) |
| **Automation** | Rules of the kind "when this happens, do that" | [Automation](automation) |
| **Statistics & history** | *Statistics*: how much you downloaded, when and from where. *History*: finished and failed packages, to search and to add again | [Statistics](statistics), [Download history](download-history) |
| **Logs** | What the service did, with filters. Here you also create a diagnostic bundle | [Diagnostics and maintenance](diagnostics-and-maintenance) |
| **Audit log** | Who signed in, what each token did and what was deleted | [Accounts, sessions and permissions](accounts-sessions-and-permissions) |

<a id="layout"></a>

## Finding your way around

**The sidebar.** Small numbers show the active and all packages in Downloads, the packages that wait in the LinkGrabber
and the channels in Streams. The switch at the top makes the sidebar narrow. Click the rDownloader mark to make it wide
again.

**The buttons at the top.** In Downloads and in the LinkGrabber they are icons. Point at one to see its name.

**The bar at the bottom** is visible in every view. It shows the speed, the time left and how many downloads are
running. You can change two things there. Both apply without a restart:

- **max**: how many downloads may run at once. Type a number from 1 to 32 and press <kbd>Enter</kbd> or click **Apply**.
- **The speed limit** for everything. Type a number in MiB/s and press <kbd>Enter</kbd> or click **Limit**. The cross
  removes the limit.

On a narrow window, *max* is hidden. While something is ticked, the bar shows how many packages and files that are and
how large they are together.

**The foot of the sidebar** has a gear for **Language and theme**, **Sign out** and the version. Click the version to open
**About rDownloader**.

**The browser tab** shows the speed and the number of active downloads while something is running, for example
`1.5 MiB/s · 3 active · rDownloader`. You can [switch this off](#sizes-tab-title-and-lists).

**Before anything is deleted or reset**, a question names what it affects and how much.

## Search

The search finds views, settings pages and single settings. From two letters on, it also finds packages and files in
Downloads.

1. Press <kbd>Ctrl</kbd>+<kbd>K</kbd> (<kbd>⌘</kbd>+<kbd>K</kbd> on a Mac), or click **Search** at the top of the sidebar.
   The keys work everywhere, also while you are typing in a field.
2. Type a few letters in your language, for example *proxy* or *hotfolder*. Other common words work too, such as *dark
   mode* or *quota*, and so do names such as *ntfy*, *S3* or *TOTP*.
3. Choose with <kbd>↑</kbd> and <kbd>↓</kbd> and press <kbd>Enter</kbd>. <kbd>Esc</kbd> closes the search.

A setting opens on its page and is outlined for a moment. A package or file is shown in Downloads.

## Keyboard shortcuts

Shortcuts with a single key are off by default. Switch them on under **Settings → Interface → This browser → Keyboard
shortcuts**, then press <kbd>?</kbd> for the list. All keys are on
[Keyboard and accessibility](keyboard-and-accessibility).

## Settings

![The Settings overview: a card with a round icon for every settings page, grouped under General (Queue & retries, Interface), Downloads (Hotfolders, LinkGrabber, Storage & rules, Post-processing, Bandwidth, Unattended operation) and Sources & protocols, which starts with Services](images/screenshots/22-settings-overview.png)

**Settings** opens an overview with one card for each page. Many pages have tabs.

Most pages have a bar with **Save**. Your changes count only after you save. If you leave the settings before that,
rDownloader asks *Discard unsaved changes?* Pages with lists, such as accounts or Usenet servers, save each entry on its
own.

<a id="forms-and-copies"></a>
<a id="general"></a>
<a id="downloads"></a>
<a id="sources--protocols"></a>
<a id="integrations"></a>
<a id="network--security"></a>
<a id="administration"></a>

What is on which page, and how saving works in detail, is in the
[Settings overview](settings-overview).

<a id="interface-preferences"></a>

## Make it yours

![Settings → Interface on its This browser tab, beside Display: the Appearance card with language, theme, colour theme, browser notifications and push on this device](images/screenshots/24-settings-interface.png)

These choices are under **Settings → Interface → This browser**. They apply **only to the browser you are using**, so your
phone and your computer can look different.

- **Language**: English, German, French or Spanish. At first rDownloader takes the language of your browser. A language
  marked *(in progress)* is not finished and shows some texts in English. You can [help to translate](translating).
- **Theme**: **Light**, **Dark** or **System**, which follows your operating system.
- **Colour theme**: **Signal (default)**, **Ocean**, **Violet**, **Forest**, **Rose** or **Amber**. Each works in light and
  in dark. Warnings and errors keep their colours.
- **Keyboard shortcuts**: off by default.
- **Browser notifications**: tell you when links arrive, the list is finished or a download fails.
- **Push on this device**: notifications even when no tab is open. This needs `https` or `localhost`. See
  [Push to this device](notifications#push-to-this-device).

![The Downloads view in a grid of every colour theme — Signal, Ocean, Violet, Forest, Rose and Amber, each in light and in dark — with the same packages: a finished one, a running download, a paused and a failed one](images/screenshots/58-color-palettes.png)

![The Downloads view in Ocean, dark: blue accents for the active page, the progress bars, the running download's rate and the statistics headings, on dark slate greys](images/screenshots/59-palette-ocean-dark.png)

![The Downloads view in Rose, light: rose-red accents for the active page, the progress bars and the statistics headings on white, the switch for metadata in rose](images/screenshots/60-palette-rose-light.png)

![The Downloads view in Forest, dark: green accents on warm, stone-coloured dark greys](images/screenshots/61-palette-forest-dark.png)

### Sizes, tab title and lists

The tab **Settings → Interface → Display** applies to **every browser**:

- **Data sizes**: binary (KiB, MiB, GiB) or decimal (kB, MB, GB). Binary is the default.
- **Data size unit**: **Scale automatically**, or one fixed unit for every value. With a fixed unit you can compare a
  column of sizes at a glance. Very small values then read `<0.001`.
- **State in the browser tab**: shows the speed in the tab title. On by default.
- **Show cover images**: whether the results of an indexer load their pictures.
- **Hand to provider**: whether you can hand NZB files to a provider from the LinkGrabber, from Downloads and from
  indexer hits.
- **Show packages closed**: whether new packages start closed. On for Downloads, off for the LinkGrabber. A package that
  you opened or closed yourself stays that way in this browser.

## Installing it as an app

Your browser can install rDownloader as an app, with its own window and an icon on the home screen. Use the browser's
menu for that. The app always shows the current state of your downloads. After an update it offers
*New version available — reload*. See [Updates](updates).

### Sharing a link to it

On a phone with the app installed, you can share a link from another app to rDownloader. The LinkGrabber opens with the
link filled in. If there is no link in what you share, nothing happens.

## The guided tour

The setup assistant offers a short tour of the interface at its end. To see it again, use **App tour** at the top of
**Settings → System**.

## Related pages

- [Your first download](first-download)
- [The download queue](download-queue)
- [Settings overview](settings-overview)
- [Keyboard and accessibility](keyboard-and-accessibility)
- [Defaults and limits](defaults-and-limits)
