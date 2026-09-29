# Writing a transfer backend

A transfer backend carries the bytes of a protocol rDownloader does not speak itself. Links with
the URL schemes it declares are routed to it, and it runs on the same queue, under the same speed
limit, with the same resume rules as the built-in HTTP, FTP and SFTP transfers. It moves bytes;
where they land and whether the download counts as finished is the application's decision.

| | |
| --- | --- |
| Scaffold | `rdownloader plugin new --type transfer` |
| `plugin_type` | `transfer` |
| World | `transfer-plugin` |
| Exports | `probe`, `run` |
| Template | [`sdk/templates/transfer`](https://github.com/degoya/rDownloader/tree/main/sdk/templates/transfer) |
| Contract | [Interface `transfer`](plugin-reference#interface-transfer) |

## What the host promises

- **You move bytes; the application decides where they land and whether they count.** You never
  see a path and never promote a file: `sink` writes into this transfer's own part file, and the
  length is checked against `probe` without you.
- **`sink.committed()` is the truth about what reached the disk.** Resume from it, not from your
  checkpoint: the checkpoint is your notes, and it may lag behind after a crash.
- **A connection is a number the host owns.** Every socket is closed when the invocation ends, so a
  leaked handle costs nothing — but closing early frees a slot. Reads are paced by the transfer's
  bandwidth limit before the bytes reach you.

## Permissions

The scaffold asks for `net_stream`: raw TCP or TLS to the hosts and ports it lists. There is no
wildcard port — a backend free to reach any port on a host it named would be a port scanner with
a manifest. `sink` is granted by the type itself, and `net_http` may be added for a protocol that
needs a side channel over HTTPS.

A transfer backend carries a `[transfer]` section instead of a provider: its `slug` (the namespace
of its messages) and the `schemes` whose links it serves. A `[provider]` section is refused for
this type.

Ask for exactly what you use. The install preview shows every grant to the person deciding
whether to install the plugin, and a component importing an interface its manifest does not
grant cannot be instantiated at all. Every capability is listed under
[Capabilities](plugin-reference#capabilities).

## Rules worth knowing first

Two rules to keep: check `should-stop` between reads, or the execution budget stops you without
a checkpoint; and report `resumable: false` when your protocol cannot continue a file, so the host
starts over instead of trusting a resume. The host records size and modification time on the first
attempt and refuses a continuation whose file changed.

## Step by step

### 1. Scaffold it

`plugin new` reads its templates from `sdk/templates`, so run it from a checkout of the repository:

```bash
git clone https://github.com/degoya/rDownloader.git
cd rDownloader
rdownloader plugin new --type transfer --out ../myprotocol
cd ../myprotocol
```

`rdownloader plugin new` is part of the application. Without an installation, the packaging tool
`rd-pack` — `cargo build --profile release-test -p rd-pack` in the checkout — takes the same
arguments: `target/release-test/rd-pack plugin new --type transfer --out ../myprotocol`.

The directory name becomes the crate name and the plugin's slug (`--name` sets another). The
scaffold gets a plugin id of its own, its own copy of the contract in `wit/rdownloader.wit` — so
nothing about the build needs the checkout any more — and its own Ed25519 key pair:
`plugin-signing.key`, whose public half is already in `manifest.toml`. Keep that file out of
version control.

### 2. Make it yours

- `src/lib.rs` reads your addresses, your protocol's reply lines and the checkpoint. The scaffold
  speaks a deliberately small line protocol over TLS so that what you read is the contract; replace
  it with yours.
- `src/guest.rs` holds `probe` (size and modification time, asked before the first byte) and `run`
  (connect, resume from `sink.committed()`, write, stop on request).
- `manifest.toml`: `[transfer] schemes`, `[capabilities.net_stream] hosts` and `ports`,
  `max_concurrent_downloads`.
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
  --component target/wasm32-unknown-unknown/release/myprotocol.wasm \
  --locales locales --key plugin-signing.key --output myprotocol.rdplug
rdownloader plugin conformance myprotocol.rdplug --json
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
`rdownloader plugin install myprotocol.rdplug --root data/plugins`. **Review before installing** shows
every permission it asks for and the key it is signed with; the first package signed with a key
this installation has not seen asks to trust that key — compare its fingerprint. The plugin becomes
active after the next restart; see [Installing and trust](installing-and-trust).

Queue a link with your scheme, for example through the LinkGrabber; the transfer shows in the
download queue like any other. An upgrade of the backend takes effect the next time a job starts.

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

- [Transfer backends](plugin-reference#transfer-backends) in the plugin reference — what the host does
  with each call, in full
- [Interface `transfer`](plugin-reference#interface-transfer) — every function and type, generated from
  the contract
- [Developing a plugin](developing-a-plugin) — the tools, translations, errors and
  what every type shares
- [The `transfer` template](https://github.com/degoya/rDownloader/tree/main/sdk/templates/transfer) on GitHub
