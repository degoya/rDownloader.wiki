# Hosters and accounts

A **hoster** is a site that stores files, such as DDownload or Rapidgator. A **multihoster** is a service that
downloads from many hosters with one account, such as Premiumize.me or AllDebrid.

**For most hosters you do not need an account.** Then there is a waiting time and often a captcha, as on the
hoster's own page. A paid account is faster and lets you download several files at once. Multihosters and cloud
drives always need an account.

You add accounts under **Settings → Accounts**. What applies to a single provider is in the
[Hosters reference](hosters-reference).

## Adding an account

![Settings → Accounts on its Accounts tab, beside Site logins: the form for a new account with provider, display name, username, connection route, API key and cookie session, beside the account list, each account on a single line with its switch, name, key icon, up and down to set the order, Test, edit and delete, and under the name what only some accounts have — Take over from browser, Connect — and Supported hosters](images/screenshots/34-settings-accounts.png)

1. Open **Settings → Accounts**.
2. Under **New account**, choose the **Provider** and enter a **Display name**.
3. If there is a **Sign-in method**, choose one. The [table of providers](hosters-reference#all-providers) shows what
   each provider needs.
4. Enter your password or API key. An API key is a long code from the settings page of your provider. Everything is
   stored encrypted.
5. Click **Create account**. rDownloader checks the account at once. The result appears on its row.

If the provider you want is missing from the list, install its plugin under **Settings → Plugins → Catalogue**.

**Connection route** is optional. It sends the traffic of this account through a
[proxy](security-and-privacy#proxy-profiles) that you set up under **Settings → Network**.

### The list of accounts

Each row has a switch to turn the account off, the arrows **Move up** and **Move down**, and icons for **Test**, edit
and delete. If the provider reports them, you also see the status, the remaining traffic and the traffic used.
**Supported hosters** on a multihoster's row lists what it can download from.

When you edit an account, leave the password or key empty to keep the stored one. If you choose another **Provider**, enter it
again, because the stored one belongs to the previous provider.

Deleting an account also deletes its stored password or key. This is refused while unfinished downloads use the
account.

<a id="providers-you-sign-in-to-with-a-code"></a>
### Signing in with a code or in the browser

For some providers you do not enter a password. You sign in once at the provider, and rDownloader renews the sign-in
by itself.

- **Real-Debrid**: choose **Connect with a code** and create the account. Its row shows an address and a code. Open the
  address, sign in to Real-Debrid and confirm the code. You can close the page while it waits. If the code has expired,
  click **Connect** for a new one.
- **Premiumize.me**: create the account without an API key and click **Connect** on its row. Confirm the code in the same
  way. **Connect** is there as long as no key is stored. You can also enter the API key yourself.
- **Google Drive, OneDrive, SharePoint, Dropbox, Box, pCloud and Put.io**: you first register an application of your own
  at the provider. See [Cloud drives](hosters-reference#cloud-drives).

**Before you confirm anything, look at the address bar of the browser.** The page must belong to your provider.

### Taking a session over from the browser

DDownload, KatFile and FileJoker can use the sign-in of your browser. This also helps if a sign-in fails because of a
captcha.

> **Cookies give access to your account at the hoster.** Use only the cookies of this hoster, and never pass them on.

1. Install and pair the [browser extension](browser-extension).
2. Sign in to the hoster in that browser.
3. Click **Take over from browser** on the row of the account in rDownloader.
4. Open the extension in the browser and choose
   [**Hand over this session**](browser-extension#handing-a-session-to-an-account).

Only the cookies of this hoster are sent. They are stored encrypted, and the account is checked at once. You can also
paste cookies into **Cookie session** by hand. Cookies that belong to a whole ending such as `com` are refused. See
[Where a cookie may go](security-and-privacy#where-a-cookie-may-go).

If rDownloader has not heard from an extension recently, it warns you and offers **Pair the browser extension**.

### Taking accounts over from another download manager

**Import accounts…** reads the encrypted account file of JDownloader 2, a backup of it (`.jd2backup`) or its folder. The
file is only read, and nothing changes there. The preview never shows a password.

1. Click **Choose a file** or **Choose a folder**.
2. Tick the accounts you want. An account that is already here is not added twice.
3. Click **Take over**.

Accounts of Turbobit, HitFile, MEGA, DDownload, Premiumize.me, Nitroflare, KatFile and FileJoker show *needs a new
sign-in*. Add them by hand. The [setup assistant](first-run#step-6--accounts) offers the same import.

<a id="what-a-green-test-means"></a>
### What the account test tells you

**Test** really signs in or uses the stored session. Green means it works. These notes can appear beside it:

| Note | Meaning |
| --- | --- |
| *premium status not confirmed*, *the subscription was not checked* | You are signed in, but the provider did not say whether the account is paid |
| *cookie session not confirmed* | The API key works. Whether the cookies still do, could not be seen |
| The session has expired | The message says what to replace: the API key or the browser session |

More in the [reference](hosters-reference#the-account-test-in-detail).

<a id="how-a-link-finds-its-provider"></a>
## Which account a link goes to

If several accounts can download a file, rDownloader chooses in this order each time the file starts:

1. your account at the hoster itself
2. your multihoster accounts, from the top of the accounts list to the bottom. Change the order with **Move up** and
   **Move down**

If you want another order for one hoster, use the card **Order per hoster** on the same page. It needs at least two
active accounts that cover the hoster. Choose the hoster, click **Add row** and arrange the accounts. This is saved at
once.

An account you chose by hand for a download stays with it.

**If a multihoster is at its limit for a hoster**, the next account takes over at once. If every account is at its limit,
the file waits, and its row says until when. The exact rules are in the
[reference](hosters-reference#when-an-account-is-at-its-limit).

The [online check](linkgrabber#the-online-check) uses the same order.

## Downloading without an account

You do not have to set anything up. rDownloader waits as long as the hoster asks for and then downloads. If the hoster
wants a [captcha](#captchas), you or a paid service solve it. Nothing is bypassed.

- **One free download at a time per hoster.** Hosters allow only one for each internet address (IP address).
- **If the hoster blocks your address**, all free downloads from it wait until the block ends. If it names no time,
  rDownloader waits 15 minutes. Downloads with an account go on.
- **A web page is never saved as your file.** If the hoster sends one, the download fails and shows what the hoster
  wrote.

After a restart, a waiting captcha is asked again.

### Reconnect

If free downloads wait because of an address limit, a new internet address helps. rDownloader can run **a script you
write** that asks your router for one. It is off by default.

1. Put the script into the [scripts folder](post-processing#running-your-own-script).
2. Open **Settings → Network → Reconnect** and choose it under **Script**.
3. Switch on **Reconnect when downloads are stuck**. **Reconnect now** tries it.

It runs only while free downloads really wait for such a limit, and only when nothing else is downloading. **With
*Interrupt running transfers*, running downloads are paused for it** and go on afterwards.

To see whether the address has changed, rDownloader asks a service on the internet. That is the only part of this that
contacts anybody else. You can choose which one under **Address checks**. More in the
[reference](hosters-reference#reconnect-in-detail).

## Captchas

Some hosters want to know that you are a person. There are two ways to answer:

<a id="image-captchas"></a>
<a id="click-captchas"></a>
<a id="widget-captchas"></a>
- **You do it yourself.** Pictures appear in rDownloader: type the characters or click the right spot. Captchas such as
  reCAPTCHA, hCaptcha and Cloudflare Turnstile only work on the hoster's own page. For these you need the
  [browser extension](browser-extension). It tells you that a captcha waits and opens the page with one
  click.
- <a id="configuring-a-solver"></a>**A paid service does it.** Set it up
  under **Settings → Captcha & solver**. Check yourself whether the hoster's terms
  allow this. The service then answers instead of you. Without one, nothing is bought.

![Settings → Captcha & solver: the solver service, its API endpoint, whether plain http is allowed, its API key, whether to ask for image captchas, and the answer timeout](images/screenshots/35-settings-captcha.png)

A captcha waits 180 seconds for your answer. You can set 15 to 600 seconds. **Decline** lets the download fail.

All kinds of captchas and the setup of a service are in the [reference](hosters-reference#captchas-in-detail).

## When a provider is busy

If a provider says that there were too many requests, rDownloader waits before it asks again, usually 60 seconds. This
does not use up a [retry](download-queue#retries). You do not have to do anything. The waiting times are in the
[reference](hosters-reference#waiting-times-of-the-providers).

## The bundled providers

rDownloader brings plugins for

- **hosters**: DDownload, Rapidgator, Nitroflare, KatFile, 1fichier, Keep2Share, FileJoker, MediaFire, MEGA, Pixeldrain,
  KrakenFiles, Turbobit and HitFile. All of them work without an account
- **140 smaller hosters** that use the same software, XFileSharing. They work without an account only
- **multihosters**: Premiumize.me, AllDebrid, Debrid-Link, LinkSnappy, Real-Debrid, Offcloud, Premium.to and TorBox
- **cloud drives**: Google Drive, OneDrive, SharePoint, Dropbox, Box, pCloud, Put.io and Seedr

Which sign-in each one needs is in the [table of all providers](hosters-reference#all-providers).

<a id="mega"></a>
<a id="pixeldrain"></a>
<a id="filejoker-katfile-ddownload-and-xfilesharing-sites"></a>
<a id="box-pcloud-and-putio"></a>
<a id="torbox-offcloud-and-seedr"></a>
<a id="premiumto"></a>
<a id="ddownload-specifically"></a>
<a id="real-debrid"></a>
<a id="turbobit-and-hitfile"></a>
<a id="mediafire-and-krakenfiles"></a>
<a id="the-generic-xfilesharing-resolver"></a>
What is special about a single provider:
[DDownload](hosters-reference#ddownload),
[FileJoker and KatFile](hosters-reference#filejoker-katfile-ddownload-and-xfilesharing-sites),
[Box, pCloud, Put.io and other cloud drives](hosters-reference#cloud-drives),
[KrakenFiles and MediaFire](hosters-reference#krakenfiles-and-mediafire),
[MEGA](hosters-reference#mega),
[Offcloud, Seedr and TorBox](hosters-reference#offcloud-seedr-and-torbox),
[Pixeldrain](hosters-reference#pixeldrain),
[Premium.to](hosters-reference#premiumto),
[Real-Debrid](hosters-reference#real-debrid),
[Turbobit and HitFile](hosters-reference#turbobit-and-hitfile),
[XFileSharing sites](hosters-reference#xfilesharing-sites).

<a id="where-a-hoster-deliberately-has-no-resolver"></a>
Some services are [not supported on purpose](hosters-reference#services-without-support).

Folder links work too. They bring all files of the folder into the LinkGrabber.

<a id="work-that-runs-at-a-provider"></a>
Some providers can also fetch a torrent or an NZB for you. See [Remote jobs](remote-jobs).

## Related pages

- [Hosters reference](hosters-reference)
- [The LinkGrabber](linkgrabber)
- [The download queue](download-queue)
- [Remote jobs](remote-jobs)
- [Bundled plugins](bundled-plugins)
- [Security and privacy](security-and-privacy)
