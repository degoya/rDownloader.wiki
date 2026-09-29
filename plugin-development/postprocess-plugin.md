# Writing a post-processing step

A post-processing step runs once a package has been downloaded, after cleanup and before a user
script: checking, converting, renaming, tagging. It is switched on globally or per category, in an
ordered list — installing one changes nothing until somebody enables it.

| | |
| --- | --- |
| Scaffold | `rdownloader plugin new --type postprocess` |
| `plugin_type` | `postprocess` |
| World | `postprocess-plugin` |
| Exports | `run` |
| Template | [`sdk/templates/postprocess`](https://github.com/degoya/rDownloader/tree/main/sdk/templates/postprocess) |
| Contract | [Interface `postprocess`](plugin-reference#interface-postprocess) |

## What the host promises

- **You never name a file.** A package handle plus the names in `files` is all there is, and both
  only mean anything inside this invocation. `files` holds every file of the package, folders
  walked, as relative paths (`Film/film.mkv`). A file may be renamed to a bare name in the folder
  it is in, never over an existing one.
- **Stopping is normal.** Check `should-stop` and return `stopped` with a checkpoint; the host
  stores it and hands it back, so a service restart resumes instead of starting over.

## Permissions

The scaffold asks for nothing: reading the package is part of the type, through `source`, which no
manifest can ask for. Add `net_http` only for a step that has to reach a service.

`[extension] claims` stays empty: a step is switched on per category rather than matched against a
link.

Ask for exactly what you use. The install preview shows every grant to the person deciding
whether to install the plugin, and a component importing an interface its manifest does not
grant cannot be instantiated at all. Every capability is listed under
[Capabilities](plugin-reference#capabilities).

## Rules worth knowing first

Nothing to do is `skipped`, not `failed` — a failure would fail every package in a category the
step is switched on for. And the checkpoint holds everything a resumed run needs, not only an
offset: the scaffold's keeps the file, the offset and the checksum so far.

## Step by step

### 1. Scaffold it

`plugin new` reads its templates from `sdk/templates`, so run it from a checkout of the repository:

```bash
git clone https://github.com/degoya/rDownloader.git
cd rDownloader
rdownloader plugin new --type postprocess --out ../mystep
cd ../mystep
```

`rdownloader plugin new` is part of the application. Without an installation, the packaging tool
`rd-pack` — `cargo build --profile release-test -p rd-pack` in the checkout — takes the same
arguments: `target/release-test/rd-pack plugin new --type postprocess --out ../mystep`.

The directory name becomes the crate name and the plugin's slug (`--name` sets another). The
scaffold gets a plugin id of its own, its own copy of the contract in `wit/rdownloader.wit` — so
nothing about the build needs the checkout any more — and its own Ed25519 key pair:
`plugin-signing.key`, whose public half is already in `manifest.toml`. Keep that file out of
version control.

### 2. Make it yours

- `src/lib.rs` holds the work and the checkpoint; the scaffold computes a CRC-32 per file, reading
  in chunks and stopping half-way without losing what was done.
- `src/guest.rs` holds `run`.
- `manifest.toml`: `[limits] timeout_milliseconds` — a step may run for minutes.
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
  --component target/wasm32-unknown-unknown/release/mystep.wasm \
  --locales locales --key plugin-signing.key --output mystep.rdplug
rdownloader plugin conformance mystep.rdplug --json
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
`rdownloader plugin install mystep.rdplug --root data/plugins`. **Review before installing** shows
every permission it asks for and the key it is signed with; the first package signed with a key
this installation has not seen asks to trust that key — compare its fingerprint. The plugin becomes
active after the next restart; see [Installing and trust](installing-and-trust).

Enable the step under **Settings → Post-processing**, globally or for one category, and
download a package into it; see [Post-processing](post-processing#plugin-steps).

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

- [Post-processing steps](plugin-reference#post-processing-steps) in the plugin reference — what the host does
  with each call, in full
- [Interface `postprocess`](plugin-reference#interface-postprocess) — every function and type, generated from
  the contract
- [Developing a plugin](developing-a-plugin) — the tools, translations, errors and
  what every type shares
- [The `postprocess` template](https://github.com/degoya/rDownloader/tree/main/sdk/templates/postprocess) on GitHub
