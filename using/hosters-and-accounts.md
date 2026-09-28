# Hosters and accounts

One-click hosters (DDownload, Rapidgator, …) and multihosters (Premiumize.me, AllDebrid, …) are
handled by **resolvers**: signed WebAssembly plugins that turn a hoster page address into a
downloadable link. Twenty-seven are bundled with the release.

You do not need an account for most of them — the bundled hosters can follow their own anonymous
flow, countdown and captcha included. An account lifts the speed and concurrency limits.

Configure accounts under **Settings → Accounts**.

## The bundled providers

| Provider | Type | Supported credentials | Works without an account |
| --- | --- | --- | --- |
| DDownload | Hoster | Account credentials, **or** API key | Yes — countdown and widget captcha |
| Rapidgator | Hoster | Username and password | Yes — countdown and reCAPTCHA |
| Nitroflare | Hoster | Account e-mail and premium key | Yes — countdown and reCAPTCHA |
| KatFile | Hoster | API key or cookies | Yes — countdown and widget captcha |
| 1fichier | Hoster | API key | Yes — countdown only, no captcha |
| Keep2Share | Hoster | Username and password | Yes — image captcha |
| FileJoker | Hoster | Cookies | Yes — countdown and widget captcha |
| MediaFire | Hoster | None — the plugin knows no account | Yes — no countdown, no cookie |
| MEGA | Hoster, encrypted | E-mail address and password, optional | Yes — public file and folder links |
| Pixeldrain | Hoster | API key, optional | Yes — its limits are reported, not worked around |
| KrakenFiles | Hoster | None — premium is not part of this cut | Yes — Turnstile |
| Turbobit | Hoster | Username and password | Yes — Turnstile and countdown |
| HitFile | Hoster | Username and password | Yes — Turnstile and countdown |
| Google Drive | Cloud drive | Your own OAuth application | No |
| OneDrive / SharePoint | Cloud drive | Your own OAuth application | No |
| Dropbox | Cloud drive | Your own OAuth application | No |
| Box | Cloud drive | Your own OAuth application, with its client secret | No — shared links included |
| pCloud | Cloud drive | Your own OAuth application, with its app secret | No |
| Put.io | Cloud storage with a torrent client | Your own OAuth application, with its client secret | No |
| Seedr | Cloud storage with a torrent client | E-mail address and password; premium plan | No |
| XFileSharing sites | Hoster | None — the resolver takes no account | Yes — countdown and captcha |
| Premiumize.me | Multihoster | API key | No, by design |
| AllDebrid | Multihoster | API key | No, by design |
| Debrid-Link | Multihoster | API key | No, by design |
| LinkSnappy | Multihoster | Username and password | No, by design |
| Real-Debrid | Multihoster | Connect with a code, **or** private API token | No, by design |
| Offcloud | Multihoster | API key | No, by design |
| TorBox | Debrid service | API key | No, by design |

Every one of them is a plugin, and only a plugin: nothing is compiled into the application. The bundled plugins are installed when the service starts, before it answers, so the
list above is there from the first start; a plugin that no longer verifies — a withdrawn key, a
damaged package — is missing from it and listed with its reason under **Settings → Plugins**.

**A multihoster needs an account by design** and is excluded from the anonymous path: the whole
point of the service is that your subscription resolves somebody else's hoster link.

Beside the resolvers there are **folder crawlers**, which turn one address into the list of files
behind it: Google Drive, OneDrive, Dropbox, Box, pCloud, MediaFire, MEGA and Premiumize folders,
Pixeldrain lists, a public
Nextcloud or ownCloud share, an open directory index served by Apache, nginx, Caddy or lighttpd,
and the PeepLink / AlfaLink link containers. A crawler that turns out not to own an address says
so, and the search carries on to the next one rather than the link becoming an error.

> **Built against published APIs, not yet run against live accounts.** Box, pCloud, Put.io,
> Offcloud, TorBox, Seedr, Pixeldrain and MEGA accounts each follow their
> provider's documented API and are tested against recorded answers; none has yet been confirmed
> against a real account or the live service. Premiumize.me's remote jobs have been — see
> [Remote jobs](remote-jobs).

### MEGA

MEGA encrypts every file in your own browser, so the key is not the service's to hand out — it
travels in the part of the link after the `#`. rDownloader takes that key into the encrypted
vault at intake and describes the decryption to its own download engine, which decrypts as it
writes, verifies MEGA's own integrity value before the file is put in its place, and so costs
neither a second pass over the file nor a second copy on disk. Public **file** links
(`mega.nz/file/…#key`) and public **folder** links (`mega.nz/folder/…#key`) both work; a folder's
names, sizes and structure are read in one call.

- **A folder comes back whole or not at all.** One folder link brings at most a thousand files; a
  larger one is refused with a message saying so rather than arriving as a package quietly
  missing its end.
- **A used-up quota waits the time MEGA names.** MEGA's transfer quota answer carries its own
  countdown, and that wait is honoured and reported as a quota, not as a generic failure.
- The key stays in the vault for as long as the download exists and is forgotten with it, so a
  resumed download still decrypts with the key it started with.

**A MEGA account signs in with your e-mail address and password**, and the password still never
enters the plugin. MEGA's sign-in does not take the password but values computed from it; the
plugin names the steps, rDownloader does the arithmetic inside the application, and only what
MEGA is meant to receive comes back. The session is kept beside the password, not over it.

**Files in your own account download too.** Paste `mega.nz/fm/<handle>` for a folder of the
signed-in account and the LinkGrabber lists it like a shared folder; `mega.nz/fm/file/<handle>`
is one file. Each file resolves, decrypts and is checked the same way.

Not built: files that reached your account through somebody else's share, accounts old enough to
use MEGA's legacy key derivation, two-factor sign-in, and password-protected links (`#P!`). The
account path has not been run against a real MEGA account yet.

### Pixeldrain

Public files (`pixeldrain.com/u/…`) need nothing, and a list (`/l/…`) is unpacked into its files
under the list's own title. The address a job carries is the file's identifier, not a signed
link, so a download that waits in the queue still works when its turn comes.

Without an account Pixeldrain's own limits — the per-address allowance, the transfer volume, the
number of parallel downloads, a captcha — are **reported with their own message rather than
worked around**. The allowance is checked before a download is queued, so it does not run out in
the middle of a transfer. To lift the limits, add a Pixeldrain account and paste the **API key**
from your Pixeldrain settings, with no user name. The key goes to `pixeldrain.com` only.

### Box, pCloud and Put.io

Three more drives you sign in to with an application of your own (see
[Providers you sign in to with a code](#providers-you-sign-in-to-with-a-code)). Unlike Google
Drive, OneDrive and Dropbox, all three also need the **client secret** in the account's secret
field, because their sign-in does not work without one; the token the sign-in obtains is kept
beside it, never over it. None of them has a device code, so a browser that can reach this
machine is needed for the sign-in. The redirect address to register is
`http://127.0.0.1:8710/api/v1/oauth/callback` (adjust the port if you serve on another one).

- **Box** — folders, files and shared links on `app.box.com` and on an enterprise's own
  `<name>.app.box.com`. Even a public shared link needs a signed-in account. For a
  password-protected shared link, add `?shared_link_password=…` to the pasted address; the
  password goes to Box in a header, never in the download address, and is struck from every log
  line. Every download is pinned to the file version it was resolved at, so a file somebody
  replaced during a pause is not spliced onto what is already on disk. A wrong password and a
  missing permission look the same, because Box answers them the same way. Box opens a shared
  link only through its `boxapi` request header; the plugin sandbox allows that header and never
  puts a stored credential into it.
- **pCloud** — public links in every spelling pCloud uses, and folders and files of your own
  drive. pCloud runs two separate data centres, Europe and the United States; **you do not
  configure which one you are on**. rDownloader reads it from the address, retries the other
  exactly once when an answer can only mean "wrong data centre", and shows on the account row
  which one answered. pCloud's download links expire after a few hours, so a fresh one is fetched
  for every attempt and every resume. A password-protected public link is refused, because
  pCloud's API documents no way to supply the password. pCloud issues no refresh token: if you
  revoke the application at pCloud, sign in again.
- **Put.io** — files in your account resolve, and magnets and `.torrent` files run as
  [remote jobs](remote-jobs). Put.io's tokens do not expire; revoking the application at Put.io
  ends the sign-in at once.

### TorBox, Offcloud and Seedr

- **TorBox** takes the **API key** from your TorBox settings page. A magnet, a `.torrent`, an
  `.nzb` or an ordinary link becomes a [remote job](remote-jobs) on the account; the resolver
  handles only TorBox's own download addresses, renewing the short-lived link on every attempt.
- **Offcloud** takes the **API key** from your account page. It resolves other hosters' links
  like any multihoster, and its cloud downloads — a magnet or an ordinary link — run as remote
  jobs. The key travels in a header, never in an address that could end up in a log.
- **Seedr** takes the **e-mail address and password** you sign in to Seedr with; its API knows no
  other credential and is available only on a premium plan. Magnets and `.torrent` files run as
  remote jobs. The pair is sent to `www.seedr.cc` only — the API calls and the downloads of
  finished files alike, and never to another host a redirect leads to. An HTTP authentication
  profile for `www.seedr.cc`, which an earlier build needed, can be deleted.

### Where a hoster deliberately has no resolver

Several well-known services were measured and refused, each with the reason written down rather
than left as a gap somebody might fill by guessing:

| Service | Why not |
| --- | --- |
| GoFile | The only account-free listing route is the site's own bot gate; the documented API is premium-only |
| WeTransfer | The public API was retired in 2022, and the terms forbid automated extraction |
| FileFactory | The official API accepts no connection; the site's internal one changed three times in a year |
| filecrypt.cc | Every container answers with a proof-of-work gate that measures how a human used the widget |
| UploadGig, SwissTransfer | The operator's own `robots.txt` withholds the download path |
| Smash | Every package is account-scoped and sold to the sender; there is no route to somebody else's transfer |
| IcerBox | The terms forbid automated downloading, the service sells premium only, and the files the shipped AvaxHome rule leads to have free downloads switched off |
| `nfile.cc`, `dwp.la` | Not hosters but link cloakers that redirect to one. Their redirect is not followed at intake yet, so open such a link in the browser and paste the address it lands on |

The common line: rDownloader answers a captcha, it does not defeat a bot check. Where passing a
service would mean faking a browser fingerprint or inventing evidence about how a person moved
their mouse, the answer is no.

For filecrypt.cc specifically, the route that works is unchanged: open the folder in your browser
and press Click'n'Load, which the [capture agent](capture-agent) receives, or
import a DLC file you downloaded by hand.

## Adding an account

![Settings → Provider accounts: the form for a new account with provider, sign-in method, display name, connection route and API key, beside the still empty account list](images/screenshots/34-settings-accounts.png)

1. **Settings → Accounts → Add**.
2. Pick the provider. If it offers more than one way to hold an account, pick the **Sign-in
   method**: for DDownload **Account credentials** or **API key**, for Real-Debrid **Connect with
   a code** or **API key**. The provider list comes from the
   authentication plugins the service loaded at start. Right after a start or a plugin update
   the picker says *Loading the plugins the providers come from*; the existing accounts are
   shown meanwhile.
3. Enter the credential. It goes straight into the encrypted vault.
4. Optionally assign a **proxy profile**, so this account's traffic goes out through a specific
   route.

A newly saved account is checked on its own straight afterwards, without the dialog waiting for
it — a check reaches into the provider's resolver, which can park on a captcha for as long as
somebody takes to answer. The result appears on the row.

Accounts can be enabled, disabled, tested and deleted from the list. Where the provider reports
it, the row shows account status, premium status, label and remaining traffic — in the language
of the interface, not in whatever English the provider's plugin happened to write.

### What a green test means

**A green account test means the stored session actually works**, not that something is stored:

- Where an account holds cookies, the test makes a request that only a live session can answer,
  so an expired jar fails the test rather than leaving the download to meet a captcha with
  nothing explaining why. An expired session has its own message, separate from an invalid account, and says which of the two to replace: the API key is
  fine, the browser session is not.
- **Premium is claimed only where it was read.** A sign-in that never saw a subscription date
  reports *the subscription was not checked* rather than *Premium active*. A false premium flag
  can also mean the expiry was missing or unreadable, which is why the wording is *premium status
  not confirmed* rather than *no premium*.
- Zero cookies stays green on purpose where the provider's link checks run on the API key alone.
  The label states the absence in words.
- **A session that cannot be confirmed either way is not a failure.** For DDownload with an API
  key and an imported cookie session, the test asks the account page. An expired session is
  still reported as expired; a page that says neither leaves the test green, with premium status
  and traffic from the API and the label *cookie session not confirmed*. **KatFile with an API key** behaves the same
  way.
- **A DDownload account holding cookies only** — no key, no sign-in — asks the account page too.
  Here nothing else proves the account, so a page that says
  neither is reported as *DDownload did not confirm the cookie session*, with the advice to try
  again later. KatFile and FileJoker still ask the homepage.
- A page the test cannot read is written to the [log](diagnostics-and-maintenance)
  as a warning naming its title, its length and which known markers it carries — **never its
  content**, which can hold your address and API key.

**Credential modes are enforced.** A manifest declares one credential slot per mode, each with its
own hosts, and the account records which mode it uses. An API key is never sent to a login form,
and a password never to an API host — even though the same account field holds both.

### DDownload, specifically

An account holds either credentials or the API key from the provider's own settings page, for
anyone who would rather not store a password. A cookie session does not have to be pasted as a whole
`Cookie:` header out of the browser developer tools: see
[Taking a session over from the browser](#taking-a-session-over-from-the-browser).

Neither credential is ever visible to the plugin: both are substituted inside the application,
each pinned to its own host, so the password only ever reaches the login form and the key only
ever reaches the API. The sign-in answers the Cloudflare Turnstile widget on the login form
through the same captcha broker the free flow uses. The session lives as long as the process.

### Taking a session over from the browser

Where a provider accepts a cookie session — DDownload, KatFile and FileJoker — its account row
offers **Take over from browser**. rDownloader cannot read your browser's cookies itself, so the
request goes to the [browser extension](browser-extension#handing-a-session-to-an-account):
open it in the browser that is signed in at the hoster, and **Hand over this session** there. Only
that hoster's cookies are sent, they are stored encrypted with the account like typed-in cookies,
and the account is checked as soon as they arrive.

Without a paired extension, an account waiting for the browser's session warns about it and
offers **Pair the browser extension** in a dialog on the same page — in the settings as in the
setup assistant. The warning goes as soon as an extension reports in.

This is also the way out when a sign-in meets a browser that is already signed in. The hoster
then skips its login form, no captcha appears to be answered, and the account test stops
within 15 seconds with a message saying so — take the session over, or sign out of the hoster in
the browser and test again — instead of waiting until the captcha times out.

**Cookies are kept to the provider's site.** Whether pasted, imported or handed over, a cookie for
a public suffix such as `com` is refused and nothing is stored; see
[Where a cookie may go](security-and-privacy#where-a-cookie-may-go).

### Providers you sign in to with a code

Some providers are not a stored password at all. For Google Drive, OneDrive,
SharePoint, Dropbox, Box, pCloud, Put.io, Premiumize and Real-Debrid the account is a sign-in you
complete once, and rDownloader renews the token afterwards without asking you again — where the
provider issues renewal material at all; pCloud and Put.io tokens simply do not expire.

Two shapes, depending on the provider: a **device code** — the interface shows a short code, you
confirm it on the provider's own site — or a **browser redirect**. A provider that does not serve
the entrance you asked for refuses with a stated reason rather than opening a sign-in that dies in
front of you, and a refusal says which it was: consent denied, the code's window expired, an
unreadable reply, or the sign-in refused.

> **Each installation registers its own application.** rDownloader ships no OAuth client id and no
> client secret, for the obvious reason: a secret in an open-source repository stands in the git
> history, in every signed plugin and in every release archive, and the provider's rate limits are
> per application, so one shipped registration would put every installation in the world into one
> bucket. Your own means your own limits and your own revocation. Until one is registered, the
> sign-in refuses and the message names the steps. The registration path per provider is in the
> repository's `README.md`. Real-Debrid is the exception: it issues each person a client of their
> own during the sign-in, so there is nothing to register.

**Renewal with your own application works for Put.io and Box.** Such a renewal sends
two stored secrets at once — the application's client secret and the refresh material of your
sign-in, and each goes where it belongs.

### Real-Debrid

A Real-Debrid account offers two sign-in methods:

- **Connect with a code** (the default) — there is no credential to type in. Save the account;
  the sign-in starts at once and its row shows an address and a code. Open real-debrid.com/device,
  signed in to Real-Debrid, and confirm the code. From then on rDownloader keeps the sign-in
  renewed without asking you again — no username, no token to copy, no application to register.
  You can close the page while it waits; the sign-in carries on. If the code expires or the
  sign-in stops being accepted, press **Connect** on the row for a new one.
- **API token** — the private API token. Open real-debrid.com/apitoken, signed in, copy the token
  and enter it as the account's credential; no username is needed. The token stays valid until
  you renew it there — then enter the new one.

Links of other hosters and torrent jobs both use whichever of the two the account holds. A refused
sign-in says why: the consent was declined, the code expired, Real-Debrid asked for two-factor
confirmation, or it is receiving too many requests right now.

### Turbobit and HitFile

One operator, two brands, one shared implementation. Without an account a link downloads the way
the site's own page does it — the Turnstile answered through the captcha broker, then the
countdown the site states, one file per guest window. With an account the premium mirror is taken
without captcha or countdown, and the password only ever reaches the operator's API host.

The link the site hands out is good for exactly one request from your address and then expires,
so it is resolved immediately before the transfer, never probed and never remembered. A stopped,
failed or restarted transfer resolves again.

### MediaFire and KrakenFiles

Neither takes an account. MediaFire resolves public file links through its documented API and the
file page's own download button — no cookie, no countdown — and a sibling crawler lists a public
folder. **Premium is deliberately not offered**: MediaFire's official route needs an application
registered in your own account, and this project ships no key for it.

KrakenFiles downloads through the file page's own form with a Turnstile answer obtained through
the host. Premium accounts, password-protected files and folder links are not part of this cut.

The download form answers only with the page's `hash` request header; the plugin sandbox allows
that header and never puts a stored credential into it.

## How a link finds its provider

rDownloader picks the provider and the account from the URL and, for a multihoster, from that
service's hoster catalogue. The account and resolver route actually used are recorded on every
download.

**A provider exists exactly while its plugin does.** The provider table is filled solely from
installed plugin manifests — nothing is compiled into the list. It is rebuilt whenever a plugin is
installed, removed or switched off, not only at startup, so the accounts list offers exactly what
this installation can resolve.

An account whose plugin was uninstalled stays, and stays editable, so you can switch it off. Only
creating a *new* account for an unknown provider is refused.

Where a plugin is offered for selection, its version is visible: installing a plugin never removes
the older one, and the highest version wins at load time.

## The generic XFileSharing resolver

One resolver claims **140 XFileSharing sites across 211 domains**, and takes no account at all —
which is exactly what a resolver spanning many independent installations of the same hosting
script needs, because an account at one clone is not an account at another. Such a provider
resolves links and stays out of the accounts list entirely.

The domain list is derived, not guessed: JDownloader models 315 of its hoster plugins as stock
XFileSharing installations naming 682 domains; the dead ones and those already served by
rDownloader's own resolvers were removed, and each of the remainder was asked whether it still
serves the XFileSharing login form. What answered is what is in the list. The manifest states how
far each site deviates from the base flow rather than implying they all behave identically.

Video and image hosts among them take nothing away from the media and gallery pipelines — link
intake asks those first.

## Downloading without an account

Every named hoster that has a free flow, and the XFileSharing sites, follow the hoster's own: wait
out the countdown, answer the captcha, post the download form. Nothing is bypassed and nothing is
faked — where a site asks for a Cloudflare Turnstile answer, that answer comes from a solver
service or from you, in your own browser.

Three rules govern it:

- **One free download at a time per hoster.** Free flows share the anonymous HTTP client and its
  cookie jar, and hosters allow one free download per IP anyway — a second attempt would break the
  first one's session and earn both an IP block.
- **An IP block holds back every free link of that host** until it expires. When the hoster names
  no duration, rDownloader waits **fifteen minutes**. Premium downloads are unaffected.
- **A hoster landing page is never stored as the finished file.** A plugin-resolved link whose
  response turns out to be markup fails with `download.not_a_file`, quoting the hoster's own
  wording.

Waiting captchas and active IP blocks are held in memory only. Restarting the service drops a
captcha still waiting for an answer — the download behind it returns to the queue and is resolved
again, raising a fresh challenge. An IP block is likewise forgotten, so the first free link of
that hoster is tried once more after a restart and re-arms the block if the hoster still refuses.

### Reconnect

Hosters limit anonymous downloads per address, so a script you write can ask your router for a new
one when free downloads are stuck behind such a limit. Configure it under **Settings → Network**.

It runs in the same sandbox as post-processing scripts, only inside the times you allow, keeps its
distance from the previous attempt, and by default waits until nothing is transferring.

**Off by default.** The address checks that confirm the change are the one part of this feature
that talks to somebody outside your machine, and which addresses are asked is configurable.

## Captchas

![Settings → Captcha & solver: the solver service, its API endpoint and key, whether to ask for image captchas, and the answer timeout](images/screenshots/35-settings-captcha.png)

A captcha a sandboxed resolver cannot answer is handed to the application, which either buys an
answer from a solver service or asks you. Six kinds are carried:

| Kind | Where it is answered |
| --- | --- |
| **Image captcha** | In the rDownloader interface, or by a solver service |
| **Click captcha** | In the rDownloader interface, or by a solver service |
| **reCAPTCHA v2** | In your own browser through the extension, or by a solver service |
| **hCaptcha** | Same |
| **Cloudflare Turnstile** | Same |
| **CutCaptcha** | A solver service only |

### Image captchas

An image captcha appears as a prompt anywhere in the web interface — the picture inline, a
countdown to the deadline, and the choice to answer or decline.

### Click captchas

A click captcha is a picture with a prompt asking you to click one particular spot in it. Click
the picture to place a mark, click again to move it, and press the button to send. **Nothing is
sent on the click itself**, because a wrong spot fails the download. The keyboard works too: the
arrow keys move the mark by one pixel, <kbd>Shift</kbd> with them by ten, <kbd>Enter</kbd> sends
it. Whatever size the picture was rendered at, the coordinate is translated into the image's own
pixels before it leaves.

### Widget captchas

reCAPTCHA v2, hCaptcha and Turnstile are bound to the hoster's own domain and are **never
rendered inside rDownloader** — neither the web interface nor the desktop agent can show them.
Two ways to answer one:

- **In your own browser, through the [browser extension](browser-extension).** The
  extension announces a waiting captcha with a notification, a badge and a line in its popup; one
  click opens the hoster's own page in a tab and hands the answer back. Closing the tab without
  answering declines the captcha. Nothing about the token is stored, logged or echoed.
- **A solver service**, which answers it without you.

The prompt says which of the two applies to you: that the extension is connected and will open
the page, or that none is and a solver service is therefore the only route, with a link to the
pairing page. It does **not** tell you to start the desktop agent: there is no desktop captcha window, because
Cloudflare recognises an embedded browser, and hiding that would be defeating a bot check rather
than answering one.

A **CutCaptcha** is the one kind no browser rDownloader drives can read. It is neither queued for
a person nor offered to the extension: without a configured solver service the download fails at
once with a stated reason instead of waiting out the manual timeout.

### Configuring a solver

**Settings → Captcha & solver.** Any service with a 2captcha-compatible
`createTask`/`getTaskResult` API works — 2captcha, CapMonster, CapSolver and others. Configure an
`https` endpoint and an API key; the key lives in the encrypted vault.

The stored key can be **tested** against the service before any download depends on it. The test
reports the remaining balance, or a translated reason for the refusal.

Behaviour when the solver cannot help:

- A **rejected key** or an **empty balance** stops the attempt, rather than quietly falling back
  to asking you.
- A service that is merely **busy** falls back to asking you — for image captchas only.

The answer timeout is configurable between **15 and 600 seconds** (default 180). The waiting time
is reserved from the resolver's own budget, so a generous timeout is never cut short mid-answer.

## Work that runs at a provider

Some things are not a download but a job somebody else's service performs for you — handing a
magnet, a `.torrent` or an `.nzb` to a provider account is the example. Those have their own view,
**Remote jobs** in the sidebar (<kbd>5</kbd>), beside Subscriptions: a job that runs elsewhere is
something to watch and answer, not a setting. It has its own states, a selection step where you pick
which entries of the job you actually want, and two different ways to end one — at the provider, or
only in the list here.

Six providers offer this: Real-Debrid, TorBox, Premiumize.me, Put.io, Offcloud and Seedr. See
[Remote jobs](remote-jobs) for which takes what.

## Related pages

- [The LinkGrabber](linkgrabber)
- [The download queue](download-queue)
- [Remote jobs](remote-jobs) — work that runs at a provider account
- [Plugin overview](overview) — what a resolver is and what it may do
- [Bundled plugins](bundled-plugins)
- [Security and privacy](security-and-privacy) — where credentials live
