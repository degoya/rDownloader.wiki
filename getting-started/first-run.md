# First run

The first time you open <http://127.0.0.1:8710/>, the **Setup assistant** starts. It has six steps. Only two of
them are required: a password and a folder for your downloads.

## The short way

1. **Password:** enter a password with at least 10 characters.
2. **Client:** click **Skip**.
3. **Storage:** add the folder your downloads go to and click **Continue**.
4. **API & MCP** (for scripts and AI assistants): click **Skip**.
5. **Your services:** tick the services you use and click **Continue**, or click **Skip**.
6. **Accounts:** add an account if you have one. Then click **Finish**, or **Finish & take the tour** for a short
   tour of the interface.

<a id="finishing"></a>

You can now [add your first download](first-download). Everything you skipped is also in the **Settings**. To run
the assistant or the tour again, use **Setup assistant** and **App tour** at the top of **Settings → System**.

## The two required steps

### Step 1 — Password

![Setup assistant, its first step: setting the administrator password, with the steps Password, Client, Storage, API & MCP, Your services and Accounts across the top](images/screenshots/01-setup-wizard-password.png)

The password protects the web interface and everything else that can control rDownloader from outside. It needs
**at least 10 characters**.

The same step has a field **Time zone**. It already shows the one of your browser. The bandwidth schedule and quiet hours run in
it. You can change it here, or later under **Settings → Bandwidth**.

There is one administrator account and no other users. Scripts and AI assistants get their own keys instead, the
[API tokens](accounts-sessions-and-permissions).

Later, you find these under **Settings → Security → Sign-in**:

- a new password, a second factor and passkeys. See
  [Accounts, sessions and permissions](accounts-sessions-and-permissions).
- **Disable admin login**, for a computer that only you use. Anyone who opens rDownloader **on this computer** then
  gets in without a password. Every other computer still has to sign in, and so does everyone who comes through a
  reverse proxy or a Docker port. In a container the sign-in is therefore always required.

### Step 3 — Storage

![Setup assistant, the Storage step: in one card the form for a new storage root — name, absolute path, minimum free space with Global default as its placeholder, default root — beside the still empty list of storage roots](images/screenshots/03-setup-wizard-storage.png)

> **In a container, choose a folder that is mounted as a volume.** Files in any other folder are lost when the
> container is recreated. rDownloader marks such a folder.

A **storage root** is the folder that rDownloader writes downloads to. Enter the full path, for example
`D:\Downloads` or `/home/you/Downloads`. If the folder does not exist, rDownloader creates it.

With the first storage root you also get a category named **Downloads**, so every download has a place to go.

More folders, limits for free space, categories and rules are under **Settings → Storage & rules**. See
[Storage, categories and rules](storage-categories-and-rules).

## The optional steps

### Step 2 — Client

![Setup assistant, the Client step: the steps Password, Client, Storage, API & MCP, Your services and Accounts across the top, a notice that no browser extension has reported in yet, the pairing steps, and the form for pairing a native capture agent beside the still empty list of paired connections](images/screenshots/02-setup-wizard-pairing.png)

Two helpers can send links to rDownloader for you: the [browser extension](browser-extension) and
the [desktop capture agent](capture-agent). Without them you paste links by hand.

To connect the browser extension:

1. Install the extension. Use the browser in which you are signed in to your hoster.
2. Click **Pair** and copy the token. **It is shown only once.**
3. Enter the address of your rDownloader and the token in the options of the extension.
4. Click **Test connection**, then **Save**. The assistant shows *Browser extension connected*.

For the capture agent, create a token here as well. Enter it on the agent's
[link page](capture-agent#capture-agent-on-another-computer).

**Some accounts need the extension.** Hosters such as DDownload can take over the sign-in from your browser, and
only the extension can pass it on. Without it you can use a user name and password or an API key.

A token of this kind can send links to the LinkGrabber and read a few events. It cannot read download paths, change
the settings of rDownloader or use the MCP server. More rights are separate boxes that you tick yourself. See
[Pairing](capture-agent#pairing).

You can do this later under **Settings → Clients & API**, on the tabs *Desktop* and *Browser*.

### Step 4 — API & MCP

This step is for scripts and AI assistants that should control rDownloader. It creates an API token and shows the
command that connects an assistant. **The token is shown only once.** If you lose it, revoke it and create a new
one.

How to connect an assistant is on [MCP server](mcp-server).

### Step 5 — Your services

Support for each hoster, cloud drive or notification service is a **plugin**, a small add-on. Here you choose which
services you want.

1. Find your services by category or by name, and tick them. A service brings everything that belongs to it.
2. Untick what you do not need. A line below the list counts what is installed and removed.
3. Click **Continue**. **Skip** changes nothing.

Good to know:

- Services that need **no account** are already installed, so many links work straight away.
- A service marked **Needs an account or destination** does nothing until you add its account in the next step or
  its destination in the settings.
- Before something is removed, rDownloader asks *Remove services?* **Cancel** changes nothing. A service that an
  unfinished download still uses stays installed.
- A removed service stops at the next start and does not come back by itself.
- Some plugins run only after a restart. The next step tells you if so. You can add the accounts anyway.

You find everything later under **Settings → Plugins**: what you have on *Installed*, and the rest on *Catalogue*,
including plugins that a new release brings. Where the plugins come from is on
[Installing and trust](installing-and-trust#where-plugins-come-from). What there is to choose from is on
[Bundled plugins](bundled-plugins).

### Step 6 — Accounts

The step has two tabs:

- **Hoster accounts** are your logins at hosters and multihosters. They make downloads faster and avoid captchas.
  Many hosters also work without an account. See [Hosters and accounts](hosters-and-accounts).
- **Usenet** is for your Usenet servers. You need at least one to download NZB files. See
  [Usenet and NZB](usenet).

Your passwords are stored encrypted. If you chose no service with an account, **Choose services** leads you back. If
an account needs the browser extension, you can pair it from here.

**Coming from another program?** A hint above the tabs offers three imports. You see a preview and choose what is
taken over:

- [accounts](hosters-and-accounts#taking-accounts-over-from-another-download-manager) from another download
  manager
- [Usenet servers](usenet#taking-servers-over-from-sabnzbd-or-nzbget) from SABnzbd or NZBGet
- [categories](storage-categories-and-rules#taking-categories-over-from-sabnzbd-or-nzbget) from SABnzbd or
  NZBGet

You can close the hint. It is there again when you run the assistant again, and the imports are in the settings too.

## What to check next

**Can other computers reach your rDownloader?** Then read
[Security and privacy](security-and-privacy) and [Reverse proxy](reverse-proxy) first.

The tab **Settings → System → Status** shows whether the setup is complete: the sign-in, a storage root, a category
and the finished assistant. It also warns about a folder in a container that is not mounted.

After that, you may want to:

- [add your first download](first-download)
- choose the language and theme with the gear at the foot of the sidebar
- switch off what you do not use, for example BitTorrent or Usenet, under **Settings → Services**
- pair the [browser extension](browser-extension) to solve reCAPTCHA, hCaptcha and Turnstile
  yourself. There is no other way, except for a paid solver service. See
  [Hosters and accounts](hosters-and-accounts).
- switch on [site rules](site-rules), which read release pages. Thirteen come with rDownloader, all switched
  off.

## Related pages

- [Installation](installation)
- [Your first download](first-download)
- [The interface](the-interface)
- [Accounts, sessions and permissions](accounts-sessions-and-permissions)
