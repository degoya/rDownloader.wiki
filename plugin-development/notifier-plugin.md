# Writing a notification destination

A notification destination delivers rDownloader's messages to one more service — a chat, a push
service, a server of the person's own. It delivers one message and reports how it went; retries,
backoff and quiet hours belong to the application.

| | |
| --- | --- |
| Scaffold | `rdownloader plugin new --type notifier` |
| `plugin_type` | `notifier` |
| World | `notifier-plugin` |
| Exports | `deliver` |
| Imports beyond `host` and `http` | `destination-settings` |
| Template | [`sdk/templates/notifier`](https://github.com/degoya/rDownloader/tree/main/sdk/templates/notifier) |
| Contract | [Interface `notifier`](plugin-reference#interface-notifier) |

## What the host promises

- **Retrying is not your decision.** Report a failure and say what kind it is; the delivery hub
  applies its own backoff and quiet hours, the same ones the built-in webhook uses.
- **A secret reaches your request without reaching you.** Put `{{secret}}` in a header, a query
  value or the body and the host substitutes the destination's token on the way out.
- **Only a few headers are sent at all** — `authorization`, `content-type`, `accept` and a handful
  more; anything else goes in the query or the body.

## Permissions

The scaffold asks for `net_http` with the service's API. A destination that may live on a server of
the person's own adds `*` beside the services it names; the host then narrows every delivery to the
host its destination names, and requires `https` outside the person's own network.

`[extension] claims` stays empty: a destination is chosen by name when a notification target is
created.

## Settings of a target

A destination can let each target choose among fixed values — ntfy's priority per severity is
one. Declare each setting in the manifest:

```toml
[[extension.settings]]
name = "priority_info"                  # a-z, 0-9 and _
choices = ["1", "2", "3", "4", "5"]     # every value offered, in this order
default = "2"                           # optional; without it the setting may stay unset
```

The target editor offers each setting as a select. Its label is your own code
`<slug>.setting.<name>` in `locales/*.json` (an optional hint `<slug>.setting.<name>.description`),
each value's label `<slug>.choice.<value>`; without them the name and the value are shown.
Saving a target refuses a name you did not declare and a value you do not offer. During
`deliver`, ask the host through the interface `destination-settings`:

```rust
use rdownloader::plugin::destination_settings;

let priority = destination_settings::setting("priority_info"); // Option<String>
```

You hear the target's value, otherwise your default, otherwise `None`. Read `None` and anything
unexpected as "use the default" rather than failing the delivery. At most 16 settings, each with
1–32 choices.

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
rdownloader plugin new --type notifier --out ../mynotifier
cd ../mynotifier
```

`rdownloader plugin new` is part of the application. Without an installation, the packaging tool
`rd-pack` — `cargo build --profile release-test -p rd-pack` in the checkout — takes the same
arguments: `target/release-test/rd-pack plugin new --type notifier --out ../mynotifier`.

The directory name becomes the crate name and the plugin's slug (`--name` sets another). The
scaffold gets a plugin id of its own, its own copy of the contract in `wit/rdownloader.wit` — so
nothing about the build needs the checkout any more — and its own Ed25519 key pair:
`plugin-signing.key`, whose public half is already in `manifest.toml`. Keep that file out of
version control.

### 2. Make it yours

- `src/lib.rs` builds the address and the JSON body and decides how an answer is treated —
  delivered, retry, unauthorised or refused.
- `src/guest.rs` holds `deliver`.
- `manifest.toml`: `[capabilities.net_http] domains`.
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
  --component target/wasm32-unknown-unknown/release/mynotifier.wasm \
  --locales locales --key plugin-signing.key --output mynotifier.rdplug
rdownloader plugin conformance mynotifier.rdplug --json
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
`rdownloader plugin install mynotifier.rdplug --root data/plugins`. **Review before installing** shows
every permission it asks for and the key it is signed with; the first package signed with a key
this installation has not seen asks to trust that key — compare its fingerprint. The plugin becomes
active after the next restart; see [Installing and trust](installing-and-trust).

Create a target of the kind **Plugin destination** under [Notifications](notifications),
with your destination and its token, then [send a test](notifications#testing).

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

- [Notification destinations](plugin-reference#notification-destinations) in the plugin reference — what the host does
  with each call, in full
- [Interface `notifier`](plugin-reference#interface-notifier) — every function and type, generated from
  the contract
- [Developing a plugin](developing-a-plugin) — the tools, translations, errors and
  what every type shares
- [The `notifier` template](https://github.com/degoya/rDownloader/tree/main/sdk/templates/notifier) on GitHub
