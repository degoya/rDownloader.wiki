# Statistics

The **Statistics** tab shows what rDownloader has loaded: how many transfers finished or failed, how much data
that was, and from which providers.

It is the first tab of **Statistics & history**. Open it from the sidebar or press <kbd>7</kbd>. The second tab
is the [download history](download-history).

![Statistics & history on its Statistics tab: the ranges from a day to a year as one choice row, the figures for the chosen range, the data transferred per hour, and the tables by kind and by provider](images/screenshots/18-statistics.png)

<a id="the-range"></a>

Choose the time beside the heading: **24 hours**, **7 days**, **30 days** or **1 year**. Everything on the page
follows it, except **All time** and the Usenet table. The figures are saved and survive a restart. What is
happening right now is in the bar at the bottom of the window.

## The six figures

| Tile | What it counts |
| --- | --- |
| **Completed** | Finished transfers |
| **Failed** | Transfers that ended with an error or are blocked |
| **Retries** | How often a transfer was tried again |
| **Transferred** | The amount of data |
| **Turnaround** | The average time from adding a transfer to its end |
| **All time** | All data since the beginning, with the number of transfers |

**Turnaround is not a speed.** It includes all waiting: in the queue, for a retry, a captcha or the schedule.

## The chart and the two tables

**Data transferred** shows bars per hour for 24 hours and per day for longer times.

- **By kind**: HTTP, Usenet, media, gallery, stream recording, torrent, FTP, SFTP and transfers by plugins.
- **By provider**: the provider of the account, or *no account*.

Each row shows Done, Failed, Retried and Data. The names in the first column are the same in every language.

The statistics contain no file names, addresses, hosts or account names.

## Traffic per Usenet server

This table appears if you use Usenet servers. For each server it shows today, the last **7**, **30** and
**365** days, the total and the quota. The day starts at midnight UTC. *Used up* also tells you what happens
now. How to set a quota is on [Usenet](usenet#traffic-and-quota-per-server).

The figures are saved every ten seconds, so a crash loses at most that. They count what the server sent. That
is one to three per cent more than the files and a little for each article, and an article fetched twice counts
twice.

## Retention: hourly figures become daily ones

<a id="where-the-figures-come-from"></a>

The figures are counted per hour. After some time they are added up per day, and later deleted. You set both
under **Settings → System → Logs & retention → Transfer statistics**:

- **Keep hourly figures**: after how many days hours become days.
- **Retention**: how many days the daily figures are kept.

The default values are in [Defaults and limits](defaults-and-limits). **All time** is never changed
by this.

## Starting from zero

> **This cannot be undone.** It also deletes **All time** and the traffic per Usenet server.

Click **Clear** under **Settings → System → Logs & retention → Transfer statistics**. The question tells you
how many entries go. The quota of a Usenet server, the logs, downloads, packages and settings stay. The metrics
below start from zero too. See [Diagnostics and
maintenance](diagnostics-and-maintenance#clearing-logs-audit-records-and-statistics).

## Scraping the same figures

This is for people who watch their servers with Prometheus, a program that collects figures, and Grafana, which
draws them.

1. Create a token under **Settings → Clients & API → API & MCP** and tick only the **Metrics** area. **Such a
   token can read the metrics and nothing else.** An ordinary read-only token does not work here.
2. Let Prometheus read `/api/v1/metrics` at the address of rDownloader.
3. If you like, import the ready [Grafana
   dashboard](https://github.com/degoya/rDownloader/blob/main/packaging/grafana/rdownloader-dashboard.json)
   under *Dashboards → New → Import* and choose your Prometheus data source.

How to run Prometheus beside the container is on [Docker and
NAS](docker-and-nas#monitoring-with-prometheus-and-grafana).

The metrics show:

- the queue by kind and state, and how long downloads have been waiting
- the current speed and active transfers
- finished and failed transfers, data, retries and turnaround by kind and provider
- accounts by provider and blocked hosts
- free, total and blocked space for each storage root

The counters never go back, not after a restart either. Only clearing the statistics resets them.

![Prometheus's query page graphing rdownloader_transfer_rate_bytes_per_second over a stretch of demo downloads: a line for the kind http, rising and falling](images/screenshots/52-prometheus-graph.png)

The dashboard also shows the version and the uptime. You choose the data source and the instance at the top.

![The rDownloader dashboard in Grafana during a stretch of demo downloads: the data source and instance pickers at the top, then version, uptime, downloads waiting in the queue, active runners, the transfer rate and blocked hosts, and below them the transfer rate by kind and the queue by state over time](images/screenshots/50-grafana-dashboard.png)

## Related pages

- [The download queue](download-queue)
- [Defaults and limits](defaults-and-limits)
- [Diagnostics and maintenance](diagnostics-and-maintenance)
- [Accounts, sessions and permissions](accounts-sessions-and-permissions)
