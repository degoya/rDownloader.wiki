# Security reference

This page is for looking things up: the exact rules behind [Security and privacy](security-and-privacy). Start
there if you want to know what is protected and what you should do.

## The web interface

- **Host names.** rDownloader checks the host name of every request. IP addresses, `localhost`, the host of the
  external URL and names of a local network (a single word, `.local`, `.home.arpa`, `.internal`) always work.
  Other names work only if they are listed under [Allowed host names](reverse-proxy#allowed-host-names). This stops
  DNS rebinding: a foreign page that points its own name at `127.0.0.1`.
- **Disable admin login** counts only for requests that come from this machine and carry no header of a proxy, such as
  `X-Forwarded-For`. **A proxy or tunnel on this machine that sets no such header looks like you**, so everybody behind it
  gets in without a password.
- **Headers of every answer:** `X-Content-Type-Options: nosniff`, `Referrer-Policy: same-origin` and
  `X-Frame-Options: DENY` with `frame-ancestors 'none'`. The interface runs under a content security policy that
  allows only its own scripts.

## What the vault holds

The vault is encrypted with XChaCha20-Poly1305. Its master key is in the keyring of the operating system. On Linux
and macOS, a private file (`0600`) is used if there is no keyring. Every entry is sealed together with its name, so a file
moved to another entry cannot be decrypted. The database holds only a reference to each entry. Apart from
archive passwords, which a sign-in and a token with `api:queue` can read, no entry is ever returned by the API or sent
in an event.

It contains:

- credentials of hosters, multihosters and proxies
- passwords of Usenet servers
- logins for remote transfers (FTP, SFTP, WebDAV)
- secrets of notification targets
- API keys of indexers and of the captcha solver
- tokens for GitHub and GitLab release subscriptions
- captured request bodies
- [authentication profiles](security-and-privacy#authentication-profiles)
- archive passwords of packages, NZB imports and subscription hits

**A key file that cannot be read stops the start.** A new key is made only if the file is missing. If it is there but
cannot be read, because of its permissions or a disk error, rDownloader stops with
`secret.master_key_unreadable` before it changes anything. `rdownloader doctor` reports the same.

**Archive passwords** have one entry per package, which is deleted with the package. Neither the database nor the
copies made before an upgrade contain them. A full backup contains them only encrypted with the key of the backup, and
a restore puts them into the vault of that machine. A settings export never contains them.

## Where an account's credential may go

- It is sent only to the hosts the provider's plugin declares, and only over TLS.
- **Only that plugin can cause it to be sent.** An address the plugin did not resolve, such as a direct link or a
  mirror from a Metalink file, is fetched without the credential, even at the provider's own host.
- It does not follow a redirect to another host. This includes the sign-in tokens of cloud drives and the logins of
  Seedr and Pixeldrain.
- A client secret is never sent in place of a token. An account that has no token yet sends nothing.

[Authentication profiles](security-and-privacy#authentication-profiles) are checked for every address of a request.
A redirect inside the profile's site keeps the header, a redirect out of it loses it.

**The key of the captcha solver** is sent only in the body of the request to the solver, never in an address. The
solver's address must be a complete `https` address.

Cookies of an account that you entered as a header go only over `https`. A redirect adds no `Referer`; one that a plugin
or a rule sets stays.

<a id="changed-addresses"></a>
### A changed address asks for the credential again

A stored password, key or token belongs to the address you entered it for. If you change the address, the form asks for the
credential again. This holds for accounts (provider), Usenet servers, subscriptions, indexers, the captcha solver,
authentication profiles, notification targets, proxies, remote logins and object storage profiles. For authentication
profiles, switching on **Include subdomains** counts as a change too.

Upper and lower case, a dot at the end or a default port written out are no change. Over MCP such a change is
refused. For the REST API, see
[A changed address needs its credential again](rest-api#a-changed-address-needs-its-credential-again).

### Who reads whole download addresses

A signed-in session and tokens with `api:queue` read download addresses whole. Every other token, notifications and webhooks get
them [shortened](rest-api#shortened-download-addresses): scheme, host, port and file name, because the
rest can contain a login or a key.

## Cookies

The [rules for cookies](security-and-privacy#where-a-cookie-may-go) are checked when you save a profile, and again when
you change its host or the subdomain setting. The list of public endings is Mozilla's Public Suffix List, which is
built in. In the cookie file for `yt-dlp`, refused cookies are left out, and the download goes on.

A cookie of a parent domain is normal, because a browser gives a page those cookies too. It goes to the
profile's own host, not to all hosts of that domain.

## Captured browser downloads

- **No header with credentials is stored.** Cookies, `Authorization` and similar headers are removed in the
  extension and again on the server. Only a fixed list of harmless headers is kept.
- **The content of a form is the one exception**, because such a download cannot be repeated without it. It is
  encrypted in the vault and never returned. You see only the names of the fields and the size. **It is sent again only
  after a person has approved that request.** The browser extension never sends such content, so it can come only from
  another program that uses the API.
- A repeated request goes only to the addresses that were approved for it. A program can narrow this, but never widen
  it.

**An answered captcha.** The answer is never stored, logged or shown in a notification. The extension keeps nothing
about a captcha on disk. Its permission is for that one page and ends when the tab closes.

**A session for an account.** The plugin of the provider decides the site. Nothing is read until you press **Hand
over this session**. A capture token can answer or decline such a request, but it can neither start one nor choose the
account. The rest is under
[Handing a session to an account](browser-extension#handing-a-session-to-an-account).

**A file from an allowed site.** rDownloader fetches the address once, with the cookies for exactly this address, and
keeps them nowhere: not in the vault, the database or the log. The address may be in your own network, but never on this
machine. A handed-over address therefore cannot make rDownloader call its own API. The rest is under
[How an allowed file is handed over](browser-extension#how-an-allowed-file-is-handed-over).

## Links a document or a page proposes

An address that comes from a Metalink file, an NZB, a link container or a release page:

- **never reaches this machine (loopback), rDownloader's own address, a link-local address or the metadata address of
  a cloud server**
- **reaches your own network only if you handed the document over yourself**: you uploaded it in the web interface or put
  it into a [watched folder](hotfolders). What comes through an API token, the browser extension, the capture
  agent or MCP reaches only the public internet

Entries of a subscription follow [its own switch](subscriptions#entries-in-your-own-network) instead. While
it is on, they may point into your own network and to this machine.

All containers count, `.dlc`, `.ccf`, `.rsdf`, `.crawljob` and `.txt` as well as `.rdlinks`. A link to this machine is
marked in the LinkGrabber and not requested. This holds for the online check, the download, mirrors, an NZB behind such a link, and FTP, SFTP and WebDAV. FTP
ignores an address that the server names for the data connection.

`yt-dlp`, `gallery-dl` and `streamlink` are not given such an address, and rDownloader checks every connection they open
for such a link, redirects included. RTMP, RTSP and MMS streams cannot be checked and are left out. With
[Proxy resolves names itself](#proxy-resolves-names-itself) on, the proxy is responsible for the names it looks up. **A proxy in a
tool's own configuration file is used before this check**: set the proxy in rDownloader instead.

### Release pages

[Site rules](site-rules) read pages that somebody else wrote. For them:

- The address that a name leads to is checked, not the name. This includes an IPv4 address inside an IPv6 one.
- rDownloader connects to exactly the address it checked.
- Every redirect is checked before it is followed.
- **JavaScript is never run.** Simple encodings (Base64, hex, rot13, percent encoding, joined texts) are decoded.
  Anything that is a real program is refused with a code.

## Torrents

**The passkey of a private tracker never leaves rDownloader.** It is replaced before the tracker's address appears in
the API, an event or a log, wherever in the address it is. You can still keep, reorder and remove the tracker.
Addresses of web seeds and proxies are treated the same way. Error texts of a tracker are shortened.

**A `.torrent` file can name any tracker.** Asking a tracker for its numbers therefore refuses loopback, link-local,
unique-local, unspecified, broadcast and multicast addresses and follows no redirects. Private addresses of your
network are allowed there, so that your own tracker works.

**The addresses of other torrent users are personal data of those people.** They are never logged or stored in an
event. The API shows only the network: three parts of an IPv4 address, the routing prefix of an IPv6 address, and no
port. Full addresses appear only if you switch them on.

## Redaction in detail

These are removed from stored errors, REST errors and logs:

- signed parameters of addresses, including those of AWS, Azure and Google
- `Authorization` and `Cookie`
- references into the vault
- whole fields whose name says that they hold a credential
- user and password in addresses such as `ftp://user:password@host/`

## Encrypted connections

TLS connections are checked against the certificates your system trusts. You can add your own certificate authority
under **Settings → Network → Proxies & TLS**. **A certificate file that contains nothing usable is refused.** rDownloader
does not silently go on without it.

## Proxy profiles

Under **Settings → Network → Proxies & TLS** you keep proxies (HTTP, HTTPS, SOCKS5) for the global route, an account, a
Usenet server, a download or torrent peers.

- **Edit:** leave the password empty to keep the stored one. If you change the type, host or port, enter the password
  again. **A stored password is never sent to a different proxy.** For a proxy without a login, clear the username.
- **Duplicate:** the copy opens unsaved and asks for the password again, because the browser never gets it.
- **Delete:** asks first. A profile in use is not deleted: by an account, a Usenet server, an unfinished download, the
  global route or torrent peers. Change that choice and save first.

Creating, changing and deleting a profile is recorded in the audit log, with its address and the names of the changed
fields, never the password.

### Proxy resolves names itself

This switch on each profile is off by default.

- **Off:** rDownloader looks up every address that a page, a document or a plugin named, checks it, and has the proxy
  connect to exactly that address. A name cannot change to an internal address after the check.
- **On:** the proxy looks names up. **Use this only if nothing but the proxy can resolve names.** The proxy is then
  responsible for what it lets through.

While the switch is off:

- The proxy must allow `CONNECT` to the target's port, also for plain `http`. Squid allows only port 443 by default.
- A proxy that filters by name sees only an address.
- A proxy that refuses is reported with its status. A name this machine cannot resolve is reported as
  `proxy.name_unresolved`. It is not passed to the proxy unchecked.
- `socks5h://` works like `socks5://`.

### Which requests follow which proxy

| Request | Which proxy |
| --- | --- |
| Downloads and mirrors, plugins, the LinkGrabber's check, site rules | The proxy profile that applies, or none. The addresses are checked as above |
| `yt-dlp`, `gallery-dl`, `streamlink` | The proxy profile that applies. Without one, the environment |
| Files from the [browser extension](browser-extension#how-an-allowed-file-is-handed-over) | The global proxy profile, or none. The address is always checked |
| `rclone`, Apprise | The environment. `rclone` also uses its own `RCLONE_…` variables |
| Sign-in at your identity provider | The proxy profile that applies, or none |
| The command-line client's call to rDownloader on this machine | None from the environment |
| Object storage you entered | The global proxy profile. Without one, the environment, and the address is always checked |
| Webhooks, browser push, the reconnect's IP check | The environment. The address is always checked; there is no switch |
| Trackers, captcha solvers, plugin repositories, downloads of tools and updates, trace export | The environment |

*The environment* means the variables `HTTP_PROXY`, `HTTPS_PROXY` and `NO_PROXY`. A host in `NO_PROXY` is reached
without the proxy. Where the table does not name the environment, these variables never change the route.

rDownloader names itself `rDownloader/<version>` (user agent) in all these requests. Only a link with a user agent of
its own, for example from the browser extension, uses that one.

## The plugin sandbox

Plugins are signed WebAssembly components with limited resources. Each one declares what it needs, and **WASI, the
usual access to the system, is not allowed**.

**Network:**

- A plugin reaches only the hosts in its manifest, or the one host of a notification target. A redirect to another
  host is refused. `Authorization` and cookies are dropped whenever the host changes.
- A name is looked up once, and only the checked addresses are used.
- **It reaches this machine and your network only through an address you entered yourself**: a storage destination, an
  address you had crawled or a notification target. Everything else is refused with `plugin.http_local_target`.
- **rDownloader's own services are never reachable**, not even through an address you entered or a redirect
  (`plugin.http_own_service`). Nor are link-local addresses, including the metadata address of a cloud server.
- A manifest cannot name an IP address or `localhost`.

**Trust:**

- There are separate keys for releases of the application, plugins, the tool list and repositories. A key for one is
  not valid for another.
- A single bad package can be withdrawn by its checksum without withdrawing the key. Both are recorded in the audit
  log.
- **A plugin repository only delivers; it vouches for nothing.** Its index is signed with a repository key: built in for
  the official one, approved by you for any other. Every package must still be signed with a plugin key you trust.
- A package is installed only if its size and checksum match the index, and the index names its real publisher, version
  and permissions.
- An automatic update is installed only with a key you already trust. If it
  [claims more](installing-and-trust#updates-that-claim-more) than the installed version, it waits for your review.
- Two plugins with the same short name are never switched on together.

See [Installing and trust](installing-and-trust#plugin-repositories).

**MEGA** encrypts files on your side. The key never goes to the provider. It stays in the vault, and rDownloader
decrypts the file itself. The key is never logged, sent in an event or shown.

### Credential placeholders

A plugin never holds a stored credential. It writes a placeholder such as `{{secret}}` into its request, and the
sandbox replaces it on the way out, only for hosts the manifest allows. Text from elsewhere must never be replaced:

- **An address with `{{` in it is refused**, also in an encoded form. It never reaches a plugin. This holds for
  downloads, link checks, folders, stream transforms, remote jobs and transfers, with the code
  `plugin.address_carries_marker`. A link check marks the link *unknown* and goes on with the others.
- **The placeholder `{{basic}}`** stands for a login with user name and password (HTTP Basic). It is filled in only in the
  `Authorization` header and only at the upload destination's own host.
- **What a plugin gets back names the placeholder, never the value**: addresses in answers, redirects and errors, and the
  plugin's log.
- **The content of a file is never changed.** Placeholders are replaced only in forms and JSON, which sign-ins use,
  never in an upload or a `PUT`. A file named `{{secret}}.txt` is stored under exactly that name.
- **Text in a notification cannot become a secret.** Every `{` in the name of a package, a file or a feed is shown as
  `❴`. See [Braces in notification text](notifications#braces-in-notification-text).

## Files and programs

**Folders.** A storage root may not be, contain or lie inside the folders for data, scripts, tools, helper programs or
plugins. Watched folders do not follow symbolic links out of their allowed folders, and one on this machine may not
reach those protected folders either.

**Archives.**

- A ZIP, SFV or PAR2 file that names an absolute path or `../` is refused. Such a PAR2 set repairs nothing.
- An archive password is passed on only as a password, never as an option. On Windows, 7-Zip cannot take a password
  with a `"`, so it is not tried.
- **`unrar` before 6.12 and 7-Zip before 25.00 are never started.** Both let an archive write outside its folder.
  Nothing switches this limit off. See [External tools](external-tools#the-archive-tools-security-floor).
- On Linux and macOS, unpacking fails if a file has more than one name (a hard link). Nothing of it reaches the package.
  **On Windows this check does not exist.**

**Programs and scripts.**

- Your scripts and the programs of post-processing get only `PATH`, `HOME`, the temporary folder, time zone, language
  and the values for this run, not the rest of rDownloader's environment. **`rclone` also gets** its own `RCLONE_…`
  variables, which can hold the password of its configuration, `XDG_CONFIG_HOME`, `XDG_CACHE_HOME` and the proxy
  variables. See [Post-processing](post-processing#what-a-script-inherits).
- `yt-dlp`, `gallery-dl`, `streamlink` and Apprise also get the proxy variables, those for certificates and
  `XDG_CONFIG_HOME` and `XDG_CACHE_HOME`. **If a proxy variable contains a login, they get it too.**
- `yt-dlp`, `gallery-dl` and `streamlink` start in an empty folder, so a stray `yt-dlp.conf` is not read. When `ffmpeg`
  converts a recording, it can open only local files.
- **Windows:** system libraries and programs such as PowerShell are loaded only from the Windows system folder. A file
  placed next to rDownloader or in the current folder is never run in their place.

**Linux packages (deb, rpm).** The systemd units limit rDownloader, the capture agent and everything they start:

- no new rights (`NoNewPrivileges`), so a script cannot gain any through `sudo`
- no setuid or setgid files and no realtime scheduling
- only native system calls from the set for ordinary services (`SystemCallFilter=@system-service`). Others are refused
  with a permission error
- network only through Unix, IPv4, IPv6 and netlink sockets

**Docker.** The reference compose file drops every Linux capability except `CHOWN`, `DAC_OVERRIDE`, `SETUID` and
`SETGID`, which the container needs for `PUID` and `PGID`. It also sets `no-new-privileges`. See
[Docker and NAS](docker-and-nas).
