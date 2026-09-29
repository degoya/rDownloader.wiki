# Installing plugins and trust

Plugins are managed under **Settings → Plugins**. The page groups installed plugins by the types
actually present, with a count each, shows per plugin which version runs and which one the next
start runs, and lists the plugin repositories and the updates they offer.

## Where plugins come from

![Settings → Plugins: the inventory of 69 installed plugins filtered by type, and each plugin's version, permissions, hosts and update setting](images/screenshots/42-settings-plugins.png)

**Bundled.** Sixty-nine ship in the release, next to the executable under `plugins/`. Only the
services you chose are installed — in the setup assistant, or with one click under **Available
services** on this page — and `serve` updates the installed ones automatically at startup. An
update never installs a plugin you did not choose; see
[Bundled plugins](bundled-plugins#choosing-what-is-installed).

> A build that shipped **without** bundled plugins says so at startup, rather than presenting an
> installation with no hoster resolvers and nothing explaining why. In Docker the log line is
> `no bundled plugin packages found`.

**From a repository.** Updates and further plugins come from the [plugin
repositories](#plugin-repositories) — the official one is built in.

**Manually.** Install a `.rdplug` package through the web interface (an upload) or from the
command line:

```bash
rdownloader plugin install myhoster.rdplug --root data/plugins
```

### Review before installing

Every install from the web interface — an upload or a package from a repository, signed with a
trusted key or not — first opens **Review before installing**: the package's name and version,
the versions already installed here, the publisher (author and signing key), every permission it
asks for — capabilities, **Web addresses**, **Direct connections to** — its release notes and its
package digest. For an update, **New compared with v…** comes first: the permissions the newest
installed version does not have yet, each as a red badge, or a line saying it asks for nothing
new. The key line says where the key stands:

| Key | What happens |
| --- | --- |
| Signed with a key you already trust | **Install** installs it |
| A key this installation has not seen before | **Install** trusts it — compare the fingerprint first |
| The key id belongs to a different trusted key | Cannot be installed |
| A plugin repository withdrew this signing key | Cannot be installed |
| Unsigned package | Only a development installation accepts it |

A package that was withdrawn, or that this build cannot run, says so and cannot be installed.

**When it runs.** A plugin installed for the first time runs at once when it is a hoster, a
multihoster or a sign-in plugin — an account you add right after installing it can be tested
straight away. Every other kind of plugin, and every update of a plugin that already runs, becomes
active after the next restart: a download already under way must not change plugin half-way. The
message after installing says which of the two it was. Until the restart, testing an account whose
plugin waits for it says exactly that: **installed; it runs after the next restart**.

## Trust

Every `.rdplug` carries an **Ed25519 signature**. Verification happens when it is installed, and
again at every startup.

**Compiled code is cached, never trusted blindly.** A plugin is compiled once and the result kept
in `plugin-cache/` in the data directory, so later starts do not compile again. Every cache entry
is checked against a record the service wrote itself before it is used; a damaged, copied-in or
unrecorded entry is deleted and compiled again, never run. The signature and digest checks of the
package still come first on every load.

### The release key

Compiled into the application. Additional trusted release keys can be passed at service start,
repeatable:

```bash
rdownloader serve --trusted-plugin-key KEY_ID=BASE64_PUBLIC_KEY
```

`--no-default-plugin-key` drops the compiled-in one.

### Trust on first use, for third-party keys

When a package is signed with a key rDownloader does not know, the install preview — or the CLI —
**shows the fingerprint and asks you to approve it** before the key is trusted persistently.

```bash
rdownloader plugin keys list
rdownloader plugin keys trust --from-package myhoster.rdplug
rdownloader plugin keys revoke <KEY_ID>
```

### Trust roots, roles and rotation

Trust roots are a **table with a role** — application release, plugin, tool manifest, repository,
site-rule pack — and an optional expiry. Rotating a key is therefore an entry with an overlap
window, rather than a build that stops trusting everything signed with the old one.

A key trusted for one role signs nothing under another: a tool-manifest key cannot vouch for a
plugin package, and a site-rule key cannot vouch for an application release.

**An individual artefact can be withdrawn by its digest** without revoking the key that signed it.
Revoking the key would take down every other artefact the same author signed. Both kinds of
withdrawal — a key and a single package — leave a record in the [audit
log](diagnostics-and-maintenance), and lifting one does too.

The signature, digest, trust and freshness primitives are shared by plugin packages, the managed
tool manifest, the site-rule pack and application releases. The length-prefixed digest framing is
pinned by a byte-literal test and **never changes**, so every `.rdplug` already published keeps
verifying.

## Plugin repositories

A repository publishes one signed index of the packages it offers and of what it withdraws.
**A repository only delivers packages**: each one still has to be signed by a plugin key you
trust, exactly as an uploaded one does, and a downloaded package is installed only when its size
and digest match the index and its entry tells the truth about it — the same plugin id, name,
version, type, contract, signing key, author and permissions as the package itself, and signed at
all, development mode or not. A package that differs is refused with *The downloaded package does
not match its index entry*.

The repositories are listed under **Plugin repositories** in Settings → Plugins:

- **Official** — the index attached to the newest rDownloader release, signed with the key
  compiled into the application. It is built in: it can be switched off (**Use Official**), never
  removed.
- **A third-party repository** is added under **Add a repository** with its **Index address
  (https://)** and its **Repository public key (Base64)**, as its publisher publishes it.
  rDownloader fetches the index, checks that the key signs it and shows **Approve the repository
  key** with the key's fingerprint and the number of packages offered. Approve only if that
  fingerprint matches the one the publisher published. A changed key means removing the repository
  and adding it again.

The repositories are checked shortly after the service starts, then every 24 hours (**Check every
(hours)**, 1 to 168), and on **Check now**. Each repository shows when it was last checked
successfully, until when its index is valid, and the reason when the last check failed. An index
that is tampered with, signed by another key, older than one already accepted, or expired is
refused whole. Offline, only a stored index that still verifies is used.

Switching a repository off stops its checks, updates and offers; **Remove repository** removes a
third-party one. Either way, **plugins installed from it stay installed**.

### Updates

**Updates** lists, per installed plugin, a newer version from an enabled repository: newer than
every installed version and **signed with the key the installed version is signed with**. A newer
version under another key comes from a different publisher and shows only as an offer.
**Available plugins** lists what the repositories offer that is not installed here, marked when it
needs another plugin contract, a newer rDownloader, or was withdrawn.

**Review update** opens the install preview. An update that asks for a capability, a web address
or a stream host the installed version does not have is marked **New permissions** and waits for
your review in every case; hovering the mark names exactly what is new.

Each plugin's **Versions** panel has **Install updates automatically**. Switched on, the next
repository check installs an update on its own — only under a plugin key that is already trusted,
and never one marked **New permissions**. Either way, an installed update becomes active at a
restart; only a plugin installed for the first time can run at once.

## Versions: running, under test, previous

Installing never removes the version it replaces: a download already under way keeps the version
it started with. Each plugin card has a **Versions** panel:

- **Running** — the version that runs now; **From the next start** — the one the next start
  runs, with **Restart to apply** when the two differ. Right after an update is installed,
  **Running** still names the old version: the new one runs only after the restart.
- **Activate** another installed version (**Another installed version**), or **Roll back to** the
  one that ran before.
- **Test** puts a version **Under test** beside the running one. **Only downloads started with
  this version on purpose run it**, until you activate it; **Discard** ends the test.
- **Release notes** — what the repositories say about each version, as plain text, newest first.
  For the official plugins these are the changelog entries of that version.

Activating and testing first check the version in full, as the next start would load it, and
refuse a version that would not load. **Every choice takes effect at the next start.** New work
runs only the active version; the other installed versions serve only the downloads that
started on them.

An installed update becomes active at the next start, and the version it replaces becomes the
one **Roll back** returns to. A plugin you hold on an older version on purpose — rolled back,
an older version activated, or a newer one under test — keeps running that version; the update
waits installed beside it.

**Trying a version on one download.** Once a version under test is loaded (after a restart), a
download whose hoster plugin has it offers **Test with {name} v{version}** in its row menu. It
starts that download on the tested version. A running download keeps the version it started
with; pause it first.

Every version choice is recorded in the [audit log](diagnostics-and-maintenance).

## Development mode

```bash
rdownloader serve --plugin-development-mode
```

Accepts **unsigned** packages. It is for local development only — never for a release, and never
on an installation reachable from anywhere else.

### Withdrawing one build

The plugin manager has a screen of its own for this: it lists what is withheld, marks the affected
version on its card, and lets you withdraw one build or lift it again. Two things are easy to get
wrong and are stated there:

- **It takes effect at the next start.** Nothing already running is torn down, exactly as with a
  revoked key.
- **The author's signing key stays trusted**, so every other plugin signed with it keeps loading.

A withdrawal is stored and read back when the service starts.

**Withdrawals from a repository.** The official repository's index can withdraw single packages
and whole signing keys; they reach this list and a key list of their own when the index is
accepted. A package signed by a withdrawn key is refused outright, the trust prompt included. A
third-party repository can withdraw only package versions that were installed here from it.

**A download pinned to a withdrawn version** is not moved to another version without a word. A
download that would have started on its own is held, and every affected download says *The plugin
version … this download was pinned to has been withdrawn*. Resuming it continues with the
plugin's current version.

## Enabling, disabling and removing

Every installed plugin can be:

- **deleted**, behind a confirmation;
- **switched off** without being removed — it stays installed and listed so it can be switched
  back on, but it is no longer loaded, compiled or executed, and **its provider is no longer
  offered when creating an account**.

A disabled plugin takes effect on the next start.

## When a plugin cannot run

**Incompatible plugins are skipped at startup without blocking the service**, and are listed in
the plugin manager **with the reason** and a way to remove them — rather than disappearing
silently.

The two reasons: it was built for an older contract, or it asks for a permission this version does
not know.

## Diagnostics

Each plugin carries a **sanitised execution history**: which version, which entry point, which
failure class, with a quotable correlation id and **no credentials**. It is shown in the plugin
manager and served by `GET /api/v1/plugins/{id}/executions`. A plugin that has never recorded
anything shows no diagnostics section at all, rather than one that opens onto nothing.

A log line about a plugin carries the plugin's **name** beside its id — a UUID is the right thing
to grep for and the wrong thing to read.

## Before you install a third-party plugin

The install preview shows the publisher, the signing key's standing and **every permission the
package asks for** before you commit. Read the domain allowlist: a resolver that asks for a wildcard domain, or for credential
expansion it does not need, is asking for more than its job requires.

Remember what the sandbox does **not** allow, so you do not need to worry about it: no file
system, no other processes, no network beyond the declared domains — a redirect to anywhere else
included — no WASI.

## Related pages

- [Plugin overview](overview) — what the types are and what each may do
- [Bundled plugins](bundled-plugins)
- [Packaging, signing and distribution](packaging-signing-and-distribution)
- [Security and privacy](security-and-privacy)
