# Plugin overview

A plugin teaches rDownloader one more thing: a hoster, a cloud drive, a file format or an app that receives
your notifications. Almost everything that belongs to one particular provider is a plugin. Without a hoster's
plugin, rDownloader cannot download from that hoster.

You rarely have to deal with plugins. You choose your services in the
[setup assistant](first-run) or under **Settings → Plugins → Catalogue**, and rDownloader
installs what belongs to them.

- Install, update, switch off: [Installing plugins and trust](installing-and-trust)
- What comes with rDownloader: [Bundled plugins](bundled-plugins)
- Write your own: [Developing a plugin](developing-a-plugin)

<a id="why-plugins-rather-than-compiled-in-code"></a>

## Why plugins

- When a hoster changes its site, only its plugin has to be updated, not the whole program.
- You install only what you use, and you can switch each plugin off on its own.
- A provider appears in the account list as soon as its plugin is installed, and goes when you remove or
  disable the plugin.
- Other people can publish plugins for services rDownloader does not know.

## The twelve types

Seventy-three plugins come with rDownloader. They cover eleven of the twelve types.

<a id="resolvers"></a>

| Type | What it does for you | Bundled |
| --- | --- | --- |
| **Resolver** | Downloads from a hoster, cloud drive or multihoster, and checks links and accounts | 28 |
| **Folder crawler** | Turns the address of a folder into the files in it | 12 |
| **OAuth provider** | Signs an account in on the provider's website or with a code, and renews the sign-in | 7 |
| **Auth provider** | Signs an account in or checks it, for example with a PIN | 5 |
| **Notification destination** | Sends messages to a service | 6 |
| **Post-processing step** | Adds a step after a package has finished | 3 |
| **Intake parser** | Reads a file format or text that rDownloader does not know | 2 |
| **Metadata enricher** | Adds details to a link, such as a rating | 2 |
| **Stream transform** | Downloads from providers that encrypt their files | 1 |
| **Remote job** | Lets a provider fetch torrents, NZBs or links for you | 6 |
| **Transfer backend** | Downloads over a protocol rDownloader does not know | none |
| **Upload destination** | Sends finished packages to a server or cloud store | 1 |

A service can consist of several plugins. MEGA, for example, has one for files, one for folders and one for the
sign-in. The catalogue installs them together.

<a id="capabilities"></a>
<a id="the-sandbox"></a>

## What a plugin may do

A plugin runs in a sandbox, a closed space inside rDownloader. Its access to the
network and to your accounts is limited to what it asked for. You see this list on the page
[Review before installing](installing-and-trust#review-before-installing).

A plugin can ask for:

- web requests to named web addresses
- direct connections to named servers and ports
- the cookies of your account. **They work like a sign-in**, so grant this only to a plugin you trust
- help with a captcha
- the use of a stored credential, without seeing it

**Post-processing and upload plugins can also read and rename the files of the finished package** they work on. This
belongs to their type and is not in the list, which may then say *Asks for no permissions.* A new name never
replaces an existing file.

No plugin gets access to the rest of your file system or starts other programs. rDownloader has no function for
that. It also limits a plugin's memory, computing time, waiting time and the size of the answers it receives.

<a id="credentials-never-reach-a-plugin"></a>

**Your stored passwords and keys stay with rDownloader.** A plugin only writes a placeholder. rDownloader puts the
real value in when it sends the request, and only for the web addresses this credential belongs to. A sign-in
that needs a value calculated from your password, as with MEGA, gets only the result.

There are two exceptions:

- A plugin with the permission for account cookies reads their values.
- A sign-in plugin receives the new access key from the provider and hands it to rDownloader for storage. It
  cannot read it back later.

More about this is in [Security and privacy](security-and-privacy).

<a id="what-each-type-may-and-may-not-do"></a>

## Good to know about single types

### Metadata enrichers

An enricher asks a service on the internet about your links, so it is **off by default**. Switch it on with
**Settings → Post-processing → Scripts & upload → Ask enricher plugins about links**. Only links that an
enricher feels responsible for are sent.

The result appears as small chips under the name in the download list and the LinkGrabber. An enricher only
adds details. It cannot change a file name, a size or a provider. **Show metadata** above either list hides the
chips without deleting anything.

<a id="auth-providers"></a>
<a id="oauth-providers"></a>

### Signing in

Some plugins show you an address and a code. Open the address, enter the code, and rDownloader notices when you
are done. You can close the browser or restart rDownloader in between. The address must be
on one of the web addresses you saw before installing, and rDownloader shows it instead of opening it. Check that
it is the provider's own site before you sign in.

An OAuth sign-in is renewed one minute before it expires. If the provider refuses, you have to sign in again.
If it cannot be reached, rDownloader keeps the sign-in and tries again later.

<a id="stream-transforms"></a>

### Encrypted downloads

Some providers, such as MEGA, encrypt every file and put the key into the link. rDownloader decrypts the file
while it writes it, so you need no second step and no extra space. It then checks the provider's own checksum.
If that does not match, for example because of a wrong key, the download fails and the partial file is kept.

The key is stored in the encrypted vault and is never logged or shown. If the parts of a download do not fit
the provider's checksum, rDownloader uses a single connection. That is slower but correct.

### Remote jobs

A remote job runs at the provider, also while your computer is off. rDownloader remembers it and never hands
over the same content twice. Deleting the job at the provider and removing it from your list are two separate
actions. **Deleting it at the provider cannot be undone.** See [Remote jobs](remote-jobs).

<a id="folder-crawlers"></a>
<a id="intake-parsers"></a>

### Folder crawlers and intake parsers

Whatever they find goes to the [LinkGrabber](linkgrabber) first, like a link you paste. They cannot
start a download. The folder a file was in becomes the suggested package name. If a folder is empty or cannot
be reached, you get a message with the reason.

### Notification destinations

rDownloader itself decides about retries and quiet hours, the same way for every service. See
[Notifications](notifications).

### Transfer backends

A transfer backend shares the queue and the speed limit with all other downloads. Details are in the
[Plugin reference](plugin-reference#transfer-backends).

### Post-processing steps

Installing a step changes nothing until you switch it on, for everything or for one category. Steps run after
the cleanup and before your own script, in the order you switched them on. An empty list in a category means
that no step runs there. See [Post-processing](post-processing#plugin-steps).

### Upload destinations

Set the upload target to `plugin:<plugin-id>/<destination>`. If you chose to move the files, your copy of a
file is deleted only after the destination confirmed in a separate check that it has it. The sign-in comes
from your stored FTP, SFTP and WebDAV logins, matched by host and port. The login must be switched on and meant for
the protocol of the destination. See
[Post-processing](post-processing-reference#webdav-and-other-plugin-destinations).

## Versions

Installing a newer version never removes the older one. New downloads use the active version, which is the
newest unless you chose another. A change takes effect at the next start. How to go back or test a version is
under [Versions](installing-and-trust#versions-running-under-test-previous).

- If the plugin version of a waiting download is no longer installed, the download continues with the current
  version of the same plugin.
- If that version was **withdrawn**, the download says so and waits until you resume it.
- A download over a **transfer backend** stays with the version it began with. If that version is missing, a
  file with no data yet starts anew.

> **When a new rDownloader needs rebuilt plugins**, the bundled ones come with it. Waiting and paused downloads
> and remote jobs simply continue. The one exception is a download that is running on a transfer backend. It
> fails with `plugin.pinned_version_missing`, and you have to start it again. No bundled plugin is of this
> type.

A plugin from somebody else that was built for an older plugin interface no longer runs. It stays in the list
with the reason until its author has rebuilt it.

## The technical side

A plugin is a `.rdplug` package: a description of the plugin (the manifest), a WebAssembly component, optional
translations and an Ed25519 signature. It is written against the contract `rdownloader:plugin@0.12.0`, with
manifest version 3. The rules for authors are in
[Developing a plugin](developing-a-plugin#what-the-host-enforces), the details of every type in the
[Plugin reference](plugin-reference).

## Related pages

- [Installing plugins and trust](installing-and-trust)
- [Bundled plugins](bundled-plugins)
- [Developing a plugin](developing-a-plugin)
- [Plugin reference](plugin-reference)
- [Hosters and accounts](hosters-and-accounts)
