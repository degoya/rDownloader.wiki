# Plugin overview

Almost everything provider-specific in rDownloader is a **plugin**: a signed WebAssembly
component that runs in a sandbox and reaches exactly what its manifest declares. Sixty-nine
ship with the release, across eleven plugin types.

Plugins are `.rdplug` packages: a manifest, a WebAssembly component, optional translations, and an
**Ed25519 signature**. The contract is the versioned WIT interface `rdownloader:plugin@0.9.0`,
manifest version 3. The application accepts this contract version alone: a package built against
another one is refused at its manifest check and stays listed in the plugin manager with the
reason, and has to be rebuilt.

> **When a release raises the contract version**, the bundled plugins come rebuilt with higher
> versions, so the upgrade installs them over the old ones. **Queued and paused downloads need
> nothing from you**:
> a download pinned to a resolver version that is no longer loaded is resolved again through the
> current version of the same plugin, and remote jobs find their plugin by its id and carry on.
> The one exception is a download **in progress on a transfer-backend plugin**, whose half-written
> checkpoint only the old build can read: it fails with `plugin.pinned_version_missing` and has to
> be started again. No transfer backend is bundled.

## Why plugins rather than compiled-in code

- A hoster's protocol changes on its own schedule. A plugin can be replaced without a new release
  of the application.
- **A provider exists exactly while its plugin does.** The provider table is filled solely from
  installed plugin manifests — nothing is compiled into it — and is rebuilt whenever a plugin is
  installed, removed or switched off.
- Third parties can publish resolvers for new hosters without touching the core repository.
  Provider metadata and translations travel in the package.
- One service, format or destination per plugin, so each can be updated, versioned and switched
  off on its own.

## The twelve types

| Type | What it does | Bundled |
| --- | --- | --- |
| **Resolver** | Turns a hoster page address into a downloadable link | 27 |
| **Folder crawler** | Turns one address that stands for many files into those files | 12 |
| **OAuth provider** | Authorization-code with PKCE, or device code, with automatic renewal | 7 |
| **Auth provider** | Signs an account in through the provider itself, instead of pasting an API key | 5 |
| **Notification destination** | Delivers one message to a service | 3 |
| **Post-processing step** | Contributes one more step to the pipeline | 3 |
| **Intake parser** | Turns a file format or text the built-in scanner does not understand into LinkGrabber candidates | 2 |
| **Metadata enricher** | Adds fields to a link that has just resolved | 2 |
| **Stream transform** | Resolves an address whose bytes the application itself has to decrypt | 1 |
| **Remote job** | Runs work at a provider that outlives the call that started it | 6 |
| **Transfer backend** | Carries a protocol's bytes on the shared queue | none (reference in the repository) |
| **Upload destination** | Sends a finished package to a remote store | 1 |

See [Bundled plugins](bundled-plugins) for the full list.

## Capabilities

**A manifest declares the plugin type, the ABI version it speaks, and every grant it asks for** —
web requests with their domain allowlist, account cookies, captcha solving, and the credentials it
may expand.

**One grant is one WIT interface.** A plugin that was not granted a capability **cannot link the
interface for it**, so the permission is enforced before the plugin runs rather than checked at
each call.

**The file system and other processes have no interface at all.** They are not capabilities that
happen to be denied — there is nothing to ask for.

A component that imports anything outside `rdownloader:plugin` — above all a `wasi:` interface
pulled in by a dependency — is refused when it is packaged and again when it is installed.

The plugin manager shows the type, ABI version and granted permissions of every installed package
**before you install it**.

## The sandbox

Wasmtime, with:

- **no WASI access**,
- **domain allowlists** from the manifest,
- **cookie and secret boundaries** — a plugin sees a marker, never a credential,
- **memory limits**,
- a **fuel budget**,
- a **timeout**,
- a **maximum response size**.

## Credentials never reach a plugin

Across every type, the same rule holds: **the plugin writes a reference-less marker, and the host
substitutes the one secret that call was granted.** A marker written without a grant is refused
rather than sent empty.

So a resolver's API key is substituted inside the application, pinned to the host its own
credential mode talks to; an auth provider never sees what it obtained; a notifier's token is put
into the header, query, body or address by the host.

Two host services cover what that rule alone would leave out:

- **HTTP Basic.** A provider whose API takes only a Basic header — Seedr, Pixeldrain — cannot
  build one from markers the host substitutes on the way out, because the plugin holds neither
  half. The host expands `{{basic:<reference>}}` to the encoded pair itself, under the same
  host and credential-mode checks as every other marker. A provider row can also declare that
  the download engine sends the account's Basic pair with the transfer, to the provider's own
  hosts only.
- **Computing over a credential.** A sign-in like MEGA's needs values *derived* from the
  password, not the password. A plugin may name one of its own credentials and a short chain
  of steps (PBKDF2, AES decryption, taking bytes); the host runs the chain and returns only the
  last step's output, charging the plugin's budget what the work would have cost inside the
  sandbox. It needs its own capability, and a plugin whose network access reaches beyond the
  credential's own hosts is refused it.

What a plugin writes against is in the
[Plugin reference](plugin-reference#credentials-the-plugin-never-sees).

## What each type may and may not do

### Resolvers

Match a URL, check an account, resolve a link, check a link's availability, report a multihoster's
hoster catalogue.

A link check answers *online*, *offline* or *unknown* — or *cached*: the
provider holds the file in its own cache right now, which is more than online and can end without
notice. The application records when that was measured and shows it in the
[LinkGrabber](linkgrabber#the-online-check); the link itself stays online. Among the
resolvers, Premiumize answers it; a [remote-job](#remote-jobs) plugin can answer it too, for links
no resolver of its own reaches.

A provider can declare **more than one credential mode**, each with its own hosts — an API key is
never sent to a login form, and a password never to an API host. A provider can also declare that
it takes **no account at all**, which is what a resolver spanning many independent installations
of the same hosting script needs.

### Transfer backends

Carry a protocol's bytes on the shared queue, under the same speed limit.

**A transfer plugin never sees a path.** It writes into the download's own staging file, sockets
are host-owned, and the application verifies the length itself before moving the finished file
into place. Resume checkpoints are opaque and pinned to the version that wrote them.

### Intake parsers

**Asked whether they claim an input before being shown it**, so a parser for one format does not
see every paste.

What they return are **proposals**: the same review, blocklist and routing rules apply as to a
pasted link. A parser cannot queue anything and never supplies request metadata. A rewrite that
changes the host or the scheme is discarded — a normaliser tidies, it does not redirect.

A failing parser costs only its own feature; intake keeps working.

### Auth providers

The interface shows an address and a code, and the service polls until it is confirmed.

**A sign-in address must be on a domain the plugin's own manifest declares**, and it is *shown*
rather than opened. A plugin that could name any address would be a signed phishing page.

The flow lives in the database, so closing the browser or restarting the service mid-sign-in loses
nothing.

### OAuth providers

Two ways in — a redirect (authorization code with PKCE, at one fixed callback address) and a
device code — and one way on: automatic renewal from stored refresh material, a minute before
expiry.

A callback quoting a state no flow claims belongs to nobody, and a state is dropped the moment it
is answered, so a code cannot be presented twice.

Three rules the flow turns on:

- **A provider that refuses ends the sign-in.**
- **A provider that cannot be reached does not** — a call that never completed says nothing about
  the credential, so the token is kept and tried again later.
- **"Not confirmed yet" and "slow down" are waiting**, not failure. A code is never invalidated
  while the person is still walking to the other screen.

A provider that no installed plugin claims is the third case, and the only final one: no amount of
waiting installs a plugin, so it is recorded as failed on the first attempt.

### Folder crawlers

`claims-url` decides narrowly and reaches nothing; `crawl` walks the folder **under the plugin's
own limits** on depth, breadth and cycles, and hands back names, sizes and the folder each file
sat in — which becomes the package suggestion.

An empty, missing or unreachable folder reports a stable code in the reader's own language rather
than producing an empty package.

### Remote jobs

A magnet, a `.torrent`, an `.nzb` or an ordinary link handed to a provider account answers with an
identifier, not a file. It runs for minutes or hours, it may stop half-way and refuse to continue
until somebody has said which files they want, and the account keeps it afterwards whether anybody
wanted that or not. No other type can hold that: a
resolver answers with one file, a crawler with a list in one call, a transfer backend carries bytes
for exactly as long as one download lasts.

**Every function a remote-job plugin exports is short and none of them waits.** Each returns on the
provider's next answer; what has to last — the entry, the remote identifier, your selection, the
restart — belongs to the application, which writes it down. That is why such a job survives a
restart of the service and a machine that was switched off in between.

**The same content is never submitted twice.** The plugin derives a key from the source without
making a request — for BitTorrent that is the info hash — and the key is written down before
anything is sent, so a second attempt finds the job already running instead of starting another.

Ending a job is two separate actions, and the interface keeps them apart: **delete it at the
provider**, which happens outside this machine and cannot be undone, or **remove it from the list**
here, which touches nothing in your account.

**A remote-job plugin can also answer the cache question** before anything is handed over: whether
its provider holds a magnet, a stored `.torrent` (asked by its info hash), an NZB, or a hoster link
another plugin resolves ready right now. It declares which of these kinds it can ask about, and the
LinkGrabber asks one account per provider before the online check. The question only reads — nothing
is created at the provider, and submitting stays the only call that puts anything in an account. The
answer raises a link to *cached*, never turns one offline and never changes who resolves it. TorBox
answers for torrents, Usenet and web downloads, Premiumize's transfers plugin for magnets.

### Stream transforms

A few providers encrypt every file on the client and keep the key out of their own reach: it rides
in the link's fragment, the storage server never sees it, and a plain download returns ciphertext.

A stream-transform plugin answers with the address **and a declarative description of the
transform** — a named cipher and integrity primitive with their parameters. Four properties follow
from that, and they are the point of the design:

- **The plugin describes, the host computes.** What crosses the boundary is parameters for
  primitives the application implements, never code and never a callback per buffer. A primitive
  the application does not know is a refusal, never a fallback.
- **The bytes never leave the application.** Decryption happens on the write path that was already
  going to write at that offset, so there is no second pass and no second copy on disk.
- **Key material is a secret from the moment it arrives.** It goes into the vault; nothing written
  down, logged, broadcast or displayed carries it.
- **The provider's integrity value is checked before the file is promoted.** A wrong key otherwise
  produces a file of exactly the right length under exactly the right name. A mismatch fails the
  attempt and keeps the partial file.

A resume validates the transform, not only the bytes: a continuation whose description differs
starts over rather than resuming somebody else's state. And a download whose connection boundaries
do not line up with the provider's falls back to a single connection rather than computing a value
it cannot compute — correct and slower, never fast and wrong.

### Metadata enrichers

**Add and never replace.** A field whose name collides with something the application resolved
itself is dropped, so an enricher cannot rewrite a file name, a size or a provider.

**Off by default**, because an enricher reaches a service outside this machine. Only links a
plugin claims are sent at all.

What an enricher adds shows as chips under the package or link name in the download list and the
LinkGrabber, labelled in your language (a field the interface does not know keeps its own name).
**Show metadata** in either toolbar hides them without deleting anything.

### Notification destinations

Deliver one message and report the outcome. **Retries, backoff and quiet hours stay with the
notification hub**, so one destination cannot set a retry policy that affects the others.

A target naming a plugin that is not installed is refused **when it is saved**, not when an event
arrives.

### Post-processing steps

Run **after cleanup and before a user script**, switched on globally or per category — installing
one changes nothing until somebody enables it. The list is ordered, so steps run in the order they
were switched on. A category's empty list means "none here" and switches a globally enabled step
off.

A step is given a package handle and the list of files it may read; **it cannot name a path**.
Stopping mid-step stores a checkpoint, so a restart resumes. "Nothing to do" is reported as
*skipped*, not as a failure.

A step may rename the package's files, still by name rather than by path: a new name carrying a
separator or a `..`, or one already taken, is refused by the host.

### Upload destinations

The post-processing upload target may be `plugin:<plugin-id>/<destination>`. Everything after the
first slash belongs to the plugin's own vocabulary.

**Commit before delete**: the destination is asked, in a call of its own, whether it really holds
each uploaded file — and only then is the local copy removed under `move`. A server that accepts
an upload and stores nothing cannot take the only copy with it.

A storage plugin declares a **wildcard domain**, because a server's address is not knowable in
advance; the grant that applies is the host of the destination the upload is for. It is also the
**only plugin type allowed the HTTP methods that write**.

Credentials come from the stored remote logins the FTP, SFTP and WebDAV transports use, matched on
host and port — and the plugin gets the user name, never the password.

## Versions

**Installing a plugin never removes the older one.** New jobs run the plugin's active version —
the newest installed one, unless you activated, rolled back to or put another version under test
in the plugin manager; a running service keeps its loaded instances, and a changed choice, until
restart. See [Versions: running, under test,
previous](installing-and-trust#versions-running-under-test-previous).

Where a plugin is offered for selection, its version is visible, and the plugin manager shows
which version runs and which one the next start runs.

Downloads pinned to a resolver version that is no longer installed are released at startup and
resolve through the current version of the same plugin. A download pinned to a **withdrawn**
version says so and waits for you to resume it.

## Native fallbacks

Fifteen of the twenty-seven bundled resolvers are **also compiled into the application** as
fallbacks.
Each hoster's protocol logic exists **once** and is compiled for both, reading one manifest and
confined by the same permissions — so the plugin and the fallback cannot behave differently.

The twelve without one — the cloud-storage resolvers, Real-Debrid, TorBox, Offcloud, Seedr,
Pixeldrain and the generic XFileSharing resolver — exist only as plugins, which is the ordinary
case for anything added since.

## Related pages

- [Installing and trust](installing-and-trust)
- [Bundled plugins](bundled-plugins)
- [Developing a plugin](developing-a-plugin)
- [Plugin reference](plugin-reference) — the manifest field by field, every plugin type
- [Hosters and accounts](hosters-and-accounts)
