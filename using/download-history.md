# Download history

The history remembers what you downloaded, even when the package has long left the download list. For each
package you see the name, type, category, folder, size, source addresses, the result and the time.

Open **Statistics & history** and choose the **History** tab, or press <kbd>h</kbd>. You can bookmark it
(`/stats?tab=history`). Old bookmarks to `/history` work too. **Refresh** reloads the list.

## Searching and filtering

1. Enter part of a name or an address under **Search**. Capital letters do not matter.
2. Choose an **Outcome**, a **Type** or a **Period** if you like.
3. Click **Apply filters**. **Reset filters** shows everything again.

The newest entries come first, 50 at a time. **Load more** shows the next ones. The arrow at the end of a row
opens the details: category, folder, when it was added and all addresses.

## Adding an entry again

**Add again** puts the addresses of an entry back into the [LinkGrabber](linkgrabber), as one package with the
same name. They are checked like any links you paste, and your blocklist and rules apply.

- An NZB you imported has no address, so the button is disabled.
- If a secret part of the address was removed, the link may no longer work. The online check tells you.

## What gets an entry

| The package… | Entry |
| --- | --- |
| is loaded, and unpacking and everything after it worked | **Completed** |
| is loaded, but repair, unpacking, a virus scan or the upload failed | **Failed**, with the code of that step |
| could not load any file | **Failed**, with the error of the download |
| is loaded, but [no unpack program was found](post-processing#not-unpacked) | **Not unpacked**. The filter counts it as completed |
| is waiting for another try | None yet |

If you try a package again, it keeps one entry with the latest result. A restart neither loses an entry nor
doubles it.

**The history contains no secrets.** User names, passwords, keys and similar parts of an address are removed or
masked, and so is everything after a `#`. Archive passwords are never stored.

## Exporting the history

Click **Export** and choose *CSV for a spreadsheet* or *NDJSON for scripts*. You get what the filters show, at
most the newest 10,000 entries.

## Retention and clearing

Under **Settings → System → Logs & retention → Download history retention** you set how many entries are kept
(100–100,000, normally 10,000) and for how many days (1–3,650, normally 365). The oldest go first, as soon as one
of the two limits is reached. A change applies within a minute.

> **You cannot undo clearing the history.**

**Clear history** deletes every entry. It asks first and tells you how many there are. Your files, the download
list, the statistics and the logs stay. The audit log records it.

## For automation tools

Sonarr, Radarr and similar programs see the history through the [SABnzbd-compatible
API](automation-tool-compatibility), including packages that have left the list. If such a
program deletes an entry, it disappears only for that program. You still see it here.

Over the [REST API](rest-api) it is `GET /api/v1/history` with `q`, `outcome`, `kind`, `from`,
`to`, `limit` and `offset`. The [MCP](mcp-server) tools are `list_download_history`,
`readd_history_entry` and `clear_download_history`.

## Related pages

- [The download queue](download-queue)
- [The LinkGrabber](linkgrabber)
- [Statistics](statistics)
- [Defaults and limits](defaults-and-limits)
