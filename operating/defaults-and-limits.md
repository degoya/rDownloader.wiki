# Defaults and limits

All default values and limits in one place. Where a range is given, you can change the value within it.

[What a restart does not keep](#what-is-not-persisted) is at the end.

## Where the settings live

**Settings** opens an overview of all pages, in six groups. Each page has an address of its own, for example
`/settings/bandwidth`, so you can bookmark it.

| Group | Pages |
| --- | --- |
| **General** | Queue & retries · Interface |
| **Downloads** | Hotfolders · LinkGrabber · Storage & rules · Post-processing · Bandwidth · Unattended operation |
| **Sources & protocols** | Services · Accounts · Captcha & solver · Site rules · Usenet · BitTorrent · Media · FTP, SFTP, WebDAV & S3 |
| **Integrations** | Plugins · Tools · Notifications · Clients & API |
| **Network & security** | Network · Security |
| **Administration** | Backup & restore · System · About rDownloader |

## Queue and transfers

| Setting | Default / limit |
| --- | --- |
| Simultaneous downloads | 3 |
| HTTP chunks per file | 4 |
| Connections per host | 6; `0` lifts the limit |
| Package by package | off |
| Usenet connections per server | `0` = as many as the server allows |
| Usenet files at once | `0` = automatic, 2–8. Or a fixed number, 1–8. Together they count as one of the simultaneous downloads |
| Retries per file | 11, configurable 0–100. Waiting for a hoster's limit or IP block does not count. After 16 MiB or 5 % of the file, whichever is less, the count starts anew |
| Retries after minutes | 3 (after 1, 2 and 4 minutes), configurable 0–10. With `0` the long wait comes at once |
| Long wait between retries | 30 minutes, configurable 1–1440 |
| An HTTP(S) server that does not answer | Two minutes for the answer and for each further piece, then a retry |
| A Usenet server that does not answer | 30 seconds until signed in, then the next connection or server |
| Measuring free space | One second. A disk that does not answer counts as not measurable |
| Waits in a row for a hoster's limit | 48. One hour each if the hoster names no time, 15 minutes for an IP block |
| Automatic retry of failed downloads | Disabled; when on, after 6 hours (1–24), 3 rounds per download (0–100, `0` = no limit) |
| Global download limit | Unlimited |
| Upload limit for all uploads, also per bandwidth profile | Unlimited |
| SHA-256 generation | Enabled |
| Links from one folder or document | 1,000. A message says how many more there are |
| WebDAV upload, per file | 60 MiB. For larger files use [rclone](post-processing-reference#webdav-and-other-plugin-destinations) |
| Import history | Retained |
| Mirror recognition | Enabled |
| Automatic removal of finished packages | Disabled; when on, after 24 hours, configurable 1–720 |
| Packages with errors on automatic removal | Kept |
| Downloads during post-processing | Paused |

## Post-processing

| Setting | Default / limit |
| --- | --- |
| Global post-processing level | `+Unpack` |
| Post-process only verified packages | On |
| SFV verification | On |
| Deleting PAR2 files after the repair | Off |
| Unpacking archives inside archives | Off. At most 3 further rounds |
| Refuse archive tools of unknown version | Off |
| Maximum archive entries | 20,000 |
| Maximum extracted archive size | 100 GiB |
| Files up to this size can count as samples | 300 MiB |
| Script timeout | 3,600 seconds |

## Media, galleries and recordings

| Setting | Default / limit |
| --- | --- |
| Parallel media jobs | 2, configurable 1–8 |
| Media probe timeout | 60 seconds, configurable 5–600 |
| Media pause between requests / before each download | 0 seconds (off), configurable 0–600 |
| Videos taken from one playlist or channel | 200. A longer one is cut, and its package says so |
| Parallel gallery jobs | 2, configurable 1–8 |
| Stream check interval | 120 seconds, configurable 60–3,600 |
| Parallel recordings | 2, configurable 1–8 |
| Concurrent recordings per channel | 1 |

## Services

| Setting | Default |
| --- | --- |
| Torrent, Usenet, media, galleries, recordings, remote transfer | All enabled |

## BitTorrent

| Setting | Default |
| --- | --- |
| Data sharing with peers | **Disabled** |
| Seeding | Disabled |
| Target ratio | 1.0 when seeding is enabled |
| Peer port | Random |
| Upload limit | Unlimited |
| Active torrent downloads | 4, configurable 1–32 |
| Active seeds | No limit |
| Asking trackers for seeders and leechers | 8 trackers at a time, at most 30 seconds each |
| Trackers on your own network | Not contacted |

## File size limits

| Item | Limit |
| --- | --- |
| NZB file | 64 MiB |
| `.torrent` file | 16 MiB |
| A file sent as JSON (REST or MCP) | 48 MiB |
| A request to the REST API | 2 MiB. With a file 65 MiB, with browser cookies a little over 8 MiB |
| Links in one pasted text | 10,000 |
| Entries in one bulk request (online check, re-resolve, export) | 500 |
| Calls in one aria2 JSON-RPC request | 100 |
| `.sfv` index | 4 MiB |
| A `.torrent` or `.nzb` handed to a remote job | 16 MiB |
| Files from one MEGA folder link | 1,000. A larger folder is refused, not cut |
| Entries in the review of an FTP or SFTP folder | 5,000. A larger folder is cut, and the review says so |
| Links the browser extension or capture agent sends at once | 100 |
| Request headers stored with a captured link | 32, only from a fixed list |
| One captured header or text field | 4,096 characters |
| `rdownloader://` links per address | 50, and 8,192 characters |

## Hosters and captchas

| Setting | Default / limit |
| --- | --- |
| Concurrent free downloads | 1 per hoster |
| Captcha answer timeout | 180 seconds, configurable 15–600 |
| A captcha page in your browser that shows no captcha | The wait ends after 15 seconds |
| A request to take a session over from the browser | Waits five minutes |
| Pause after an IP block | 15 minutes if the hoster names no time |
| Reconnect | Disabled |

## Authentication

| Setting | Default |
| --- | --- |
| Session without use | Ends after 12 hours, configurable 1–720 |
| Session in all | Ends 30 days after signing in, at most 90 |
| Administrator password | At least 10 characters |
| Second factor (TOTP) | Off. You get ten recovery codes, each for one use |
| Passkeys | None. Independent of the second factor |
| Limit for failed sign-ins | Per address, plus a delay for all of at most 2 seconds |
| Trusted proxies | None |
| Session cookie | Automatic, follows the external URL |

## Watched folders

| Setting | Default / limit |
| --- | --- |
| Poll interval, all watched folders | 30 seconds, configurable 5–3,600 |

## Logs, audit and statistics

| Setting | Default | Range |
| --- | --- | --- |
| Log level | Info | Error, Warning, Info, Debug. `RUST_LOG` overrides it |
| Debug for a while | — | 15, 30 or 60 minutes, one area |
| Log lines per plugin call | 50 | fixed. The rest is counted in one warning |
| Log records kept | 20,000 | 1,000 – 500,000 |
| Log days kept | 14 | 1 – 365 |
| Audit records kept | 100,000 | 10,000 – 2,000,000 |
| Audit days kept | 365 | 30 – 3,650 |
| Hourly transfer figures kept | 30 days | 1 day up to the retention |
| Daily transfer figures kept | 365 days | 7 – 3,650 |
| Download history entries kept | 10,000 | 100 – 100,000 |
| Download history days kept | 365 | 1 – 3,650 |
| Scripts in a full backup | 2,000 files and 256 MiB | fixed. More is left out |
| Archive password list in a full backup | 16 MiB | fixed. A larger one is left out |
| Newest backup before an update, once the update has proved itself | 14 days | 0 (for good) – 3,650 |
| Compiled plugin code kept in `plugin-cache/` | 256 MiB | fixed |
| Skipped or dismissed subscription entries kept whole | 30 days | 0 (for good) – 3,650 |
| Stored service events (progress is not stored) | 30 days | fixed |
| OpenTelemetry trace export | Disabled | — |
| OpenTelemetry timeout | 5 seconds | 1 – 60 |

Where there is a limit for the number and one for the days, the one reached first applies. Lines of the
level `trace` are never stored.

## Interface

| Setting | Default |
| --- | --- |
| Byte units | Binary (KiB/MiB/GiB) |
| Size of the unit (KiB, MiB, GiB) | Chosen automatically |
| State in the browser tab | Enabled |
| Packages start closed in the Downloads | Enabled |
| Packages start closed in the LinkGrabber | Off |
| Schedule time zone | From the setup assistant, normally that of your browser. Otherwise `Europe/Berlin` |
| Theme | System |
| Language | Auto-detected from the browser |
| Subscription hits in the LinkGrabber | List, per subscription |
| Cards turn by themselves | Off, per subscription. Six seconds per page when on |
| Card aspect ratio | 2:1, per subscription |

## Addresses and ports

| Item | Default |
| --- | --- |
| Web interface and API | `127.0.0.1:8710` |
| Capture agent (Click'n'Load) | `127.0.0.1:9666` and `[::1]:9666`, loopback only |
| Docker listen address | `0.0.0.0:8710` |

## External tools

| Setting | Default |
| --- | --- |
| Managed tool versions | Disabled |
| Tool manifest | The built-in one. You can enter another address |
| Compatibility rule overrides | None |

All three are under **Settings → Tools → Managed tools**. The
[search order](external-tools#where-a-tool-is-looked-up) and the
[minimum versions](external-tools#the-minimum-versions) are on [External tools](external-tools).

## What is not persisted

Everything important survives a restart. Only these things are kept in memory and are gone afterwards:

- **An open captcha.** The download goes back to the queue and asks for a new one.
- **A request to take a session over from the browser.** Click **Take over from browser** again.
- **A running IP block.** The first free link of that hoster is tried once more. If the hoster still
  refuses, the block starts again.
- **Missed live updates.** A browser or program that reconnects normally gets what it missed. After a
  restart it is told that there is nothing to catch up on.

## Related pages

- [The download queue](download-queue)
- [Post-processing](post-processing)
- [Accounts, sessions and permissions](accounts-sessions-and-permissions)
- [External tools](external-tools)
- [Troubleshooting](troubleshooting)
