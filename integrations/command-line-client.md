# Command line client

The program `rdownloader` is the service, but it can also control a running one, on this computer or on
another. The service has to be running for that.

## Connecting

| Flag | Environment variable | Default |
| --- | --- | --- |
| `--server` | `RDOWNLOADER_SERVER` | `http://127.0.0.1:8710` |
| `--token` | `RDOWNLOADER_TOKEN` | — |
| `--timeout` | — | 30 seconds |
| `--json` | — | table output otherwise |

Create a token under **Settings → Clients & API → API & MCP**. These areas are needed:

- `api:read` for reading the queue
- `api:intake` for adding links
- `api:queue` for reading the LinkGrabber and for everything that controls or removes

See [Accounts, sessions and permissions](accounts-sessions-and-permissions).

## Queue commands

```bash
rdownloader queue list
rdownloader queue summary
rdownloader queue add "https://example.com/file.bin"
rdownloader queue pause <id>
rdownloader queue resume <id>
rdownloader queue remove <id> --yes
```

`queue add` takes direct HTTP(S) links and magnets. Links to hosters belong in the LinkGrabber, see below.

## LinkGrabber commands

```bash
rdownloader links add "https://hoster.tld/file"
rdownloader links add - < links.txt
rdownloader links list
rdownloader links enqueue <package-id>
rdownloader links remove <id> --yes
```

`links add -` reads one link per line from standard input: from a file, or from another program. Three
options decide where the links go:

| Option | Does |
| --- | --- |
| `--category <name or id>` | Gives the links that category; a name is looked up, and an unknown one ends with exit code `2` |
| `--package <name>` | Puts all the links into one package of that name |
| `--enqueue` | Sends them straight into the download list instead of the LinkGrabber |

A category given by **name** needs a token that may read the categories (`api:config`); an id does
not.

### Feeding links from your own script

A script that finds links can hand them to the LinkGrabber by printing one per line:

```bash
./find-links.sh | rdownloader links add - --server http://nas:8710 --token "$TOKEN"
```

The token needs the `api:intake` area. The links arrive in the LinkGrabber as one batch and are
checked and grouped like any pasted list; add `--category`, `--package` or `--enqueue` as above.
Run the script from cron or the Windows Task Scheduler.

Without an outside scheduler, let rDownloader run the script itself: an
[Own script subscription](subscriptions#your-own-script) runs it on an interval or a cron
schedule and keeps a run history.

## Following events

```bash
rdownloader events
rdownloader events --json | jq -r '.kind'
```

`events` shows live what happens, one line per event: the time, the name and the details, shortened to fit. With
`--json`, each line is the complete event as JSON. You see what your token may see. [What the events
mean](rest-api#what-arrives) is in the REST API.

If the connection drops, `events` connects again and goes on where it stopped. If the token is refused, it ends
with an [exit code](#exit-codes). Stop it with <kbd>Ctrl</kbd>+<kbd>C</kbd>.

## Shell completion

`rdownloader completions <shell>` prints the completion script for `bash`, `zsh`, `fish`,
`powershell` or `elvish`. Load it the way your shell expects, for example:

```bash
rdownloader completions bash > ~/.local/share/bash-completion/completions/rdownloader
rdownloader completions zsh > "${fpath[1]}/_rdownloader"
rdownloader completions fish > ~/.config/fish/completions/rdownloader.fish
```

In PowerShell, add `rdownloader completions powershell | Out-String | Invoke-Expression` to your
profile. The script completes every command and flag.

## Removals need `--yes`

Every command that removes something needs `--yes`. **It does not ask again.**

## Output

You get a table, or with `--json` the unchanged JSON of the server, for example for `jq`.

## Exit codes

| Code | Meaning |
| --- | --- |
| `0` | Success |
| `1` | Anything else |
| `2` | Bad arguments |
| `3` | Server unreachable |
| `4` | Credential rejected |
| `5` | Not found |

## The other subcommands

These commands have other purposes:

| Command | Page |
| --- | --- |
| `serve` | [Installation](installation) |
| `doctor` | [Diagnostics and maintenance](diagnostics-and-maintenance) |
| `doctor site-rules` | [Diagnostics and maintenance](diagnostics-and-maintenance) |
| `openapi [--output PATH]` | [REST API](rest-api) |
| `plugin …` | [Packaging, signing and distribution](packaging-signing-and-distribution) |
| `tools …` | [External tools](external-tools): signing the list of tools |
| `update …` | [Updates](updates): the signed update list of a release (for maintainers) |
| `autostart install\|remove\|status` | [Installation reference](installation-reference#start-at-login-in-detail) |
| `stop [--wait SECONDS]` | [Installation](installation#stopping-the-service): stops the service on this machine and waits until it has ended |
| `auth reset-password`, `auth password-login on` | [Accounts, sessions and permissions](accounts-sessions-and-permissions#a-forgotten-password), [Sign in with an identity provider](sign-in-with-an-identity-provider#switching-the-password-sign-in-off): only on this machine |

## Related pages

- [REST API](rest-api)
- [MCP server](mcp-server)
- [Accounts, sessions and permissions](accounts-sessions-and-permissions)
