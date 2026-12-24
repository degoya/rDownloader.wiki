# Writing a resolver plugin

A resolver makes a hoster, a multihoster or a debrid service downloadable. It turns one link into exactly one
file: an address, a name, a size and headers. It also checks whether links are alive and reports on the account:
valid or not, premium or not, how much traffic is left. rDownloader itself fetches the bytes, not the plugin.

Pick another type when

- one address stands for many files: [folder crawler](crawler-plugin)
- the provider encrypts on the client: [stream transform](stream-transform-plugin)
- the provider works for minutes or hours before there is a file: [remote job](remote-job-plugin)

| | |
| --- | --- |
| Scaffold | `rdownloader plugin new --type resolver --out ../myhoster` |
| `plugin_type` | `resolver` |
| World | `resolver-plugin` |
| Exports | `match-url`, `check-account`, `resolve`, `check`, `hosters` |
| Template | [`sdk/templates/resolver`](https://github.com/degoya/rDownloader/tree/main/sdk/templates/resolver) |
| Contract | [Interface `resolver`](plugin-reference#interface-resolver) |

## What the host promises

- **You are asked before you are handed a link.** `match-url` reaches nothing, and the host also checks the link
  against `match_domains` in `manifest.toml`. A resolver that claims links belonging to nobody fails
  conformance.
- **You never see the account's password.** The host expands `{{secret:<reference>}}` in a header or query value
  on the way out, only towards the domains the manifest grants, and only for the account the call is made for.
  Cookies are different: with the `cookies` capability you read their values.
- **The link check without an account costs nobody anything.** During it, `wait` and captchas are refused with
  `plugin.check_limit_reached`, and *offline* counts as *unknown* in that call.
- **An address you get back names the marker, not the credential**, for example after a redirect.
- **An account check states findings, not hopes.** Say *offline* only if the hoster says that the file is gone. An error or a
  page you cannot read is *unknown*. Answer `premium: true` only where the check actually read a
  subscription.

## Permissions

The scaffold asks for:

- `secrets`: the account's password slot, which requests reach only as `{{secret:…}}`
- `net_http` with the hoster's own domains

A resolver may also ask for `cookies` (the account's cookies for one address) and `captcha` (a challenge for the
configured solver or the person), and for nothing else.

The manifest carries:

- `[provider]`: the row the account form is built from, with the slug, `kind`, the credentials it takes and the
  hosts the secret may be sent to. See [The provider row](plugin-reference#the-provider-row).
- `match_domains`: the links it claims at intake
- `download_domains`: where a resolved file may be served from

Ask for exactly what you use. The install preview shows every grant. All of them are listed under
[Capabilities](plugin-reference#capabilities).

## Step by step

<a id="1-scaffold-it"></a>
<a id="3-test-it"></a>
<a id="4-build-the-component"></a>
<a id="5-package-and-sign-it"></a>
<a id="7-publish-it"></a>

Scaffolding, testing, building, signing, installing and publishing are the same for every type. Follow
[Step by step](developing-a-plugin#step-by-step) with `--type resolver`. What is special to this type
is below.

<a id="2-make-it-yours"></a>

### Make it yours

- `src/lib.rs` decides which links are yours. Replace `HOSTS` and keep it in step with `match_domains`. Claim
  exact hosts and their sub-domains, never a host that merely ends in the same letters.
- `src/guest.rs` holds the calls against your provider's API: the account check, `resolve`, the batch link check
  and `hosters`.
- `manifest.toml`: `match_domains`, `download_domains`, the `[provider]` row and
  `[capabilities.net_http] domains`. Use the narrowest list that works, including the CDN a download redirects
  to.
- `locales/en.json`: the English text of every failure code you report.

<a id="6-install-and-trust-it"></a>

### Try it

Once the plugin is [installed](developing-a-plugin#6-install-and-trust-it):

1. Add an account for your provider under **Settings → Accounts** and test it. See
   [Hosters and accounts](hosters-and-accounts).
2. Paste a link into the LinkGrabber. The online check and the download go through your plugin.

## Read next

- [Resolvers](plugin-reference#resolvers) in the plugin reference: what the host does with each call,
  in full
- [Interface `resolver`](plugin-reference#interface-resolver): every function and type, generated
  from the contract
- [Developing a plugin](developing-a-plugin): the tools, translations, errors and limits
- [Packaging, signing and distribution](packaging-signing-and-distribution)
