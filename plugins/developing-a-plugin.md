# Developing a plugin

`rdownloader plugin new` creates a scaffold: a small, working plugin of the type you choose. It **builds,
packages and passes conformance before you change a line**, so the first failure you see is about your code, not
about the setup.

This page has the steps and rules that all types share. The page of your type, from the
[table of types](#scaffolding), has what is different: its promises, permissions, rules, what to change and how
to try it.

## What you need

| Tool | Version |
| --- | --- |
| Rust | 1.100, Edition 2024 |
| Target | `wasm32-unknown-unknown` |
| `wasm-tools` | 1.261.0, the version the bundled plugins are made with. It makes the component and checks its imports |
| The repository | A checkout, for the templates in `sdk/templates` |

```bash
rustup target add wasm32-unknown-unknown
cargo install wasm-tools --version 1.261.0 --locked
git clone https://github.com/degoya/rDownloader.git
```

**Licences.** Templates and contract are MIT. The bundled plugins are GPL-3.0-or-later.

## Step by step

The examples build a resolver called `myhoster`. Replace the type and the name with yours.

### 1. Scaffold it

```bash
cd rDownloader
rdownloader plugin new --type resolver --out ../myhoster
cd ../myhoster
```

Run it from the checkout, or from a folder that holds a copy of `sdk/templates`. A release binary does not carry
the templates.

Without an installation of rDownloader, build the packaging tool `rd-pack` in the checkout. It takes the same
arguments for `new`, `package`, `verify`, `conformance` and `index`. It has no `keygen`, `install` or `keys`:

```bash
cargo build --profile release-test -p rd-pack
target/release-test/rd-pack plugin new --type resolver --out ../myhoster
```

The directory name becomes the crate name and the plugin's slug. `--name` sets another one. The scaffold gets:

- a plugin id of its own
- a copy of the contract `rdownloader:plugin@0.12.0` in `wit/rdownloader.wit`, so the build needs no checkout
- an Ed25519 key pair in `plugin-signing.key`, with the public half already in `manifest.toml`
- a `.gitignore` with `plugin-signing.key`, `target/` and `*.rdplug`

> **Keep `plugin-signing.key` out of version control** and leave those lines in the `.gitignore`. Move the key
> into your secret store before you publish.

### 2. Make it yours

1. Read the comment at the top of `src/lib.rs`. It states what the host promises your type.
2. Change `description` and `author` under `[metadata]` in `manifest.toml`.
3. Change the files that the page of your type lists under *Make it yours*.
4. Write the English text of every code you report into `locales/en.json`.

The scaffold's `README.md` names its files and the rules worth knowing first.

### 3. Test it

```bash
cargo test
```

The tests need no WebAssembly toolchain: only `src/guest.rs`, the translation into the contract's types, is
specific to `wasm32`. Give every answer of your provider that you read a test of its own.

### 4. Build the component

```bash
cargo build --release --target wasm32-unknown-unknown
wasm-tools component new target/wasm32-unknown-unknown/release/myhoster.wasm -o target/myhoster.wasm
```

Details and the rule about imports are under [Building without WASI](#building-without-wasi).

### 5. Package and sign it

```bash
rdownloader plugin package --manifest manifest.toml \
  --component target/myhoster.wasm \
  --locales locales --key plugin-signing.key --output myhoster.rdplug

KEY_ID=$(sed -n 's/^key_id = "\(.*\)"/\1/p' manifest.toml)
PUBLIC_KEY=$(sed -n 's/^public_key = "\(.*\)"/\1/p' manifest.toml)
rdownloader plugin conformance myhoster.rdplug --trusted-key "$KEY_ID=$PUBLIC_KEY" --json
```

`--trusted-key` is needed because the command knows only the built-in key. The two `sed` lines read yours from the
manifest. [Conformance](#conformance) has to be clean before you publish.

**For a key that outlives the scaffold:**

1. Run `rdownloader plugin keygen --role plugin --output ./keys`. Keep `keys/` out of version control too.
2. Put the content of `keys/rdownloader-plugin.pub` into `public_key` in `manifest.toml`.
3. Put the key id the command prints into `key_id`, or a name of your own.
4. Package with `--key keys/rdownloader-plugin.key`, and set the two variables above again.

In CI, the variable `RDOWNLOADER_PLUGIN_SIGNING_KEY` with the private key's PEM text replaces `--key`. See
[Packaging, signing and distribution](packaging-signing-and-distribution).

### 6. Install and trust it

- **Unsigned, for a first try**: package with `--development` instead of `--key`, and start
  [a service in development mode](#testing-against-a-running-service).
- **Signed, in the web interface**: drop the file onto the upload field under **Settings → Plugins → Catalogue**.
- **Signed, on the command line**: trust the key, install, then restart rDownloader:

  ```bash
  rdownloader plugin keys trust --from-package myhoster.rdplug --yes
  rdownloader plugin install myhoster.rdplug
  ```

  You need both. Without `keys trust`, `install` refuses the package. Both commands use the service's own data folder. For a portable copy, run them in the folder
  the service starts from, or name the places with `--database` and `--root`.

In the web interface, **Review before installing** shows every permission and the signing key. For a key this installation has not
seen, compare the fingerprint before you choose **Trust and install**. The message afterwards says whether the
plugin runs at once or after a restart. See
[Installing plugins and trust](installing-and-trust#review-before-installing).

Then try it as the page of your type describes.

### 7. Publish it

Publish the `.rdplug` with the fingerprint of your key, or run a
[plugin repository](running-a-plugin-repository), so that people get new versions in their
**Catalogue**. A repository only delivers: each user still has to approve your plugin key.

The reusable workflow
[`sdk/ci/plugin.yml`](https://github.com/degoya/rDownloader/blob/main/sdk/ci/plugin.yml) builds, checks the
imports, packages and runs conformance on every push and pull request. It signs only on a push to the default
branch or a tag, so a pull request never sees the key.

## Scaffolding

`--type` takes every world of the contract, thirteen in all. Each has a page of its own:

| `--type` | What it does |
| --- | --- |
| [`resolver`](resolver-plugin) | Turns a hoster link into a downloadable address and checks links |
| [`transfer`](transfer-plugin) | Carries the bytes of a protocol the application does not know |
| [`intake`](intake-plugin) | Turns text and URLs into LinkGrabber candidates |
| [`intake-mirrors`](intake-mirrors-plugin) | An intake parser that also states every source of a file |
| [`crawler`](crawler-plugin) | Turns one address into the files behind it |
| [`remote-job`](remote-job-plugin) | Runs a job that lives at a provider and outlives the call |
| [`auth`](auth-plugin) | Signs an account in through the provider's own flow |
| [`oauth`](oauth-plugin) | Signs an account in by OAuth and renews the token |
| [`enricher`](enricher-plugin) | Adds metadata to a link |
| [`notifier`](notifier-plugin) | Delivers notifications to one more destination |
| [`postprocess`](postprocess-plugin) | Runs one more step after a package has been downloaded |
| [`storage`](storage-plugin) | Uploads finished packages somewhere |
| [`stream-transform`](stream-transform-plugin) | Answers with an address and how its bytes become a file |

<a id="every-scaffold-is-a-working-example"></a>

Each scaffold does something a real plugin of its type does, for example a PIN sign-in, a resumable chunked
upload, a CRC-32 over a package or a bounded folder walk. The templates are in
[`sdk/templates`](https://github.com/degoya/rDownloader/tree/main/sdk/templates).

## Building without WASI

`cargo build` makes a WebAssembly core module. `wit_bindgen::generate!` in `src/guest.rs` has embedded the world
it implements, so `wasm-tools component new` needs neither a world nor a WASI adapter to turn it into the
component. The finished plugin imports **only** the WIT host contract.

**A component that imports anything outside `rdownloader:plugin` is refused**, when it is packaged and again when
it is installed. That includes a `wasi:` interface pulled in by a dependency you did not choose directly.

To find the offending interface, run the script from the checkout:

```bash
scripts/check-plugin-imports.sh target/myhoster.wasm
```

It reads the import section with `wasm-tools`. The CI workflow runs the same check.

## Capabilities

Each grant in `[capabilities]` is one permission; most stand for one WIT interface.

- **Ask for exactly what you use.** The install preview shows every grant to the person who decides whether to
  install your plugin.
- A component that imports an interface its manifest does not grant is refused when it is packaged and when it is
  installed. So a missing grant fails in your build, not in a user's download.
- The file system, other processes and the network beyond your declared domains are not capabilities. There is no
  interface for them, so there is nothing to ask for.

Every capability is listed in the [Plugin reference](plugin-reference#capabilities).

## What the host enforces

These rules hold for every type:

- **One plugin, one service, format or destination**, so that each can be updated and switched off on its own.
- **You never see a stored password or key.** You write a marker, and the host puts in the one secret this call was
  granted, only towards the hosts the credential belongs to. A marker without a grant is refused, not sent empty. See
  [Credentials the plugin never sees](plugin-reference#credentials-the-plugin-never-sees). There are two exceptions:
  with the `cookies` capability you read the account's cookie values, and a sign-in plugin holds the new token until it
  hands it to the host. Treat both as secrets.
- **You propose, the application decides.** Links go through the LinkGrabber review, the blocklist and the routing
  rules. Retries, backoff and the quiet hours of notifications belong to the application.
- **A failing intake parser costs only its own feature.** The intake keeps working.
- **You are called in a sandbox** (Wasmtime) without WASI, with limits on memory, computing time (fuel), run time
  and the size of an answer. See [Limits](#limits).
- **A missing plugin is reported early.** A notification target that names a plugin that is not installed is
  refused when it is saved. A sign-in for a provider that no installed plugin claims fails at once.
- **An OAuth sign-in answer can be used only once.**
- **A transfer is bound to its plugin version** before the first byte. A newer version never continues a file an
  older one began. Partial data without that binding is discarded and the file starts anew.

What each type may and may not do is on its page above and in the
[Plugin reference](plugin-reference#plugin-types).

## Translations

The scaffold ships `locales/en.json`. **English is the one language a localised plugin must carry.** A package
with any locale file and no `en.json` is refused.

The interface is offered in German, English, Spanish and French. The bundled plugins ship all four as `de.json`,
`en.json`, `es.json` and `fr.json`. A language you leave out falls back to English. A metadata field the
interface does not know is shown under its own name.

## Errors and user-facing text

**User-facing text never lives in the plugin as prose.** Report a stable code and translate it in your own
catalogue.

An error value from a provider that does not look like a code is **dropped whole**. Do not filter it: filtering
keeps the digits of a leaked credential.

**Read an HTTP status that nothing else explains the way the bundled plugins do**, so that people see the same
result whichever plugin served the link:

| Status | Category | Why |
| --- | --- | --- |
| `401`, `403` | `account-invalid`, or `permanent` when the request carried no account | A bot wall must not send anybody to fix credentials they never gave |
| `404`, `410` | `permanent` | The file is gone and is not retried. A link check still reports it `offline` |
| `451` | `offline` | Withheld for legal reasons, often regionally. It is retried |
| `429` | `rate-limited`, with the provider's `Retry-After` | |
| `5xx` | `transient`, with the provider's `Retry-After` if it sent one | |

Take `Retry-After` in seconds, at most one day: the host holds every wait to a day anyway. Read `Retry-After: 0`
as your own default wait, not as "retry at once".

## Limits

`[limits]` in your manifest names only what you change. A field you leave out has the default:

| Field | Default | Most a manifest may declare |
| --- | --- | --- |
| `memory_bytes` | 64 MiB | 512 MiB |
| `fuel` | 2 000 000 000 | 40 000 000 000 |
| `timeout_milliseconds` | 15 000 (15 s) | 1 800 000 (30 min) |
| `max_response_bytes` | 8 MiB | 64 MiB |
| `wait_budget_milliseconds` | 600 000 (10 min) | 1 800 000 (30 min) |

A value above the last column is refused when the plugin is packaged.

Your manifest states every other required field itself: the identity, the signing key and `[metadata]`. The
bundled plugins keep theirs in a shared file for `plugin package --defaults`. Your plugin needs no such file.

## Conformance

```bash
rdownloader plugin conformance myhoster.rdplug --trusted-key "KEY_ID=PUBLIC_KEY" --json
```

Take `KEY_ID` and `PUBLIC_KEY` from `key_id` and `public_key` in your `manifest.toml`. For an unsigned package, use
`--development-mode` instead of `--trusted-key`.

This answers, for a machine to read, whether this application would run your package. Besides what an installation
checks, it asks:

- **a resolver or a crawler** whether it claims links on hosts it does not declare
- **every package** whether each German, Spanish or French catalogue it ships has every code the English one has
- **every other type but OAuth** one question of its own

The run has no network: every request your plugin makes is refused. Each question has a stable `id` in the
report, so a CI job can act on the one that failed. A crash (a trap) never counts as a refusal.

| Type | Check `id` | What is asked |
| --- | --- | --- |
| notifier | `notifier_empty_destination` | A delivery to an empty destination is refused, not reported as delivered |
| auth | `auth_no_credentials` | A sign-in begun without credentials authorizes no account |
| intake | `intake_unknown_input` | Text in no format the parser reads yields no candidate |
| transfer | `transfer_undeclared_scheme` | An address in a scheme the manifest does not declare is refused |
| storage | `storage_unreached_verify` | `verify` never confirms an upload it could not reach |
| remote-job | `remote_job_containers` | A `.torrent` and an `.nzb` are claimed exactly when `[extension] containers` declares them |
| enricher | `enricher_empty_input` | An empty link gets no fields, and no failure |
| postprocess | `postprocess_empty_input` | A package without files finishes or is skipped, with no failure and no warning |
| stream-transform | `stream_transform_empty_input` | The empty address is not claimed, and asking does not fail |

An OAuth plugin is only instantiated against its world.

## Testing against a running service

> Development mode accepts unsigned packages. Use it only on your own computer, never on an installation others
> can reach.

```bash
rdownloader serve --plugin-development-mode
```

Create the unsigned package with `plugin package --development`.

## Related pages

- [Plugin overview](overview): what the types are for
- [Plugin reference](plugin-reference): the manifest field by field, every type, the contract
- [Packaging, signing and distribution](packaging-signing-and-distribution)
- [Running a plugin repository](running-a-plugin-repository)
- [Installing plugins and trust](installing-and-trust)

**In the source code:**
[`sdk/README.md`](https://github.com/degoya/rDownloader/blob/main/sdk/README.md) ·
[`rdownloader.wit`](https://github.com/degoya/rDownloader/blob/main/crates/rd-plugin-api/wit/rdownloader.wit),
the contract
