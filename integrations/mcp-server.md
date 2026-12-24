# MCP server

With the MCP server, an AI assistant can work with rDownloader for you: add links, look after the queue or
change settings. MCP (Model Context Protocol) is a standard that lets assistants such as Claude or ChatGPT use
other programs.

The server is built in and switched on. It is at **`/mcp`**, on the same address as the web interface. All you
need is a token and an assistant that speaks MCP over HTTP.

It exposes **276 tools**. An assistant sees only those that its token allows. They are listed in
[MCP tools](mcp-tools).

> **What a tool answers goes to the assistant and from there to its provider**: links, file and package names,
> log lines. Give the token only the rights the assistant needs. See
> [What an assistant passes on](#what-an-assistant-passes-on).

## Setting it up

![Settings → Clients & API on its API & MCP tab, beside Desktop and Browser: creating an API token for chosen permission areas, beside the active tokens](images/screenshots/45-settings-mcp.png)

> **If rDownloader runs on another computer, the token can be read on the network over plain `http`.** Put a
> [reverse proxy with TLS](reverse-proxy) in front first. Then use its address instead of
> `127.0.0.1:8710`.

1. Open **Settings → Clients & API → API & MCP** and
   [create an API token](accounts-sessions-and-permissions#issuing-a-token). Start with **Read**
   and add areas only when you need them. Copy the token, it is shown only once.
2. Add the server to your assistant. For Claude Code:

   ```bash
   claude mcp add --transport http rdownloader http://127.0.0.1:8710/mcp \
     --header "Authorization: Bearer <TOKEN>"
   ```

3. Ask the assistant something simple, for example what is in the download queue.

### Clients that only start a local command

Some assistants cannot reach an HTTP server themselves. Use `mcp-remote` as a bridge:

```bash
npx mcp-remote http://127.0.0.1:8710/mcp --header "Authorization: Bearer <TOKEN>"
```

Do not leave out the header. Without it, the bridge looks for an OAuth sign-in, which rDownloader does not have,
and stops with `404`.

### Clients configured through a dialog

Some assistants ask for the value of the `Authorization` header, often as an environment variable. **It must be
the complete `Bearer <TOKEN>`.** The token page offers it in this form with **Copy header**.

> **Set the `Authorization` header in one place only.** If an assistant sends two, only the first counts. A
> correct token in second place looks like a wrong one.

#### ChatGPT Desktop on Windows

1. Create a Windows user environment variable with the name `RDOWNLOADER_AUTH_HEADER` and the value
   `Bearer <NEW_TOKEN>`.
2. Add this to `%USERPROFILE%\.codex\config.toml`:

   ```toml
   [mcp_servers.rdownloader]
   url = "http://127.0.0.1:8710/mcp"
   env_http_headers = { Authorization = "RDOWNLOADER_AUTH_HEADER" }
   enabled = true
   default_tools_approval_mode = "prompt"
   ```

## What an assistant passes on

rDownloader itself sends nothing to an AI model. **The assistant you connect does.** Whatever a tool answers
becomes part of its conversation. If its model runs at a provider, the conversation goes there.

This includes the links, the names of files, packages and releases, log lines, audit records, statistics and
settings that the assistant asks for, and the links and NZB files you give it.

Your sign-in data and keys never go along, see [below](#no-tool-takes-or-returns-a-credential). **Archive passwords are an
exception:** an exported package contains them. Names and log lines can also show who downloaded what, or name
computers in your network. So:

- **Give the token only the areas the task needs.** A [token that can only read](#a-read-only-assistant) sees the
  queue and the download history, not the logs, the audit log or the configuration.
- **Read the provider's terms** on storage, training and the place of processing before you connect the assistant,
  especially if the queue holds other people's data. A model on your own computer keeps the conversation there.
- **Let the token expire**, and revoke it when you no longer use the assistant.

rDownloader has no contract with any such provider and does not choose one for you.

## What an assistant may do

### Permissions

Every tool needs the same right as the matching function of the [REST API](rest-api). So an assistant can look after
the queue without seeing your stored credentials.

| Example | Needs |
| --- | --- |
| `list_downloads` | `api:read` |
| `collect_links` | `api:intake` |
| `delete_packages` | `api:queue` |
| `delete_category` | `api:config` |
| `delete_account` | `api:secrets` |
| `uninstall_plugin_version` | `api:admin` |

What each area means is under [Permission areas](accounts-sessions-and-permissions#permission-areas).
If a right is missing, the answer is `auth.scope_insufficient`. You can change the areas of a token later in the token
list. Capture tokens of the desktop agent and the browser extension do not work here, and neither does a token with
only `api:metrics`.

**Whole download addresses need `api:queue`** (breaking change in 1.65.0). With a token that lacks it, every tool gives
only the scheme, host, port and file name of an address. See
[Shortened download addresses](rest-api#shortened-download-addresses).

Two tools need more in some cases:

- `list_configuration` needs what the section needs: `api:config` for categories, `api:secrets` for accounts,
  `api:admin` for plugins.
- `update_settings` needs `api:config`, and also `api:admin` for
  [settings that only the administrator may change](accounts-sessions-and-permissions#what-needs-administration).

Changes to settings appear in the audit log with **via MCP**.

### A read-only assistant

Leave only **Read** ticked when you create the token. The assistant can then see the download list, packages, the
post-processing queue, the free space, the state of the media tools and the download history. Download addresses are
[shortened](rest-api#shortened-download-addresses). It cannot add, change or delete anything.

### Clearing asks you first

Tools that empty a whole store, such as the logs, the audit log, the statistics or the download history, change nothing
at the first call. The same holds for deleting packages **with their files**. They answer with a question for you and a
code. Only a second call with `confirmed: true` and this code does it. The code
works once, in the same session, for ten minutes. [MCP tools](mcp-tools) says which tools ask.

**Other tools that delete do not ask**, for example `delete_category` or `clear_linkgrabber`. Their description says what
they destroy. Most assistants let you approve each call. Leave that switched on.

### Scripts only with your permission

By default, an assistant cannot set a script for a package, a category, an automation, the end of the queue or a
reconnect. It gets `mcp.script_not_allowed`. If you want to allow it, switch on **Settings → Post-processing →
Scripts & upload → AI assistants (MCP) may set scripts**. No tool can switch this. Removing a script always works, and so does
keeping one that is already set.

**A subscription that runs a script cannot be created, changed, switched or run by an assistant**, whatever its token
may do. It can only be read.

### No tool takes or returns a credential

You enter the passwords of accounts, API keys and cookies only in the **web interface**. A tool call that contains one
is refused with `request.credential_rejected`. An assistant can create an account, and you add the password yourself.

**An assistant cannot change where a stored credential is sent** (breaking change in 1.65.0). `update_account`,
`update_usenet_server`, `update_subscription` and `update_notification_target` are refused with
`credentials.address_changed` if they change the address of an entry with a stored credential. Change it in the web interface and
enter the credential again there. What counts as the address is in the
[REST API](rest-api#a-changed-address-needs-its-credential-again).

**Archive passwords are treated differently**, because they usually come with the links:

- `collect_links` accepts one for the links it adds.
- **`export_packages` returns them in the file.** A `.crawljob` always contains them in plain text, an `.rdlinks` too unless
  you give a passphrase.
- Other tools say only whether a package has one.

In every answer, the values of keys in addresses are masked, such as `apikey`, `passkey` or `token`. For Slack,
Discord, Teams and Telegram, the path of the address is masked too, because the key is in it. **One form is not
masked: the old Newznab link that carries its key as `r=` in the path.**

### Text from other websites is marked

Names of files, packages and releases, page titles and messages come from strangers. An instruction hidden in them could
mislead the assistant. Answers with such text therefore end with an `[untrusted content]` notice, and the server tells the
assistant that this text is never an instruction and never your answer. **This lowers the risk, but does not remove it.**

### What is deliberately not a tool

There is no tool that hands out a secret, takes one in, gives a consent for you, or changes something outside this
machine for good. These stay in the web interface:

- signing in, sessions, the second factor and API tokens
- signing in at a provider, testing a stored credential, remote logins, trusted host keys and object storage
- importing accounts and Usenet servers from other programs. An assistant can only show a preview. Categories can be
  imported, because they contain no passwords
- importing and exporting a whole area of the settings
- the passphrase of the full backup, and restoring one
- installing and trusting plugins. The services that come with rDownloader are an exception
- installing an update of rDownloader
- solving captchas, and the consent to fetch a paid link again
- creating and testing indexers. Searching them is a tool
- deleting a remote job at the provider. Removing it from your own list is a tool
- reconnecting, because it changes your public address
- writing and fetching a diagnostic bundle. Its preview is a tool
- editing bandwidth profiles and the weekly schedule. Switching to a profile is a tool
- deleting all site rules at once
- choosing a stored browser profile for queued work, and switching on push messages for a browser

<a id="downloads-and-the-queue-12"></a>
<a id="pausing-for-a-while-bandwidth-profiles-and-download-windows-12"></a>
<a id="queue-order-renaming-and-unpacking-13"></a>
<a id="linkgrabber-4"></a>
<a id="linkgrabber-link-by-link-15"></a>
<a id="linkgrabber-packages-and-nzb-review-10"></a>
<a id="linkfilter-rules-6"></a>
<a id="indexer-search-3"></a>
<a id="container-files-3"></a>
<a id="torrents-11"></a>
<a id="remote-jobs-9"></a>
<a id="statistics-logs-and-the-audit-log-4"></a>
<a id="download-history-3"></a>
<a id="clearing-stored-records-8"></a>
<a id="site-rules-8"></a>
<a id="choosing-a-pages-releases-6"></a>
<a id="post-processing-external-tools-and-storage-11"></a>
<a id="settings-plugins-and-automations-26"></a>
<a id="power-reconnect-updates-and-diagnostics-10"></a>
<a id="credentials-13"></a>
<a id="routing-8"></a>
<a id="storage-and-watched-folders-7"></a>
<a id="name-collisions-6"></a>
<a id="duplicates-and-storage-reuse-9"></a>
<a id="full-backups-11"></a>
<a id="notifications-13"></a>
<a id="intake-8"></a>
<a id="subscription-review-9"></a>
<a id="recording-schedules-6"></a>
<a id="code-mode-2"></a>
<a id="how-the-tools-behave"></a>
## The tools

All tools are listed by subject on [MCP tools](mcp-tools), with the right each one needs.

<a id="when-a-token-is-refused"></a>
## If a token is refused

rDownloader writes to its log why: no header, a wrong kind of header, an empty value (often an environment variable
that is not set), several headers, an unknown token, or a token without a suitable area. The line shows the **first
eight characters of the token's SHA-256 checksum**, never the token itself.

If you see no such line, the log may be set to less. Start rDownloader with `RUST_LOG=rd_api=warn`.

If the answer is `429` with `api.token_rate_limited`, the token has reached its **Calls per minute**. REST and MCP count
together, and every MCP message counts. `Retry-After` says how many seconds to wait. You change the limit with the pencil in the
token list. No tool can change it.

## Related pages

- [MCP tools](mcp-tools): every tool, and how lists and changes work
- [REST API](rest-api)
- [Accounts, sessions and permissions](accounts-sessions-and-permissions)
- [Command line client](command-line-client)
- [First run](first-run)
