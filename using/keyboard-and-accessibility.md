# Keyboard and accessibility

You can use all of rDownloader without a mouse, including changing the order of lists and working on many entries at once.
The goal is WCAG 2.2, level AA, a standard for accessible web pages.

## Switching the shortcuts on

Shortcuts with a single key are **off by default**, so that a stray key or voice input triggers nothing.

1. Open **Settings → Interface → This browser**.
2. Switch on **Keyboard shortcuts**. This applies to the browser you are using.
3. Press <kbd>?</kbd> to see the list at any time.

While they are on, the tooltip of a button names its key, for example *Enqueue all (E)*. The search with
<kbd>Ctrl</kbd>+<kbd>K</kbd> and the usual keys such as <kbd>Tab</kbd>, the arrow keys, <kbd>Enter</kbd> and
<kbd>Esc</kbd> always work.

![The keyboard shortcuts dialog: the number keys and H to go to the views, the history and Settings, then the actions B, N, P and K, F for the indexer search from any page, A for links in the LinkGrabber or a direct job in Downloads, and E](images/screenshots/21-shortcuts-help.png)

## Global shortcuts

The number keys follow the sidebar from top to bottom.

| Key | Goes to |
| --- | --- |
| <kbd>1</kbd> | Downloads |
| <kbd>2</kbd> | LinkGrabber |
| <kbd>3</kbd> | Streams |
| <kbd>4</kbd> | Subscriptions |
| <kbd>5</kbd> | Remote jobs |
| <kbd>6</kbd> | Automation |
| <kbd>7</kbd> | Statistics & history |
| <kbd>h</kbd> | The history, the second tab under <kbd>7</kbd> |
| <kbd>8</kbd> | Logs |
| <kbd>9</kbd> | Audit log |
| <kbd>0</kbd> | Settings |

<a id="deep-links"></a>

Every settings page also has its own address that you can bookmark. See
[Addresses of the settings pages](settings-overview#addresses-of-the-settings-pages).

These keys work in every view:

| Key | What it does |
| --- | --- |
| <kbd>Ctrl</kbd>+<kbd>K</kbd> (<kbd>⌘</kbd>+<kbd>K</kbd> on a Mac) | Opens the [search](the-interface#search), also from a text field |
| <kbd>/</kbd> | Opens the search |
| <kbd>p</kbd> | Starts or pauses all downloads. Ends a timed pause |
| <kbd>n</kbd> | Imports files: NZB, torrent, containers, link lists |
| <kbd>f</kbd> | Opens the [indexer search](indexers) in the LinkGrabber |
| <kbd>b</kbd> | Makes the sidebar narrow or wide |
| <kbd>x</kbd> | Closes the dialog, like <kbd>Esc</kbd> |
| <kbd>?</kbd> | Shows all shortcuts |

These keys work in one view only:

| Key | View | What it does |
| --- | --- | --- |
| <kbd>a</kbd> | Downloads | Opens **Direct job** |
| <kbd>k</kbd> | Downloads | Removes completed packages from the list. The files stay. Asks first |
| <kbd>a</kbd> | LinkGrabber | **Add links** |
| <kbd>e</kbd> | LinkGrabber | **Enqueue all**. Asks if there are duplicates |
| <kbd>w</kbd> | LinkGrabber | **Add paused**. Asks if there are duplicates |
| <kbd>r</kbd> | LinkGrabber | **Delete all**. Always asks first |

**Answering a question.** Press the same key again to say yes, for example <kbd>k</kbd> twice. <kbd>x</kbd> or
<kbd>Esc</kbd> cancels.

**When the keys do nothing:**

- while you type in a text field. There, <kbd>x</kbd> types an x, so close the dialog with <kbd>Esc</kbd>
- while a dialog is open, except <kbd>x</kbd>
- while the button that belongs to the key is greyed out

A dialog that you must answer, such as a captcha, cannot be closed with <kbd>x</kbd> or <kbd>Esc</kbd>.

If no indexer is switched on, <kbd>f</kbd> takes you to the link to the indexer settings. The search field in Downloads has
no key. <kbd>Ctrl</kbd>+<kbd>F</kbd> remains the search of your browser.

## Selecting several entries

Tick a box, then hold <kbd>Shift</kbd> and tick a later one to select everything between them.
<kbd>Shift</kbd>+<kbd>Space</kbd> on a focused box does the same.

## Reordering without a pointer

In Downloads and in the LinkGrabber each row has a handle for dragging. Go to it with <kbd>Tab</kbd> and move the row with
<kbd>↑</kbd> and <kbd>↓</kbd>. The focus stays on the handle. NZB and torrent rows move the same way.

This does not work:

- while a filter is set, because you do not see the whole list
- while Downloads is sorted by a column. Choose **Back to queue order** first
- out of the group with the same priority. Change the priority first

## Column widths without a pointer

Go to the edge of a column heading with <kbd>Tab</kbd>. Then:

- <kbd>←</kbd> and <kbd>→</kbd> change the width, with <kbd>Shift</kbd> in larger steps
- <kbd>Enter</kbd> resets the column

This works in Downloads and in the LinkGrabber. See [Column widths](download-queue#column-widths).

## Answering a click captcha without a pointer

A click captcha asks you to click one spot in a picture. Go to the picture with <kbd>Tab</kbd>. The arrow keys move the mark
by one pixel, with <kbd>Shift</kbd> by ten. <kbd>Enter</kbd> or <kbd>Space</kbd> sends it. Until then you can move the mark as often as you like,
also with the mouse.

<a id="live-regions"></a>
<a id="where-a-label-became-a-glyph"></a>

## With a screen reader

- **Changes are announced**, for example when a download finishes, a captcha arrives or an action is done.
  <kbd>p</kbd> says what it did, such as *3 transfers were paused*.
- **Long lists** tell their real length, not only the rows on the screen.
- **Icons have names.** This includes states, priorities, the lock, key and yes/no icons, the speed and the time left, the
  type of a subscription and the piece bar of a torrent. Buttons with a shortcut also announce their key.
- **Column edges** are announced with the name and the width of the column.
- **Skipping the sidebar:** the first element on every page is a link to the content.

<a id="byte-display"></a>
<a id="the-browser-tab"></a>

For comparing sizes by ear, choose a [fixed data size unit](the-interface#sizes-tab-title-and-lists).
Every size is then shown in the same unit. If a changing tab title disturbs you, switch it off in the same place.

<a id="theme-and-contrast"></a>

## Colours and contrast

- Every [colour theme](the-interface#make-it-yours) keeps a contrast of at least 4.5:1 for its accent and
  for hints in empty fields, in light and in dark. The border of a field has at least 3:1.
- Nothing depends on colour alone. Every state also has a label.
- If your system is set to reduced motion, the search jumps to a setting instead of scrolling.

<a id="language"></a>

All texts, including error messages from the service, appear in the language you choose under
[Make it yours](the-interface#make-it-yours).

<a id="what-a-green-audit-does-not-prove"></a>

## What has not been tested

The views and settings pages were checked with automatic tests and by hand, and problems found were fixed. That does not
prove that rDownloader works with every aid in every setup.

## Related pages

- [The interface](the-interface)
- [The download queue](download-queue)
- [The LinkGrabber](linkgrabber)
