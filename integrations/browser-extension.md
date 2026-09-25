# Browser extension

A Manifest V3 extension for Chrome/Edge and Firefox, built from a shared codebase. It is the
companion for NAS and Docker setups, where no [desktop capture agent](capture-agent) can be
installed next to the browser.

It does two things the agent cannot: it **intercepts regular browser downloads**, and it is the
way a **widget captcha** gets answered.

It carries the same version number as the service, because the two are only useful as a pair and
negotiate a versioned capture contract between them. The popup shows that number.

## Installing and pairing

Build artefacts for both browsers live under `artifacts/browser-extensions/` after
`scripts/build-extension.sh`, as unpacked bundles and as ZIP files. Load the unpacked bundle in
`chrome://extensions` with developer mode on, or the manifest in
`about:debugging#/runtime/this-firefox` for Firefox.

Pairing uses a **capture token** from **Settings → Desktop client** — the same kind the desktop
agent uses. The pairing card offers the raw token for exactly this purpose. Enter it in the
extension's options page along with the server address, press **Test connection**, then **Save**.

**Which addresses need a permission.** The manifest holds `http://127.0.0.1:8710/*` and
`http://localhost:8710/*` from the moment the extension is installed, and nothing else. Every
other address — *including a loopback one on a different port* — is asked for when you press
**Save**, so you approve exactly the address you configured. An address the browser cannot parse,
such as an unbracketed `::1`, is named as invalid rather than failing silently.

Over plain HTTP the token is visible on the network. For a remote server, put a
[TLS reverse proxy](reverse-proxy) in front.

### Supported browsers

**Firefox 156 and Chrome 153, and nothing below.** The manifests declare those floors, so an older
browser refuses to install the extension rather than running something untested.

## What it can do

- **Context menu** — send a link, the current page, or selected text.
- **Popup** — send the current page, or every link from the clipboard; see and answer waiting
  widget captchas; hand a hoster session to an account that asked for it; read the version.
- **Package name from the page title** when you send the current page.
- **Share a site's session** for a single domain, so an authenticated page can be fetched.
- **Hand a hoster session to a provider account** that asked for it with **Take over from
  browser**.
- **Answer a widget captcha** on the hoster's own page.
- **Intercept regular browser downloads.**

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
browser and test the account again. Before 1.2.0 the account test sat there until the captcha
timed out. The hoster's tab stays open in that case, and closing it declines nothing.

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

> The desktop agent used to open an embedded window for these. Turnstile refused that window,
> measured twice, so it was removed. The extension is now the only way a person answers one by
> hand.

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

**Credential-bearing headers never leave the browser.** Cookies, `Authorization` and comparable
headers are dropped in the extension and again on the server, so they reach neither the database
nor the API, events or logs. Only an explicit allowlist of harmless headers is stored — at most 32
per link, each field capped at 4,096 characters.

### What stays in the browser

The handoff carries the **address, not the file**: rDownloader fetches it again, without the
browser's cookies or session. Some downloads only the browser can fetch, so from 1.2.1 on the
extension leaves them alone (RD-120-63):

- **NZB, torrent and ZIP files are never intercepted**, and nothing is said about it. They are
  recognised by the type the browser reports (`application/x-nzb`, `application/x-bittorrent`,
  `application/zip`, `application/x-zip-compressed`) or by a `.nzb`, `.torrent` or `.zip` ending on
  the file name, the address or an observed `Content-Disposition`. This is the case the rule
  exists for: a Newznab indexer's cart (NNTmux's `/getnzb/…`) answers only the signed-in session,
  so a fetch without it gets an error, and a one-time link is already spent by the time the
  extension hears of the download. In 1.2.0 the extension erased the browser's copy of such a file
  and handed over an address rDownloader could not fetch.
- **A download the extension observed as a `POST`** (below).

Everything else is handed over as before.

**To get those files into rDownloader anyway:**

- Point a [watched folder](hotfolders) at the browser's download folder. It picks up
  `.nzb` and `.torrent` files once the browser has finished them — `.part` and `.crdownload` files
  are not candidates — and routes them like any other intake. **A watched folder does not take
  `.zip`**: unpack an indexer's ZIP into that folder, or upload the NZBs in the
  [LinkGrabber](linkgrabber).
- For a Newznab indexer's cart, subscribe to the cart's **RSS feed** instead — a
  [subscription](subscriptions) polls the feed itself, so the browser is not involved at
  all. Add it as a subscription of kind **Feed or podcast** with the cart feed's address from the
  indexer's RSS page; its entries carry the indexer's key (`r=…`), so they download without a
  browser session. Confirmed against a real indexer on 2026-09-24. The key sits in the feed
  address in plain text, and log masking does not yet recognise `r=`.

Handing over the bytes the browser has already received, rather than the address, is planned as
RD-130-16.

### A download the page started with a `POST`

Repeating such a request needs its body, and **the extension does not read request bodies.** The
path that once did was never reachable in a normal installation — nothing in the extension ever
asked for the broad host access it needed — and "read every `POST` body on every site" is the
widest permission this extension could hold, so it was removed rather than made reachable.

A `POST` the extension actually **observed** is kept by the browser, which finishes it, and the
notification says why. Since 1.2.1 that check runs before the pause, so the browser's download is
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
public suffix such as `com`. A browser with no cookies for the site says so: sign in there first.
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
| `cookies` | Sharing a site's session for **one** origin you pick, or handing a hoster session to an account for the one site its provider declares; never for all sites, and given back after a handover |
| Host permissions | Reaching a server the manifest does not already cover, and — per captcha, for one hoster origin, released again once answered — opening that page to answer a widget |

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
