# Writing a sign-in plugin

An authentication plugin signs an account in through the provider's own flow: a PIN, a device code or a
confirmation page. No password is typed into rDownloader. `begin` starts the flow and returns what the person
has to do. `poll` asks the provider whether they have done it, and stores the key the provider hands over.

For a provider with OAuth tokens that expire and have to be renewed, write an [OAuth sign-in](oauth-plugin)
instead.

| | |
| --- | --- |
| Scaffold | `rdownloader plugin new --type auth --out ../mysignin` |
| `plugin_type` | `auth` |
| World | `auth-plugin` |
| Exports | `begin`, `poll` |
| Template | [`sdk/templates/auth`](https://github.com/degoya/rDownloader/tree/main/sdk/templates/auth) |
| Contract | [Interface `auth`](plugin-reference#interface-auth) |

## What the host promises

- **You never see a stored credential.** `credential-ref` is an opaque handle, and the key you obtain goes back
  through `credentials.store-token`. No call reads one back.
- **The account you are handed is the only one you can write to.** Naming another is refused.
- **You remember nothing between calls.** Whatever `poll` needs from `begin` goes back in `flow-state`, which
  the host hands over verbatim on the next poll. So a sign-in survives a closed browser or a service restart.

## Permissions

The scaffold asks for `net_http` with the provider's API **and** the site the person confirms on. A verification
address outside that list is refused. It is shown, not opened.

`credentials` is granted by the type and linked into no other world. An `auth` plugin may also ask for `secrets`
and `key_derivation`, for a sign-in that leaves key material behind.

`[extension] claims` names the provider slug it signs in: one plugin, one provider.

Ask for exactly what you use. The install preview shows every grant. All of them are listed under
[Capabilities](plugin-reference#capabilities).

## Rules worth knowing first

- Store the key with `credentials.store-token` **before** you answer `authorized`.
- Keep bookkeeping in `flow-state`, never a credential.
- The waiting is the host's: answer `pending(n)`, and the host asks again in `n` seconds.

## Step by step

<a id="1-scaffold-it"></a>
<a id="3-test-it"></a>
<a id="4-build-the-component"></a>
<a id="5-package-and-sign-it"></a>
<a id="7-publish-it"></a>

Scaffolding, testing, building, signing, installing and publishing are the same for every type. Follow
[Step by step](developing-a-plugin#step-by-step) with `--type auth`. What is special to this type is
below.

<a id="2-make-it-yours"></a>

### Make it yours

- `src/lib.rs` reads the provider's answers and the flow state. The scaffold runs a PIN sign-in against a
  made-up API.
- `src/guest.rs` holds `begin` and `poll`.
- `manifest.toml`: `[capabilities.net_http] domains`, `[extension] claims`.

<a id="6-install-and-trust-it"></a>

### Try it

Once the plugin is [installed](developing-a-plugin#6-install-and-trust-it):

Open **Settings → Accounts**. The account form of the provider named in `claims` offers the sign-in.

## Read next

- [Authentication providers](plugin-reference#authentication-providers) in the plugin reference: what
  the host does with each call, in full
- [Interface `auth`](plugin-reference#interface-auth): every function and type, generated from the
  contract
- [Developing a plugin](developing-a-plugin): the tools, translations, errors and limits
- [Packaging, signing and distribution](packaging-signing-and-distribution)
