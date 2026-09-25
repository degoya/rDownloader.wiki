# Keyboard and accessibility

rDownloader targets **WCAG 2.2 level AA**. Everything the interface can do is reachable without a
pointer, including the two things list interfaces usually get wrong: reordering and bulk actions.

## Global shortcuts

![The keyboard shortcuts dialog: the number keys 1 to 0 for the views and Settings, and B, N, P and ? for actions](images/screenshots/21-shortcuts-help.png)

Press <kbd>?</kbd> anywhere for the list.

| Key | Action |
| --- | --- |
| <kbd>1</kbd> | Go to Downloads |
| <kbd>2</kbd> | Go to LinkGrabber |
| <kbd>3</kbd> | Go to Streams |
| <kbd>4</kbd> | Go to Subscriptions |
| <kbd>5</kbd> | Go to Remote jobs |
| <kbd>6</kbd> | Go to Automation |
| <kbd>7</kbd> | Go to Statistics |
| <kbd>8</kbd> | Go to Logs |
| <kbd>9</kbd> | Go to the audit log |
| <kbd>0</kbd> | Go to Settings |
| <kbd>b</kbd> | Collapse or expand the sidebar |
| <kbd>n</kbd> | Import NZB/torrent |
| <kbd>p</kbd> | Start or pause all downloads |
| <kbd>?</kbd> | Show keyboard shortcuts |

The navigation keys are the sidebar, read top to bottom: <kbd>1</kbd> through <kbd>9</kbd> and
then <kbd>0</kbd> for Settings, the last entry. Learning them costs one glance at the sidebar.

> **Changed in 1.2.0.** Statistics, Logs and the audit log had no number before; they now have
> <kbd>7</kbd>, <kbd>8</kbd> and <kbd>9</kbd>. Settings moved from <kbd>7</kbd> to <kbd>0</kbd>,
> and the sidebar switch moved from <kbd>0</kbd> to <kbd>b</kbd>.

<kbd>b</kbd> does what the switch in the sidebar header does. On the collapsed 64 px rail that
switch wears the rDownloader mark, is named *Expand sidebar*, and is the same element in both
states — so pressing it with a keyboard does not cost you your focus.

<kbd>p</kbd> says out loud what it did: *3 transfers were paused*, not a silent state change.

Shortcuts are suppressed while a dialog is open or a text field, textarea or editable element has
focus — so typing `n` into a package name does not open the import dialog.

## Reordering without a pointer

Both the queue and the LinkGrabber let you drag rows by a handle. The handle is also **focusable**:
tab to it and use <kbd>↑</kbd> / <kbd>↓</kbd> to move the row. Long lists render only the rows near
the viewport, so the handle you are holding is pinned in place and focus returns to it after each
move — otherwise a keyboard reorder would end one keypress in. NZB and torrent import rows share
the LinkGrabber's one manual order, so they move the same way.

Two moves are refused with a stated reason rather than silently doing nothing:

- reordering while a **filter** is active — the visible list is not the whole package;
- moving a package **out of its priority tier** — set the priority first.

See [The download queue](download-queue).

## Live regions

Changes that happen without you doing anything — a transfer finishing, a captcha arriving, a bulk
action completing — are announced through a live region rather than only appearing visually.

Counts are announced too: "3 transfers were paused" rather than a silent state change. A long list
tells a screen reader its **real** length, not the size of the rendered window.

## Where a label became a glyph

Several row controls were reduced to icons so that the file name — a row's first obligation —
keeps its width on a narrow screen. Each one kept its word as its accessible name: *Complete* and
*Extracted* still read as those words, the priority arrow announces *Priority: High*, and a
subscription row's kind and mode glyphs carry theirs. Nothing in the interface relies on colour
alone: a state carries a label, not just a hue.

## Answering a click captcha without a pointer

A click captcha asks you to click one spot in a picture. The picture is a focusable surface: the
arrow keys move the mark by one pixel, <kbd>Shift</kbd> with them by ten, and <kbd>Enter</kbd>
sends it. Nothing is sent on the click itself, because a wrong spot fails the download — the mark
can be moved as often as you like first.

## Deep links

Every settings page has its own address — `/settings/usenet`, `/settings/bandwidth` — so a page
can be bookmarked, linked to and reached directly. `/settings` is the overview of all of them,
and older `?tab=` links redirect to the page they name. An address naming no page lands on the
overview rather than on a guess.

Only the page on screen is mounted, so a card on one page does not keep polling while another is
open.

## Theme and contrast

Light, dark or system, chosen under **Settings → Interface** or from the footer. The palette is
designed for both; nothing depends on colour alone to convey meaning — states carry a label, not
just a hue.

## Language

English, German, French and Spanish, auto-detected from the browser on the first visit and
switchable at any time. Every user-facing string exists in all four.

Backend errors carry stable `code` values, translated on the client — so an error message is in
your language, not in the server's.

## Byte display

Under **Settings → Interface**, two independent choices:

- **Ladder** — binary (KiB/MiB/GiB) or decimal (KB/MB/GB). Binary is the default.
- **Magnitude** — `Scale automatically`, or a pinned step (byte, kilo, mega, giga, tera, peta).

A pinned magnitude lets a column of sizes be compared straight down without arithmetic — useful
with a screen reader, where scanning back and forth is expensive. A pinned figure keeps roughly
three significant digits, and anything below a thousandth of its unit reads `<0.001` rather than a
`0.000` that would say nothing.

## The browser tab

While something is running, the tab reads `1.5 MiB/s · 3 active · rDownloader`, falling back to
the application name at rest. A rate that cannot honestly be measured is left out rather than
printed as a placeholder.

It is one switch under **Settings → Interface**, on by default — turn it off if a title that keeps
changing is a distraction.

## What a green audit does not prove

The project is explicit about this: automated checks and a manual pass found and fixed a set of
issues, but neither proves the interface is usable with every assistive technology in every
configuration. The repository documents what was verified, how, and what was not.

**Reference in the repository:**
[`docs/accessibility.md`](https://github.com/degoya/rDownloader/blob/main/docs/accessibility.md)

## Related pages

- [The interface](the-interface)
- [The download queue](download-queue)
- [The LinkGrabber](linkgrabber)
