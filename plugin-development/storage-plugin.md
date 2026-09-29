# Writing an upload destination

An upload destination takes finished packages somewhere else — a server, a cloud store — as the
last step of post-processing. `put` uploads one file and returns the destination's own identifier
for it; `verify` asks, separately, whether the destination really holds it.

| | |
| --- | --- |
| Scaffold | `rdownloader plugin new --type storage` |
| `plugin_type` | `storage` |
| World | `storage-plugin` |
| Exports | `put`, `verify` |
| Template | [`sdk/templates/storage`](https://github.com/degoya/rDownloader/tree/main/sdk/templates/storage) |
| Contract | [Interface `storage`](plugin-reference#interface-storage) |

## What the host promises

- **Nothing local is deleted until `verify` says the destination holds the object.** That is why
  the check is a call of its own: an upload that returned success and lost the file would
  otherwise take the only copy with it.
- **You read the package through a handle, never a path**, and only the file the job names. A
  file inside one of the package's folders is named by its relative path (`Film/film.mkv`), and
  the destination is expected to keep that path, creating the folders it needs.
- **A password never reaches you.** Credentials come from the stored remote logins, matched on the
  destination's host and port; the password reaches the request as `{{secret}}`.

## Permissions

The scaffold asks for `net_http` with `*`, because where somebody runs their server is not knowable
in advance. It is narrower than it looks: what applies to an upload is the host of the destination
that upload is for, and nothing else. A plugin for one hosted service names that service's hosts
instead. `source` is granted by the type, and a storage plugin alone may send `PUT`, `MKCOL`,
`PROPFIND` and `DELETE`. `net_stream` is available for a destination that is not HTTP.

`[extension] claims` stays empty: a destination is chosen by name in the post-processing settings.

Ask for exactly what you use. The install preview shows every grant to the person deciding
whether to install the plugin, and a component importing an interface its manifest does not
grant cannot be instantiated at all. Every capability is listed under
[Capabilities](plugin-reference#capabilities).

## Rules worth knowing first

`verify` answers `false` for a missing object; an error is for a check that could not be made.
`source.progress(done, total)` moves the upload's percentage; report per chunk and the host
throttles it.

## Step by step

### 1. Scaffold it

`plugin new` reads its templates from `sdk/templates`, so run it from a checkout of the repository:

```bash
git clone https://github.com/degoya/rDownloader.git
cd rDownloader
rdownloader plugin new --type storage --out ../myuploads
cd ../myuploads
```

`rdownloader plugin new` is part of the application. Without an installation, the packaging tool
`rd-pack` — `cargo build --profile release-test -p rd-pack` in the checkout — takes the same
arguments: `target/release-test/rd-pack plugin new --type storage --out ../myuploads`.

The directory name becomes the crate name and the plugin's slug (`--name` sets another). The
scaffold gets a plugin id of its own, its own copy of the contract in `wit/rdownloader.wit` — so
nothing about the build needs the checkout any more — and its own Ed25519 key pair:
`plugin-signing.key`, whose public half is already in `manifest.toml`. Keep that file out of
version control.

### 2. Make it yours

- `src/lib.rs` holds the destination, the checkpoint and the reading of answers; the scaffold
  uploads in resumable chunks — open, send each chunk at its offset, complete.
- `src/guest.rs` holds `put` and `verify`.
- `manifest.toml`: `[capabilities.net_http] domains`, `[limits] timeout_milliseconds`.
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
  --component target/wasm32-unknown-unknown/release/myuploads.wasm \
  --locales locales --key plugin-signing.key --output myuploads.rdplug
rdownloader plugin conformance myuploads.rdplug --json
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
`rdownloader plugin install myuploads.rdplug --root data/plugins`. **Review before installing** shows
every permission it asks for and the key it is signed with; the first package signed with a key
this installation has not seen asks to trust that key — compare its fingerprint. The plugin becomes
active after the next restart; see [Installing and trust](installing-and-trust).

Set the upload target under **Settings → Post-processing** to
`plugin:<plugin-id>/<destination>` — *Use a plugin destination* next to the field fills it in;
everything after the first slash is your plugin's own vocabulary. See
[Post-processing](post-processing#upload).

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

- [Upload destinations](plugin-reference#upload-destinations) in the plugin reference — what the host does
  with each call, in full
- [Interface `storage`](plugin-reference#interface-storage) — every function and type, generated from
  the contract
- [Developing a plugin](developing-a-plugin) — the tools, translations, errors and
  what every type shares
- [The `storage` template](https://github.com/degoya/rDownloader/tree/main/sdk/templates/storage) on GitHub
