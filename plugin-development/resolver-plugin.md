# Writing a resolver plugin

A resolver is what makes a one-click hoster, a multihoster or a debrid service downloadable. It
turns a link of its provider into exactly one downloadable file — an address, a name, a size and
headers — checks whether links are alive, and reports on the account: valid or not, premium or
not, how much traffic is left. The bytes themselves are fetched by rDownloader's own transfer
engine, not by the plugin.

Pick a [crawler](crawler-plugin) instead when one address stands for many files, a
[stream transform](stream-transform-plugin) when the provider encrypts on the client, and a
[remote job](remote-job-plugin) when the provider works on a job for minutes or hours before
there is a file.

| | |
| --- | --- |
| Scaffold | `rdownloader plugin new --type resolver` |
| `plugin_type` | `resolver` |
| World | `resolver-plugin` |
| Exports | `match-url`, `check-account`, `resolve`, `check`, `hosters` |
| Template | [`sdk/templates/resolver`](https://github.com/degoya/rDownloader/tree/main/sdk/templates/resolver) |
| Contract | [Interface `resolver`](plugin-reference#interface-resolver) |

## What the host promises

- **You are asked before you are handed a link.** `match-url` reaches nothing, and the host also
  checks the link against `match_domains` in `manifest.toml`; a resolver that claims links
  belonging to nobody fails conformance.
- **You never see a credential.** `{{secret:<reference>}}` in a header or query value is expanded
  by the host on the way out, towards the domains the manifest grants, and only for the account
  the call is made for.
- **An account check states findings, not hopes.** `premium` is `true` only where the check
  actually read a subscription.

## Permissions

The scaffold asks for `secrets` — the account's password slot, which requests reach only as
`{{secret:…}}` — and `net_http` with the hoster's own domains. A resolver may also ask for
`cookies` (the account's cookies for one address) and `captcha` (a challenge handed to the
configured solver or the person), and nothing else.

A resolver carries a `[provider]` section: the provider row the account form is built from — its
slug, `kind`, which credentials it takes and which hosts the secret may be sent to. Beside it,
`match_domains` names the links it claims at intake and `download_domains` where a resolved file
may be served from. [The provider row](plugin-reference#the-provider-row) explains
every field.

Ask for exactly what you use. The install preview shows every grant to the person deciding
whether to install the plugin, and a component importing an interface its manifest does not
grant cannot be instantiated at all. Every capability is listed under
[Capabilities](plugin-reference#capabilities).

## Step by step

### 1. Scaffold it

`plugin new` reads its templates from `sdk/templates`, so run it from a checkout of the repository:

```bash
git clone https://github.com/degoya/rDownloader.git
cd rDownloader
rdownloader plugin new --type resolver --out ../myhoster
cd ../myhoster
```

`rdownloader plugin new` is part of the application. Without an installation, the packaging tool
`rd-pack` — `cargo build --profile release-test -p rd-pack` in the checkout — takes the same
arguments: `target/release-test/rd-pack plugin new --type resolver --out ../myhoster`.

The directory name becomes the crate name and the plugin's slug (`--name` sets another). The
scaffold gets a plugin id of its own, its own copy of the contract in `wit/rdownloader.wit` — so
nothing about the build needs the checkout any more — and its own Ed25519 key pair:
`plugin-signing.key`, whose public half is already in `manifest.toml`. Keep that file out of
version control.

### 2. Make it yours

- `src/lib.rs` decides which links are yours. Replace `HOSTS` and keep it in step with
  `match_domains`; claim exact hosts and their sub-domains, never a host that merely ends in the
  same letters.
- `src/guest.rs` holds the four calls against your provider's API: the account check,
  `resolve`, the batch link check and `hosters`.
- `manifest.toml`: `match_domains`, `download_domains`, the `[provider]` row and
  `[capabilities.net_http] domains` — the narrowest list that works, including the CDN a
  download redirects to.
- `locales/en.json`: the English text of every failure code you report.

Change `description` and `author` under `[metadata]`, and read the comment at the top of
`src/lib.rs`: it states what the host promises this type, which is what shapes the code.

### 3. Test it

```bash
cargo test
```

Everything that can run without a WebAssembly toolchain lives outside the component — `src/guest.rs`,
the translation into the contract's types, exists only on `wasm32` — so the unit tests run on your
own machine straight away. Give every answer of your provider you read a test of its own.

### 4. Build the component

```bash
cargo component build --release --target wasm32-unknown-unknown
```

This needs `cargo-component` 0.21.1 and the `wasm32-unknown-unknown` target. The plugin is built
**without WASI**: a component that imports anything outside `rdownloader:plugin` — including a
`wasi:` interface a dependency pulled in — is refused when it is packaged and again when it is
installed. See [Building without WASI](developing-a-plugin#building-without-wasi).

### 5. Package and sign it

```bash
rdownloader plugin package --manifest manifest.toml \
  --component target/wasm32-unknown-unknown/release/myhoster.wasm \
  --locales locales --key plugin-signing.key --output myhoster.rdplug
rdownloader plugin conformance myhoster.rdplug --json
```

The package is signed with your key, and `conformance` answers whether this application would run
it — it has to be clean before you publish. For a key that outlives the scaffold,
`rdownloader plugin keygen --role plugin --output ./keys` writes a pair: the Base64 in the `.pub`
file goes into `public_key`, and `key_id` gets a name of your own. `--key` may be left out when
`RDOWNLOADER_PLUGIN_SIGNING_KEY` holds the private key's PEM text, which is how CI signs. Details:
[Packaging, signing and distribution](packaging-signing-and-distribution).

### 6. Install and trust it

For a first try without signing, package with `--development` instead of `--key` and start
`rdownloader serve --plugin-development-mode`, the only mode that accepts an unsigned package.

A signed package is installed under **Settings → Plugins** as an upload, or with
`rdownloader plugin install myhoster.rdplug --root data/plugins`. **Review before installing** shows
every permission it asks for and the key it is signed with; the first package signed with a key
this installation has not seen asks to trust that key — compare its fingerprint. The plugin becomes
active after the next restart; see [Installing and trust](installing-and-trust).

Add an account for your provider under **Settings → Accounts** (see
[Hosters and accounts](hosters-and-accounts)), run its account check, then paste a link
into the LinkGrabber: the online check and the download go through your plugin.

### 7. Publish it

Publish the `.rdplug` together with your key's fingerprint, or — so that people get your new
versions under **Updates** — in a plugin repository of your own: a signed index beside your
packages, built with `rdownloader plugin index build` and a key of the `repository` role, which
people add with its address and your repository public key. A repository only delivers: every
package in it still needs your plugin key, approved by the person installing it. How to build and
sign the index is in [A repository index](packaging-signing-and-distribution#a-repository-index);
keeping it running is [Running a plugin repository](running-a-plugin-repository).

The SDK's reusable CI workflow,
[`sdk/ci/plugin.yml`](https://github.com/degoya/rDownloader/blob/main/sdk/ci/plugin.yml), builds,
checks the imports, packages, signs and runs conformance on every push.

## Read next

- [Resolvers](plugin-reference#resolvers) in the plugin reference — what the host does
  with each call, in full
- [Interface `resolver`](plugin-reference#interface-resolver) — every function and type, generated from
  the contract
- [Developing a plugin](developing-a-plugin) — the tools, translations, errors and
  what every type shares
- [The `resolver` template](https://github.com/degoya/rDownloader/tree/main/sdk/templates/resolver) on GitHub
