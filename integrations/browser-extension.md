# Browser extension

The extension sends links, downloads and files from Chrome, Edge or Firefox to your rDownloader. It is all
you need on your computer when rDownloader runs elsewhere, for example on a NAS. If the
[desktop capture agent](capture-agent) can run on your computer, you can use both side by side.

It is also the only way to answer some captchas yourself, and the way to lend rDownloader a session your
browser is signed in with.

## Installing and pairing

> **Over plain `http://` the token can be read on the network.** For a server you reach over the internet, put a
> [reverse proxy with TLS](reverse-proxy) in front.

1. Install the extension from the store of your browser:
   [Chrome Web Store](https://chromewebstore.google.com/detail/rdownloader/nfdbhbkjnbdnaaekabaochlhgkaafnda),
   [Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/rdownloader/cedhajncmfngiehikgegfpcagbkddjoo)
   or [Firefox Add-ons](https://addons.mozilla.org/addon/rdownloader/).
2. In rDownloader, open **Settings → Clients & API → Browser** and press **Pair**. Tick **May download
   directly** first if hand-overs may start downloads without your review. Copy the token. It is shown only
   once.
3. Open the extension's options. Enter the address of rDownloader as **Server URL**, for example
   `http://nas.local:8710`, and paste the token as **Capture token**.
4. Press **Test connection**, then **Save**. The browser may ask for access to this address. Allow it.

**From now on, downloads you start in the browser go to rDownloader.** You can
[switch that off or limit it](#download-interception).

You need Firefox 156 or Chrome 153, or newer. The extension speaks German, English, French and Spanish.
Updates come through the store. A store may offer an older version for a while after a release. That is fine:
an older extension works with a newer rDownloader. Its version is shown in the popup.

To install it without a store, see [Installing without the store](#installing-without-the-store).

### May download directly

Without this right, everything you hand over waits in the LinkGrabber, and the notification says why. With
it, these go to the download list once they are checked:

- the **Download with rDownloader** entries of the context menu
- downloads taken over from the browser, if you also switch on **Download taken-over downloads straight
  away** in the options

The right belongs to the pairing. To add it later, pair the extension again with the box ticked.

## What it can do

**In the context menu** (right-click), there are two entries each for a link, the page and selected links:

| Entry | What happens |
| --- | --- |
| **Send link to rDownloader**, **Send this page to rDownloader**, **Send selected links to rDownloader** | The links wait in the LinkGrabber for your review |
| **Download with rDownloader**, **Download this page with rDownloader**, **Download selected links with rDownloader** | The links are checked and the online ones are queued. What needs a look stays in the [LinkGrabber](linkgrabber#queueing) |

The menu also holds [**Share session for this site with rDownloader**](#sharing-a-sites-session) and
[**Send file to rDownloader…**](#sending-a-local-file).

**In the popup** (click the toolbar icon) you can:

- send the current page. The package is named after the page title
- send every link from the clipboard
- send files from your computer
- switch **Take over browser downloads** on or off
- allow the current site to [hand its files over](#files-from-a-site-you-allow)
- answer waiting [captchas](#widget-captchas) and [session requests](#handing-a-session-to-an-account)

Every hand-over ends in one message that says whether it worked: in the popup for what you send from there,
otherwise as a browser notification with a badge on the icon. An open rDownloader tab and the desktop agent
do not repeat it. If a page lists several releases, the message tells you to
[choose them](linkgrabber#choose-before-fetching) in the LinkGrabber.

## Download interception

When you start a download in the browser, the extension hands it to rDownloader. It arrives in the
LinkGrabber, or in the download list with the [right to download directly](#may-download-directly).

Nothing is lost if this fails. The browser's download is only paused and is removed once rDownloader has
accepted it. Otherwise the browser goes on with it, or starts it again.

To keep one download in the browser, choose **Keep in browser** in the notification. To stop taking over
downloads altogether, switch off **Take over browser downloads** in the popup or the options.

Downloads that rDownloader or its web interface starts are never taken over.

### Which downloads are taken over

Choose under **Which downloads** in the options:

- **All downloads**: the default
- **Only these file types**: only the types you list. An empty list takes none
- **All except these file types**: everything but the types you list

Enter the endings under **File types**, separated by spaces or commas, for example `.mkv .iso`. `.dlc`, `dlc`
and `*.dlc` mean the same, and capitals do not matter. The list holds up to 64 entries. What is not a file
ending is named and ignored.

The type is read from the file name, the address, the name the site gives the file and the type the browser
reports.

### What stays in the browser

rDownloader gets the **address, not the file**, and fetches it again without your browser's cookies. Some
files can only be loaded by the browser itself. The extension leaves these alone, even if their type is on
your list:

- **NZB, torrent and ZIP files and link containers** (`.dlc`, `.ccf`, `.rsdf`, `.rdlinks`, `.crawljob`). The
  extension says nothing about it. To hand them over, [allow the site](#files-from-a-site-you-allow).
- **A download that a form started**, if the extension saw it. See
  [Downloads started by a form](#a-download-the-page-started-with-a-post).

If you do not want to allow a site, there are two other ways:

- Point a [watched folder](hotfolders) at the browser's download folder. It takes finished `.nzb`
  and `.torrent` files and ignores `.part` and `.crdownload`. **It does not take `.zip`**: unpack an indexer's ZIP
  into the folder, or add its NZBs in the [LinkGrabber](linkgrabber).
- For the cart of an indexer (a search engine for Usenet; the cart is the list of files you marked on the site), add
  the cart's **RSS feed** as a [subscription](subscriptions) of the kind **Feed or podcast**. The address is
  on the indexer's RSS page. **It contains your key (`r=…`) in plain text, and the masking of the logs does not
  recognise it.**

### Files from a site you allow

Allow a site if its NZB, torrent, ZIP or container files should go to rDownloader. This helps with an
indexer's cart, one-time links and downloads behind a sign-in. The same consent lets the extension answer
[Click'n'Load](#clicknload-without-the-desktop-agent) there.

1. Open the popup **on that site** and press **Hand NZB, torrent, ZIP and container files (DLC) from … to
   rDownloader**.
2. The browser asks for access to this one host and to its cookies. Allow it.
3. Leave **Take over browser downloads** switched on.

To take the consent back, press **Keep files from … in the browser again** in the popup, or **Revoke** under
**Sites that hand files over** in the options.

What arrives where:

| File | Where it goes |
| --- | --- |
| NZB | An import in the [LinkGrabber](linkgrabber#nzb-and-torrent-imports) |
| ZIP of NZBs | One import for each NZB. If one is broken, the whole ZIP is refused |
| `.torrent` | A package in the LinkGrabber |
| Link container | The [container import](linkgrabber#link-containers). DLC and CCF only if DLC import is switched on |

Anything else, such as a ZIP of photos or the sign-in page of an expired session, stays in the browser
without a message. For every other failure a message says why, and the browser keeps its copy. An NZB that a
watched folder also finds is imported only once.

How the file travels is under [How an allowed file is handed over](#how-an-allowed-file-is-handed-over).

## Widget captchas

Some captchas (reCAPTCHA, hCaptcha and Cloudflare Turnstile) work only on the hoster's own page. rDownloader
cannot show them. Either a solver service answers them, or you do, with this extension. The desktop agent
cannot do it.

1. The extension looks every 30 seconds for a waiting captcha. It shows a notification and a badge, and
   lists the captcha in the popup.
2. Press **Answer on the hoster's page**. The browser asks for access to that page, and a new tab opens.
3. Solve the captcha as usual. The answer goes to rDownloader, the tab closes and the access is given back.

**Wait for the notification.** Only it tells you whether the answer was accepted. A closing tab does not.

**Closing the tab without an answer declines the captcha, and the download fails at once.** **Decline** in
the popup does the same.

If **no captcha appears within 15 seconds**, your browser is probably signed in at the hoster already. The
sign-in in rDownloader then stops with a message. You have two ways out: use
[**Take over from browser**](#handing-a-session-to-an-account) at the account, or sign out of the hoster in
the browser and test the account again. The tab stays open, and closing it declines nothing.

The extension changes nothing on the page. **Your answer is never stored, logged or shown in a
notification**, neither in the extension nor on the server. The captcha window in rDownloader shows whether
an extension is connected.

## Click'n'Load without the desktop agent

Click'n'Load is a button on some sites that sends links straight to a download program. If no desktop agent
runs on your computer, the extension can answer it:

1. [Allow the site](#files-from-a-site-you-allow) in the popup.
2. Press the Click'n'Load button on the page. The links go to the LinkGrabber with the package name and the
   first password. A notification says how many arrived, or why rDownloader refused them.

This works **only on sites you allowed**. The page itself always reports success, so go by the notification.

If a page sends several packages in a row, you see the first result at once. About ten seconds after the last
package, one notification with the total number replaces it. Refused packages get a notification of their own,
with the reason.

The extension takes at most 30 packages a minute. Further ones are refused until the minute has passed.

A desktop agent or another Click'n'Load program on your computer comes first. While one is running, the
extension stays out of the way. It checks that whenever a page asks, and once a minute.

To switch this off, untick **Accept Click'n'Load without the desktop agent** in the options. It is on by
default and needs the pairing. A page that sends its request with a header of its own still needs the agent.

**The key a page sends along (`jk`) is never run in your browser.** rDownloader reads it in its own sandbox,
an isolated environment.

## Sending a local file

1. Choose **Send file to rDownloader…** in the popup, in a page's context menu or in the menu of the toolbar
   icon.
2. Drop your files on the page that opens, or press **or choose files…**.

You can send several NZBs, torrents, ZIPs of NZBs and link containers (`.dlc`, `.ccf`, `.rsdf`, `.rdlinks`,
`.crawljob`) at once. One message says how many went over, which were refused and why. Files of another type
are not sent.

A `.rdlinks` file with a passphrase does not work here, because the page cannot ask for it. Import it in the
LinkGrabber.

## Sharing a site's session

Share a session if rDownloader should fetch pages that only a signed-in visitor sees.

> **The cookies of a session are as good as your sign-in.** Share them only for sites you want rDownloader
> to use in your name.

1. Sign in at the site and open the page.
2. Right-click the page and choose **Share session for this site with rDownloader**. Allow the browser's
   request for this site and its cookies.
3. In rDownloader, open **Settings → Accounts → Site logins** and approve the session. **It is switched off
   until you do.**

The extension sends the cookies that the browser would send to this page. That includes cookies of the
domain above it, for example of `.hoster.com` while you are on `www.hoster.com`. The session also counts for
the site's subdomains, and the browser's request says so. No cookie value appears in a notification or a
log.

## Handing a session to an account

DDownload, KatFile and FileJoker accept a session from your browser instead of a password. rDownloader cannot
read your browser's cookies, so the extension passes them on when you ask for it.

1. Sign in at the hoster in your browser.
2. In rDownloader, open the account under **Settings → Accounts** and press **Take over from browser**. The
   page says whether an extension has checked in recently. **Without one, the session cannot arrive.**
3. The extension shows a notification. Open its popup. Under **Requested sessions** you see the site and the
   account. Press **Hand over this session** and allow the browser's request.
4. rDownloader stores the cookies encrypted with the account and checks the account at once.

**Decline** in the popup or **Withdraw request** in rDownloader ends the request. It also ends after five
minutes and when rDownloader restarts. If something is wrong, the popup names the reason, for example that
the browser has no cookies for this site.

What protects you:

- The site is set by the provider's plugin. Neither a page nor the popup can name another.
- Only cookies of this host, or of a domain above it, are sent, and only to your rDownloader.
- rDownloader refuses all of them if a single one belongs to another site or is set for a whole ending such
  as `com`.
- The browser's permission is given back after the cookies are read.

## Routing intercepted downloads separately

Downloads taken over from the browser count as their own source in the
[routing rules](storage-categories-and-rules). You can send them to another category than the links
from the context menu.

## What the extension sends

Everything goes **only to the rDownloader you paired it with**, never to us or anyone else. It is sent only
when you, or a page you allowed, hand something over:

- **Addresses**: links, pages and selected links you send, and downloads it takes over, with the page they
  came from (the referrer) and the browser's name and version (the user agent).
- **Content**: text you select and send, so that rDownloader finds the links in it. Also the files you send
  or an allowed site hands over, and the fields of a Click'n'Load request: encrypted links, key, package
  name and archive passwords.
- **Cookies of one site**: only for a [shared session](#sharing-a-sites-session), a
  [session for an account](#handing-a-session-to-an-account) or a file from an
  [allowed site](#files-from-a-site-you-allow). The browser asks you first, for each site.

### Credentials

**A download that is taken over never carries your sign-in data.** Cookies, `Authorization` and similar
headers are removed in the extension and once more on the server. At most 32 harmless headers per link are
kept, each up to 4,096 characters.

The one exception is a file from [a site you allowed](#files-from-a-site-you-allow). Its cookies are used for
one fetch and kept nowhere.

### Consent in Firefox

When you install the add-on, Firefox shows what it may send: *browsing activity*, *website activity* and
*website content*. *Authentication information* is optional. Firefox asks for it together with the first
site's cookies.

**Without this consent, no cookie leaves Firefox.** It is checked again before every read and given back
together with the `cookies` permission. You can take it back under `about:addons` → *Permissions and data*.
Sharing or handing over a session then ends as refused, and a file from an allowed site reports that its
consent is incomplete.

Chrome and Edge have no such setting. There, the request for the site is the consent.

## Permissions

Granted when you install the extension:

| Permission | What it is for |
| --- | --- |
| `contextMenus`, `activeTab`, `scripting` | The menu entries and the page you are on |
| `storage`, `notifications` | Settings and messages |
| `clipboardRead` | Sending links from the clipboard |
| `downloads`, `webRequest` | Pausing and observing a download |
| `alarms` | Looking for captchas after the browser has put the extension to sleep |
| `http://127.0.0.1:8710/*`, `http://localhost:8710/*` | An rDownloader on this computer |
| `http://127.0.0.1:9666/*`, `http://localhost:9666/*` | Noticing Click'n'Load requests and whether another program answers them |
| `webRequestBlocking`, `webRequestFilterResponse` (Firefox only) | Copying a file from an allowed site and answering Click'n'Load |
| `declarativeNetRequestWithHostAccess` (Chrome and Edge) | Answering Click'n'Load on an allowed site |

Asked for only when you use the feature. You can take them back at any time:

| Permission | What it is for |
| --- | --- |
| `cookies` | Sharing or handing over the session of one site, never of all sites. Kept as long as a site may hand files over |
| Access to your server | Asked when you press **Save**, for every address except the two above, also for `localhost` on another port |
| Access to a hoster's page | Answering one captcha. Given back afterwards |
| Access to a site you allow | Taking its files, until you revoke it |

Firefox does not know ports in these permissions. It lists `127.0.0.1` and `localhost` without a port and
asks for your server without one. The extension checks the port itself for each request.

If you decline the request for your server, nothing is saved, and a message says so. An address that the
browser cannot read, such as `::1` without square brackets, is named as invalid.

## Details

### Installing without the store

Each release has `rdownloader-chrome.zip` and `rdownloader-firefox.zip`. If you build the extension yourself
with `scripts/build-extension.sh`, the files are in `artifacts/browser-extensions/`.

- **Chrome and Edge:** unzip the file, open `chrome://extensions`, switch on developer mode and choose *Load
  unpacked*.
- **Firefox:** open `about:debugging#/runtime/this-firefox` and load the manifest. **This lasts only until
  Firefox restarts**, because Firefox keeps only add-ons that Mozilla has signed.

### Supported browsers

**Firefox 156 and Chrome 153, and nothing below.** An older browser refuses to install the extension. How it
is tested is in the [support matrix](support-matrix#browser-extension-and-web-interface).

### How an allowed file is handed over

rDownloader takes a file from an allowed site in one of three ways:

- **Firefox passes on what it received.** The extension copies the file while it arrives and holds it back
  from the browser. If rDownloader takes it, the browser's empty download is removed. If not, the browser
  gets every byte and finishes as usual. Firefox sometimes drops this copy (Mozilla bug 1787119). Then the
  second way is used.
- **rDownloader fetches the address with the site's cookies.** This is the way in Chrome and Edge. It
  happens **once**. An indexer may count it as a second download, because the browser has usually fetched the
  file already.
- **The page builds the file itself.** Some sites put a container together in the browser and save it from
  there. The extension catches this, and the browser's save window does not open. It works on `https://` and
  `http://` sites. If rDownloader does not take the file, the browser saves it as usual, and the extension's
  console says why (in Firefox: `about:debugging` → **Inspect**).

When rDownloader fetches the address:

- It gets the cookies the browser would send there, the referrer and the user agent. **The cookies go only to
  the same scheme, host and port.** A redirect elsewhere gets none. They are kept nowhere.
- It uses your global proxy profile and your own CA certificates. If that proxy does not work, the fetch stops. It
  never goes around the proxy. Without a global proxy profile it uses no proxy. The variables `HTTP_PROXY`,
  `HTTPS_PROXY` and `NO_PROXY` do not count, as for a download.
- The address and every redirect may lead into your own network, but never to the machine rDownloader runs
  on. Such a hand-over is refused with `capture.fetch_address_refused`.

### How files are recognised

The extension knows NZB, torrent, ZIP and container files by one of these:

- the ending of the file name, of the address or of the name the site gives the file
  (`Content-Disposition`): `.nzb`, `.torrent`, `.zip`, `.dlc`, `.ccf`, `.rsdf`, `.rdlinks`, `.crawljob`
- the type the browser reports: `application/x-nzb`, `application/x-bittorrent`, `application/zip`,
  `application/x-zip-compressed`, `application/dlc`, `application/x-dlc`, `application/x-ccf`,
  `application/x-rsdf`

A container that only its type gives away is handed over with the matching ending added.

A file may have up to 64 MiB, one that a page builds itself up to 16 MiB.

### A download the page started with a `POST`

Some sites start a download by sending a form (a `POST` request). To repeat it, rDownloader would need the
content of the form, and the extension does not read it.

- If the extension **saw** the form request, the browser keeps the download, and the notification says why.
- **Usually it cannot see it.** The browser does not tell how a download was started, and the extension only
  observes sites it has access to, normally none. The download is then handed over as a plain address, and
  the site may answer with something else.

If a download from a form does not arrive, choose **Keep in browser** in the notification.

<a id="we-saw-nothing-and-we-could-not-watch-are-different-answers"></a>
If the extension has access to a site but finds no matching request among the last fifty, it also leaves the
download to the browser and tells you.

### Unreachable or too old

*Unreachable* means that rDownloader does not answer. *Too old* means that it answered but does not know the
way this extension hands things over. Update rDownloader in that case.

## Related pages

- [Desktop capture agent](capture-agent)
- [The LinkGrabber](linkgrabber)
- [Hosters and accounts](hosters-and-accounts)
- [Accounts, sessions and permissions](accounts-sessions-and-permissions)
- [Reverse proxy](reverse-proxy)
