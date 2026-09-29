# Writing an intake parser

An intake parser teaches the LinkGrabber a format it does not understand: a link list, a page
layout, a container. It is shown pasted text and URLs, proposes the links it finds — grouped
into packages where the text says so — and may tidy an address into its canonical form.

A parser that also knows every mirror of a file and its hashes is the
[intake parser with mirrors](intake-mirrors-plugin).

| | |
| --- | --- |
| Scaffold | `rdownloader plugin new --type intake` |
| `plugin_type` | `intake` |
| World | `intake-plugin` |
| Exports | `claims`, `parse`, `normalize` |
| Template | [`sdk/templates/intake`](https://github.com/degoya/rDownloader/tree/main/sdk/templates/intake) |
| Contract | [Interface `intake`](plugin-reference#interface-intake) |

## What the host promises

- **You propose; the application decides.** Everything you return goes through the LinkGrabber
  review, the domain blocklist and the routing rules, exactly as a pasted link does, and a package
  hint is a suggestion, not a package. A parser cannot queue anything.
- **You are asked before you are shown anything.** `claims` runs for every paste in the
  application, so it has to be cheap and claim narrowly.
- **A rewrite from `normalize` is discarded if it changes the host or the scheme.** A normaliser
  tidies an address; it cannot redirect one.

## Permissions

The scaffold asks for nothing: a parser reads the text it is handed. Add `net_http` with the exact
domains only if your parser has to fetch something to find the links.

Like every extension type it carries an `[extension]` section: its `slug` and `claims`, the domain
patterns it is offered for. Empty means it decides per input in `claims`.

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
rdownloader plugin new --type intake --out ../myparser
cd ../myparser
```

`rdownloader plugin new` is part of the application. Without an installation, the packaging tool
`rd-pack` — `cargo build --profile release-test -p rd-pack` in the checkout — takes the same
arguments: `target/release-test/rd-pack plugin new --type intake --out ../myparser`.

The directory name becomes the crate name and the plugin's slug (`--name` sets another). The
scaffold gets a plugin id of its own, its own copy of the contract in `wit/rdownloader.wit` — so
nothing about the build needs the checkout any more — and its own Ed25519 key pair:
`plugin-signing.key`, whose public half is already in `manifest.toml`. Keep that file out of
version control.

### 2. Make it yours

- `src/lib.rs` claims, reads and normalises. The scaffold finds
  `https://files.example.com/d/<id>` links anywhere in the text and groups them under a
  `[Package name]` line; replace `PREFIX` and the reading with your format's.
- `src/guest.rs` translates the three calls into the contract's types.
- `manifest.toml`: `[extension] slug` and `claims`.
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
  --component target/wasm32-unknown-unknown/release/myparser.wasm \
  --locales locales --key plugin-signing.key --output myparser.rdplug
rdownloader plugin conformance myparser.rdplug --json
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
`rdownloader plugin install myparser.rdplug --root data/plugins`. **Review before installing** shows
every permission it asks for and the key it is signed with; the first package signed with a key
this installation has not seen asks to trust that key — compare its fingerprint. The plugin becomes
active after the next restart; see [Installing and trust](installing-and-trust).

Paste text in your format into the LinkGrabber: your candidates appear for review like any
other.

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

- [Intake parsers](plugin-reference#intake-parsers) in the plugin reference — what the host does
  with each call, in full
- [Interface `intake`](plugin-reference#interface-intake) — every function and type, generated from
  the contract
- [Developing a plugin](developing-a-plugin) — the tools, translations, errors and
  what every type shares
- [The `intake` template](https://github.com/degoya/rDownloader/tree/main/sdk/templates/intake) on GitHub
