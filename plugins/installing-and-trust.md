# Installing plugins and trust

A plugin teaches rDownloader one more service, for example a hoster or a notification app. This page shows
how to install and update plugins, and how you decide whom to trust.

Everything is under **Settings → Plugins**, on four tabs:

- **Catalogue**: every plugin you can get, with search, updates and the upload of a package file. The number
  on the tab counts the waiting updates.
- **Installed**: what you have, sorted by type, with the version that runs now and the one that runs from the
  next start.
- **Repositories**: the sources that offer plugins and updates.
- **Trust**: the publishers you confirmed and the packages this machine refuses.

Each tab has its own address, for example `/settings/plugins?tab=trust`.

## Install a plugin

![Settings → Plugins on its Catalogue tab, beside Installed, Repositories and Trust: the card Services and plugins with the switch to install updates of all plugins automatically, filters by state and by kind, a search, and the services as cards with their state and Install where a service is still available](images/screenshots/42-settings-plugins.png)

1. Open **Settings → Plugins → Catalogue**.
2. Find the service, with the search or the filter **Available**.
3. Click **Install**. If the button says **Review**, only a repository offers the plugin. Read
   [what it asks for](#review-before-installing) and then install it.
4. If the message offers **Restart now**, the plugin [runs after a restart](#when-it-runs).

You can add several services at once in the [setup assistant](first-run).

## Install a package file

A plugin from somebody else comes as a `.rdplug` file. Before you install one, read
[Before you install a third-party plugin](#before-you-install-a-third-party-plugin).

1. Open the **Catalogue** tab and drop the file onto the upload field at the top, or choose it there. It may
   have up to 65 MiB.
2. Check the page **Review before installing**.
3. Click **Install**, or **Trust and install** if the publisher is new to you.

On the command line:

```bash
rdownloader plugin keys trust --from-package myhoster.rdplug
rdownloader plugin keys trust --from-package myhoster.rdplug --yes
rdownloader plugin install myhoster.rdplug
```

1. The first command shows the key id and the fingerprint, and then ends with an error. Nothing is trusted yet.
2. Compare the fingerprint. If it is right, the second command trusts the key, so that the plugin also loads at every
   start.
3. The third command installs the package. It accepts the keys you confirmed, and refuses withdrawn keys and packages.

`--trusted-key "KEY_ID=PUBLIC_KEY"` trusts a key for this one installation only. The plugin then does not load at the
start until you confirm the key.

Restart rDownloader afterwards. For a portable copy, run the commands in the folder rDownloader starts from.

### When it runs

This applies to the catalogue and to a package file alike:

- **At once**: a hoster, multihoster or sign-in plugin that you install for the first time. You can add and
  test your account straight away.
- **After the next restart**: every other kind of plugin, every update, and whatever you install on the command
  line. A running download never changes its plugin halfway.

Until the restart, testing an account whose plugin waits says *installed; it runs after the next restart*. The
sidebar shows **Restart pending**, and **Settings → System → Updates** lists what waits. Running downloads
continue after the restart. See [Restarting when needed](updates#restarting-when-needed).

### Review before installing

This page opens before every upload and every package a repository offers for review. Nothing is installed
until you confirm. It shows:

- the name and version, and the versions you already have
- the publisher: the author and where the signing key stands. Click it for the key id and the fingerprint. For
  a new key it is already open
- every permission the plugin asks for, with its **Web addresses** and **Direct connections to**
- **By its type**: what a plugin of this kind may always do. A post-processing plugin reads and renames the files of a
  finished package, an upload plugin also uploads them
- for an update, **New compared with v…**: what your newest installed version does [not claim yet](#updates-that-claim-more),
  as red badges
- the release notes, unless they only say that this is a maintenance release
- the package digest, a checksum of the whole package. Click it to see all of it

The **key id** is the name of the publisher's signing key. The **fingerprint** is a short checksum of the key itself,
which nobody else can imitate. The key decides what you can do:

| Key | What happens |
| --- | --- |
| Signed with a key you already trust | **Install** installs it |
| A key this installation has not seen before | **Trust and install** trusts the key from now on. Compare the fingerprint first |
| The key id belongs to a different trusted key | Cannot be installed |
| A plugin repository withdrew this signing key | Cannot be installed |
| Unsigned package | Only a [development installation](#development-mode) accepts it |

A package that was withdrawn, or that this version cannot run, says so and cannot be installed.

## The catalogue and updates

**Services and plugins** on the **Catalogue** tab lists everything that came with rDownloader and everything
your repositories offer. Filter it by **All**, **Installed**, **Available** or **Updates**.

To update a plugin, choose **Updates**, click **Review update** and confirm. The update becomes active after a
restart. The old version stays installed, so you can [go back](#versions-running-under-test-previous).

rDownloader calls something an update only if it is newer than all your installed versions and signed with the
same key. A newer version with another key comes from a different publisher and is shown as a separate offer.

### Install updates automatically

- **For all plugins**: switch on **Install updates of all plugins automatically** at the top of **Services and
  plugins**. It also covers plugins you install later. While it is on, the switches of the single plugins
  cannot be changed. When you switch it off, each plugin follows its own switch again.
- **For one plugin**: switch on **Install updates automatically** under **Versions** on its card.

An update set to install by itself is marked **Automatic** and is installed at the next check. Three limits
hold for updates from a repository:

- An update that [claims more](#updates-that-claim-more) than your installed version is marked **Asks for more** and
  waits for your click.
- The update must be signed with a key you already trust.
- A plugin that you rolled back or are testing keeps the version it runs.

The update still needs a restart. To have that done for you, switch on **Restart automatically when needed**
under **Settings → System → Updates**. rDownloader then restarts once nothing has run for five minutes. See
[Restarting automatically](updates#restarting-automatically).

The [bundled plugins](bundled-plugins) you use are also updated at every start, when the installed rDownloader
brings a newer version. **This happens without a question, also if the new version claims more.** A
[notification](notifications#operational-events) then names what is new. An update never installs a plugin you
did not choose.

### Updates that claim more

Before an automatic update is installed, rDownloader compares the downloaded package with your installed version. It
waits for your click if one of these is new:

| Kind | What it means |
| --- | --- |
| Permissions | For example solving captchas, or another port for direct connections |
| **Web addresses**, **Direct connections to** | Servers the plugin may reach |
| **Downloads from** | Further servers its files may come from |
| **Links** | Links, schemes or file types the plugin handles |
| **Credentials** | Accounts it works with, and where their credentials and cookies are sent |
| **By its type** | Access to the files of a package |

- The same or less is installed without a question. An address that `*.example.org` already covers is not new. A wider
  wildcard is.
- The update still waits after a restart. The catalogue, the preview and one
  [notification](notifications#operational-events) name what is new.
- **Your click confirms exactly this package.** If the next version claims more again, it asks again. If the repository
  offers another package in the meantime, you review it again.
- If a plugin is not set to update by itself, the list compares only the permissions and says *Links and credentials are
  compared in the preview*. So look at the preview before you confirm.

## Before you install a third-party plugin

> Read the permissions before you confirm. A plugin for one hoster that asks for every web address (`*`), or
> for a credential it does not need, asks for more than its job requires.

Compare the fingerprint on the review page with the one the author publishes, for example on the author's
website. **A wrong key lets somebody else deliver updates for this plugin.**

No plugin has access to your file system, can start programs or can reach a web address it did not declare, not
even through a redirect. Only plugins that process or upload a finished package can read and rename files, and only
the files of that package. More on this is in
[Security and privacy](security-and-privacy).

## Versions: running, under test, previous

An update never removes the version it replaces, and a running download keeps the version it started with. The
**Versions** part of a plugin's card on the **Installed** tab shows:

- **Running**: the version that runs now
- **From the next start**: the version the next start runs, with **Restart to apply** if the two differ
- **Under test**: a version you are trying out
- **Release notes**: what changed in each version, newest first. **More** unfolds a long note

You can:

- **Go back**: click **Roll back to v…**. This is the version that ran before.
- **Choose another version**: pick it under **Another installed version** and click **Activate**.
- **Try a version first**: pick it and click **Test**. Only downloads you start with it on purpose use it.
  **Activate** makes it the normal version, **Discard** ends the test.

**Every choice takes effect at the next start.** A version that would not load cannot be chosen. After you
rolled back, activated an older version or started a test, a new update is installed but waits beside the
version you chose.

**To try a version on one download**, put it under test and restart. Then choose **Test with … v…** in the
download's menu. The entry appears if the plugin of that download has a version under test. Pause a running
download first.

A release note that starts with *In …:* belongs to the older version named there, because the later ones
changed nothing you would notice.

### Remove old versions

**Superseded versions** on the card lists installed versions that no longer run. Remove a single one there, or
click **Remove all**. **Remove superseded versions** at the top of the list does it for every plugin at once.

You are asked once, and a message then says how many went and which stayed. A version stays if an unfinished
download still uses it, if the next start runs it or if it is under test.

## Enabling, disabling and removing

The buttons are at the bottom of each card on the **Installed** tab:

- **Disable** keeps the plugin but no longer runs it. You cannot create accounts for its service meanwhile.
  **Enable** brings it back. Both take effect at the next start. If another plugin that is switched on has the same short
  name, **Enable** is refused and names it. Switch that one off first.
- **Delete** removes the plugin after a question.
- **Withdraw** [blocks exactly this version](#withdrawing-one-build).

## When a plugin cannot run

rDownloader skips a plugin it cannot run and starts without it. The **Installed** tab lists it with the
reason and a button to remove it:

- It was built for an older version of the plugin interface. The author has to rebuild it.
- It asks for a permission or plugin type this version does not know.
- Its description file cannot be read. The package is damaged.

## Where plugins come from

**With rDownloader.** The release brings seventy-three plugins, in the folder `plugins/` next to the program.
Only the services you choose are installed. See [Bundled plugins](bundled-plugins#choosing-what-is-installed).

> A build without bundled plugins says so at the start. In Docker the log line is
> `no bundled plugin packages found`.

**From a repository.** When you install a bundled service, rDownloader first looks in the plugin repository. It
takes the plugin from there if the version is the same or newer, the key is the same and it
[claims no more](#updates-that-claim-more). Otherwise, or without a network, it takes the bundled one. A repository that did not answer is
skipped for five minutes.

**From a file** you upload yourself.

The catalogue shows the origin of each plugin: **Bundled**, **Repository** or **Uploaded**.

**When you update rDownloader** and the new version needs rebuilt plugins, it fetches them before the update
and installs them at its first start.

## Plugin repositories

A repository is a signed list of plugins on the web. **It only delivers.** Every package in it must still be
signed with a plugin key you trust. A package that does not match its entry in the list is refused with *The
downloaded package does not match its index entry*. An unsigned package from a repository is always refused,
in development mode too.

The **official** repository is built in. You can switch it off with **Use Official**, but not remove it.

To add another one:

1. Open **Settings → Plugins → Repositories**.
2. Under **Add a repository**, enter the **Index address (https://)** and the **Repository public key
   (Base64)** that the publisher gives you.
3. **Approve the repository key** shows the fingerprint and how many packages the repository offers. Compare the
   fingerprint with the one the publisher published. **Approve only if they match.**

If the publisher changes the key, remove the repository and add it again.

rDownloader checks the repositories two minutes after the start, then every 24 hours, and when you click
**Check now**. Change the interval with **Check every (hours)**, from 1 to 168. Each repository shows the last
successful check, how long its list is valid and why a check failed. A list is refused if it was changed, has
expired, is signed with another key or is older than the one you already had. Offline, the last valid list
is used.

You can switch a repository off, or remove one you added with **Remove repository**. **The plugins you
installed from it stay installed**, but get no more updates from there.

To offer plugins yourself, see [Running a plugin repository](running-a-plugin-repository).

## Withdrawing one build

If one version of a plugin is bad, you can block exactly that version:

1. Click **Withdraw** on its card, or beside the version under **Superseded versions**.
2. Enter a reason if you like and confirm with **Withdraw this build**.

It keeps running until the next start and is then skipped. The author's key stays trusted, so the author's
other plugins and other versions still load. The card of the plugin marks the version **Withdrawn**. **Packages this machine refuses** on the **Trust** tab lists all
withdrawn packages. **Lift withdrawal** takes one back.

**A repository can withdraw too.** The official one can withdraw single packages and whole signing keys. Another
repository can withdraw only versions you installed from it. A package signed with a withdrawn key cannot be
installed at all.

**Downloads that need a withdrawn version are held.** They say *The plugin version … this download was pinned
to has been withdrawn*. Resume such a download to continue with the plugin's current version.

## Trust

Every `.rdplug` package carries a signature. It proves which key signed the package and that nobody
changed it since. It does not prove who the author is: the author's name is the author's own claim.
rDownloader checks it when you install the plugin, at every start and after every change to your plugins or
keys.

<a id="the-release-key"></a>

- **The release key** is built in. It signs the plugins that come with rDownloader.
- **Other publishers** sign with their own key. You confirm it once, at the first installation.

<a id="trust-on-first-use-for-third-party-keys"></a>

Your confirmed keys are under **Settings → Plugins → Trust → Confirmed publishers**. **Revoke** ends the trust.

> Revoking a key disables **all** plugins of this publisher from the next restart. To block only one bad
> version, [withdraw that version](#withdrawing-one-build) instead.

On the command line:

```bash
rdownloader plugin keys list
rdownloader plugin keys trust --from-package myhoster.rdplug --yes
rdownloader plugin keys revoke <KEY_ID>
```

Without `--yes`, `keys trust` only shows the fingerprint and ends with an error. It trusts nothing. Compare the
fingerprint first, then run it with `--yes`.

<a id="trust-roots-roles-and-rotation"></a>

### Details about keys

- Trust more release keys at the start with `--trusted-plugin-key`. You can repeat it.
  `--no-default-plugin-key` leaves out the built-in key.

  ```bash
  rdownloader serve --trusted-plugin-key KEY_ID=BASE64_PUBLIC_KEY
  ```

- Each key has one role: application release, plugin, tool list or repository. It is not accepted for anything
  else. A key can have an expiry date, so that a publisher can change over to a new one.
- Signatures are checked with strict Ed25519 rules. Weak public keys are refused.
- Compiled plugin code is kept in `plugin-cache/` in the data folder. A damaged or unknown entry is deleted and
  compiled again, never run. The signature of the package is checked first every time.
- Withdrawals, lifted withdrawals and version choices are recorded in the
  [audit log](diagnostics-and-maintenance).

## Diagnostics

**Diagnostics** on a plugin's card lists its last calls: the version, what it was asked to do, how it ended and
an id you can quote in a bug report. The list contains no credentials. It appears once there is something to
show. Over the REST API it is `GET /api/v1/plugins/{id}/executions`. Log lines about a plugin carry its name
beside its id.

## Development mode

> Development mode accepts **unsigned** packages. Use it only to test your own plugin on your own computer,
> never on an installation that others can reach.

```bash
rdownloader serve --plugin-development-mode
```

Or set `RDOWNLOADER_PLUGIN_DEVELOPMENT_MODE` to `true`, `1`, `yes` or `on`. `false`, `0`, `no` and `off` leave it
off. Any other value stops the start.

## Related pages

- [What plugins are](overview)
- [Bundled plugins](bundled-plugins)
- [Updates](updates)
- [Packaging, signing and distribution](packaging-signing-and-distribution)
- [Security and privacy](security-and-privacy)
