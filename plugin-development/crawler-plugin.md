# Writing a folder crawler

A crawler answers the question *what lies behind this address?* A cloud folder, a directory share or a release
page is one address and many files. `crawl` returns the list. Everything in it then goes through the same
review, validation and routing as a pasted link. Each file is usually resolved afterwards by a
[resolver](resolver-plugin) of the same provider.

| | |
| --- | --- |
| Scaffold | `rdownloader plugin new --type crawler --out ../myfolders` |
| `plugin_type` | `crawler` |
| World | `crawler-plugin` |
| Exports | `claims-url`, `crawl` |
| Template | [`sdk/templates/crawler`](https://github.com/degoya/rDownloader/tree/main/sdk/templates/crawler) |
| Contract | [Interface `crawler`](plugin-reference#interface-crawler) |

## What the host promises

- **You are asked before you are handed an address.** `claims-url` runs first and reaches nothing. A crawler
  that claims addresses on hosts it does not declare fails conformance.
- **You never see the account's stored secret.** It reaches a request only as `{{secret:<reference>}}`. The host
  expands it on the way out, only towards the hosts that reference may be sent to. Cookies are different: with
  the `cookies` capability you read their values.
- **You propose, the application decides.** Nothing you return is queued by itself, and the host caps how many
  links it takes from one answer.

## Permissions

The scaffold asks for `net_http` with the provider's API. A crawler may also ask for `cookies`, `captcha`,
`secrets` for an account's slot, and `key_derivation` for a share whose key has to be computed from a credential
it never sees.

`[extension] claims` names the provider slug whose account the crawler runs for, so the host knows which
account's credential `{{secret:<reference>}}` may expand to. Leave it empty for a crawler that needs no account,
for example for a public folder share.

A crawl makes several requests in one invocation, so its `[limits]` are larger than a resolver's. Raise them
together with the walk's own limits, never instead of them.

Ask for exactly what you use. The install preview shows every grant. All of them are listed under
[Capabilities](plugin-reference#capabilities).

## Rules worth knowing first

- **The walk bounds itself.** Limit depth and breadth and recognise cycles. Do not lean on the fuel budget: it
  stops a runaway but does not bound a correct crawl.
- **An empty or unreachable folder is a failure with a stable code**, never an empty list. An empty list would
  create a package with nothing in it.

## Step by step

<a id="1-scaffold-it"></a>
<a id="3-test-it"></a>
<a id="4-build-the-component"></a>
<a id="5-package-and-sign-it"></a>
<a id="7-publish-it"></a>

Scaffolding, testing, building, signing, installing and publishing are the same for every type. Follow
[Step by step](developing-a-plugin#step-by-step) with `--type crawler`. What is special to this type
is below.

<a id="2-make-it-yours"></a>

### Make it yours

- `src/target.rs` decides which addresses are yours. Claim narrowly.
- `src/listing.rs` reads one listing of your provider.
- `src/walk.rs` is the bounded breadth-first walk: depth, breadth and cycles.
- `src/guest.rs` holds `claims-url` and `crawl`.
- `manifest.toml`: `[capabilities.net_http] domains`, `[extension] claims`, `[limits]`.

<a id="6-install-and-trust-it"></a>

### Try it

Once the plugin is [installed](developing-a-plugin#6-install-and-trust-it):

Paste a folder address into the LinkGrabber. The files behind it arrive as candidates.

## Read next

- [Folder crawlers](plugin-reference#folder-crawlers) in the plugin reference: what the host does
  with each call, in full
- [Interface `crawler`](plugin-reference#interface-crawler): every function and type, generated from
  the contract
- [Developing a plugin](developing-a-plugin): the tools, translations, errors and limits
- [Packaging, signing and distribution](packaging-signing-and-distribution)
