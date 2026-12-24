# Accounts, sessions and permissions

rDownloader has **one administrator account**, which you create in the
[setup wizard](first-run). The setup cannot be run a second time to replace the password. There are no
further users or roles. Scripts, assistants and
other programs get [API tokens](#issuing-a-token) instead, each with only the rights it needs.

## Signing in

![The sign-in screen with its single password field](images/screenshots/04-sign-in.png)

<a id="the-password"></a>
Sign in with your password. It has at least 10 characters, at most 1,024. Under **Settings → Security →
Sign-in** you can add:

- a [second factor](#the-second-factor-totp): a code from an app on your phone, asked after the password
- a [passkey](#passkeys-webauthn): sign in with a fingerprint or PIN instead of the password
- an [identity provider](#an-identity-provider-openid-connect): sign in through a service such as Authentik

Sign out at the bottom of the sidebar, beside the connection indicator.

### Changing the password

![Settings → Security on its Sign-in tab, beside Sessions and Reachability & reverse proxy: changing the administrator password, with the local access card below](images/screenshots/47-settings-security.png)

Change the password whenever somebody else may have seen it, for example in a note, a chat or a screenshot.

1. Open **Settings → Security → Sign-in → Administrator password**.
2. Enter the **Current password**, the **New password** and **Repeat the new password**.
3. Press **Change password**.

What happens then:

- **Every other browser and device is signed out.** This window stays signed in. A message says how many
  sessions were ended.
- **API tokens keep working.** Anyone who knew the old password could have created some. Check the list under
  **Settings → Clients & API → API & MCP** and revoke what you do not recognise.
- Your second factor and its recovery codes stay as they are. You are not asked for a code.

A wrong current password counts as a failed sign-in and can lead to a [lockout](#too-many-wrong-passwords).
If a program changes the password with an API token, every session ends.

**Firefox may offer to update your saved password.** After you enter another secret in rDownloader, for
example the passphrase of a full backup, Firefox can ask *Update password for …?* Choose **Not now**. With
**Update** Firefox replaces your saved sign-in password with that passphrase. rDownloader itself is not
changed: sign in by typing your password, and let Firefox update it again.

### A forgotten password

Run this on the computer rDownloader runs on, as the user it runs as:

```sh
rdownloader auth reset-password
```

- **Docker:** `docker exec -it rdownloader rdownloader auth reset-password`
- **Windows (installed):** run it from the installation folder, like `rdownloader stop`.

It prints a new, random password **once**. Sign in with it, then
[choose your own](#changing-the-password). It does not expire, and nothing forces you to change it, so please
do.

It does not matter whether rDownloader is running. If it is stopped, the new password counts from the next
start.

| Option | What it does |
| --- | --- |
| `--prompt` | You type the new password yourself, twice and unseen (Linux and macOS only) |
| `--disable-totp` | Also removes the second factor and its recovery codes, for example after losing the phone. Passkeys stay |
| `--database` | Names a database outside the usual place |

- Every session ends, and a lockout is cleared.
- Passkeys and API tokens keep working. Check the token list if you suspect somebody else.
- If you switched the password sign-in off for an
  [identity provider](sign-in-with-an-identity-provider), it stays off. The command tells you.
  `rdownloader auth password-login on` switches it back on.

**Nobody can do this over the network**, not with a session, not with an API token and not through a reverse
proxy. But whoever can open the data folder of rDownloader has the whole installation in hand. **Keep the
folder readable only for the user rDownloader runs as.** rDownloader sets it up that way.

### The second factor (TOTP)

The second factor asks for a one-time code from an authenticator app (TOTP, RFC 6238). Any such app works. It is
optional and off by default.

1. Open **Settings → Security → Sign-in** and press **Set up** under **Two-factor sign-in**.
2. Scan the QR code. Without a camera, enter the key shown beside it by hand.
3. **Save the ten recovery codes in a safe place.** They are shown only once. Each works a single time if you
   do not have your phone.
4. Enter a code from the app. Only now is the second factor on, so a failed scan cannot lock you out.

From then on you are asked for a code after the correct password.

- **New recovery codes** replaces the old ones, which stop working.
- To add, remove or switch off a factor, or to get new recovery codes, you need the password, not a code. So a
  lost phone does not lock you out while you are signed in.
- If you have neither phone nor recovery codes, use `--disable-totp`, see
  [A forgotten password](#a-forgotten-password).

The key behind the codes is stored encrypted and is **never part of a settings backup**.

### Passkeys (WebAuthn)

A passkey replaces the password when you sign in. Your device checks a fingerprint or a PIN, so no code is
asked. The password keeps working, so losing one of them does not lock you out.

Press **Add a passkey** under **Settings → Security → Sign-in**. You can have several, give each a name and
remove them one by one. On the sign-in screen, they are above the password field.

**Passkeys need a secure address:** `localhost`, or a domain with `https` that is set as the external URL, the address
you open rDownloader at from outside. With an IP address or without an external URL, rDownloader refuses and says why.
A passkey works only for that address. This is what protects it against fake sign-in pages. See [Reverse
proxy](reverse-proxy).

Passkeys and the second factor are independent. Adding or switching off one does not change the other.

### An identity provider (OpenID Connect)

You can sign in through Authentik, Authelia, Keycloak, Pocket ID or another OpenID Connect provider. One
account there is linked to the administrator, and the password stays as the way back. See
[Sign in with an identity provider](sign-in-with-an-identity-provider).

### Signing in without a password on this computer

**Disable admin login** under **Settings → Security → Sign-in** lets anyone who opens rDownloader **on the
computer it runs on** in without a password. Other devices still have to sign in.

> **Do not switch this on if a reverse proxy or tunnel runs on this computer.** If that program does not say that it
> forwards a request, **everybody behind it gets in without a password**. See the
> [security reference](security-reference#the-web-interface). Everyone who can use this computer also gets full control
> of rDownloader.

<a id="login-rate-limiting"></a>
### Too many wrong passwords

After several failed attempts, an address is locked out for a while. This counts per address, so nobody can
lock *you* out by guessing wrong on purpose. While many attempts come in, every sign-in is also slowed down
by up to two seconds. The correct password clears both.

An IPv6 address counts together with its network (`/64`). Attempts sent at the same time all count.

Behind a reverse proxy, rDownloader sees the real address of a visitor only if you
[name the proxy](reverse-proxy). Otherwise it uses the address the request comes from.

## Sessions

A session is one signed-in browser. Sessions survive a restart.

**Settings → Security → Sessions** lists every open sign-in with its device, its address, when it was last
used and when it expires. **Sign out** ends one of them. **Sign out everywhere else** ends all but yours. If you
do not recognise an entry, end it and change the password.

### How long a sign-in lasts

Two limits under **Settings → Security → Sessions** apply, whichever comes first:

| Setting | Default | Range in hours |
| --- | --- | --- |
| **Without activity**: hours without a request | 12 hours | 1 to 720 (30 days) |
| **Maximum lifetime**: hours since you signed in, even in the middle of work | 30 days | 1 to 2,160 (90 days) |

A shorter value ends older sign-ins at once. A longer one counts from the next sign-in.

When a sign-in has expired, the sign-in screen appears with *Sign-in expired*.

## Issuing a token

A token lets a program or an assistant use rDownloader without your password.

1. Open **Settings → Clients & API → API & MCP** and enter a **Client name**.
2. Choose [what the token may do](#permission-areas). **Read** is chosen from the start. Give only what the
   program needs. The list marks **Stored credentials** and **Administration** as *Sensitive*.
3. If you like, choose when it **Expires**: *Never* (the default), or after 7, 30, 90 or 365 days. **Calls per
   minute** limits how often it may be used. Empty means no limit.
4. Create the token and copy it. **It is shown only once.** The form also offers it as `Bearer <TOKEN>`, for
   programs that want the whole header.

The list shows when each token was last used. **Revoke** what you no longer need. A revoked token stops working
at once. With the pencil you change the rights and limits of a token without replacing it.

For a download client that uses the SABnzbd or qBittorrent interface, choose **Read**, **Add links** and
**Control the queue**. See [Automation tools](automation-tool-compatibility).

### Permission areas

| Area in the form | Name in the API | What it allows |
| --- | --- | --- |
| **Read** | `api:read` | Seeing the queue, progress, post-processing and storage status, with [shortened addresses](#what-reading-does-not-show) |
| **Add links** | `api:intake` | Adding links, files and containers |
| **Control the queue** | `api:queue` | Controlling waiting and running downloads, and seeing whole download addresses |
| **Configuration** | `api:config` | Settings that contain no credentials |
| **Stored credentials** | `api:secrets` | Stored credentials and everything built on them. A [changed address](rest-api#a-changed-address-needs-its-credential-again) needs its credential again |
| **Administration** | `api:admin` | [Administration](#what-needs-administration) |
| **Metrics** | `api:metrics` | The Prometheus metrics and nothing else |

<a id="two-properties-that-are-enforced-not-merely-intended"></a>
<a id="apimetrics-is-off-the-ladder"></a>
`api:*` means all areas at once.

- **No other area includes stored credentials or administration.** Not even administration gives access to
  credentials.
- Adding links, controlling the queue, configuration and administration include **Read**. **Stored
  credentials** and **Metrics** do not.

### What needs administration

`api:admin` is needed for:

- plugins, setup, reconnect and power
- importing and exporting the whole configuration
- clearing the log, the audit log, the statistics, the notification history and the download history
- [subscriptions that run a script](subscriptions#your-own-script): creating, changing, switching and
  running them, because they start a program on this machine
- the Apprise program of a notification target
- some settings that `api:config` alone cannot change, listed below

An attempt to change one of these settings without the right is recorded in the audit log. This holds for the REST API
and for MCP.

**Who may reach rDownloader:**

- **Disable admin login**, and how long a sign-in lasts
- trusted proxies, the external URL, allowed host names, whether names of the local network are accepted, and the
  security of the session cookie

**What rDownloader runs and trusts:**

- what happens when the queue is finished, with its script, and the scripts folder
- the folder for the external tools, and the programs for unpacking, `rclone`, `yt-dlp`, `ffmpeg`, `gallery-dl` and
  `streamlink`
- reconnect: on or off, its script and the addresses that check your public IP address
- your own certificate authority, and trusting the keys of SSH servers automatically

**Where data goes and comes from:**

- the trace export, the service that unlocks DLC files and the malware scanner (clamd)
- the addresses of the tool list and of the torrent blocklist
- the file with archive passwords and the excluded domains file

**What rDownloader does with itself:**

- automatic updates with their time window, and the automatic restart
- how long backups from before an update and skipped subscription entries are kept
- whether AI assistants may set scripts. No MCP tool can change this one, whatever its token may do

<a id="the-read-surface-is-deliberately-narrow"></a>
<a id="the-event-stream-follows-the-same-rules"></a>
### What reading does not show

A token with only `api:read` is meant for status pages. It does not see:

- the LinkGrabber, the lists of scripts and upload destinations, the history of runs and the list of providers
- **whole download addresses** (since 1.65.0). It gets the scheme, host, port and file name. To see the whole address, a token
  needs `api:queue`. This holds for every token without it. See
  [Shortened download addresses](rest-api#shortened-download-addresses)
- **archive passwords**. The field `has_password` says only whether a package has one, and a `{{password}}`
  marker in a name or address is masked. To see the password, a token needs `api:queue`
- in the event stream: changes to accounts, proxies, credentials or plugins

### Limits of a token

- An **expired** token is refused like a revoked one. It stays in the list as *Expired* until you revoke it.
  Create a new one to replace it.
- **Calls per minute** counts REST, MCP and the SABnzbd and qBittorrent interfaces together. Above the limit,
  the answer is `429` with `api.token_rate_limited` and the header `Retry-After`. The next minute it works
  again.
- **Only you, signed in, can raise a limit or lift it.** A token can only make limits stricter, its own or
  another's. Otherwise it gets `api.token_limit_needs_session`.
- **A token can only pass on what it has.** This holds for the areas, the call limit
  (`api.token_rate_exceeds_grant`) and the expiry (`api.token_expiry_exceeds_grant`).
- A request for a token without any area gives `api:read`. An unknown area is refused.

### Refusals

If a right is missing, the answer is `auth.scope_insufficient` and names it. A capture token on an API address
is told that it does not cover this.

A change that comes from a web page of another site is refused with `request.cross_site_refused`, also with the
administrator login switched off. Scripts and command-line programs are not affected. If you use a reverse
proxy, see [Reverse proxy](reverse-proxy).

## Capture tokens versus API tokens

The [desktop agent](capture-agent) and the
[browser extension](browser-extension) use capture tokens. **The two kinds cannot replace each
other**, and neither can be turned into the other.

| | Capture token | API token |
| --- | --- | --- |
| Created under | **Settings → Clients & API → Desktop** or **Browser** | **Settings → Clients & API → API & MCP** |
| Add links to the LinkGrabber | Yes | With `api:intake` |
| Read the capture event stream | Yes | No |
| Pause and resume the whole queue | Only with **May control the queue** (`capture:queue`) | With `api:queue` |
| Have its own links queued once checked | Only with `capture:queue`: **May control the queue** (agent) or **May download directly** (extension) | No |
| Install rDownloader's update | Only with **May install server updates** (`capture:server_update`) | With `api:admin` |
| Use `/api/v1` | No | Yes, within its areas |
| Use `/mcp` | **No** | With any area except `api:metrics` |

`capture:queue` also lets the agent send everything from the LinkGrabber to the downloads and pause for
[game mode](capture-agent#game-mode).

<a id="everything-here-leaves-a-record"></a>
## What is recorded

The **Audit log** in the sidebar shows who did what, from which address and with what result:

- sign-ins, refused sign-ins and sign-outs, and sessions you ended (*Session ended*)
- password changes (*Password changed*), successful or not, and resets on the computer itself (*Password reset
  on the host*)
- new recovery codes and changed sign-in limits
- tokens: created, first used, changed (*Token limits changed*) and revoked, and paired or removed capture
  agents

A refused sign-in shows at which step it failed, for example "password", "passkey" or "locked out". **It never
shows what was entered.** No password appears in the log. See
[Diagnostics and maintenance](diagnostics-and-maintenance).

## How secrets are stored

- The password is stored only as a hash (Argon2id). It cannot be read back.
- Of sessions, API tokens and capture tokens, only a SHA-256 checksum is stored. A copied database or a backup
  contains none that would work.
- The session cookie is `HttpOnly` and `SameSite=Strict`: scripts in a page cannot read it, and other sites
  cannot use it.

## Related pages

- [Sign in with an identity provider](sign-in-with-an-identity-provider)
- [Reverse proxy](reverse-proxy): trusted proxies and the external URL
- [Security and privacy](security-and-privacy)
- [REST API](rest-api) · [MCP server](mcp-server)
- [Desktop capture agent](capture-agent)
