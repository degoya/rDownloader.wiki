# Running a plugin repository

A plugin repository brings your plugins, and every later version, to people without a download by hand. They add it
once under **Settings → Plugins → Repositories**, with its address and your repository public key. Your plugins then
appear on their **Catalogue** tab, and new versions show as **Update available**.

In short:

1. [Create a repository key](#keys) and publish its fingerprint.
2. [Build and sign the index](#publishing-the-first-index) over your signed packages, and upload both to an HTTPS host.
3. [Sign again](#the-validity-window) before the index expires, by default after 90 days. The
   [GitHub Pages workflow](#automating-it-with-github-pages) does this for you.

How a single package is built and signed is on
[Packaging, signing and distribution](packaging-signing-and-distribution).

## What a repository is, and what it is not

A repository is a static directory on an HTTPS host: your signed `.rdplug` packages and one
signed document, `rdownloader-plugin-index.json`, that lists them. Nothing runs on the server.

- **It delivers; it vouches for nothing.** Every package is installed like an uploaded one. It must be signed by a
  *plugin* key the person trusts. For an unknown plugin key they are asked to compare its fingerprint. Approving
  your repository key does not approve your plugin key, and the other way round.
- **It describes every package precisely.** The index names each package by the digest its
  plugin signature covers, its size, id, version, type, contract, publisher and permissions. A
  downloaded package that differs from its entry in any of these is refused before it is
  installed.
- **An update is the same publisher's newer version.** A version is offered as an update only
  when it is signed by the plugin key the installed version is signed with. A newer version under
  another key appears as a separate package with its own review.
- **It can withdraw only what it delivered**: package versions that were installed from it on that installation. It
  cannot withdraw a key, a bundled plugin or a version someone uploaded by hand.
- **It expires.** An expired index is refused, so you have to sign a new one regularly, even when nothing changed.

One repository can list packages from several authors; each author's plugin key is still trusted
on its own.

## Keys

A repository uses two kinds of key, one per role, and a key of one role signs nothing under the
other:

| Key | Signs | Who holds it |
| --- | --- | --- |
| Plugin key | each `.rdplug` | the plugin's author |
| Repository key | the index | whoever runs the repository |

Generate the repository key once:

```bash
rdownloader plugin keygen --role repository --output ./keys
```

This writes `rdownloader-repository.key` (the private key, PEM, readable only by you) and
`rdownloader-repository.pub` (the public key, Base64).

**Choose a key id of your own**, for example `example-org-repository-v1`, or take the one the command prints. Pass it as
`--key-id` every time you sign. `rdownloader-repository-v1` belongs to the official repository. People approve your key
under the id your index names, so keep both for as long as the repository exists.

- **Keep the private key offline** or in a CI secret, never in the repository and never on the
  web host. Whoever holds it can sign an index every installation of your repository accepts.
- **Publish the fingerprint** somewhere other than the web host of the index, for example in the README of your source
  repository. It is the hexadecimal SHA-256 of the public key:

  ```bash
  base64 -d < keys/rdownloader-repository.pub | sha256sum
  ```

  Adding the repository shows this fingerprint and asks the person to compare it. That comparison
  is the whole protection against someone serving an index under their own key.
- **Publish the public key** (the one line in `rdownloader-repository.pub`) and the index address
  beside it. The address is the full URL of the index file, not of its directory.

## Hosting

Any static HTTPS host works: GitHub Pages, an object storage bucket with a public HTTPS endpoint,
a plain web server. What the application requires of it:

- **HTTPS at every step.** The index address is `https://` without a user name or password; plain
  HTTP is refused, and so is a redirect to it. At most five redirects are followed.
- **Plain bytes.** The file is read as it is served; the content type does not matter.
- **Answers in time.** Each fetch — the index or one package — has 120 seconds.
- **Bounded sizes.** The signed index at most 4 MiB, a package at most 96 MiB and never more than
  the size its entry declares.

A directory that serves the packages beside the index:

```
https://example.org/rdownloader/
├── rdownloader-plugin-index.json
├── myhoster-1.0.0.rdplug
├── myhoster-1.1.0.rdplug
└── mycrawler-0.2.0.rdplug
```

**Package addresses.** By default each entry's address is the package's file name, beside the index. This keeps the
directory movable. Name the files plainly, `<name>-<version>.rdplug`: a relative address may have no leading `/`, no
`..`, no scheme, query or fragment, and no spaces.

If the packages live elsewhere, `--base-url` writes absolute addresses. It has to be `https://` and end with `/`, and
every package must be found directly under it.

## Publishing the first index

1. Put the signed packages into one directory, one `.rdplug` per plugin version. Check each with
   `rdownloader plugin verify` and `plugin conformance`, both
   [with `--trusted-key`](packaging-signing-and-distribution#verifying) for your plugin key.
2. Build and sign the index:

   ```bash
   rdownloader plugin index build ./site --out ./site/rdownloader-plugin-index.json \
     --key ./keys/rdownloader-repository.key --key-id example-org-repository-v1
   ```

   `--key` can be left out when `RDOWNLOADER_REPOSITORY_SIGNING_KEY` holds the PEM text. The
   warning that the application embeds no repository root under your key id is expected. The
   command refuses to sign an index the application would refuse, and prints how many packages it
   signed and until when the index is valid.
3. Upload the directory to the host.
4. Add the repository on a [test installation](#testing-with-a-test-installation). The command
   `rdownloader plugin index verify` cannot do this for you: it checks only the official repository's index.
5. Publish the index address, the public key and the fingerprint.

## Automating it with GitHub Pages

The SDK ships a workflow that does all of this:
[`sdk/ci/repository.yml`](https://github.com/degoya/rDownloader/blob/main/sdk/ci/repository.yml).
Copy it into `.github/workflows/` of the repository that publishes your packages, then:

1. Store the PEM text of the repository key as the secret `REPOSITORY_SIGNING_KEY`.
2. Set `KEY_ID` in the workflow to your key id.
3. Choose `PACKAGE_SOURCE`: `releases` collects every `.rdplug` attached to a published,
   non-prerelease release of the repository; `folder` takes `packages/`.
4. Set Settings → Pages → Source to *GitHub Actions*.

The index address is then `https://<owner>.github.io/<repository>/rdownloader-plugin-index.json`.

- **When it runs**: when a release is published, when `packages/`, `notes/` or `revocations.json` change on `main`, once a
  month, and by hand.
- **What it does**: it downloads `rd-pack`, which has the publishing commands of `rdownloader` with the same arguments, and checks it
  against the `SHA256SUMS` of its release. Then it builds and signs the index with relative addresses and deploys the
  packages and the index.
- **Which release** `rd-pack` comes from is set in `RDOWNLOADER_VERSION`, 1.56.0 or later.
- **The key** reaches the build step only through the secret and never appears in the log.

> GitHub switches off scheduled workflows in a public repository without activity for 60 days, and mails the owner before.
> Switch the workflow back on, or the index runs out.

## Adding a new version

Add the new package to the directory, build the index again over all packages, and upload both.
Nothing else is needed:

- **The sequence takes care of itself.** An installation refuses an index whose sequence is not
  higher than the last one it accepted, so an older index cannot be replayed; `index build` uses
  the signing time in seconds. Pass `--sequence` only with a reason: after an index with a very
  high sequence, every installation that saw it refuses all lower ones.
- **Installations see it within a day.** Each installation checks its repositories shortly after
  it starts and then every 24 hours by default (between 1 and 168, set by the person), or when
  the person clicks *Check now*.
- **Keep older versions listed while someone may need them.** An installation is offered the newest version *it can
  run*. If only the newest version is listed, an older rDownloader that cannot run it gets no update. Older entries
  also keep their release notes in the version history. Dropping a version from the index removes nothing that is
  installed. The index holds at most 512 packages.
- **Never republish a version with other content.** A version number stands for one package. A
  changed build gets a new version, raised in its `manifest.toml`.
- **Updates wait for a click by default.** A person can let a plugin update itself; even then an
  update that asks for a permission the installed version does not have waits for review.
  Whatever is installed becomes active after the next restart.

## Release notes

`--notes <dir>` reads one plain-text file per package, named after the package file: `myhoster-1.1.0.rdplug` takes
`myhoster-1.1.0.txt`. A package without a file has no notes. The SDK workflow passes `notes/` when it exists.

- **Length**: at most 2,000 characters.
- **Plain text only**: newlines and tabs are kept, other control characters refuse the index, and nothing is rendered
  as markup.
- **Where they show**: in the install preview, beside an update and in the version history. There a note longer than
  three lines is folded behind **More**.
- **What is left out**: a file that says only *Maintenance release: internal changes only, no change in behaviour.*
  gives its package no notes. Notes that several versions repeat word for word show once, at the newest.

What reads best is what the official plugins publish: one to three sentences on what a user notices. Each scaffold has a
`CHANGES.md` with a `## <version>` section per version for this.

## Withdrawing a version

Withdraw a broken or dangerous version by its package digest. Deleting it is not enough:

1. Look up the digest in your current index:

   ```bash
   jq -r '.payload.packages[] | select(.version == "1.1.0") | "\(.name) \(.package_digest)"' \
     rdownloader-plugin-index.json
   ```

2. Write it into the withdrawal file, exactly in this shape (both lists may be empty, no other
   field is accepted; each digest is 64 lowercase hexadecimal characters):

   ```json
   {
     "package_digests": [
       "3f5c…64 lowercase hex…"
     ],
     "keys": []
   }
   ```

3. Remove the package itself from the directory (with the SDK workflow: delete the asset from its
   release, or the file from `packages/`). An index that offers a package it withdraws is refused
   as contradictory, and `index build` stops with "is offered and withdrawn".
4. Build with `--revocations revocations.json` and publish. The SDK workflow passes
   `revocations.json` when it exists.

Publish the fixed version as a new version number in the same index, so that the update is waiting.

At its next check, an installation that got this version **from your repository** records the withdrawal. The version no
longer loads from the next start. A download pinned to it is held with the reason, and resuming it runs the plugin's
current version. Nothing already running is stopped.

- Keep every withdrawn digest in the file for good. An installation that was offline picks the
  withdrawal up from whichever index it sees next, and removing a digest from the file lifts
  nothing that was already recorded.
- The `keys` list is read only from the official repository. A third-party repository cannot
  withdraw a plugin key; the plugin's author rotates it as described under
  [Rotation and withdrawal](packaging-signing-and-distribution#rotation-and-withdrawal).
- A version someone uploaded by hand, or installed from another repository, is out of your
  repository's reach. Tell users; each person can
  [withdraw a version](installing-and-trust#withdrawing-one-build) on their own
  installation.

## The validity window

Every index has an issue time and an expiry. `index build` makes it valid for 90 days
(`--valid-days`, between 1 and 366). After the expiry:

- a check refuses the index as `plugin_index.stale`, and the repository shows that error;
- at the next start the installation deletes its cached copy, and the repository offers nothing
  and no update until a valid index is published;
- everything already installed stays installed and keeps working.

**Re-sign on a schedule**, well inside the window — the SDK workflow does it monthly. A re-signed
index with unchanged packages is a new index with a higher sequence, and installations take it
as such. The issue time must not be more than an hour ahead of the installation's clock, so sign
on a machine whose clock is right.

## Changing or losing the repository key

**You cannot change a repository key silently.** An installation stores the key it approved together with its key id and
refuses an index signed by another key or under another id. Each person has to remove the repository and add it again
with the new key.

- **Planned change.** Publish the new public key and fingerprint, and serve an index signed with the new key at a new
  address. Keep signing the old address with the old key until people have moved, then stop the old one. Removing a repository forgets which
  versions were installed through it, so a withdrawal from the new one does not reach versions installed through the
  old one.
- **Lost key.** No new index can be signed. The last one expires within its window, and the
  repository then offers nothing. Generate a new key, publish it with its fingerprint, and ask
  people to remove the repository and add it again. Installed plugins are not affected.
- **Leaked key.** Whoever holds it can sign indexes that installations accept. They cannot make anybody install a
  package, because that still needs a trusted plugin key. But they can hide your versions and withdraw versions
  installed from your repository. Ask people to remove the repository, then proceed as for a lost key. You cannot
  revoke the key remotely.

For a lost or leaked **plugin** key, see
[Key management](packaging-signing-and-distribution#key-management).

## Testing with a test installation

Use an installation that is not your everyday one, for example the release binary in an empty directory with a port of
its own:

```bash
mkdir rd-test && cd rd-test
rdownloader serve --listen 127.0.0.1:8711
```

The index has to be on a real HTTPS host; the application refuses anything else, including a
local plain-HTTP server. Publish it at its final address or at a staging copy, then:

1. Under **Settings → Plugins → Repositories → Add a repository**, enter the index address and the Base64 public key.
2. Compare the fingerprint the dialog shows with yours, and approve.
3. Check that the **Catalogue** tab lists every package as **Repository**, with its release
   notes, and that *Index valid until* shows the expected date.
4. Install one plugin, restart, and check that it runs.
5. Publish a newer version, click *Check now*, and check that it appears under **Updates** in the **Catalogue**.

## Troubleshooting

When a check fails, the repository in Settings → Plugins → Repositories shows *Last check failed*
with the reason. The index accepted before stays in use until it expires, so a broken publication
does not remove anything at once.

| Code | Cause | Fix |
| --- | --- | --- |
| `plugin_repository.url_invalid` | The address is not a plain `https://` URL with a host, or it carries a user name, a password or a fragment. | Give the full `https://` address of the index file. |
| `plugin_repository.key_invalid` | The pasted key is not a Base64 Ed25519 public key. | Paste the one line from `rdownloader-repository.pub`. |
| `plugin_repository.key_does_not_sign` | The pasted key signed nothing in this index — another key, or the plugin key by mistake. | Publish the public key of the repository key the index is signed with. |
| `plugin_repository.key_fingerprint_mismatch` | The fingerprint confirmed differs from the key's. | Add the repository again and confirm the fingerprint it shows. |
| `plugin_repository.already_added` | This address is already in the list. | — |
| `plugin_repository.download_failed` | The host answered with an error (404 after a move), redirected to HTTP or more than five times, took longer than 120 seconds, or sent more than allowed. | Check the address in a browser; serve over HTTPS; keep the index under 4 MiB. |
| `plugin_index.malformed` | What came back is not a signed index — an HTML page, a truncated or edited file. | Serve the file exactly as `index build` wrote it. |
| `plugin_index.untrusted` | The index is signed under another key id than the approved one. | Sign with the same `--key-id` as before; a new id means removing and adding the repository. |
| `plugin_index.bad_signature` | The key id matches but the signature does not: another key under the same id, or a file changed after signing. | Sign with the approved key; never edit the signed file. |
| `plugin_index.stale` | The index expired, its sequence is not higher than one already accepted, or it is issued more than an hour in the future. | Re-sign with the default sequence on a machine with a correct clock. |
| `plugin_index.invalid` | The content breaks a rule: a limit, a duplicate id and version, an address that leaves the directory, a package that is offered and withdrawn. | Build with `index build`, which refuses the same things. |
| `plugin_index.too_large` | The signed index is over 4 MiB. | List fewer packages or shorter notes. |
| `plugin_index.schema_version_unsupported` | The index uses a format this rDownloader cannot read. | Build with a release whose format the installations read. |
| `plugin_index.revoked` | rDownloader itself withdrew this exact document. | Publish a newly signed index. |
| `plugin_repository.digest_mismatch` | The downloaded package is not the one the index names — replaced after the index was built, or a stale cache in front of the host. | Rebuild the index after every change to the packages, and never replace a published file. |
| `plugin_repository.package_mismatch` | The package's own manifest differs from its entry, or it is unsigned. | Build the index from the very packages you publish. |

What `index build` itself refuses:

| Message | Fix |
| --- | --- |
| `the key given is not the repository root rdownloader-repository-v1` | Pass `--key-id` with your own key id. |
| `no .rdplug packages in …` | Point it at the directory that holds the packages. |
| `… is unsigned` / `… is not signed by the key its manifest names` | Package and sign with your plugin key, then verify. |
| `… is listed twice` | Two files carry the same plugin and version; keep one. |
| `… is offered and withdrawn` | Remove the withdrawn package from the directory. |
| `--valid-days must be between 1 and 366` | Choose a window in that range. |
| `the base URL … must end with '/'` / `is not https` | Give `--base-url` as `https://…/`. |

## Related pages

- [Packaging, signing and distribution](packaging-signing-and-distribution): keys, packaging and the
  index flags
- [Installing and trust](installing-and-trust#plugin-repositories): what the person
  adding your repository sees
- [Plugin reference](plugin-reference#plugin-repository-index): the index format and
  its limits
- [Developing a plugin](developing-a-plugin)
