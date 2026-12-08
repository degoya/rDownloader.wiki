# Browser extension

A Manifest V3 extension for Chrome/Edge and Firefox, built from a shared codebase. It is the
companion for NAS and Docker setups, where no [desktop capture agent](capture-agent) can be
installed next to the browser.

It does two things the agent cannot: it **intercepts regular browser downloads**, and it is the
way a **widget captcha** gets answered. Without the agent it also answers **Click'n'Load** and
takes **local files** — NZBs, torrents and link containers — so an rDownloader on a NAS needs
nothing else on the computer.

It carries the same version number as the service; the popup shows it.

## Installing and pairing

**From the stores:** Chrome installs it from the
[Chrome Web Store](https://chromewebstore.google.com/detail/rdownloader/nfdbhbkjnbdnaaekabaochlhgkaafnda),
Edge from [Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/rdownloader/cedhajncmfngiehikgegfpcagbkddjoo),
Firefox from [Firefox Add-ons](https://addons.mozilla.org/addon/rdownloader/). Updates arrive through
the store. A store may list an older version for a while after a release, until its review is
through; an older extension keeps working with a newer service.

**Without the store, and your own build:** the release's `rdownloader-chrome.zip` and
`rdownloader-firefox.zip`, or `artifacts/browser-extensions/` after `scripts/build-extension.sh`,
hold the bundles. Unzip the Chrome one and load the folder in `chrome://extensions` with developer
mode on (*Load unpacked*). In Firefox, the manifest in `about:debugging#/runtime/this-firefox` loads an unsigned
build **temporarily** — it is gone after a restart, because release Firefox keeps only add-ons
Mozilla signed.

Pairing uses a **capture token** from **Settings → Clients & API → Browser** — the same kind the desktop
agent uses; the pairing card offers the raw token. Enter it in the
extension's options page along with the server address, press **Test connection**, then **Save**.

**May download directly**, a box on the same pairing card, off unless you tick it, lets the
extension's hand-overs go straight to the queue: the **Download with rDownloader** entries below
and, where you switch it on, taken-over downloads. Without it they wait in the LinkGrabber, and
the notification says why. To give an extension that is already paired the right, pair it again
with the box ticked.

**Which addresses need a permission.** The manifest holds `http://127.0.0.1:8710/*` and
`http://localhost:8710/*` from the moment the extension is installed — and, for
[Click'n'Load](#clicknload-without-the-desktop-agent), `http://127.0.0.1:9666/*` and
`http://localhost:9666/*` — and nothing else. Every
other address — *including a loopback one on a different port* — is asked for when you press
**Save**, so you approve exactly the address you configured. An address the browser cannot parse,
such as an unbracketed `::1`, is named as invalid rather than failing silently.

In Firefox a host permission names no port: it has no match patterns with one. The add-on holds
`http://127.0.0.1/*` and `http://localhost/*`, and the address of your server is asked for without
its port; which port a request goes to is checked per request. Firefox asks inside the click, so a
declined prompt is answered with a notice and nothing is saved.

**What Firefox shows at installation.** The add-on declares what it sends: *browsing activity*,
*website activity* and *website content* as required, *authentication information* as optional —
asked for only when a site's cookies are to be handed over. All of it goes only to the rDownloader
you configured; [What the extension sends](#what-the-extension-sends) lists it.

Over plain HTTP the token is visible on the network. For a remote server, put a
[TLS reverse proxy](reverse-proxy) in front.

### Supported browsers

**Firefox 156 and Chrome 153, and nothing below.** The manifests declare those floors, so an older
browser refuses to install the extension rather than running something untested. How the
extension is tested: [Support matrix](support-matrix#browser-extension-and-web-interface).

## What it can do

- **Context menu** — two entries each for a link, the current page and selected links. **Send
  link to rDownloader**, **Send this page to rDownloader** and **Send selected links to
  rDownloader** put the links into the LinkGrabber for review. **Download with rDownloader**,
  **Download this page with rDownloader** and **Download selected links with rDownloader** download
  them: the links are checked as usual, the online ones are queued, and what needs a look stays in
  the [LinkGrabber](linkgrabber#queueing).
- **Popup** — send the current page, or every link from the clipboard; see and answer waiting
  widget captchas; hand a hoster session to an account that asked for it; allow the site you are
  on to hand its files over; switch download interception on or off; read the version.
- **Package name from the page title** when you send the current page.
- **Share a site's session** for a single domain, so an authenticated page can be fetched.
- **Hand a hoster session to a provider account** that asked for it with **Take over from
  browser**.
- **Answer a widget captcha** on the hoster's own page.
- **Intercept regular browser downloads** — all of them, or only the file types you list.
- **Hand over NZB, torrent, ZIP and link-container files** from a site you allow, which only the
  browser could load.
- **Answer Click'n'Load** on a site you allow when no desktop agent runs; see
  [Click'n'Load without the desktop agent](#clicknload-without-the-desktop-agent).
- **Send local files** with **Send file to rDownloader…**; see
  [Sending a local file](#sending-a-local-file).

Localised in German, English, French and Spanish. A browser notification and a badge report
success or failure, and **nothing it does fails silently**.

**Every hand-over is announced once, by the extension.** The context menu, an intercepted
download, a file and Click'n'Load each end in one notification; what you send from the popup is
reported in the popup's own status line instead. rDownloader recognises these hand-overs, so
neither an open rDownloader tab nor the [desktop agent](capture-agent) announces the same links a
second time. The popup reports what really happened: how many links went to the LinkGrabber, that
a page lists releases for you to choose in the LinkGrabber, or *Sending failed* with the reason —
a failure never reads as success.

## Widget captchas

A reCAPTCHA, hCaptcha or Cloudflare Turnstile widget is bound to the hoster's domain and cannot be
rendered inside rDownloader. Either a configured solver answers it, or you do — and the extension
is how.

1. Once paired, the extension asks rDownloader every 30 seconds whether a widget is waiting. A new
   one is announced with a notification and a badge, and listed in the popup. Once no captcha
   waits any more, the notification goes away.
2. **Answer on the hoster's page** asks the browser for permission for *that page's origin* only
   and opens the hoster's own page in a new tab. The extension reads the widget's answer and
   changes nothing on the page.
3. You solve the widget as you would on any site. The answer goes to rDownloader, the tab closes,
   and the permission is released.
4. **Closing the tab without answering declines the captcha**, and the download fails immediately
   instead of waiting out its timeout. **Decline** in the popup does the same.

**A page that shows no captcha ends the wait.** A browser already signed in at the hoster is
usually redirected past the login form, so there is nothing to answer. If no widget appears within
**15 seconds**, the sign-in stops with a message naming the hoster and the two ways out: take the
session over with **Take over from browser** at the account, or sign out of the hoster in the
browser and test the account again. The hoster's tab stays open, and closing it declines nothing.

**The notification, not the closing tab, tells you the outcome**: accepted, could not be handed
over (with the reason), declined, *rDownloader was not told that it was declined* (with the
reason), or no longer waiting.

**The answer is never stored, never shown in a notification and never logged**, in the extension or
on the server.

The captcha prompt in the web interface shows whether an extension is connected. The desktop agent
opens no window for these widgets — Turnstile refuses an embedded browser — so the extension is the
only way to answer one by hand.

## Download interception

When you start a download in the browser, the extension can hand it to rDownloader instead:

1. Everything that would keep it in the browser — an unreachable server, a request the
   extension should have seen and did not — is decided **before the download is touched**.
2. The browser download is then **paused** and only **removed** once the server has accepted it.
3. A failed handoff **gives it back to the browser** — resumed, or started again from its address
   where the browser cannot resume it, as Firefox cannot for signed addresses. An unreachable
   server loses nothing.

Interception can be switched off globally — with **Take over browser downloads** at the top of the popup, or in the
options — and any single download can be kept in the browser through the notification's action.

A taken-over download lands in the LinkGrabber. With **Download taken-over downloads straight
away** in the options (off by default) and a pairing with **May download directly**, it goes to the
queue once checked instead.

### Which downloads are taken over

The options decide under **Which downloads**:

- **All downloads** — the default.
- **Only these file types** — only a download of a listed type goes to rDownloader. An empty list
  takes none, and the options page says so.
- **All except these file types** — every download but the listed types.

**File types** is a list of file extensions separated by spaces or commas, such as `.mkv .iso`;
`.dlc`, `dlc` and `*.dlc` mean the same, capitals do not matter, and a repeated entry counts once.
The list keeps up to 64 entries; an entry that is not a file extension is named and ignored. A
download's type is read from its file name, its address, the name the site gives it and the type
the browser reports.

The list is asked first; a download it leaves out stays in the browser. One it lets through goes
on as described below — including the types only the browser can fetch: **an NZB, torrent, ZIP or
link container such as `.dlc` reaches rDownloader as a file only from a
[site you allowed](#files-from-a-site-you-allow)**; from any other site the browser downloads it,
and the options page says so next to the list.

**Downloads started by rDownloader itself, or from the server's own web interface, are never
intercepted.**

A service that does not answer is reported as **unreachable**; "too old" means a service that
answered but does not know the extension's capture contract.

### Credentials

**Credential-bearing headers never leave the browser** with an intercepted download: cookies,
`Authorization` and comparable headers are dropped in the extension and again on the server. The
one hand-over that carries cookies is a file from [a site you allowed](#files-from-a-site-you-allow),
and those are used for one fetch and kept nowhere. Only harmless headers are kept — at most 32 per
link, each capped at 4,096 characters.

### What stays in the browser

The handoff carries the **address, not the file**: rDownloader fetches it again, without the
browser's cookies or session. Some downloads only the browser can fetch, so unless you
[allow the site](#files-from-a-site-you-allow), the extension leaves them alone:

- **NZB, torrent and ZIP files and link containers are never intercepted**, and nothing is said
  about it. They are recognised by the type the browser reports (`application/x-nzb`,
  `application/x-bittorrent`, `application/zip`, `application/x-zip-compressed`, and for containers
  `application/dlc`, `application/x-dlc`, `application/x-ccf`, `application/x-rsdf`) or by a `.nzb`,
  `.torrent`, `.zip`, `.dlc`, `.ccf`, `.rsdf`, `.rdlinks` or `.crawljob` ending on the file name,
  the address or an observed `Content-Disposition`. Fetched again by rDownloader, a container
  would only be downloaded, not imported. A Newznab indexer's cart
  (NNTmux's `/getnzb/…`) answers only the signed-in session, and a one-time link is already spent
  by the time the extension hears of the download.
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
  browser session. The key sits in the feed address in plain text, and log masking does not
  recognise `r=`.

### Files from a site you allow

For a site you allow, its NZB, torrent, ZIP and link-container downloads go to rDownloader after
all — an indexer's cart, a one-time link, a download behind a session. The same consent lets the
extension answer [Click'n'Load](#clicknload-without-the-desktop-agent) on that site.

1. Open the popup **on that site** and press **Hand NZB, torrent, ZIP and container files (DLC)
   from <site> to rDownloader**. The browser asks for access to that one host and for `cookies` —
   Firefox also for sharing authentication information. This works in Chrome, Edge and Firefox.
2. From then on such a download from that site is taken by rDownloader. **Take over browser
   downloads** has to be on.

The same button in the popup — **Keep files from <site> in the browser again** — takes the consent
back, and the options page lists every allowed site under **Sites that hand files over**, each
with **Revoke**. Without a consent nothing changes: the file stays in the browser, as above.

rDownloader takes the file in one of two ways, and **never fetches it a second time**:

- **Firefox hands over the bytes it received.** The extension copies the response as it arrives and
  holds it back from the browser until rDownloader has it. Taken, the browser's empty download is
  removed; refused, the browser receives every byte and finishes the download as usual.
- **The address with that host's cookies** — in Chrome, and in Firefox when its copy breaks off.
  The extension hands over the cookies the browser would send to the download's address, with the
  address, the referrer and the user agent. rDownloader fetches the file **once**, sends the
  cookies only to that address's own scheme, host and port — a redirect elsewhere goes without
  them — and **keeps them nowhere**. The fetch goes through your global proxy and trusts your
  custom CA like every other check; a proxy that does not work stops it instead of fetching
  directly. The browser has usually fetched the file already, so an
  indexer counts this as a second download.
  The address, and every address a redirect leads to, may lie in your own network but never on
  this machine; such a hand-over is refused with `capture.fetch_address_refused`.

- **The file a page builds itself.** Some sites never serve a container from an address: the
  page assembles the DLC in the browser and saves it from a temporary in-page address. On a site
  you allowed, the extension catches that save, hands the file's content to rDownloader, and the
  browser's download window does not open. If rDownloader does not take it — the same rules as
  above: paired, **Take over browser downloads** on, a type your list lets through — the browser
  saves the file as usual, and the extension's console (in Firefox: `about:debugging` →
  **Inspect**) says why. This works in Chrome, Edge and Firefox, on an `https://` site and on a
  plain `http://` one alike.

**Known limit in Firefox:** Firefox may drop the copy of a response it turns into a download
(Mozilla bug 1787119). The address hand-over then takes its place.

rDownloader accepts an **NZB**, a **`.torrent`**, a **ZIP of NZBs**, as NNTmux's cart hands one
out — one import per NZB inside, and the whole ZIP refused if one NZB in it is broken — or a **link
container** (`.dlc`, `.ccf`, `.rsdf`, `.rdlinks`, `.crawljob`). An NZB lands as an import in the
[LinkGrabber](linkgrabber), a torrent as a LinkGrabber package, a container through the
LinkGrabber's [container import](linkgrabber#link-containers). A container only its
content type announced is handed over with the matching ending added. A DLC or CCF needs DLC
import switched on in the settings; otherwise the browser keeps it and the notice says why.
Anything else — a ZIP of photos, an expired session's login page — is refused and stays in the
browser without a notice; any other failure says why and leaves the browser its copy. The
browser's copy is removed only after rDownloader took the file. An NZB that also reaches a watched
folder on the browser's download folder is still one import.

### A download the page started with a `POST`

Repeating such a request needs its body, and **the extension does not read request bodies** — it
does not ask for that permission.

A `POST` the extension **observed** is kept by the browser, which finishes it, and the notification
says why.

**A default installation cannot tell a `POST` from a `GET`.** The browsers' download API does not
name the method, and the extension observes requests only for addresses it holds host access for —
normally none. Such a download is handed over as a `GET`, and a site that answers a `GET`
differently gets the wrong request. If a download from a form does not arrive, keep it in the
browser through the notification's action.

### "We saw nothing" and "we could not watch" are different answers

Where the extension *does* hold host access for the address but finds no matching request among
the last fifty it observed, the download is kept by the browser and says so: it may have been a
form request that must not be repeated as a `GET`.

## Click'n'Load without the desktop agent

A hoster page with a Click'n'Load button asks `http://127.0.0.1:9666/` whether a downloader
listens, and shows its button only if one answers. Without the [desktop agent](capture-agent) —
rDownloader on a NAS, a computer without the agent — nothing does. The extension answers in its
place:

- **Only on the sites you allowed** under [Files from a site you allow](#files-from-a-site-you-allow);
  every other page is left alone.
- **The agent first.** The extension checks the port whenever a page looks for it and once a
  minute. While anything answers there — the desktop agent or another Click'n'Load program — the
  extension answers nothing and hands nothing over.
- The page sees its button as usual. Its links go to the LinkGrabber with the package name and the
  first password, and a notification says how many arrived, or why rDownloader refused them. **The
  page's key (`jk`) is never run in the browser**: rDownloader reads or evaluates it in its own
  sandbox. The page hears *success* either way.
- **Accept Click'n'Load without the desktop agent** in the options switches it off; it is on by
  default and needs the pairing. A page that posts with a header of its own still needs the agent.

## Sending a local file

**Send file to rDownloader…** — in the popup, in a page's context menu and in the toolbar button's
own menu — opens a page of the extension with **Drop files here** and **or choose files…**. Drop
or choose one or several NZBs, torrents, ZIPs of NZBs and link containers (`.dlc`, `.ccf`,
`.rsdf`, `.rdlinks`, `.crawljob`); each goes to rDownloader like a file from an allowed site, and
the whole selection ends in one notice: how many went over, which were refused and why. A file of
another type is refused before it is sent and named in that notice. A sealed `.rdlinks` cannot be
opened this way, since the page asks for no passphrase; import it in the LinkGrabber. Nothing here
needs the desktop agent.

## Sharing a site's session

**Share session for this site with rDownloader**, in the page's context menu only, asks the browser
for the `cookies` permission together with a host permission for that one site — in Firefox, in
the same prompt, also for sharing authentication information — reads the cookies
the browser would send to the page you are looking at, and posts them to rDownloader.

The profile **arrives disabled** and has to be approved in the web interface. No cookie value is
ever shown in a notification or written to a log.

What is read is what the browser would send to that address, **including cookies a parent domain
set** (a login cookie is usually set on `.hoster.com` while you are on `www.hoster.com`).

By default the share also covers the site's subdomains, and the permission it asks for says so; a
share without them reads only the page's own cookies and asks for less.

## Handing a session to an account

The service cannot read your browser's cookies. So where a provider accepts a cookie session —
DDownload, KatFile and FileJoker — a provider account offers **Take over from browser** in
**Settings → Accounts**, and the request goes to the extension:

1. The account says it is waiting for the extension, and whether one has checked in recently.
   Without one, the session cannot arrive. **Withdraw request** takes it back.
2. The extension announces the request with a notification, and its popup lists it under
   **Requested sessions**, naming the site and the account.
3. **Hand over this session** is your consent. The browser then asks for the `cookies` permission
   and that one site — Firefox also for sharing authentication information; both are released
   again after the read. **Decline** tells rDownloader the
   session will not come.
4. The cookies arrive, are stored encrypted with the account, and **the account is checked at
   once**.

The site is always the one the provider's plugin declares — neither a page nor the popup can name
another. Only cookies of that host, or of a domain above it, are sent, and only to your paired
rDownloader; the service refuses the whole set if a single cookie lies outside the site or is set
for a public suffix such as `com`. A browser with no cookies for the site says so: sign in there
first. When the service refuses a handover, the popup names the reason. A request nobody answers
expires after **five minutes** and does not survive a restart.

## Routing intercepted downloads separately

Intercepted browser downloads count as **their own intake source** in the
[routing rules](storage-categories-and-rules), so they can be sent to a different
category from links you send through the context menu.

## What the extension sends

Everything the extension sends goes only to the rDownloader you paired it with — never to us or
anyone else — and only when you or a page you allowed hands something over:

- **Addresses** — the links, pages and selected links you send from the context menu, the popup
  or the clipboard, and the downloads it takes over, with the download's referrer and the
  browser's user agent.
- **Page content handed over** — text you select and send, whose links rDownloader extracts; on a
  site you allowed, a Click'n'Load request's fields: the encrypted links, the key, the package name
  and the archive passwords; NZB, torrent and container files from an allowed site or chosen
  under [Sending a local file](#sending-a-local-file).
- **Cookies of one site** — only for [a session share](#sharing-a-sites-session),
  [a session handover to an account](#handing-a-session-to-an-account) or a file hand-over from
  [a site you allowed](#files-from-a-site-you-allow), each after the browser's permission prompt
  for that site.

**In Firefox, no cookie leaves the browser without your consent to share authentication
information.** It is asked for in the same prompt as the site's cookies, checked again before
every cookie read, and given back together with the `cookies` permission. Declined or taken back —
in `about:addons` → *Permissions and data* — a session share and a handover end as refused, and a
file hand-over says its consent is incomplete. Chrome has no such category; there the permission
prompt for the site is the consent.

## Permissions

Granted on installation: `activeTab`, `contextMenus`, `storage`, `notifications`, `clipboardRead`,
`downloads`, `webRequest`, `alarms`, `scripting` — menu entries, settings, notices, the clipboard
action, pausing and observing a download, and polling for captchas after the browser has put the
extension to sleep.

Asked for only when you use the feature, and revocable at any time:

| Optional | Why |
| --- | --- |
| `cookies` | Sharing a site's session for **one** origin you pick, or handing a hoster session to an account for the one site its provider declares; never for all sites, and given back after a handover. Kept while a site is allowed to hand files over, which reads the cookies for one download address at a time. Firefox asks for the optional consent to share authentication information with it |
| Host permissions | Reaching a server the manifest does not already cover; per captcha, for one hoster origin, released again once answered — opening that page to answer a widget; and each site you allow to hand files over, until you revoke it |

Granted on installation as well: the host permissions `http://127.0.0.1:9666/*` and
`http://localhost:9666/*`, so the extension can ask whether something answers the Click'n'Load
port and see a page's requests to it. In Firefox the same two hosts without a port.

The Firefox build additionally carries `webRequestBlocking` and `webRequestFilterResponse`, which
copying a response and answering Click'n'Load take; neither reaches a site without the host grant
above. The Chrome build carries `declarativeNetRequestWithHostAccess`, which answers Click'n'Load
there — again only for an allowed site.

The manifest declares `http://*/*` and `https://*/*` as *optional* host permissions only so that a
single origin can be requested; neither is granted at install time, and every grant is for one
origin at a time.

**Reference in the repository:**
[`extension/README.md`](https://github.com/degoya/rDownloader/blob/main/extension/README.md)

## Related pages

- [Desktop capture agent](capture-agent)
- [The LinkGrabber](linkgrabber)
- [Storage, categories and rules](storage-categories-and-rules)
- [Security and privacy](security-and-privacy)
