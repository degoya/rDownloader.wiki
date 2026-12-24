# Hosters reference

This page is for looking things up: what each provider needs, how long rDownloader waits, and rare cases. To add an
account, start with [Hosters and accounts](hosters-and-accounts).

## All providers

### Hosters

| Provider | What an account needs | Without an account |
| --- | --- | --- |
| 1fichier | API key | Yes, with a waiting time |
| DDownload | Username and password, or API key with cookies | Yes, waiting time and captcha |
| FileJoker | Cookies | Yes, waiting time and captcha |
| HitFile | Username and password | Yes, waiting time and captcha |
| KatFile | API key or cookies | Yes, waiting time and captcha |
| Keep2Share | Username and password | Yes, picture captcha |
| KrakenFiles | Accounts are not supported | Yes, captcha |
| MediaFire | Accounts are not supported | Yes, without waiting |
| MEGA | E-mail address and password | Yes, public files and folders |
| Nitroflare | E-mail address and premium key | Yes, waiting time and captcha |
| Pixeldrain | API key | Yes, within Pixeldrain's limits |
| Rapidgator | Username and password | Yes, waiting time and captcha |
| Turbobit | Username and password | Yes, waiting time and captcha |
| [XFileSharing sites](#xfilesharing-sites) | Accounts are not supported | Yes, waiting time and captcha |

### Multihosters

They always need an account, because it is your subscription there that downloads from the hoster.

| Provider | What the account needs |
| --- | --- |
| AllDebrid, Debrid-Link, Offcloud, TorBox | API key |
| Premiumize.me | Sign-in with a code, or API key |
| LinkSnappy | Username and password |
| Premium.to | User ID and API key |
| Real-Debrid | Sign-in with a code, or private API token |

### Cloud storage

They always need an account.

| Provider | What the account needs |
| --- | --- |
| Dropbox, Google Drive, OneDrive, SharePoint | An application of your own |
| Box, pCloud, Put.io | An application of your own, with its client secret |
| Seedr | E-mail address and password, premium plan |

If a provider is missing, its plugin is not installed or no longer trusted. **Settings → Plugins → Installed** shows the
reason. The list follows installing, switching off and removing at once. An account whose plugin is gone stays, and you
can switch it off.

> **Not yet tried with a real account:** Box, pCloud, Put.io, Offcloud, TorBox, Seedr, Pixeldrain accounts and MEGA
> accounts. They follow the published descriptions of their providers and are tested against recorded or rebuilt answers.

### Folder links

These links bring a list of files into the LinkGrabber: folders at Google Drive, OneDrive, Dropbox, Box, pCloud,
MediaFire, MEGA and Premiumize, Pixeldrain lists, public shares of Nextcloud and ownCloud, open folder listings of Apache,
nginx, Caddy and lighttpd, and PeepLink and AlfaLink pages.

### Services without support

| Service | Why |
| --- | --- |
| GoFile | Without an account, only its check for bots leads to the files. The official interface is for paid accounts |
| WeTransfer | The public interface ended in 2022. The terms forbid automatic downloads |
| FileFactory | The official interface does not answer. The internal one changes too often |
| filecrypt.cc | Its check measures how a person moves the mouse |
| UploadGig, SwissTransfer | The operator excludes the download path from automatic access (`robots.txt`) |
| Smash | Every transfer belongs to the sender's account |
| IcerBox | The terms forbid automatic downloads. Free downloads are switched off for the files people link to |
| `nfile.cc`, `dwp.la` | They only forward to a hoster. Open the link in the browser and paste the address you arrive at |

rDownloader answers captchas. It does not pretend to be a person to get past a check for bots.

For **filecrypt.cc**, open the folder in your browser and press Click'n'Load. The
[capture agent](capture-agent) receives the links. You can also import a DLC file you downloaded there.

## Notes on single providers

### DDownload

- **With username and password**, rDownloader signs in itself. DDownload protects this with a captcha, which is
  [answered like any other](hosters-and-accounts#captchas). The sign-in lasts until rDownloader restarts.
- **With an API key**, you see the account status and file details. Downloads also need the cookies of your browser. See
  [Taking a session over from the browser](hosters-and-accounts#taking-a-session-over-from-the-browser).
- The API key is asked at most three times a second, which is DDownload's own limit. KatFile's key is spaced out in the
  same way.
- Each attempt asks for one download link only. If DDownload answers with a page that rDownloader does not know, the
  download stops with *a page this version does not recognize*. The account stays usable.

### FileJoker, KatFile, DDownload and XFileSharing sites

A link with `/file/` before the file code works like one without. It is used exactly as you pasted it.

### Cloud drives

For Google Drive, OneDrive, SharePoint, Dropbox, Box, pCloud and Put.io you register an application of your own at the
provider. rDownloader brings none, because a secret in an open project would be public and everybody would share the same
limits. Until you have registered one, the sign-in is refused.

1. Register the application at your provider, as described below. When it asks for a **redirect address** (redirect URI
   or callback URL), enter `http://127.0.0.1:8710/api/v1/oauth/callback`. Change the port if yours is different. Most
   providers compare this address exactly.
2. In rDownloader, add an account for the provider. Enter the ID or key you got, and the secret if one is named below.
3. Start the sign-in and agree in the browser window that opens.

If a sign-in is refused, the message says why: you declined, the code expired, or the answer could not be read.

**Register at Google** (for Google Drive), in the [Google Cloud Console](https://console.cloud.google.com/)

1. Create a project and enable the **Google Drive API** for it.
2. Under **APIs & Services → OAuth consent screen**, add yourself as a test user.
3. Under **Credentials**, create an **OAuth client ID** of the type **Desktop app**, with the redirect address.
4. You need the **client ID**. No secret is needed.

**Register at Microsoft** (for OneDrive and SharePoint), in the [Microsoft Entra admin center](https://entra.microsoft.com/)

1. Under **App registrations**, create a registration for **Accounts in any organizational directory and personal
   Microsoft accounts**.
2. Under **Authentication**, add the platform **Mobile and desktop applications** with the redirect address.
3. On the same page, switch on **Allow public client flows**. You can then also sign in with a short code from any other
   device.
4. You need the **Application (client) ID**. No secret is needed. In an organisation, the administrator may have to
   agree first.

**Register at Dropbox**, in the [Dropbox App Console](https://www.dropbox.com/developers/apps)

1. Create an app with **Scoped access** and access to the **Full Dropbox**. An app limited to its own folder cannot open
   shared links.
2. Under **Permissions**, tick `account_info.read`, `files.metadata.read`, `files.content.read` and `sharing.read`, and
   submit.
3. Under **Settings → OAuth 2**, add the redirect address.
4. You need the **App key**. No secret is needed.

**Register at Box**, in the [Box Developer Console](https://app.box.com/developers/console)

1. Create a **Custom App** with **User Authentication (OAuth 2.0)**.
2. Under **Configuration → Application Scopes**, tick **Read all files and folders stored in Box**, and nothing that
   writes.
3. Add the redirect address under **OAuth 2.0 Redirect URI**.
4. You need the **Client ID** and the **Client Secret**.

**Register at pCloud**: create an application in the [pCloud App Console](https://docs.pcloud.com/) with the redirect
address. You need the **App key** and the **App secret**.

**Register at Put.io**: create an application at [app.put.io/oauth](https://app.put.io/oauth) with the redirect address.
You need the **Client ID** and the **Client Secret**.

rDownloader only asks for the right to read at Google, Microsoft, Dropbox and Box. Box, pCloud and Put.io have no short
code: the browser you sign in with must be able to reach this machine.

**Box**

- Works with folders, files and shared links, also at `<name>.app.box.com`. Even a public link needs an account.
- For a link with a password, add `?shared_link_password=…` to the address. The password never appears in the download
  address or in a log.
- A download stays with the version of the file it started with. If somebody replaces the file during a pause, the two are
  not mixed.
- A wrong password and a missing permission look the same, because Box gives the same answer to both.

**pCloud**

- Works with public links and with your own files and folders. Links with a password are refused, because pCloud offers no
  way to send it.
- pCloud has two data centres, in Europe and in the USA. You do not have to choose. The row of the account shows yours.
- The links pCloud gives out expire after some hours. rDownloader gets a new one for every attempt.
- The sign-in stays valid until you withdraw it at pCloud. Then sign in again.

**Put.io**

- Works with the files in your account. Magnets and `.torrent` files run as [remote jobs](remote-jobs).
- The sign-in stays valid until you withdraw it at Put.io.

### KrakenFiles and MediaFire

- **MediaFire** works with public files and folders. Paid accounts are not supported, because each would need an
  application of its own at MediaFire.
- **KrakenFiles** needs a captcha. Paid accounts, files with a password and folder links are not supported.

### MEGA

- **Everything is encrypted.** The key is in the part of the link after the `#`. rDownloader keeps it encrypted as long as
  the download is in the list, decrypts while it downloads, and checks the file before it is put in its place.
- **Folders** come complete or not at all. One link brings at most 1,000 files. A larger folder is refused with a message.
- **If the traffic is used up**, rDownloader waits as long as MEGA says.
- **With an account**, your own files work too: paste `mega.nz/fm/<handle>` for a folder or `mega.nz/fm/file/<handle>` for a
  file. Your password never reaches the plugin.
- **Not supported:** files that others shared with your account, very old accounts, two-factor sign-in and links with a
  password (`#P!`).

### Offcloud, Seedr and TorBox

- **TorBox**: take the API key from your TorBox settings. A magnet, a `.torrent`, an `.nzb` or a link becomes a
  [remote job](remote-jobs). As a download link, rDownloader reads only TorBox's own addresses and renews them for every
  attempt.
- **Offcloud**: take the API key from your account page. It downloads from other hosters. Magnets and links can also run as
  remote jobs.
- **Seedr**: enter the e-mail address and password you use there. You need a premium plan. Magnets and `.torrent` files run
  as remote jobs. The sign-in data goes to `www.seedr.cc` only.

### Pixeldrain

Files and lists (`/l/…`) work without an account. Pixeldrain has limits for each address, for the traffic and for downloads
at the same time. They are not bypassed. rDownloader checks before the download whether you still have allowance.

To lift the limits, add an account with the **API key** from your Pixeldrain settings, without a username. The key goes to
`pixeldrain.com` only.

### Premium.to

1. Sign in at premium.to and open the **Account** menu. It shows your **user ID** and your **API key**.
2. In rDownloader, add an account for *Premium.to*. Enter the user ID as the username and the API key as the key. Do not use
   the password of the website.
3. The row then shows the remaining traffic. **Supported hosters** lists what the account can download from.

- The plugin needs rDownloader 1.63.0 or newer. A user has confirmed the download with a real account. The single error
  messages and the unit of the remaining traffic, which rDownloader reads as bytes, are not confirmed yet. Please report
  anything that looks wrong.
- rDownloader always uses HTTPS, although the description of the service names only `http`. User ID and API key go to
  `api.premium.to` only. Premium.to may send a download on to a file server with both in the address. rDownloader uses that
  address over HTTPS only and never stores or shows it.
- Premium.to cannot check a link without downloading it. rDownloader therefore
  [asks the hoster itself](linkgrabber#who-checks-a-hoster-link).

### Real-Debrid

- **Connect with a code** is the default. Create the account, open real-debrid.com/device and confirm the code from the
  account's row. You need no username, no key and no application of your own.
- **API key** takes the private API token from real-debrid.com/apitoken. It stays valid until you renew it there. Then enter
  the new one.

Both work for links and for torrents. If the sign-in is refused, the message says why: declined, expired, a second factor
is needed, or too many requests.

### Turbobit and HitFile

Both belong to one operator. Without an account you answer a captcha, wait, and get one file at a time. With an account
there is neither.

The download link works once and expires quickly. rDownloader therefore gets a new one for every start.

### XFileSharing sites

One plugin reads **139 sites under 205 addresses** that run the same software. It takes no account, because an account at
one site does not work at another. Video and picture sites among them go to the media and gallery downloaders first.

## The account test in detail

- If an account uses cookies, the test asks something that only a valid session can answer. An expired session therefore
  fails the test, not the download.
- *Premium* appears only if the provider said so.
- An account without cookies stays green if the provider checks links with the API key alone. A note says so.
- **DDownload or KatFile with an API key and cookies**: if the page says neither yes nor no, the test stays green with the
  note *cookie session not confirmed*.
- **DDownload with cookies only**: in the same case the test says *DDownload did not confirm the cookie session*. Try again
  later.
- If the browser session gets in the way of signing in, the test stops within 15 seconds and says so. Take the session over,
  or sign out in the browser and test again.
- If the test meets a page it cannot read, it writes a warning with the title and length to the
  [log](diagnostics-and-maintenance). The content is never written, because it can hold your address and API key.

**Your sign-in data goes only where it belongs:** an API key only to the provider's interface, a password only to its
sign-in form. The plugin sees neither. See
[Where an account's credential may go](security-and-privacy#where-an-accounts-credential-may-go).

## When an account is at its limit

If a multihoster reports its limit for a hoster, or that the hoster is not available or not supported:

- The account is held back **for this hoster only**, for the time the service names, or for one hour. Its other hosters go
  on.
- The file goes to the next account at once and uses up no retry. What is already loaded is kept if the size is the same.
- An account whose traffic is used up is skipped in the same way.
- If all accounts are held back, the row says *Every account for rapidgator.net is at its limit, continues from 14:05*.
- In the LinkGrabber, such a link reads *unknown*, not *offline*.
- A restart ends all of these holds.

In **Order per hoster**, accounts that you leave out follow the accounts list. Other addresses of a hoster, such as `rg.to`,
belong to its row. A new account goes to the end of the accounts list.

Every download records which account and plugin it used.

### Connection limits of an account

Every chunk of a file is a connection. If a hoster such as DDownload refuses one more, rDownloader learns the limit:

- More files of the account wait for a free connection, for at most 15 minutes, and use up no retry.
- Running files share the connections. A single file still uses as many as **Chunks per file** allows.
- The limit is kept for an hour, or until more connections work again.
- A download link the hoster already gave out is kept for the next try. If the hoster counts traffic for each link, a file is
  counted once.

### What a package cost

Some hosters count traffic for each link and not for each byte. When the first file of a package starts and when the last
one ends, the log therefore records the remaining traffic of the account, with the code `scheduler.account_traffic`. The
difference is what the package used. DDownload and KatFile also report the used traffic. It can include traffic that came
back in the meantime. The lines are in the [diagnostic bundle](diagnostics-and-maintenance#the-diagnostic-bundle)
too.

## Waiting times of the providers

If a provider answers without saying how long to wait, these times apply. If it names a time (`Retry-After`), that time
applies.

| Provider | Too many requests (HTTP 429) | Server error (5xx) |
| --- | --- | --- |
| AllDebrid, Debrid-Link, Keep2Share, LinkSnappy, Nitroflare, Put.io, Rapidgator, Real-Debrid, Seedr, TorBox | 60 seconds | 5 minutes |
| 1fichier | 5 minutes | 5 minutes |
| Offcloud | 1 hour, because it reports used-up traffic this way | 5 minutes |

Waiting after a 429 uses up no retry. A server error does. See
[Retries in detail](download-queue-reference#retries-in-detail).

If a hoster blocks your address and names no time, free downloads wait 15 minutes. After a restart the first free link is
tried once and waits again if the hoster still refuses.

## Reconnect in detail

Reconnect is under **Settings → Network → Reconnect**.

| Setting | Default | Range |
| --- | --- | --- |
| **Reconnect when downloads are stuck** | off | |
| **Wait between attempts** | 10 minutes | 1–1440 |
| **Give up after** | 180 seconds, for the script and the wait for a new address | 30–900 |
| **Address checks** | `api.ipify.org`, `ipv4.icanhazip.com`, `checkip.amazonaws.com` | One address per line, asked in this order |
| **Interrupt running transfers** | off | |
| **Allowed times** | Any time | |

- It never runs for downloads with an account, because the limit does not apply to them.
- With **Interrupt running transfers**, running downloads are paused and go on afterwards. A file you pause in the meantime
  stays paused. **Pause all** keeps all of them paused.
- After it, the address limits are forgotten and the waiting files are queued again.
- The script runs in the same protected environment as
  [post-processing scripts](post-processing-reference#what-a-script-inherits).
- An address check may be in your own network. Link-local addresses and the ports of rDownloader itself are refused, also
  after a redirect. Only the first 1 KiB of the answer is read.
- Switching it on and changing the script or the address checks needs the administration permission (`api:admin`).

## Captchas in detail

| Kind | Where you can answer it |
| --- | --- |
| Picture captcha | In rDownloader, or a service |
| Click captcha | In rDownloader, or a service |
| reCAPTCHA v2, hCaptcha, Cloudflare Turnstile | In your browser with the extension, or a service |
| CutCaptcha | Only a service. Without one, the download fails at once |

- **Picture captcha**: a window appears on every page of rDownloader, with a countdown.
- **Click captcha**: click the spot that the text asks for. Another click moves the mark. **Nothing is sent before you press
  the button**, because a wrong spot lets the download fail. With the keyboard, the arrow keys move the mark by one pixel, or by
  ten with <kbd>Shift</kbd>. <kbd>Enter</kbd> sends it.
- **In your browser**: the extension shows a notification, a number on its icon and a line in its window. One click opens the
  hoster's page and sends the answer back. If you close the tab, the captcha counts as declined. The answer is neither stored nor
  logged. The window in rDownloader tells you whether an extension is connected. rDownloader itself and the desktop agent cannot
  show these captchas.

### Setting up a service

Any service with an interface like 2captcha works, for example 2captcha, CapMonster or CapSolver.

1. Under **Settings → Captcha & solver**, choose **2captcha-compatible API** as the **Solver service**.
2. Enter the **API endpoint**, an address with `https`, and the **API key**. The key is stored encrypted. If you change the
   server later, also only for a test, enter the key again.
3. Save, then click **Test connection**. It shows the remaining balance or the reason why the service refuses.

**An address with plain `http` is refused** (`captcha.endpoint_plain_http`), because your key would be sent unencrypted. Use
**Allow plain http** only for a service on this machine or in your own network. Redirects of the service are not followed.

| Problem | What happens |
| --- | --- |
| The key is wrong or the balance is empty | The attempt stops. You are not asked instead |
| The service is busy | You are asked instead, but only for picture and click captchas |
| The connection breaks while a captcha is being solved | rDownloader asks for the same answer again, so you do not pay twice |
| The service cannot use the key of the hoster's page | Only this captcha fails |

**If a service is set up, it answers all captchas.** The browser extension is then no longer asked.

**Ask me for image captchas** is on by default. If you switch it off, rDownloader never asks you, and the browser extension
does not either. Without a service, downloads with a captcha then fail.

If a hoster rejects an answer, rDownloader tries at most two more times, because each answer can cost money at a service.

## Related pages

- [Hosters and accounts](hosters-and-accounts)
- [Download queue reference](download-queue-reference)
- [Remote jobs](remote-jobs)
- [Bundled plugins](bundled-plugins)
- [Security and privacy](security-and-privacy)
