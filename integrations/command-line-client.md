# Command line client

The `rdownloader` binary is not only the service. It can also drive a running service — the local
one, or one on another machine — over the REST API.

There is **no second code path that opens the database directly**: a running service already holds
that file, and two writers would corrupt it.

## Connecting

| Flag | Environment variable | Default |
| --- | --- | --- |
| `--server` | `RDOWNLOADER_SERVER` | `http://127.0.0.1:8710` |
| `--token` | `RDOWNLOADER_TOKEN` | — |
| `--timeout` | — | 30 seconds |
| `--json` | — | table output otherwise |

Issue a token under **Settings → API & MCP**. Read-only commands work with an `api:read` token;
adding and removing need more. See
[Accounts, sessions and permissions](accounts-sessions-and-permissions).

## Queue commands

```bash
rdownloader queue list
rdownloader queue summary
rdownloader queue add "https://example.com/file.bin"
rdownloader queue pause <id>
rdownloader queue resume <id>
rdownloader queue remove <id> --yes
```

`queue add` takes direct HTTP(S) links and magnets. Hoster links belong in the LinkGrabber — see
below.

## LinkGrabber commands

```bash
rdownloader links add "https://hoster.tld/file"
rdownloader links add - < links.txt
rdownloader links list
rdownloader links enqueue <package-id>
rdownloader links remove <id> --yes
```

`links add -` reads from standard input, one link per line — the route for a file of links or the
output of another program. Three options shape where the links go:

| Option | Does |
| --- | --- |
| `--category <name or id>` | Gives the links that category; a name is looked up, and an unknown one ends with exit code `2` |
| `--package <name>` | Puts all the links into one package of that name |
| `--enqueue` | Sends them straight into the download list instead of the LinkGrabber |

A category given by **name** needs a token that may read the categories (`api:config`); an id does
not.

### Feeding links from your own script

A script that finds links — scraping a page, reading a mailbox, querying a service — can hand
them to the LinkGrabber by printing one per line:

```bash
./find-links.sh | rdownloader links add - --server http://nas:8710 --token "$TOKEN"
```

The token needs the `api:intake` area. The links arrive in the LinkGrabber as one batch and are
checked and grouped like any pasted list; add `--category`, `--package` or `--enqueue` as above.
Run the script from cron or the Windows Task Scheduler.

Without an outside scheduler, let rDownloader run the script itself: an
[Own script subscription](subscriptions#your-own-script) runs it on an interval or a cron
schedule and keeps a run history.

## Removals need `--yes`

Every destructive command requires `--yes`. These commands end up in scripts, where a prompt
either hangs forever or gets answered by accident.

## Output

A table by default; the server's unchanged JSON with `--json`. Pipe the latter into `jq` for
scripting.

## Exit codes

| Code | Meaning |
| --- | --- |
| `0` | Success |
| `1` | Anything else |
| `2` | Bad arguments |
| `3` | Server unreachable |
| `4` | Credential rejected |
| `5` | Not found |

Distinct codes per failure class, so a script can tell "the server is down" from "the token is
wrong" without parsing text.

## The other subcommands

`rdownloader` also carries commands that are not about a running service:

| Command | Page |
| --- | --- |
| `serve` | [Installation](installation) |
| `doctor` | [Diagnostics and maintenance](diagnostics-and-maintenance) |
| `doctor site-rules` | [Diagnostics and maintenance](diagnostics-and-maintenance) |
| `openapi [--output PATH]` | [REST API](rest-api) |
| `plugin …` | [Packaging, signing and distribution](packaging-signing-and-distribution) |
| `tools …` | [External tools](external-tools) — signing the managed-tool manifest |
| `site-rules verify <file>` | Checks a signed rule file exactly as **Import rules** does, without importing it — see [The LinkGrabber](linkgrabber#site-rules--release-pages-recognised-by-rule) |
| `site-rules …` | Signing the rule pack that recognises release pages |
| `autostart install\|remove` | [Installation](installation) |

## Related pages

- [REST API](rest-api) — what these commands talk to
- [MCP server](mcp-server) — the same operations for an AI assistant
- [Accounts, sessions and permissions](accounts-sessions-and-permissions)
