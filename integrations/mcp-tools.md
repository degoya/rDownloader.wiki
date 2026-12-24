# MCP tools

This page lists every tool of the [MCP server](mcp-server) by subject. You do not need it to use an assistant: it
finds the tools by itself. It helps you decide which rights to give, and it helps you build a client of your own.

What stays out is under [What is deliberately not a tool](mcp-server#what-is-deliberately-not-a-tool).

## How the tools behave

- **Ids:** wherever a tool needs an id, a listing tool gives it.
- **Lists come in pages.** For downloads, packages and the LinkGrabber the answer is `{items, total, truncated}`: 50
  entries, up to 200 with `limit`, starting at `offset`. `total` is the length of the whole list. `list_nzb_imports`
  returns everything unless you give `limit` (1 to 1,000) or `offset`.
- **Changes keep the rest.** A tool that updates something changes only the fields you give. `clear` names fields to
  set back to their default.
- **Same rules as elsewhere.** The tools check the same things and return the same error codes as the
  [REST API](rest-api).
- **Tools marked "asks first"** need a [second call to confirm](mcp-server#clearing-asks-you-first).

## Adding links

**Right:** `api:intake`, unless a tool names another.

**Links to hosters go through the LinkGrabber:** `collect_links`, then `check_links`, then `enqueue_collector`. Direct
HTTP(S) links and magnet links can go straight to `add_downloads`.

| Tool | What it does |
| --- | --- |
| `collect_links` | Puts up to 10,000 links into the LinkGrabber. With `enqueue`, what is online is queued after the check; `start_paused` adds it paused. One folder or document brings up to 1,000 links; `crawled_left_out` counts the rest |
| `check_links` | Checks links again, up to 500 ids at once. Needs `api:queue` |
| `list_collector` | Lists the packages in the LinkGrabber. Needs `api:queue` |
| `enqueue_collector` | Queues packages. Names free downloads and, for each package that failed, its error code. Needs `api:queue` |
| `add_downloads` | Adds direct links and magnets to the download list. `paused` adds them paused |
| `import_container` | Imports a `.dlc`, `.rsdf`, `.ccf` or `.rdlinks`. Takes a `passphrase`; `enqueue: true` queues after the check |
| `import_torrent` | Imports a `.torrent` |
| `import_nzb` | Imports an `.nzb` for review |

The three imports take the file as base64 in `content`, up to **48 MiB**. A larger one is refused with
`container.too_large`. More than 10,000 links are refused with `collector.too_many_links`.

## Links in the LinkGrabber

**Right:** `api:queue`, unless a tool names another.

| Tool | What it does |
| --- | --- |
| `list_candidates` | Lists the links with the ids that the other tools need |
| `update_candidate` | Changes the file name or the media variant |
| `move_candidates` | Moves links to another package |
| `reorder_candidates` | Changes the order of links |
| `delete_candidates` | Deletes links |
| `clear_linkgrabber` | Empties the whole LinkGrabber **without asking** |
| `enqueue_candidate` | Queues a single link |
| `get_candidate_details` | Reads the formats of a media link, the files of a torrent or a folder listing |
| `set_candidate_plan` | Chooses formats or files. For media also the audio format (MP3, M4A, Opus, FLAC), a section and the pauses between requests |
| `preview_candidate_media` | Shows what a media choice would give |
| `resolve_candidate_torrent` | Loads the file list of a magnet link |
| `set_candidate_mirror` | Chooses a mirror, takes the choice back or ungroups the mirrors |
| `get_mirror_preference`, `set_mirror_preference` | Preferred quality and language, and hidden hosters (`hidden_hosters`) |
| `unhide_candidates` | Shows links that a LinkFilter rule hid, so that they are queued with their package |

## Packages and NZBs in the LinkGrabber

**Right:** `api:queue`, unless a tool names another.

| Tool | What it does |
| --- | --- |
| `update_collector_package`, `update_collector_packages` | Change one or several packages |
| `delete_collector_package` | Deletes a package |
| `regroup_collector` | Works out the automatic packages again |
| `reorder_collector` | Changes the order |
| `list_nzb_imports`, `get_nzb_import` | List the NZB imports, read one with its files |
| `update_nzb_import`, `enqueue_nzb_import`, `delete_nzb_import` | Change, queue or delete an NZB import |

## LinkFilter rules

**Right:** `api:config`, unless a tool names another.

| Tool | What it does |
| --- | --- |
| `list_link_filters` | Lists the rules in the order they are asked |
| `create_link_filter` | Adds a rule at the end |
| `update_link_filter` | Changes a rule |
| `delete_link_filter` | Deletes a rule. The links it hid are shown again |
| `reorder_link_filters` | Changes the order |
| `apply_link_filters` | Uses the rules on the links already in the LinkGrabber. **A delete rule deletes.** `dry_run` only counts. Needs `api:queue` |

Conditions and actions are the same as [in the settings](linkgrabber#linkfilter-rules).

## Release pages

**Right:** `api:intake` to list and fetch releases, `api:queue` for the rest.

A [site rule](site-rules) can show the releases of a page before it fetches any links.

| Tool | What it does |
| --- | --- |
| `list_page_entries` | Lists the releases of a page with season, episode, resolution, language and hoster. Fetches nothing |
| `list_page_picks`, `get_page_pick` | List the pages that wait for a choice, read one |
| `resolve_page_entries` | Fetches the chosen releases one after the other. Answers at once |
| `cancel_page_pick` | Stops fetching |
| `discard_page_pick` | Removes the page from the list |

- If a release needs a captcha, **a person solves it**. Meanwhile the release reads `captcha` and the page
  `waiting_for_captcha`. Rules without a captcha, such as `blender-releases`, finish at once.
- A page given to `collect_links`, or handed in from the clipboard, the browser extension or Click'n'Load, lands on the
  same list. The answer is `site_rules.pick_waiting`, which is not an error. Listing the same page again keeps its list.
- If the list is gone, the answer is `site_rules.pick_not_found` with a `reason`: `discarded`, `evicted` or `unknown`. List the
  page again.

## Site rules

**Right:** `api:config`, unless a tool names another.

| Tool | What it does |
| --- | --- |
| `list_site_rules` | Lists the rules and where each comes from |
| `set_site_rule_enabled`, `set_site_rule_group_enabled` | Switch a rule or a group on or off |
| `create_site_rule`, `update_site_rule`, `delete_site_rule` | Create, change or delete a rule |
| `test_site_rule` | Tries a rule on a real page without saving it, and answers the packages with their links and mirrors |
| `restore_site_rule_examples` | Brings back the rules that come with rDownloader, switched off. Leaves existing ones alone |

The descriptions of the tools explain the format, so an assistant can write, test and save a rule. Its rules are marked as
written through MCP. Exporting and importing rules is done in the web interface.

## Downloads and packages

**Right:** `api:read` to look, `api:queue` to change, unless a tool names another.

| Tool | What it does |
| --- | --- |
| `list_downloads`, `get_download` | List the downloads, read one |
| `list_packages` | Lists the packages. `extraction_result` is `not_unpacked` if [no unpack program was found](post-processing#not-unpacked) |
| `search_queue` | Finds packages and files by a part of their name |
| `get_status_summary` | Sums up the state of the queue |
| `get_download_sources` | Lists the mirrors of a Metalink download and their state |
| `control_downloads` | `pause`, `resume`, `cancel` or `remove`. `reset` loads again from the start and **discards the partial data**. **`reset_delete_files` also deletes the finished file for good, without asking** |
| `delete_packages` | Removes packages from the list. With `delete_files` also their files; **this asks first** |
| `export_packages` | Returns packages as an `.rdlinks` or `.crawljob` file. **The file contains the archive passwords.** A `passphrase` encrypts an `.rdlinks`; a `.crawljob` is always readable. Needs `api:queue` |
| `reresolve_downloads` | Uses the plugin version installed now for the next start. `check_now` checks at once, except hosters without an account |
| `rename_download` | Renames a file |
| `update_package`, `update_packages` | Change one or several packages |
| `rename_package_folder` | Renames the folder of a package |
| `reorder_packages`, `reorder_downloads` | Change the order |
| `clear_finished_packages` | Removes completed or failed packages. **For failed ones it deletes the files too**, while `clear_failed_delete_files` is on (the default). A package that is not unpacked stays, unless you clear the whole list |
| `reset_package` | Starts a failed package from zero. **Deletes what it put on disk** |
| `extract_downloads`, `extract_packages` | Unpack now. This also finishes a package that is not unpacked, once the program is there |
| `get_package_postprocess` | Reads the post-processing of a package |

## Pausing, speed and times

**Right:** `api:read` to look, `api:queue` to change, unless a tool names another.

| Tool | What it does |
| --- | --- |
| `pause_queue` | Pauses the queue for `minutes` or `until` a time. It resumes by itself |
| `get_queue_pause` | Reads the pause, also one from the schedule (`schedule_pause`), and the stop mark |
| `resume_queue` | Ends the pause |
| `set_stop_mark`, `clear_stop_mark` | Pause the queue once a certain download or package is done. One mark at a time |
| `set_package_start_after` | Holds a package back until a certain time. Without a time, it is released |
| `get_bandwidth_status` | Says which profile is active and who chose it |
| `list_bandwidth_profiles` | Lists the profiles. Needs `api:config` |
| `switch_bandwidth_profile` | Switches a profile on until the schedule changes, until a time or until you switch back. Needs `api:config` |
| `return_to_bandwidth_schedule` | Goes back to the schedule. Needs `api:config` |
| `get_package_speed_limit`, `set_package_speed_limit` | The speed limit of one package. Not for packages with a torrent |
| `get_package_download_window`, `set_package_download_window` | The weekly times of a package, and *ignore the schedule's pause*. Without its own, it follows the category |
| `set_category_download_window` | The weekly times of a category. Needs `api:config` |

To download although a profile pauses everything, switch to another profile.

## Name collisions and duplicates

**Right:** `api:read` to look, `api:queue` to change, unless a tool names another.

| Tool | What it does |
| --- | --- |
| `list_collision_policies` | Lists what happens when a file name is taken |
| `set_category_collision_policy` | Sets this for a category. Needs `api:config` |
| `get_package_collision_policy`, `set_package_collision_policy` | The same for a package: rename, skip, overwrite, compare or ask |
| `list_collision_prompts` | Lists downloads that wait for a decision |
| `decide_collision` | Decides: rename, skip or overwrite. Overwriting is recorded in the audit log |
| `get_download_duplicates` | Finds the same source in the queue and the same content on disk |
| `lookup_duplicates` | Checks addresses before they are queued. With `duplicates_include_history`, also against the history. Needs `api:queue` |
| `dedupe_download` | Replaces a finished file by a hard link to an identical one |
| `get_storage_reuse` | Says what each kind of transfer can reuse from the disk |
| `get_link_support` | Tests which storage roots support hard links |
| `list_storage_operations` | Lists verified moves and hard links |
| `check_content_index` | Compares the list of known contents with the disk. Needs `api:queue` |
| `clear_storage_operations`, `clear_content_index` | Empty these lists. Ask first. No file is moved or deleted. Need `api:admin` |

## Torrents

**Right:** `api:read` to look, `api:queue` to change, unless a tool names another.

| Tool | What it does |
| --- | --- |
| `get_torrent_details` | Reads one `view`, such as peers, pieces, seeding or trackers |
| `set_torrent_file_plan` | Chooses the files |
| `update_torrent_trackers` | Changes the trackers, or asks them again |
| `set_torrent_seeding` | Seeding goals of a torrent |
| `set_category_seeding` | Seeding goals of a category. Needs `api:config` |
| `stop_seeding` | Stops seeding |
| `recheck_torrent` | Checks the files again |
| `move_torrent` | Moves the files to a folder below a storage root |
| `get_torrent_engine` | Reads what the torrent engine can do and its network state |
| `list_network_interfaces` | Lists the network interfaces. Needs `api:config` |
| `test_torrent_port` | Tests the incoming port from this machine only. Needs `api:config` |

## Indexer search

**Right:** `api:intake`, unless a tool names another.

| Tool | What it does |
| --- | --- |
| `list_indexers` | Lists the indexers you set up. Needs `api:secrets` |
| `search_indexers` | Searches by term, or with `search_type` `tv` (season, episode, TVDB, TVmaze, IMDb) or `movie` (IMDb, TMDb) |
| `grab_indexer_results` | Puts hits into the LinkGrabber for review |

One request goes out per indexer and page. The key of an indexer is used but never shown. `download` contains a placeholder instead.

## Remote jobs

**Right:** `api:secrets`, unless a tool names another.

See [Remote jobs](remote-jobs).

| Tool | What it does |
| --- | --- |
| `list_remote_job_providers` | Lists the providers that can take a job. `container: nzb` means NZB files too. Needs `api:config` |
| `list_remote_jobs` | Lists the jobs |
| `submit_remote_job` | Hands over a magnet, an address, or a `.torrent` or `.nzb` as base64 in `container` (up to 16 MiB) |
| `submit_nzb_import_remote_job` | Hands over an NZB import from the LinkGrabber |
| `submit_package_remote_job` | Hands over the NZB of a queued package |
| `hand_over_collector_package` | Hands over every link of a LinkGrabber package. Names what stayed and why |
| `hand_over_subscription_item` | Hands over a hit of a subscription that waits for review, as an NZB file |
| `choose_remote_job_entries` | Chooses the files of a job |
| `forget_remote_job` | Removes one job from your list only. Nothing is deleted at the provider |
| `clear_remote_jobs` | The same for all jobs, or those of one provider and state. Running ones stay. Asks first |

## Subscriptions and streams

**Right:** `api:config`, unless a tool names another.

| Tool | What it does |
| --- | --- |
| `list_subscriptions`, `create_subscription`, `update_subscription`, `delete_subscription` | Manage subscriptions, also their view (`view`, `autoplay`, `card_ratio`) and whether entries may point into your own network (`allow_local_network`) |
| `set_subscription_enabled` | Switches a subscription on or off |
| `poll_subscription` | Looks for new entries now. Needs `api:queue` |
| `get_subscription_review_summary` | Says how many hits wait |
| `list_subscription_items`, `list_subscription_runs` | List the hits and the runs |
| `review_subscription_item` | Queues or dismisses one hit |
| `review_pending_subscription_items` | Queues or dismisses the open hits. `until` takes the `newest_discovered_at` of your last list, `item_ids` only certain ones |
| `requeue_subscription_items` | Queues hits again that were already decided |
| `clear_subscription_history` | Clears the decided hits and the runs of a subscription **without asking**. Waiting hits stay. A subscription that queues automatically does not load a cleared hit again; one you review may offer it again |
| `list_stream_channels`, `create_stream_channel`, `update_stream_channel`, `delete_stream_channel` | Manage stream channels |
| `list_stream_schedules`, `create_stream_schedule`, `update_stream_schedule`, `delete_stream_schedule` | Manage recording schedules |
| `list_stream_runs` | Lists the recordings |
| `record_stream_now` | Starts a recording now. Needs `api:intake` |

Subscriptions that run a script can [only be read](mcp-server#scripts-only-with-your-permission).

## Categories, rules and storage

**Right:** `api:config`, unless a tool names another.

| Tool | What it does |
| --- | --- |
| `list_configuration` | Lists one section: categories, storage roots, accounts, proxy profiles, plugins and more |
| `create_category`, `update_category`, `delete_category` | Manage categories |
| `set_category_default_priority` | The priority of new packages in a category: low, normal or high |
| `list_category_rules`, `create_category_rule`, `update_category_rule`, `delete_category_rule` | Manage the rules that sort into categories |
| `test_category_regex` | Tries a pattern on sample names. With `replacement`, also shows the result |
| `preview_category_import` | Shows which categories a SABnzbd or NZBGet configuration would bring. Pass the file **without its server section** |
| `import_categories` | Takes these categories over. Scripts are never taken over |
| `create_storage_root`, `update_storage_root`, `delete_storage_root` | Manage storage roots |
| `list_hotfolders`, `create_hotfolder`, `update_hotfolder`, `delete_hotfolder` | Manage watched folders |
| `get_storage_capacity` | Reads the free space. Needs `api:read` |
| `resume_storage_target` | Goes on with downloads that waited for free space. Needs `api:queue` |

## Post-processing and tools

**Right:** `api:config`, unless a tool names another.

| Tool | What it does |
| --- | --- |
| `list_postprocess_options` | Lists scripts, plugin steps and upload destinations. Needs `api:queue` |
| `list_postprocess_queue` | Lists what is being processed. Needs `api:read` |
| `update_category_postprocess` | Post-processing of a category, with sort templates (`sorting`) and name rules (`package_name_rules`) |
| `preview_category_sorting` | Shows what the templates make of sample names. Nothing is moved |
| `preview_package_name` | Shows the name and folder that the name rules give |
| `test_malware_scanner` | Asks the scanner (clamd) for its version. A new address needs `api:admin` |
| `list_managed_tools` | Lists the external tools. Needs `api:read` |
| `manage_tool` | Installs, activates or rolls back a tool |
| `refresh_tool_manifest` | Looks for new versions of the tools |

## Settings, agent and automations

**Right:** `api:config`, unless a tool names another.

| Tool | What it does |
| --- | --- |
| `get_settings`, `update_settings` | Read and change the settings |
| `get_capture_agent_settings`, `update_capture_agent_settings` | Clipboard pause, shortcuts and game mode of the [desktop agent](capture-agent) |
| `list_automations`, `create_automation`, `update_automation`, `delete_automation` | Manage automations. *Call a webhook* takes only a webhook, e-mail or Apprise target (`automation.target_not_supported`) |
| `toggle_automation` | Switches an automation on or off |
| `get_automation_vocabulary` | Lists the triggers, conditions and actions there are |
| `dry_run_automations` | Tests triggers and conditions, also of an unsaved `draft`. Runs nothing. Needs `api:queue` |
| `list_automation_runs`, `list_automation_versions` | List runs and versions |
| `reset_automation_versions` | Keeps only the current version as version 1. **Deletes the older ones with their runs.** Asks first |

Some settings of `update_settings`:

| Setting | What it is |
| --- | --- |
| `aria2_rpc_enabled` | The [aria2 adapter](automation-tool-compatibility#the-aria2-adapter) |
| `media_sleep_requests_seconds`, `media_sleep_interval_seconds` | Pauses between requests for media |
| `duplicates_include_history` | Look for duplicates in the download history too |
| `multihoster_host_order` | The order of multihosters per hoster |
| `update_auto_install`, `update_auto_install_window` | Automatic updates. Need `api:admin` |
| `restart_when_needed` | Automatic restart. Needs `api:admin` |
| `update_backup_retention_days` | Days the newest backup from before an update stays. Needs `api:admin` |
| `subscription_item_retention_days` | Days a skipped subscription entry stays whole. Needs `api:admin` |

## Accounts, proxies and Usenet servers

**Right:** `api:secrets`, unless a tool names another.

> **The files for the two import previews contain passwords.** If you give such a file to an assistant, its provider
> receives them. Preview and take over accounts and servers in the web interface instead.

No tool reads or sets a password. See [No tool takes or returns a
credential](mcp-server#no-tool-takes-or-returns-a-credential).

| Tool | What it does |
| --- | --- |
| `create_account`, `update_account`, `delete_account` | Manage accounts |
| `list_account_hosters` | Lists the hosters an account covers |
| `set_account_order` | The order of all accounts. It decides [which multihoster gets a link first](hosters-and-accounts#which-account-a-link-goes-to) |
| `preview_account_import` | Shows which accounts a JDownloader 2 account file contains, without passwords |
| `create_proxy_profile`, `update_proxy_profile`, `delete_proxy_profile` | Manage proxy profiles |
| `list_usenet_servers`, `create_usenet_server`, `update_usenet_server`, `delete_usenet_server` | Manage Usenet servers |
| `set_usenet_server_quota` | The traffic quota of a server, and what happens when it is used up |
| `preview_usenet_server_import` | Shows which servers a SABnzbd or NZBGet configuration would bring, without passwords |


## Plugins

**Right:** `api:admin`, unless a tool names another.

| Tool | What it does |
| --- | --- |
| `set_plugin_enabled` | Switches a plugin on or off. Refused with `plugin.short_name_taken` if another plugin that is on has the same short name |
| `uninstall_plugin_version` | Uninstalls one version |
| `remove_superseded_plugin_versions` | Removes all replaced versions, except those a download still needs |
| `list_plugin_executions` | Lists the latest runs of a plugin |
| `get_plugin_messages` | Reads the texts of the plugins. Needs `api:read` |
| `list_plugin_updates` | Lists updates and offers of the repositories, and what an update claims newly |
| `get_plugin_update_settings`, `set_plugin_update_settings` | Automatic plugin updates. An update that [claims more](installing-and-trust#updates-that-claim-more) still needs your click |
| `list_bundled_services` | Lists the services that come with rDownloader |
| `install_bundled_services` | Installs them. New hoster and sign-in plugins run at once |
| `remove_bundled_services` | Removes them, except versions a download still needs |

## Notifications

**Right:** `api:config`, unless a tool names another.

| Tool | What it does |
| --- | --- |
| `list_notification_targets`, `create_notification_target`, `update_notification_target`, `delete_notification_target` | Manage targets |
| `list_notification_rules`, `create_notification_rule`, `update_notification_rule`, `delete_notification_rule` | Manage rules, also with [your own wording](notifications#own-wording) |
| `list_notification_destinations` | Lists the kinds of target there are |
| `list_notification_placeholders` | Lists the placeholders for each event |
| `list_notification_deliveries` | Lists what was sent |
| `list_web_push_subscriptions` | Lists the browsers with [push messages](notifications#push-to-this-device) |
| `delete_web_push_subscription` | Stops one, for example of a lost device |

- The path and query of a target's address are shown as `[redacted]`. If the assistant passes this address back, the stored one stays.
- A rule sends `download_started` and `links_added` only if it lists them.

## Full backup

**Right:** `api:admin`, unless a tool names another.

See [Backup and restore](backup-and-restore). The passphrase and restoring are only in the web interface.

| Tool | What it does |
| --- | --- |
| `get_backup_status` | Reads the state and the schedule |
| `update_backup_schedule` | Changes the schedule |
| `run_backup` | Makes a backup now, with your scripts and the archive password list |
| `list_backup_runs`, `list_backup_archives`, `list_backup_verifications` | List runs, archives and checks |
| `create_backup_destination`, `update_backup_destination`, `delete_backup_destination` | Manage destinations |
| `preview_backup_retention` | Shows what the retention would delete. Deletes nothing |
| `verify_backup_archive` | Checks an archive |

## Statistics, logs and history

**Right:** `api:admin`, unless a tool names another.

| Tool | What it does |
| --- | --- |
| `get_transfer_stats` | Transfer statistics. Needs `api:read` |
| `get_usenet_server_traffic` | Traffic of each Usenet server: today, 7, 30 and 365 days and in total, with its quota. Needs `api:secrets` |
| `get_metrics` | The Prometheus metrics. Needs `api:metrics` |
| `list_log_records` | Reads the log |
| `get_log_level`, `set_log_level` | How much is logged: error, warn, info (the default) or debug |
| `start_log_debug` | Logs one area in detail for 15, 30 or 60 minutes. Ends by itself |
| `stop_log_debug` | Ends this early |
| `list_audit_records` | Reads the audit log. `via` filters how an action came: `rest`, `mcp`, `capture`, `compat` or `internal` |
| `list_download_history` | Searches the [download history](download-history) by name, address, outcome, kind and time, in pages. Needs `api:read` |
| `readd_history_entry` | Puts the sources of an entry back into the LinkGrabber. Needs `api:intake` |

While rDownloader runs with `RUST_LOG`, the log level cannot be changed (`diagnostics.log_level_locked`). Secrets stay masked in detailed logs too.

## Clearing and cleaning up

All of these need `api:admin`. Those that clear or clean up ask first.

| Tool | What it does |
| --- | --- |
| `get_data_reset_preview` | Says how many records there are |
| `clear_log_records` | Empties the log |
| `clear_audit_records` | Empties the audit log |
| `clear_transfer_stats` | Empties the statistics |
| `clear_download_history` | Empties the download history |
| `clear_notification_deliveries` | Removes finished notifications from the history |
| `discard_pending_notification_deliveries` | Discards waiting notifications. **They are never sent** |
| `get_cleanup_preview` | Says how much space old backups, the plugin cache and the database use, and how much could go |
| `clean_up_data_directory` | Frees this space |

See [Clearing logs, audit records and
statistics](diagnostics-and-maintenance#clearing-logs-audit-records-and-statistics) and [Cleaning up the data
folder](diagnostics-and-maintenance#cleaning-up-the-data-folder).

## System

**Right:** `api:admin`, unless a tool names another.

| Tool | What it does |
| --- | --- |
| `get_about` | Version, addresses of the project and licences. Needs `api:read` |
| `get_update_status` | The version on offer, whether this installation updates itself (`installs_itself`) and does so automatically (`auto_install`). Needs `api:read` |
| `check_for_updates` | Looks for an update now. Installs nothing |
| `get_restart_status` | Says whether a restart is pending, and why |
| `restart_service` | Restarts rDownloader. Refused during downloads unless `allow_active` is set. The MCP session ends |
| `get_power_status` | Reads the countdown to switching off |
| `cancel_power_action` | Stops it. No tool starts one |
| `get_reconnect_status` | Reads the state of the reconnect |
| `preview_diagnostic_bundle` | Shows what a diagnostic bundle would contain |

See [Restarting when needed](updates#restarting-when-needed).

## Code Mode

**Right:** `api:read`, and each call the right of its own tool.

Instead of calling many tools in a row, an assistant can write one short JavaScript program that calls them and returns
only the result. Long lists then stay out of the conversation.

| Tool | What it does |
| --- | --- |
| `describe_tools` | Finds tools by name or keyword and returns how to call them, as TypeScript |
| `run_code` | Runs the body of an `async` function. `await rd.call(name, args)` calls a tool |

- **Reading only.** A tool that changes something throws `mcp.code_mode_read_only`.
- **Same rules as a direct call.** Each call needs its own right, addresses are masked, and text from other websites is
  marked.
- **A closed sandbox** without network, files, environment, timers or modules.
- **Limits:** 10 seconds, 64 MiB of memory, 500 calls (8 at once) and a result of 1 MiB. `mcp.code_mode_limit` names the one
  that was reached. An error in the program gives `mcp.code_mode_error` with the line.
- At most four programs run at once. One that waits longer than 30 seconds gets `mcp.code_mode_busy`.
- Every run and every call in it is recorded in the audit log with tool, duration and result, never with the arguments.
