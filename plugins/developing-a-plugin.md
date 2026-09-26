# Developing a plugin

`rdownloader plugin new` scaffolds a plugin that **builds, packages and passes conformance before
you change a line of it** — so the first failure you see is about your code, not about the setup.

## What you need

| Tool | Version |
| --- | --- |
| Rust | 1.98, Edition 2024 |
| `cargo-component` | 0.21.1 — the version the bundled plugins are built with |
| Target | `wasm32-unknown-unknown` (`rustup target add`) |
| `wasm-tools` | For the import check |

## Scaffolding

```bash
rdownloader plugin new --type resolver --out ./myhoster
cd myhoster
cargo component build --release --target wasm32-unknown-unknown
```

`--type` takes eleven of the twelve worlds: `resolver`, `transfer`, `intake`, `auth`, `oauth`,
`crawler`, `remote-job`, `enricher`, `notifier`, `postprocess`, `storage`.

**`stream-transform` has no template yet.** Start from any other one — every scaffold ships the
complete contract in `wit/rdownloader.wit` — set `plugin_type = "stream-transform"` in
`manifest.toml` and point `[package.metadata.component.target] world` at
`stream-transform-plugin`. `plugins/example-stream-transform/` in the repository is a working
reference.

The directory name becomes the crate name and the manifest's provider slug; `--name` sets a
different one.

> `plugin new` reads its templates from `sdk/templates`, so run it from a checkout of the
> repository or from a directory holding a copy of that folder. A release binary on its own does
> not carry them.

The scaffold brings **its own copy of the WIT contract**, `rdownloader:plugin@0.9.0`, in `wit/`, so nothing about the build
needs a checkout of rDownloader, and **its own Ed25519 key pair** in `plugin-signing.key` — which
belongs in your secret store, not in version control.

## Building without WASI

```bash
cargo component build --release --target wasm32-unknown-unknown
```

`cargo-component` additionally needs the `wasm32-wasip1` target for its own componentisation; the
finished plugin nevertheless imports **only** the WIT host contract.

**A component that imports anything outside `rdownloader:plugin` is refused** — when it is
packaged, and again when it is installed. That includes a `wasi:` interface pulled in by a
dependency you did not choose directly.

`scripts/check-plugin-imports.sh` reads the import section with `wasm-tools` and names the
offending interface. The CI workflow template runs the same check.

## Capabilities

Each grant in `[capabilities]` is **one WIT interface**.

- A component importing an interface its manifest does not grant is refused at packaging time and
  again at install time, and **cannot be instantiated at all** — so asking for less than you use
  fails loudly at build time rather than quietly at a user's download.
- **Ask for exactly what you use.** The plugin manager shows your grants to the person deciding
  whether to install you.
- The file system, other processes, and the network beyond your declared domains are **not
  capabilities that happen to be denied**. There is no interface for them.

## Translations

The scaffold ships `locales/en.json`. **English is the one language a localised plugin must
carry** — a package with any locale file and no `en.json` is refused.

The interface is offered in German, English, Spanish and French, and the bundled plugins ship all
four as `de.json`, `en.json`, `es.json` and `fr.json`. A language a plugin lacks falls back to
English.

## The three scaffolds that arrive with real logic

Both keep everything that does not need a WebAssembly toolchain **outside** the component, so
`cargo test` runs in a fresh scaffold straight away.

### `oauth`

A full authorization-code flow with PKCE **and** a device-code flow beside it, including SHA-256
and base64url written out in `src/pkce.rs` — a guest has no WASI to borrow them from.

```bash
rdownloader plugin new --type oauth --out ./myprovider
cd myprovider && cargo test
```

**The PKCE verifier and the `state` are built from `host.random-bytes`** — 32 bytes of operating
system entropy each, drawn separately, and from nothing else. A value computed from the clock and
the account id is one anybody holding those public inputs can recompute, and a recomputable
verifier defeats the whole point of PKCE. **An empty answer from `host.random-bytes` is a
refusal**: fail the sign-in on it.

It ships serving both ways in — `oauth_flows = ["redirect", "device"]` at the top of
`manifest.toml`, **above the first `[table]` header**, or TOML makes it a key of that table.
Delete the entrance your provider does not offer, from the manifest **and** from `src/guest.rs`:
the host calls only what the manifest names, so there is no stub to keep working. A manifest that
leaves the field out serves the redirect and nothing else.

Three rules the flow turns on, before you change it:

1. **A provider that refuses ends the sign-in; one that cannot be reached must not.**
2. **"Not confirmed yet" is waiting**, neither of the above.
3. **Nothing a provider wrote is ever repeated verbatim.**

### `crawler`

A breadth-first walk of a folder tree with its own limits on depth, breadth and cycles, an address
matcher that claims narrowly, and a listing reader. Twelve unit tests run in a fresh scaffold.

```bash
rdownloader plugin new --type crawler --out ./myfolders
cd myfolders && cargo test
```

Two rules that matter most:

1. **The walk bounds itself** rather than leaning on the fuel budget.
2. **An empty or unreachable folder is a failure with a stable code** — never an empty list, which
   would create a package with nothing in it.

### `remote-job`

The seven short calls of a job, none of which waits, and the two calls of the cache question;
the content key derived locally in `src/source.rs`
from a magnet or a bencoded container; SHA-1 written out in `src/digest.rs` so the only dependency
stays `wit-bindgen`; and the provider's state vocabulary mapped in `src/reply.rs`. Twelve unit
tests run in a fresh scaffold.

```bash
rdownloader plugin new --type remote-job --out ./myprovider
cd myprovider && cargo test
```

Three rules to keep before you change it:

1. **`identify` never makes a request, and never invents a key.** It is what stops a duplicate:
   the key is written down *before* `submit` is called, so a second submission of the same content
   is impossible before any network call happens. A key that changed between two calls, or that
   needed a request to compute, would defeat the guard it exists for.
2. **Nothing waits.** Each function returns on the provider's next answer; the row, the remote
   identifier, the clock, the person's answer and the restart belong to the application.
3. **An unknown state waits** rather than failing a job that is going perfectly well. That is the
   arm of `src/reply.rs` that matters.
4. **Only a provider that keeps the answer may ask.** After `choose`, the next poll has to read
   the selection back from the provider. A job that answers `awaiting-choice` a second time is
   ended by the application under `remote_job.choice_not_kept`, never asked again.

**The cache question** is two functions that reach no job. `cache-kinds` names what the plugin can
ask its provider about — `torrent` (a magnet; a `.torrent` the application holds arrives as the
magnet of its info hash), `usenet` (an NZB address or its bytes) and `hoster` (a file address
another installed plugin resolves). It reaches nothing and is asked once per load; the scaffold
returns an empty list, and then `check-cached` is never called. `check-cached` takes an account
and up to 100 queries and answers **exactly one answer per query, in the order given** — a list of
any other length is refused whole, because a shifted list would put one link's cache on another.
Each answer is `cached`, `known` (the provider knows it but does not hold it; stored as online) or
`unknown`, with an optional file name and size. There is deliberately no *offline*: a cache that
does not hold a file has not shown the file is gone. The call is **read-only at the provider** — a
provider whose only way to find out is to submit answers `unknown` — and a failure drops the
whole call's answers and changes no link.

## Conformance

```bash
rdownloader plugin conformance myhoster.rdplug --json
```

Answers machine-readably whether this application would run your package. Run it before you
publish anything.

## Errors and user-facing text

**User-facing text never lives in the plugin as prose.** It lives as a stable code, translated in
the plugin's own catalogue — the same rule the application follows.

An error value a provider wrote that is not code-shaped is **dropped whole** rather than filtered:
filtering keeps the digits of a leaked credential.

## Testing against a running service

```bash
rdownloader serve --plugin-development-mode
```

accepts unsigned packages. Package with `--development` to produce one. Local development only.

## Related pages

- [Plugin overview](overview) — what each type may and may not do
- [Plugin reference](plugin-reference) — the manifest field by field, every plugin type, the
  contract
- [Packaging, signing and distribution](packaging-signing-and-distribution)
- [Installing and trust](installing-and-trust)

**Reference in the repository:**
[`sdk/README.md`](https://github.com/degoya/rDownloader/blob/main/sdk/README.md) ·
[`rdownloader.wit`](https://github.com/degoya/rDownloader/blob/main/crates/rd-plugin-api/wit/rdownloader.wit),
the contract
