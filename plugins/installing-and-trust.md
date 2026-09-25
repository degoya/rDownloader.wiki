# Installing plugins and trust

Plugins are managed under **Settings → Plugins**. The page groups installed plugins by the types
actually present, with a count each, and marks which of two installed versions is the one being
loaded.

## Where plugins come from

![Settings → Plugins: the .rdplug upload, the inventory of 72 installed plugins filtered by type, and each plugin's version, permissions and hosts](images/screenshots/42-settings-plugins.png)

**Bundled.** Seventy-two ship in the release, next to the executable under `plugins/`. `serve`
installs newer versions of them automatically at startup.

> A build that shipped **without** bundled plugins says so at startup, rather than presenting an
> installation with no hoster resolvers and nothing explaining why. In Docker the log line is
> `no bundled plugin packages found`.

**Manually.** Install a `.rdplug` package through the web interface (from a URL or an upload) or
from the command line:

```bash
rdownloader plugin install myhoster.rdplug --root data/plugins
```

## Trust

Every `.rdplug` carries an **Ed25519 signature**. Verification happens when it is installed, and
again at every startup.

### The release key

Compiled into the application. Additional trusted release keys can be passed at service start,
repeatable:

```bash
rdownloader serve --trusted-plugin-key KEY_ID=BASE64_PUBLIC_KEY
```

`--no-default-plugin-key` drops the compiled-in one.

### Trust on first use, for third-party keys

When a package is signed with a key rDownloader does not know, the Plugins view — or the CLI —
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

A withdrawal is stored and read back when the service starts. It used to live only in the running
process and was forgotten on the next one.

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

The plugin manager shows the type, the ABI version and **every granted permission** before you
commit. Read the domain allowlist: a resolver that asks for a wildcard domain, or for credential
expansion it does not need, is asking for more than its job requires.

Remember what the sandbox does **not** allow, so you do not need to worry about it: no file
system, no other processes, no network beyond the declared domains, no WASI.

## Related pages

- [Plugin overview](overview) — what the types are and what each may do
- [Bundled plugins](bundled-plugins)
- [Packaging, signing and distribution](packaging-signing-and-distribution)
- [Security and privacy](security-and-privacy)
