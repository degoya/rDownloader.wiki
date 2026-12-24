# Writing an OAuth sign-in plugin

An OAuth plugin signs an account in by an authorization-code redirect with PKCE, by a device code, or both. It
renews the token before it expires. It is the sibling of the [sign-in plugin](auth-plugin) for providers whose
tokens do not last.

| | |
| --- | --- |
| Scaffold | `rdownloader plugin new --type oauth --out ../myprovider` |
| `plugin_type` | `oauth` |
| World | `oauth-plugin` |
| Exports | `begin`, `poll`, `device-begin`, `device-poll`, `refresh` |
| Template | [`sdk/templates/oauth`](https://github.com/degoya/rDownloader/tree/main/sdk/templates/oauth) |
| Contract | [Interface `oauth`](plugin-reference#interface-oauth) |

## What the host promises

- **You never see a stored credential.** You hold the tokens an exchange produces only until you hand them over
  with `store-oauth-token`. Later requests reach them only as `{{secret:<reference>}}`.
- **You do not choose where the person is sent.** The address `begin` returns must lie on a domain the manifest
  declares. The host refuses anything else.
- **You remember nothing.** What has to survive from `begin` to `poll`, the PKCE verifier, travels in
  `flow-state`. The host stores it verbatim and never shows it.

## Permissions

The scaffold asks for `net_http` with the provider's authorization and token endpoints. That list also bounds
the sign-in page a person is sent to. `credentials` is granted by the type.

- `oauth_flows = ["redirect", "device"]` names the ways in the plugin serves. The host calls only what it names,
  and a manifest without it serves the redirect alone. **Write it at the top of `manifest.toml`, above the first
  `[table]` header.** Otherwise TOML makes it a key of that table.
- `[extension] claims` names the provider slug it signs in.

Ask for exactly what you use. The install preview shows every grant. All of them are listed under
[Capabilities](plugin-reference#capabilities).

## Rules worth knowing first

**Build the PKCE verifier and the `state` from `host.random-bytes` and from nothing else**: 32 bytes of
operating-system entropy each, drawn separately. Anybody who knows the clock and the account id can recompute a
value made from them. An empty answer from `host.random-bytes` is a refusal: fail the sign-in on it.

Three rules the flow turns on:

1. **A provider that refuses ends the sign-in; one that cannot be reached must not.**
2. **"Not confirmed yet" is waiting**, neither of the above.
3. **Nothing a provider wrote is ever repeated verbatim.**

## Step by step

<a id="1-scaffold-it"></a>
<a id="3-test-it"></a>
<a id="4-build-the-component"></a>
<a id="5-package-and-sign-it"></a>
<a id="7-publish-it"></a>

Scaffolding, testing, building, signing, installing and publishing are the same for every type. Follow
[Step by step](developing-a-plugin#step-by-step) with `--type oauth`. What is special to this type is
below.

<a id="2-make-it-yours"></a>

### Make it yours

- `src/pkce.rs` writes PKCE, SHA-256 and base64url out, because a guest has no WASI to borrow them from.
- `src/flow.rs` reads the token answers.
- `src/guest.rs` holds both entrances and `refresh`. **Delete the entrance your provider does not offer**, from
  `oauth_flows` and from `src/guest.rs` alike.
- `manifest.toml`: `oauth_flows`, `[capabilities.net_http] domains`, `[extension] claims`.

<a id="6-install-and-trust-it"></a>

### Try it

Once the plugin is [installed](developing-a-plugin#6-install-and-trust-it):

Open **Settings → Accounts**. The account form of the provider named in `claims` offers the sign-in. The renewal
runs by itself before the token expires.

## Read next

- [OAuth providers](plugin-reference#oauth-providers) in the plugin reference: what the host does
  with each call, in full
- [Interface `oauth`](plugin-reference#interface-oauth): every function and type, generated from the
  contract
- [Developing a plugin](developing-a-plugin): the tools, translations, errors and limits
- [Packaging, signing and distribution](packaging-signing-and-distribution)
