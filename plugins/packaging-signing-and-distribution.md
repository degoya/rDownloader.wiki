# Packaging, signing and distribution

A `.rdplug` package is a manifest, a WebAssembly component, optional translations, and an Ed25519
signature. This page is the reference for making one and getting it to users. For the way from a scaffold to a
first package, see [Step by step](developing-a-plugin#step-by-step).

## Generating a key

```bash
rdownloader plugin keygen --output ./keys --role plugin
```

> **Keep the private key in your secret store, not in version control.** The scaffold writes a first key into
> `plugin-signing.key`, which its `.gitignore` keeps out of a commit. Move it into your secret store before you
> publish anything.

This writes `keys/rdownloader-plugin.key` (private) and `keys/rdownloader-plugin.pub` (public). Put the content of the
`.pub` file into `public_key` in `manifest.toml`. Put the key id the command prints into `key_id`, or a name of your own.
The command also prints the matching value for `--trusted-key`.

`--role` takes `plugin`, `release`, `tool-manifest` or `repository`. A plugin needs `plugin`: a key trusted for one
role signs nothing under another.

## Packaging

```bash
rdownloader plugin package \
  --manifest manifest.toml \
  --component target/myhoster.wasm \
  --locales locales \
  --key plugin-signing.key \
  --output myhoster.rdplug
```

- `--key` names the private key, here the one of the scaffold. For the pair from `keygen` it is
  `keys/rdownloader-plugin.key`. It has to match the `public_key` in the manifest.
- `--key` can be left out when **`RDOWNLOADER_PLUGIN_SIGNING_KEY`** holds the PEM text. The CI workflow signs this
  way.
- `--development` writes an **unsigned** package instead. Only `serve --plugin-development-mode` and
  `verify`, `conformance` and `install` with `--development-mode` accept one. Use it for a local test, never for a release.

## Verifying

```bash
rdownloader plugin verify myhoster.rdplug --trusted-key "KEY_ID=PUBLIC_KEY"
rdownloader plugin conformance myhoster.rdplug --trusted-key "KEY_ID=PUBLIC_KEY" --json
```

- **`--trusted-key`** names your key: `key_id` and `public_key` from your `manifest.toml`. Without it, both commands know
  only the built-in key and refuse your package. You can repeat it.
- `verify` checks the signature against these keys.
- [`conformance`](developing-a-plugin#conformance) answers whether this application would run the package. It has to
  pass before you publish.
- `--no-default-plugin-key` ignores the built-in release key.
- `--development-mode` accepts an unsigned package.

## Installing

```bash
rdownloader plugin keys trust --from-package myhoster.rdplug --yes
rdownloader plugin install myhoster.rdplug
```

You need both commands. `keys trust` confirms the key, so that `install` accepts the package and the service loads it. A
withdrawn key or package is refused. `--trusted-key "KEY_ID=PUBLIC_KEY"` trusts a key for one installation only. The plugin
runs after the next restart. `--root` names another plugin folder than the service's own.

In the web interface it is the **Catalogue** tab under **Settings → Plugins**, for an upload and for a package from a
repository. Both open [Review before installing](installing-and-trust#review-before-installing) first.

## Key management

```bash
rdownloader plugin keys list
rdownloader plugin keys trust --from-package myhoster.rdplug [--yes]
rdownloader plugin keys revoke <KEY_ID>
```

`keys trust` without `--yes` shows the key and its fingerprint, ends with an error and trusts nothing.

A user who installs your package for the first time sees the **fingerprint** of your key
and has to approve it. Publish the fingerprint where they can compare it.

### Rotation and withdrawal

A trusted key carries a **role** and an optional **expiry**, so a key can be rotated with an
overlap window.

**Withdraw one bad build by its digest, not by revoking the key.** Revoking a key takes down every package its author
ever signed. A published `.rdplug` keeps verifying in every later release.

## CI

The SDK ships a **reusable workflow**,
[`sdk/ci/plugin.yml`](https://github.com/degoya/rDownloader/blob/main/sdk/ci/plugin.yml). Copy it into
`.github/workflows/`. It builds the component, checks the imports, packages, signs from
`RDOWNLOADER_PLUGIN_SIGNING_KEY` and runs conformance.

- **It signs only on a push to the default branch or a tag.** A pull request builds an unsigned development package,
  checked in development mode, so code nobody has merged never runs beside the signing key.
- It can only read the repository, and its actions are pinned to commits.
- The rDownloader release it downloads (`RDOWNLOADER_VERSION`, the release the SDK came with) is checked against that
  release's `SHA256SUMS`.

## Distribution

You publish a plugin **without changing the core repository**. Provider metadata and translations travel in the
package. There are two ways to users:

- **A file.** Publish the `.rdplug` and the fingerprint of its key. Users upload it under **Settings → Plugins →
  Catalogue**.
- **A repository.** Publish a signed index beside your packages. Users add it with its address and your repository
  public key. Your plugins then show in their **Catalogue** under **Available**, and new versions under **Updates**. A
  repository only delivers: every package in it still needs your plugin key, approved by the user.

### A repository index

A repository is one signed JSON document, `rdownloader-plugin-index.json`. For each package it lists the plugin id,
version, type, contract version, minimum rDownloader version, digest, size, address, publisher (key id, fingerprint,
author), permissions and plain-text release notes. It also lists the package digests it withdraws. It is signed with
a **repository** key, a role of its own beside the plugin key:

```bash
rdownloader plugin keygen --role repository --output ./keys
rdownloader plugin index build ./packages --out rdownloader-plugin-index.json \
  --key ./keys/rdownloader-repository.key --key-id example-repository-v1 \
  --base-url https://example.org/plugins/ --notes ./notes
```

- `index build` reads every signed `.rdplug` in the directory and checks that each is signed by
  the key its manifest names. `--key` can be omitted when `RDOWNLOADER_REPOSITORY_SIGNING_KEY`
  holds the PEM text. `--key-id` names your key; without it the index claims the official
  repository's id, and a key that is not the official one is refused under it.
- `--sequence` defaults to the signing time in Unix seconds, so a later index always supersedes an
  earlier one; a client refuses an index older than one it already accepted.
- The index is valid for 90 days (`--valid-days`, at most 366); an expired index is refused, so
  publish a new one before then.
- `--base-url` makes the package addresses absolute. Without it they are relative to the index's
  own address and cannot leave its directory.
- `--notes <dir>` takes the [release notes](running-a-plugin-repository#release-notes), one
  `<package file stem>.txt` of at most 2,000 characters per package.
- `--revocations <file>` takes the
  [withdrawal list](running-a-plugin-repository#withdrawing-a-version).
- `rdownloader plugin index verify <index> --packages <dir>` checks an index against the built-in key of the
  **official** repository, and each listed package against its digest and size. To check an index of your own, add
  the repository to a test installation.

The entry must match the package. A client refuses a downloaded package whose id, name, version, type, contract,
signing key, author or permissions differ from its entry. A repository of your own can withdraw only versions that
were installed from it.

Give users the index address and the Base64 of the repository public key, and publish its fingerprint. Adding the
repository shows that fingerprint for them to compare. The limits of the format are in the
[Plugin reference](plugin-reference#plugin-repository-index).

Hosting, new versions, signing again before the index expires, a lost key and the GitHub Pages workflow are on
[Running a plugin repository](running-a-plugin-repository).

## A checklist before publishing

1. `cargo test` passes in the scaffold's own tests.
2. `cargo build --release --target wasm32-unknown-unknown` and `wasm-tools component new` succeed.
3. The import check passes: nothing outside `rdownloader:plugin`.
4. `locales/en.json` exists.
5. The manifest asks for **exactly** the capabilities you use, with the narrowest domain
   allowlist that works.
6. `rdownloader plugin conformance <package> --trusted-key "KEY_ID=PUBLIC_KEY" --json` is clean.
7. The key fingerprint is published somewhere users can compare it.
8. Publishing through a repository: a test installation adds the repository, lists the package
   in the **Catalogue** under **Available** and installs it.

## Related pages

- [Developing a plugin](developing-a-plugin)
- [Installing and trust](installing-and-trust)
- [Plugin overview](overview)
- [Plugin reference](plugin-reference): keys and trust, building a package, superseded versions
- [Running a plugin repository](running-a-plugin-repository)
- [Command line client](command-line-client)

**Reference in the repository:**
[`sdk/`](https://github.com/degoya/rDownloader/tree/main/sdk)
