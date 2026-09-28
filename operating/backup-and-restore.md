# Backup and restore

Two different things are called "backup" here, and they solve different problems:

1. **The settings bundle** — everything you configured, exported as one versioned JSON file, with
   or without your credentials.
2. **Per-area bundles** — subscriptions, stream channels or automations on their own, portable
   between installations.

Neither backs up your **downloaded files**. That is your storage's job.

## The settings bundle

![Settings → Backup & restore: exporting the settings, optionally with credentials under a passphrase, and importing a bundle](images/screenshots/48-settings-backup.png)

**Settings → Backup & restore.**

### What it contains

The settings document and the configuration tables:

- storage roots,
- categories and routing rules,
- watched folders,
- stream channels,
- subscriptions,
- proxy profiles,
- provider accounts,
- Usenet servers,
- authentication profiles.

It also records which application version wrote it and when.

**What it does not carry**: the queue and its history, downloaded files, the audit log, the stored
log records, your post-processing scripts, the archive password list, installed plugins, and the
site rules — those have an export of their own, below.

### With or without secrets

Two export modes:

- **Without credentials** — safe to keep anywhere. Accounts and servers arrive without their
  passwords and API keys, which you re-enter afterwards.
- **With encrypted credentials** — protected by a passphrase you choose. Key derivation is
  **Argon2id**, encryption is **XChaCha20-Poly1305**.

> The TOTP seed **never** travels in a settings backup, in either mode. A test fails if that
> changes.

### Restoring

Before anything is written, the bundle is validated: format version, ids, references and settings.

The restore then **atomically replaces** the configuration tables, so no partially imported
configuration can remain if something goes wrong halfway.

Encrypted secrets are transferred into **new vault references** during import — the old
references are not reused.

Afterwards you get a summary of what was imported, and settings that can change at runtime take
effect immediately.

A bundle that claims no default storage root, or several, is **repaired** on import — exactly one
root is always the default.

## Per-area bundles

Subscriptions, stream channels with their schedules, and automations each export to their own
bundle, from their own view (**Subscriptions**, **Streams**, **Automation**). Site rules export and
import the same way, from **Settings → Site rules**; an imported rule arrives switched off.
Categories and routing rules export together or on their own from **Settings → Storage & rules**
— see [Exporting and importing](storage-categories-and-rules#exporting-and-importing).

They behave differently from the settings bundle on purpose:

- They **merge by name** rather than replacing.
- They carry **no credentials**, and therefore need no passphrase.
- They reference categories, notification targets and channels **by name**, so the bundle means
  the same thing on another installation.

Two consequences:

- **A subscription that needed an API key arrives switched off.** Enter the key, then enable it.
- **A script subscription is neither exported nor imported** in a bundle, because it starts a
  program on the machine. The settings backup, which only the administrator makes and restores,
  carries it.
- **An automation whose action cannot be resolved is skipped whole**, rather than imported without
  the action — a rule that silently does nothing is worse than a rule that is missing.

### Duplicating a subscription

A subscription can be duplicated as the starting point for a similar one. The copy arrives
**disabled and without the original's API key**.

## What to back up on disk

If you want a real disaster-recovery copy, back up the **data directory**:

| Path | Holds |
| --- | --- |
| `data/rdownloader.sqlite3` | The database: queue, packages, configuration, history |
| `data/secrets/` | The encrypted secret store |
| `data/plugins/` | Installed plugin versions |
| `data/passwords.txt` | The archive password list |
| `data/scripts/` | Your post-processing scripts |
| `data/tools/` | Managed external-tool versions — re-downloadable, so optional |
| `data/plugin-cache/` | Compiled plugin code — rebuilt when missing, so optional |
| `data/plugin-repositories/` | The last verified index of each plugin repository — fetched again, so optional |

In Docker that is the whole of `/config`.

**Stop the service first**, or copy the SQLite database with a tool that understands it — a naive
copy of a live database can be inconsistent.

> The secret store's master key comes from the **operating-system keyring**, with a private `0600`
> fallback file on Unix. A copy of `data/` on a different machine may therefore not be able to
> decrypt the secrets. The settings bundle with encrypted credentials is the portable route.

## Before an upgrade

Back up `data/` before replacing binaries. Migrations run automatically on the first start of a
new version and are not designed to be undone.

## Related pages

- [Installation](installation) — upgrading
- [Security and privacy](security-and-privacy) — where secrets live
- [Subscriptions](subscriptions) · [Automation](automation)
- [Diagnostics and maintenance](diagnostics-and-maintenance)
