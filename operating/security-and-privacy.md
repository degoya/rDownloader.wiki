# Security and privacy

rDownloader runs on your own machine. Your passwords and accounts stay there, stored encrypted. There is no
telemetry, no usage data and no account with the project.

This page tells you in plain words what is protected, what leaves your machine and what you should do yourself.
The exact rules are in the [security reference](security-reference).

## What you should do

- **Use a good password**, and change it if somebody else may have seen it. A
  [second factor or a passkey](accounts-sessions-and-permissions#signing-in) makes the sign-in safer.
- **Keep the data folder private.** Whoever can open it can stop rDownloader and set a new administrator
  password without knowing the old one. Only the user rDownloader runs as should be able to read it. See
  [A forgotten password](accounts-sessions-and-permissions#a-forgotten-password).
- **Do not open the port to the internet.** For access from outside, use a
  [reverse proxy with TLS](reverse-proxy), which encrypts the connection.
- **Be careful with Disable admin login.** It lets everyone on this computer in without a password. **Do not switch it
  on if a reverse proxy or tunnel runs on this computer: everybody behind it may then get in too.** **Settings →
  Security** warns you while a trusted proxy or an external URL is set. The technical reason is in the
  [reference](security-reference#the-web-interface).
- **Give every program its own token** with only the
  [rights it needs](accounts-sessions-and-permissions#permission-areas), and revoke tokens you no longer use.
- **Install plugins only from people you trust.** See
  [Installing and trust](installing-and-trust).
- **Keep rDownloader up to date.** Only the latest version gets security fixes. See [Updates](updates).

## What is protected

### Local by default

- rDownloader listens only on `127.0.0.1:8710`, so only your own computer can reach it. This stays so until you
  change it.
- It answers only to [names it knows](reverse-proxy#allowed-host-names). A page from the internet cannot trick
  your browser into reaching it under another name.
- Other pages cannot show rDownloader inside a frame, and its interface runs only its own scripts.

There is one administrator and no further users. For other people or programs, use
[tokens](accounts-sessions-and-permissions).

### The secret vault

Passwords, keys and tokens are kept in an encrypted vault, not in the database. They are never shown again or
returned by the API, never written to a log or sent in an event, and never part of a backup you export without secrets.

**Archive passwords are the one exception.** They are encrypted too, but the LinkGrabber, the download list and
the subscription review show them, because you need the exact value when unpacking fails. A token with `api:queue`
can read them as well, and they are part of an
[exported package file](mcp-server#no-tool-takes-or-returns-a-credential).

The key of the vault is in the keyring of your operating system, or on Linux and macOS in a private file. **If
that file is there but cannot be read, rDownloader does not start** and reports
`secret.master_key_unreadable` with the name of the file. Nothing is lost: make the file readable again, and
everything opens as before.

What is in the vault is listed in the [reference](security-reference#what-the-vault-holds).

### Your accounts

- The credential of an account goes only to the hosts of its provider, and only encrypted (TLS). It does not
  follow a redirect to another host.
- A plugin never sees a stored password.
- If you change the address of an entry, such as an account or a server, you
  [enter its credential again](security-reference#a-changed-address-asks-for-the-credential-again).
- Programs that only read get [shortened download addresses](security-reference#who-reads-whole-download-addresses).

<a id="where-an-accounts-credential-may-go"></a>
<a id="the-captcha-solver-key-specifically"></a>
Details, also on the key of a captcha solver: [Where credentials may go](security-reference#where-an-accounts-credential-may-go).

### Your browser

<a id="captured-browser-downloads"></a>
<a id="a-captcha-answered-in-your-browser"></a>
<a id="a-session-handed-over-from-your-browser"></a>
<a id="a-file-handed-over-from-a-site-you-allowed"></a>
With the [browser extension](browser-extension), cookies leave the browser only when you allow
it, for one site, and only to your own rDownloader. Your answer to a captcha is never stored. How this works is
under [Handing a session to an account](browser-extension#handing-a-session-to-an-account),
[Files from a site you allow](browser-extension#files-from-a-site-you-allow) and in the
[reference](security-reference#captured-browser-downloads).

### Links from pages and files

<a id="fetching-a-page-by-rule"></a>
<a id="links-a-document-or-a-page-proposes"></a>
A web page, an NZB or a link container can name any address. **rDownloader never follows such a link to itself,
to this machine or to the internal address of a cloud server.** It follows one into your own network only if you
handed the document over yourself, by uploading it in the web interface or through a watched folder.

Entries of a subscription follow [its own switch](subscriptions#entries-in-your-own-network). While it is
on, they may point into your own network and to this machine.

This also holds for everything `yt-dlp`, `gallery-dl` and `streamlink` open while they load such a link. **One limit:** a
proxy in the configuration file of one of these tools is used before rDownloader can check the connection. Set the
proxy in rDownloader instead.

The exact rules are in the [reference](security-reference#links-a-document-or-a-page-proposes), also for
[release pages](security-reference#release-pages).

### File system

- Downloads can only be written to the [storage roots](storage-categories-and-rules) you set up. These
  cannot overlap the folders with rDownloader's data, scripts, tools and plugins. A download therefore never
  becomes a program that rDownloader runs.
- An archive that names a place outside its own package is refused. Old versions of the unpackers with a known flaw
  are [never started](external-tools#the-archive-tools-security-floor). On Linux and macOS, rDownloader also checks for
  hard links to files elsewhere; **on Windows this check does not exist.**
- Your scripts and the tools do not get the passwords rDownloader was started with. **The exception is `rclone`**, which
  gets its own `RCLONE_…` variables, including the password of its configuration. `rclone` and the download tools also
  get the proxy variables, with a login if one is in them.

Details: [Files and programs](security-reference#files-and-programs).

### Plugins

<a id="the-plugin-sandbox"></a>
Plugins are signed and run in a sandbox, a closed-off environment. A plugin reaches only the hosts it declares,
never rDownloader itself, and your own network only through an address you entered. Details:
[The plugin sandbox](security-reference#the-plugin-sandbox).

<a id="tracker-urls-and-peer-addresses"></a>
<a id="transport-security"></a>
<a id="proxy-profiles"></a>
### Torrents, encryption and proxies

- The passkey of a private tracker is never shown, logged or sent in an event, and the addresses of other torrent users are never logged.
- Encrypted connections are checked against the certificates your system trusts. You can add your own.
- The stored password of a proxy is never sent to a different proxy.

Details: [Torrents](security-reference#torrents), [Encrypted connections](security-reference#encrypted-connections),
[Proxy profiles](security-reference#proxy-profiles).

<a id="crash-safety"></a>
### If the machine crashes

An interrupted download costs time, not data. Only what was really fetched counts, and the resumed file is the
same, byte for byte, as without the interruption.

## What leaves this machine, and when

### Connections a new installation makes

Without any setup, rDownloader makes only these connections:

| What | When | How to switch it off |
| --- | --- | --- |
| Update check: the project's releases on GitHub | A few minutes after the start, then every 24 hours | **Settings → System → Updates → Check automatically** |
| Plugin index: the official plugin repository on GitHub | Two minutes after the start, then every 24 hours | **Settings → Plugins → Repositories → Use Official** |
| Update check of a [capture agent](capture-agent) installed without rDownloader, on GitHub | A minute after the agent starts, then once a day | `rdownloader-capture update --auto-check off` |

Each one asks for a public, signed file. GitHub sees your **IP address** and the name and version of the program,
such as `rDownloader/<version>`. It gets no identifier of your installation, no settings and nothing about your
downloads. GitHub's own privacy terms apply. If you install an update or a plugin from the official repository, it
is downloaded from GitHub too.

### Everything else

Anything else leaves your machine only because you added, set up or sent it:

- **Downloads:** hosters, trackers, other torrent users, Usenet servers, feeds, indexers and storage destinations
  see your requests. The torrent engine does not start before you have a torrent.
- **The link check:** if none of your accounts can check a link, rDownloader asks the hoster directly. **The
  hoster then sees your IP address**, but no account. This is on by default. To switch it off, use **Settings →
  LinkGrabber → General → Check links at the hoster without an account**. See
  [Who checks a hoster link](linkgrabber#who-checks-a-hoster-link).
- **`yt-dlp`, `gallery-dl` and `streamlink`** contact the sites of the links you give them. Fetching these tools
  automatically is off by default.
- **Reconnect:** checking your public IP address asks outside services. It is off by default and needs a
  reconnect that you set up.
- **An AI assistant** connected over MCP **passes what it reads on to its provider**. See
  [What an assistant passes on](mcp-server#what-an-assistant-passes-on).
- **Metadata enrichers** ask outside services about your links. They are off by default, and only links that a
  plugin is responsible for are sent.
- **Trace export (OpenTelemetry)** is off by default and needs an address you enter.

Some things stay here unless you pass them on:

- **The diagnostic bundle** is only written to disk, never uploaded. You see beforehand what it would contain and
  approve it. It never contains names or contents of downloads, addresses with credentials, or secrets.
- **The audit log** is not sent anywhere. You can export what a filter shows. See
  [Diagnostics and maintenance](diagnostics-and-maintenance).
- **The interface** loads nothing from the internet, not even icons.

### Redaction

Before a log line is stored, passwords, tokens, cookies and signed parts of addresses are removed. No copy on
disk holds more than the log viewer shows. The names of the parameters stay, so that a log is still useful for
support. See the [reference](security-reference#redaction-in-detail).

## Use in an organisation

rDownloader is built for one person's own machines. If you run it for colleagues or employees, it records what can
be **personal data of employees**:

- **Sessions**: the address and browser of each sign-in.
- **The audit log**: sign-ins, use of tokens, changed settings and deletions, with time and address. It keeps them
  for 365 days unless you change that (30 to 3,650).
- **The download history, the statistics and the service log**: what was downloaded and when.

All of it stays on this machine, and none is sent to the project. Set how long it is kept under **Settings →
System → Logs & retention** ([Defaults and limits](defaults-and-limits)).

Whether you may record this, for how long, and whom you must inform or involve, for example a data protection
officer or a works council, is for you as the operator to settle **before** you open rDownloader to others. This is
a pointer, not legal advice.

## Authentication profiles

An authentication profile lets rDownloader sign in at one site for you, with a browser session (cookies), HTTP
Basic, a bearer token or, in addition, a client certificate. Set it up under **Settings → Accounts → Site logins**.
It is stored in the vault, and you choose it for a download.

**Before a download sends such credentials, rDownloader asks you.** It shows what kind of credential goes to which
host. The download is then limited to the addresses you approve.

If you change the host later or switch on **Include subdomains**, enter the credentials again. They are kept only for the
hosts you entered them for.

Its credentials go only to the site you name and, if you tick **Include subdomains**, to its subdomains. They are
lost on a redirect to another site, and are never sent over plain `http` if they were meant for `https`.

### Where a cookie may go

If a site says that a cookie was refused, one of these rules applied. They hold for profiles, for cookie sessions
of accounts, for sessions from the browser and for the cookies given to `yt-dlp`:

| Cookie set for | What happens |
| --- | --- |
| A whole ending such as `com` or `co.uk` | Refused, and nothing is stored: *A cookie is set for a public suffix such as com or co.uk* |
| Another site | Refused, and nothing is stored: *A cookie lies outside {host}; nothing was stored* |
| The domain above, such as `.example.com` for `www.example.com` | Accepted, but sent only to the host of the profile |

A `Cookie:` header you paste goes only to the profile's host, unless the profile includes subdomains. Your input
stays in the form, so you can correct it. More is in the [reference](security-reference#cookies).

## A credential placeholder counts only where the plugin wrote it

Plugins use placeholders in double curly braces, such as `{{secret}}`, that rDownloader replaces with the stored
value. **A link that contains `{{` is therefore refused** with `plugin.address_carries_marker`. In a link check it
reads *unknown*. This keeps a prepared link from collecting your password. See the
[reference](security-reference#credential-placeholders).

## Reporting a vulnerability

Please report it privately: on GitHub, open the **Security** tab of the repository and choose **Report a
vulnerability**. The [security policy](https://github.com/degoya/rDownloader/blob/main/SECURITY.md) says what a
report should contain and how soon you hear back.

These look like findings, but are intended:

- After the first start there is no password yet, and only this machine can reach rDownloader.
- The administrator can run scripts and install plugins.
- The limit on sign-in attempts cannot lock the owner out of their own service.

## Related pages

- [Security reference](security-reference)
- [Accounts, sessions and permissions](accounts-sessions-and-permissions)
- [Reverse proxy](reverse-proxy)
- [Backup and restore](backup-and-restore)
- [Plugin overview](overview)
