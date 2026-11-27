# Keyboard and accessibility

rDownloader targets **WCAG 2.2 level AA**. Everything the interface can do is reachable without a
pointer, including the two things list interfaces usually get wrong: reordering and bulk actions.

## Global shortcuts

![The keyboard shortcuts dialog: the number keys and H to go to the views, the history and Settings, then the actions B, N, P and K, F for the indexer search from any page, A for links in the LinkGrabber or a direct job in Downloads, and E](images/screenshots/21-shortcuts-help.png)

Single-key shortcuts are **off** until you switch them on in this browser: **Settings → Interface →
This browser → Keyboard shortcuts**. While they are off, no key does anything and no tooltip or menu
names one; <kbd>Ctrl</kbd>/<kbd>Cmd</kbd>+<kbd>K</kbd> and normal keyboard operation (Tab, arrows,
Enter, Esc) always work. Switched on, press <kbd>?</kbd> anywhere for the list.

| Key | Action |
| --- | --- |
| <kbd>1</kbd> | Go to Downloads |
| <kbd>2</kbd> | Go to LinkGrabber |
| <kbd>3</kbd> | Go to Streams |
| <kbd>4</kbd> | Go to Subscriptions |
| <kbd>5</kbd> | Go to Remote jobs |
| <kbd>6</kbd> | Go to Automation |
| <kbd>7</kbd> | Go to Statistics & history |
| <kbd>h</kbd> | Go to the download history, the second tab of Statistics & history |
| <kbd>8</kbd> | Go to Logs |
| <kbd>9</kbd> | Go to the audit log |
| <kbd>0</kbd> | Go to Settings |
| <kbd>b</kbd> | Collapse or expand the sidebar |
| <kbd>n</kbd> | Import files (NZB, torrent, containers, link lists) |
| <kbd>p</kbd> | Start or pause all downloads; ends a timed pause while one holds |
| <kbd>k</kbd> | Remove completed packages (on Downloads); <kbd>k</kbd> again confirms |
| <kbd>f</kbd> | Search: opens the indexer search in the LinkGrabber, from any page |
| <kbd>a</kbd> | Add: links in the LinkGrabber, a direct job on Downloads |
| <kbd>e</kbd> | Enqueue all (in the LinkGrabber); <kbd>e</kbd> again confirms |
| <kbd>w</kbd> | Add all paused (in the LinkGrabber); <kbd>w</kbd> again confirms |
| <kbd>r</kbd> | Delete all links (in the LinkGrabber); <kbd>r</kbd> again confirms |
| <kbd>x</kbd> | Close the dialog |
| <kbd>?</kbd> | Show keyboard shortcuts |
| <kbd>/</kbd> | Open the search |
| <kbd>Ctrl</kbd>+<kbd>K</kbd> (<kbd>⌘</kbd>+<kbd>K</kbd> on a Mac) | Open the search, also from inside a text field |

The navigation keys follow the sidebar from top to bottom: <kbd>1</kbd> through <kbd>9</kbd>, then
<kbd>0</kbd> for Settings, the last entry. <kbd>h</kbd> opens the history tab of the page under
<kbd>7</kbd> directly.

<kbd>b</kbd> does what the switch in the sidebar header does; on the collapsed rail that switch
shows the rDownloader mark and is named *Expand sidebar*. Your keyboard focus stays on it.

<kbd>p</kbd> announces what it did, e.g. *3 transfers were paused*. The **Start all** / **Pause all**
button, and **Resume now** while a timed pause holds, tell a screen reader their key, as every
button in the top bar with a shortcut does.

<kbd>k</kbd> works on the Downloads page only. It is the menu's *Remove completed packages*: the
same question first, then every package whose files have all finished leaves the list. Press
<kbd>k</kbd> a second time to answer the question; its button shows the key. The files stay in
their destination folder.

<kbd>f</kbd> opens the indexer search from every page: it goes to the LinkGrabber and opens the
indexer search drawer — the **Search indexers** button, which shows the key — with the keyboard in
its field. While no indexer is enabled under **Settings → Usenet → Indexers** the indexer field is
disabled, and the key lands on the hint's link to those settings instead. The name search on
Downloads has no key; click into it. <kbd>Ctrl</kbd>+<kbd>F</kbd> stays your browser's find, and
<kbd>Shift</kbd>+<kbd>F</kbd> does nothing. See [Usenet and NZB](usenet#searching-indexers-from-the-linkgrabber).

<kbd>a</kbd>, <kbd>e</kbd>, <kbd>w</kbd> and <kbd>r</kbd> are the LinkGrabber's buttons **Add
links**, **Enqueue all**, **Add paused** and **Delete all**; each button's tooltip names its key —
*Enqueue all (E)* — and a key
does nothing while its button is disabled or outside the LinkGrabber. When one of them asks first
— **Delete all** always, the two enqueue buttons when duplicates would be taken along — the same
key a second time answers the question. See [The LinkGrabber](linkgrabber#queueing). On
Downloads <kbd>a</kbd> opens the **Direct job** dialog instead, the icon button beside the page
title whose tooltip reads *Direct job (A)*; the address field has the keyboard. See
[The download queue](download-queue#controls).

**The key that asks a question answers it; <kbd>x</kbd> closes every dialog.** <kbd>x</kbd> works
like <kbd>Esc</kbd>: it closes the dialog on top, cancelling a question, and leaves alone a dialog
that cannot be dismissed, such as a captcha. In a text field it types an x, so a dialog whose
cursor sits in a field — **Add links**, for instance — closes with <kbd>Esc</kbd> there.

Shortcuts are suppressed while a dialog is open or a text field, textarea or editable element has
focus — so typing `n` into a package name does not open the import dialog. The one exception in
a dialog is <kbd>x</kbd>, which closes it.

## Reordering without a pointer

Both the queue and the LinkGrabber let you drag rows by a handle. The handle is also **focusable**:
tab to it and use <kbd>↑</kbd> / <kbd>↓</kbd> to move the row; focus stays on the handle after each
move, in long lists too. NZB and torrent import rows share the LinkGrabber's order and move the
same way.

Two moves are refused with a stated reason rather than silently doing nothing:

- reordering while a **filter** is active — the visible list is not the whole package;
- moving a package **out of its priority tier** — set the priority first.

## Column widths without a pointer

The column edges in the header of the download list and the LinkGrabber are focusable too: tab to
one and use <kbd>←</kbd> / <kbd>→</kbd> to move it (<kbd>Shift</kbd> for larger steps), and
<kbd>Enter</kbd> to reset that column. A screen reader announces each edge as a separator with the
column's name and its current width. See [Column widths](download-queue#column-widths).

See [The download queue](download-queue).

## Live regions

Changes that happen without you doing anything — a transfer finishing, a captcha arriving, a bulk
action completing — are announced through a live region rather than only appearing visually.

Counts are announced too. A long list tells a screen reader its **real** length, not the number of
rows currently drawn.

## Where a label became a glyph

Several row controls are icons so the file name keeps its width on a narrow screen. Each keeps its
word as its accessible name: *Complete* and *Extracted* still read as those words, the priority
arrow announces *Priority: High*, and a subscription row's kind and mode icons carry theirs.
The rate and time left in a queue row, the lock, key and yes/no icons and a torrent's piece bar
are read out by name as well.

## Answering a click captcha without a pointer

A click captcha asks you to click one spot in a picture. The picture is a focusable surface: the
arrow keys move the mark by one pixel, <kbd>Shift</kbd> with them by ten, and <kbd>Enter</kbd>
sends it. Nothing is sent on the click itself, so the mark can be moved as often as you like first.

## Deep links

Every settings page has its own address — `/settings/usenet`, `/settings/bandwidth` — so a page
can be bookmarked, linked to and reached directly. `/settings` is the overview of all of them; an
address naming no page lands on the overview.

## Theme and contrast

Light, dark or system, chosen under **Settings → Interface → This browser** or from the footer. Beside it, a
**Colour theme** on the same tab changes the accent and the greys for this browser —
Signal (default), Ocean, Violet, Forest, Rose or Amber; every one keeps its accent at a contrast
of at least 4.5:1 in light and in dark, and warnings and errors keep their colours. A field's
border keeps at least 3:1 and its placeholder at least 4.5:1, in both modes and every theme. Nothing depends on
colour alone: a state carries a label, not just a hue.

## Language

English, German, French and Spanish, auto-detected from the browser on the first visit and
switchable at any time. Every user-facing string exists in all four.

Error messages from the service are shown in your language too.

## Byte display

Under **Settings → Interface → Display**, two independent choices:

- **Ladder** — binary (KiB/MiB/GiB) or decimal (KB/MB/GB). Binary is the default.
- **Magnitude** — `Scale automatically`, or a pinned step (byte, kilo, mega, giga, tera, peta).

A pinned magnitude lets a column of sizes be compared straight down — useful with a screen reader.
A pinned figure keeps roughly three significant digits; anything below a thousandth of its unit
reads `<0.001`.

## The browser tab

While something is running, the tab reads `1.5 MiB/s · 3 active · rDownloader`, falling back to
the application name at rest. A rate that cannot be measured is left out.

It is one switch under **Settings → Interface → Display**, on by default — turn it off if a title
that keeps changing is a distraction.

## What a green audit does not prove

Automated checks over every view and settings page and a manual pass found and fixed a set of
issues, but neither proves the interface is usable with every assistive technology in every
configuration.

## Related pages

- [The interface](the-interface)
- [The download queue](download-queue)
- [The LinkGrabber](linkgrabber)
