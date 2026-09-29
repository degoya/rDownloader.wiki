# Browser extension

A Manifest V3 extension for Chrome/Edge and Firefox, built from a shared codebase. It is the
companion for NAS and Docker setups, where no [desktop capture agent](capture-agent) can be
installed next to the browser.

It does two things the agent cannot: it **intercepts regular browser downloads**, and it is the
way a **widget captcha** gets answered.

It carries the same version number as the service, because the two are only useful as a pair and
negotiate a versioned capture contract between them. The popup shows that number.

## Installing and pairing

**From the stores:** Chrome and Edge install it from the
[Chrome Web Store](https://chromewebstore.google.com/detail/rdownloader/nfdbhbkjnbdnaaekabaochlhgkaafnda),
Firefox from [Firefox Add-ons](https://addons.mozilla.org/addon/rdownloader/). Updates arrive through
the store. A store may list an older version for a while after a release, until its review is
through; an older extension keeps working with a newer service.

**Without the store, and your own build:** the release's `rdownloader-chrome.zip` and
`rdownloader-firefox.zip`, or `artifacts/browser-extensions/` after `scripts/build-extension.sh`,
hold the bundles. Unzip the Chrome one and load the folder in `chrome://extensions` with developer
mode on (*Load unpacked*). In Firefox, the manifest in `about:debugging#/runtime/this-firefox` loads an unsigned
build **temporarily** — it is gone after a restart, because release Firefox keeps only add-ons
Mozilla signed.

Pairing uses a **capture token** from **Settings → Desktop client** — the same kind the desktop
agent uses. The pairing card offers the raw token for exactly this purpose. Enter it in the
extension's options page along with the server address, press **Test connection**, then **Save**.

**Which addresses need a permission.** The manifest holds `http://127.0.0.1:8710/*` and
`http://localhost:8710/*` from the moment the extension is installed, and nothing else. Every
other address — *including a loopback one on a different port* — is asked for when you press
**Save**, so you approve exactly the address you configured. An address the browser cannot parse,
such as an unbracketed `::1`, is named as invalid rather than failing silently.

**What Firefox shows at installation.** The add-on declares what it sends: the addresses of links
and downloads you hand over and of the downloads it takes over, and — only with the optional
cookie permission — the cookies and headers of a session handover. All of it goes only to the
rDownloader you configured.

Over plain HTTP the token is visible on the network. For a remote server, put a
[TLS reverse proxy](reverse-proxy) in front.

### Supported browsers

**Firefox 156 and Chrome 153, and nothing below.** The manifests declare those floors, so an older
browser refuses to install the extension rather than running something untested.

## What it can do

- **Context menu** — send a link, the current page, or selected text.
- **Popup** — send the current page, or every link from the clipboard; see and answer waiting
  widget captchas; hand a hoster session to an account that asked for it; allow the site you are
  on to hand its files over; read the version.
- **Package name from the page title** when you send the current page.
- **Share a site's session** for a single domain, so an authenticated page can be fetched.
- **Hand a hoster session to a provider account** that asked for it with **Take over from
  browser**.
- **Answer a widget captcha** on the hoster's own page.
- **Intercept regular browser downloads.**
- **Hand over NZB, torrent and ZIP files** from a site you allow, which only the browser could
  load.

Localised in German, English, French and Spanish. A browser notification and a badge report
success or failure, and **nothing it does fails silently**.

## Widget captchas

A reCAPTCHA, hCaptcha or Cloudflare Turnstile widget is bound to the hoster's domain and cannot be
rendered inside rDownloader. Either a configured solver answers it, or you do — and the extension
is how.

1. Once paired, the extension asks rDownloader every 30 seconds whether a widget is waiting. A new
   one is announced with a notification and a badge, and listed in the popup.
2. **Answer on the hoster's page** asks the browser for permission for *that page's origin* — not
   its subdomains and never all sites — opens the hoster's own page in a new tab, and injects a
   small reader once the page has loaded. The reader watches the widget's answer field and changes
   nothing on the page.
3. You solve the widget as you would on any site. The answer goes to rDownloader, the tab closes,
   and the permission is released.
4. **Closing the tab without answering declines the captcha**, and the download fails immediately
   instead of waiting out its timeout. **Decline** in the popup does the same.

**A page that shows no captcha ends the wait at once.** A sign-in asks for a captcha on the login
page, but a browser that is already signed in at that hoster is usually redirected straight past
the form, and there is nothing to answer. If no widget appears within **15 seconds**, the reader
says so, and the sign-in stops with a message naming the hoster and the two ways out: take the
session over with **Take over from browser** at the account, or sign out of the hoster in the
browser and test the account again. The hoster's tab stays open in that case, and closing it declines nothing.

**The tab closing is not the report — the notification is.** A tab closes on an answer the server
rejected exactly as it does on one it took, and again when a poll finds the captcha no longer
waiting. So every ending names the hoster and what the server answered: accepted, could not be
handed over with the reason, declined, *rDownloader was not told that it was declined* with the
reason, or no longer waiting. The one message the flow will not give you is a decline it has not
seen confirmed.

**The answer is never stored, never shown in a notification and never logged**, in the extension or
on the server. Neither is anything else about a captcha: tab ids, origin grants and notification
ids live in session storage and never reach disk, so a browser restart can never make the extension
close a tab it did not open.

The captcha prompt in the web interface reports whether an extension is connected, because the poll
names itself.

> The desktop agent opens no window for these: Turnstile refuses an embedded browser window. The
> extension is the only way a person answers one by hand.

## Download interception

When you start a download in the browser, the extension can hand it to rDownloader instead.

The handoff is deliberately careful:

1. The browser download is **paused** first.
2. It is only **removed** once the server has accepted it.
3. A failed handoff **resumes it in the browser** — an unreachable server loses nothing.

Interception can be switched off globally, and any single download can be kept in the browser
through the notification's action.

**Downloads started by rDownloader itself, or from the server's own web interface, are never
intercepted** — otherwise the two would fight over the same file.

A service that does not answer at all is reported as **unreachable**, not as too old. "Too old" is
reserved for a build that answered and does not know the capture contract.

### Credentials

**Credential-bearing headers never leave the browser** with an intercepted download. Cookies,
`Authorization` and comparable headers are dropped in the extension and again on the server, so
they reach neither the database nor the API, events or logs. The one hand-over that carries
cookies is a file from [a site you allowed](#files-from-a-site-you-allow), and those are used for
one fetch and kept nowhere. Only an explicit allowlist of harmless headers is stored — at most 32
per link, each field capped at 4,096 characters.

### What stays in the browser

The handoff carries the **address, not the file**: rDownloader fetches it again, without the
browser's cookies or session. Some downloads only the browser can fetch, so unless you
[allow the site](#files-from-a-site-you-allow), the extension leaves them alone:

- **NZB, torrent and ZIP files are never intercepted**, and nothing is said about it. They are
  recognised by the type the browser reports (`application/x-nzb`, `application/x-bittorrent`,
  `application/zip`, `application/x-zip-compressed`) or by a `.nzb`, `.torrent` or `.zip` ending on
  the file name, the address or an observed `Content-Disposition`. This is the case the rule
  exists for: a Newznab indexer's cart (NNTmux's `/getnzb/…`) answers only the signed-in session,
  so a fetch without it gets an error, and a one-time link is already spent by the time the
  extension hears of the download.
- **A download the extension observed as a `POST`** (below).

Everything else is handed over.

**To get those files into rDownloader anyway:**

- [Allow the site](#files-from-a-site-you-allow) in the popup — the direct way.
- Point a [watched folder](hotfolders) at the browser's download folder. It picks up
  `.nzb` and `.torrent` files once the browser has finished them — `.part` and `.crdownload` files
  are not candidates — and routes them like any other intake. **A watched folder does not take
  `.zip`**: unpack an indexer's ZIP into that folder, or upload the NZBs in the
  [LinkGrabber](linkgrabber).
- For a Newznab indexer's cart, subscribe to the cart's **RSS feed** instead — a
  [subscription](subscriptions) polls the feed itself, so the browser is not involved at
  all. Add it as a subscription of kind **Feed or podcast** with the cart feed's address from the
  indexer's RSS page; its entries carry the indexer's key (`r=…`), so they download without a
  browser session. Confirmed against a real indexer. The key sits in the feed
  address in plain text, and log masking does not yet recognise `r=`.

### Files from a site you allow

For a site you allow, its NZB, torrent and ZIP downloads go to rDownloader after all — an
indexer's cart, a one-time link, a download behind a session.

1. Open the popup **on that site** and press **Hand NZB, torrent and ZIP files from <site> to
   rDownloader**. The browser asks for access to that one host and for `cookies`.
2. From then on such a download from that site is taken by rDownloader. **Take over browser
   downloads** has to be on.

The same button in the popup — **Keep files from <site> in the browser again** — takes the consent
back, and the options page lists every allowed site under **Sites that hand files over**, each
with **Revoke**. Without a consent nothing changes: the file stays in the browser, as above.

rDownloader takes the file in one of two ways, and **never fetches it a second time**:

- **Firefox hands over the bytes it received.** The extension copies the response as it arrives and
  holds it back from the browser until rDownloader has it. Taken, the browser gets nothing and its
  empty download is removed; refused, the browser receives every byte and finishes the download as
  usual. Only the Firefox build can do this.
- **The address with that host's cookies** — in Chrome, and in Firefox when its copy breaks off.
  The extension reads exactly the cookies the browser would send to the download's address and
  hands them over with the address, the referrer and the user agent. rDownloader fetches the file
  **once**, sends the cookies only to that address's own scheme, host and port — a redirect
  elsewhere goes without them — and **keeps them nowhere**: no cookie store, no row, no log line.
  The browser has usually fetched the file already, so an indexer counts this as a second download.
  The address, and every address a redirect leads to, may lie in your own network but never on
  this machine; such a hand-over is refused with `capture.fetch_address_refused`.

**Known limit in Firefox:** Firefox may drop the copy of a response it turns into a download
(Mozilla bug 1787119). The address hand-over then takes its place.

rDownloader accepts an **NZB**, a **`.torrent`**, or a **ZIP of NZBs**, as NNTmux's cart hands one
out — one import per NZB inside, and the whole ZIP refused if one NZB in it is broken. An NZB lands
as an import in the [LinkGrabber](linkgrabber), a torrent as a LinkGrabber package.
Anything else — a ZIP of photos, an expired session's login page — is refused and stays in the
browser without a notice; any other failure says why and leaves the browser its copy. The
browser's copy is removed only after rDownloader took the file. A watched folder on the browser's
download folder may see that copy for a moment; an NZB that arrives twice is one import, because
imports are keyed by the file's content.

### A download the page started with a `POST`

Repeating such a request needs its body, and **the extension does not read request bodies.** "Read
every `POST` body on every site" is the widest permission this extension could hold, so it does
not ask for it.

A `POST` the extension actually **observed** is kept by the browser, which finishes it, and the
notification says why. That check runs before the pause, so the browser's download is
never touched.

**A default installation cannot tell a `POST` from a `GET`.** Neither Chrome's nor Firefox's
download API names the method, and the extension observes requests only for addresses it holds
host access for — which in a normal installation is none. Such a download is therefore still
handed over as a `GET`, and a site that answers a `GET` differently gets the wrong request. If a
download from a form does not arrive, keep it in the browser through the notification's action.

rDownloader's own capture contract still accepts a body, and the LinkGrabber's approval flow for
replaying one is unchanged; the extension simply never sends one.

### "We saw nothing" and "we could not watch" are different answers

The extension observes requests only for addresses it holds host access for, which in a normal
installation is nothing at all — so a plain download is handed over on what the browser's own
download API reports. Where the extension *does* hold access for the address and still finds no
matching request, the download is kept by the browser and says so: a request that was started by a
form and then aged out of the correlation buffer is exactly the one that must not be repeated as a
`GET`.

That buffer holds fifty requests, and a `GET` is dropped from it before any `POST`.

## Sharing a site's session

**Share session for this site with rDownloader**, in the page's context menu only, asks the browser
for the `cookies` permission together with a host permission for that one site, reads the cookies
the browser would send to the page you are looking at, and posts them to rDownloader.

The profile **arrives disabled** and has to be approved in the web interface. No cookie value is
ever shown in a notification or written to a log.

What is read is what the browser says it would send to that address, **including cookies a parent
domain set** — which matters, because a login cookie is usually set on `.hoster.com` while you are
on `www.hoster.com`.

By default the share also covers the site's subdomains, and the permission it asks for says so. A
share without them reads only the page's own cookies and asks for less. The option bounds the read
it names.

## Handing a session to an account

The service cannot read your browser's cookies. So where a provider accepts a cookie session —
DDownload, KatFile and FileJoker — a provider account offers **Take over from browser** in
**Settings → Accounts**, and the request goes to the extension:

1. The account says it is waiting for the extension, and whether one has checked in recently.
   Without one, the session cannot arrive. **Withdraw request** takes it back.
2. The extension announces the request with a notification, and its popup lists it under
   **Requested sessions**, naming the site and the account.
3. **Hand over this session** is your consent. The browser then asks for the `cookies` permission
   and that one site; both are released again after the read. **Decline** tells rDownloader the
   session will not come.
4. The cookies arrive, are stored encrypted with the account, and **the account is checked at
   once**.

The site is always the one the provider's plugin declares, carried by the request and read again
from the service before a cookie is touched — neither a page nor the popup can name another. Only
cookies of that host, or of a domain above it, are sent, and only to your paired rDownloader; the
service refuses the whole set if a single cookie lies outside the site, or if one is set for a
public suffix such as `com`. A cookie the site set with an empty value — DDownload sets several —
is carried as it is, in the handover as in the account's cookie jar and a cookie-file import. A
browser with no cookies for the site says so: sign in there first. When the service refuses a
handover, the popup names the reason in a sentence of its own.
A request nobody answers expires after **five minutes**, and lives in memory only.

## Routing intercepted downloads separately

Intercepted browser downloads count as **their own intake source** in the
[routing rules](storage-categories-and-rules), so they can be sent to a different
category from links you send through the context menu.

## Permissions

Granted on installation: `activeTab`, `contextMenus`, `storage`, `notifications`, `clipboardRead`,
`downloads`, `webRequest`, `alarms`, `scripting` — menu entries, settings, notices, the clipboard
action, pausing and observing a download, and polling for captchas after the browser has put the
extension to sleep.

Asked for only when you use the feature, and revocable at any time:

| Optional | Why |
| --- | --- |
| `cookies` | Sharing a site's session for **one** origin you pick, or handing a hoster session to an account for the one site its provider declares; never for all sites, and given back after a handover. Kept while a site is allowed to hand files over, which reads the cookies for one download address at a time |
| Host permissions | Reaching a server the manifest does not already cover; per captcha, for one hoster origin, released again once answered — opening that page to answer a widget; and each site you allow to hand files over, until you revoke it |

The Firefox build additionally carries `webRequestBlocking` and `webRequestFilterResponse`, which
copying a response takes; neither reaches a site without the host grant above. Chrome's build has
neither.

The manifest declares `http://*/*` and `https://*/*` as *optional* host permissions. Neither is
granted at install time and neither shows a warning; they exist because a browser refuses a
per-origin request for an origin no manifest pattern covers. Every grant is for one origin at a
time.

**Reference in the repository:**
[`extension/README.md`](https://github.com/degoya/rDownloader/blob/main/extension/README.md)

## Related pages

- [Desktop capture agent](capture-agent)
- [The LinkGrabber](linkgrabber)
- [Storage, categories and rules](storage-categories-and-rules)
- [Security and privacy](security-and-privacy)
