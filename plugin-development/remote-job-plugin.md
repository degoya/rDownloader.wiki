# Writing a remote job plugin

A remote job is work that happens at somebody else's provider and outlives the call that started
it. A magnet handed to a debrid account answers with an identifier, not a file: it runs for
minutes or hours, it may stop half-way until a person has said which files they want, and the
account keeps it afterwards. This is the type to write for a debrid or cloud-download provider;
the files it finishes are then fetched like any other download.

Seven short calls carry a job, and none of them waits; two more answer whether the provider's
cache already holds a source.

| | |
| --- | --- |
| Scaffold | `rdownloader plugin new --type remote-job` |
| `plugin_type` | `remote-job` |
| World | `remote-job-plugin` |
| Exports | `claims`, `identify`, `submit`, `adopt`, `poll`, `choose`, `discard`, `cache-kinds`, `check-cached` |
| Template | [`sdk/templates/remote-job`](https://github.com/degoya/rDownloader/tree/main/sdk/templates/remote-job) |
| Contract | [Interface `remote-job`](plugin-reference#interface-remote-job) |

## What the host promises

- **Nothing here waits.** Every call returns on the provider's next answer. The waiting lives on
  a row in the host's database, which costs no fuel and survives a restart.
- **You remember nothing.** A guest is instantiated fresh for every call; whatever the next one
  needs goes into `remote-handle.job-state`, which the host stores verbatim and hands back.
- **The duplicate is prevented on the host's side.** `identify` gives the host a content key
  derived locally, the host writes it down before `submit` is called, and `adopt` closes the one
  window that leaves — a crash between the request leaving and the identifier coming back.
- **You never see a credential.** The account's token reaches a request only as
  `{{secret:<reference>}}`, towards the domains the manifest declares.

## Permissions

The scaffold asks for `secrets` — the one vault slot the account's token lives in — and `net_http`
with the provider's API. A remote-job manifest without at least one `net_http` domain is refused:
a job that cannot reach its provider cannot submit, poll, choose or delete. `job-context` is
granted by the type.

`[extension] claims` names the provider slug whose account the jobs run on; the host looks the
account up and expands the secret for it.

Ask for exactly what you use. The install preview shows every grant to the person deciding
whether to install the plugin, and a component importing an interface its manifest does not
grant cannot be instantiated at all. Every capability is listed under
[Capabilities](plugin-reference#capabilities).

## Rules worth knowing first

1. **`identify` never makes a request and never invents a key.** A key that changed between two
   calls, or that needed a request, would defeat the guard it exists for.
2. **An unknown state waits** rather than failing a job that is going well.
3. **Only a provider that keeps the answer may ask.** After `choose`, the next poll has to read
   the selection back from the provider; a job that asks a second time is ended.
4. **`discard` is called from one explicit, confirmed request and from nowhere else.** What
   rDownloader did not put in somebody's account on its own it does not take out on its own.

The scaffold's `cache-kinds` returns an empty list, and then `check-cached` is never called. A
provider whose cache can be asked answers exactly one answer per query, in the order given, and
reads only — see [The cache question](plugin-reference#the-cache-question).

## Step by step

### 1. Scaffold it

`plugin new` reads its templates from `sdk/templates`, so run it from a checkout of the repository:

```bash
git clone https://github.com/degoya/rDownloader.git
cd rDownloader
rdownloader plugin new --type remote-job --out ../myjobs
cd ../myjobs
```

`rdownloader plugin new` is part of the application. Without an installation, the packaging tool
`rd-pack` — `cargo build --profile release-test -p rd-pack` in the checkout — takes the same
arguments: `target/release-test/rd-pack plugin new --type remote-job --out ../myjobs`.

The directory name becomes the crate name and the plugin's slug (`--name` sets another). The
scaffold gets a plugin id of its own, its own copy of the contract in `wit/rdownloader.wit` — so
nothing about the build needs the checkout any more — and its own Ed25519 key pair:
`plugin-signing.key`, whose public half is already in `manifest.toml`. Keep that file out of
version control.

### 2. Make it yours

- `src/source.rs` derives the content key of a magnet or a `.torrent` locally; `src/digest.rs`
  writes SHA-1 out, so the only dependency stays `wit-bindgen`.
- `src/reply.rs` maps your provider's state vocabulary.
- `src/guest.rs` holds the calls against your provider's API.
- `manifest.toml`: `secrets`, `[capabilities.net_http] domains`, `[extension] claims`.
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
  --component target/wasm32-unknown-unknown/release/myjobs.wasm \
  --locales locales --key plugin-signing.key --output myjobs.rdplug
rdownloader plugin conformance myjobs.rdplug --json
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
`rdownloader plugin install myjobs.rdplug --root data/plugins`. **Review before installing** shows
every permission it asks for and the key it is signed with; the first package signed with a key
this installation has not seen asks to trust that key — compare its fingerprint. The plugin becomes
active after the next restart; see [Installing and trust](installing-and-trust).

Add an account for your provider under **Settings → Accounts**, then use **Hand a magnet to an
account** under [Remote jobs](remote-jobs): the job shows there with its progress.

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

- [Remote jobs](plugin-reference#remote-jobs) in the plugin reference — what the host does
  with each call, in full
- [Interface `remote-job`](plugin-reference#interface-remote-job) — every function and type, generated from
  the contract
- [Developing a plugin](developing-a-plugin) — the tools, translations, errors and
  what every type shares
- [The `remote-job` template](https://github.com/degoya/rDownloader/tree/main/sdk/templates/remote-job) on GitHub
