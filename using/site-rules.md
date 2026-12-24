# Site rules

A site rule teaches rDownloader to read a web page with download links. You paste the address of the page, and
you get a package with the right name and only the download links. If the page lists several releases, you get
one package for each.

You find them under **Settings → Site rules**. **All rules are switched off at first**, so rDownloader opens no
page without your wish.

## Use a rule

1. Open **Settings → Site rules** and switch on the rule for your site. The switch of its group must be on
   too.
2. Paste the address of a page into the [LinkGrabber](linkgrabber).
3. Some rules show you a list first. Tick what you want and click **Fetch links**. See [Choose before
   fetching](linkgrabber#choose-before-fetching).

The switches apply from the next link you paste. You need no restart.

To try a rule, open it with the pencil. Its **Probe address** is a real page that you can paste.

![Settings → Site rules: the Write a rule form on the left; on the right the rule list with Export, Import and a menu, its rules grouped by project — Internet Archive, Blender and Linux — each group with its count and switch, each rule switched off, with its host, description, Duplicate, edit and delete](images/screenshots/36-settings-siterules.png)

## The rules that come with rDownloader

There are thirteen. The project publishes no others. You can import rules for other sites or [write your
own](writing-site-rules).

| Group | Rule | What it reads |
| --- | --- | --- |
| **Linux** | **Debian installation images** | An image folder on `cdimage.debian.org`. The package is named after the network installer |
| **Linux** | **Ubuntu release images** | A release folder on `releases.ubuntu.com`, such as `24.04/` or `noble/`. The package is named after the page title |
| **Linux** | **Fedora release images** | The image folder of one release on the kernel.org mirror |
| **Linux** | **Arch Linux installation image** | The ISO folder on Arch's own mirror, `latest/` or one with a date |
| **Linux** | **Linux Mint release images** | A version folder on `pub.linuxmint.io`, such as `22.3/` |
| **Blender** | **Blender releases** | A folder on `download.blender.org/release/`. You choose version, platform and format |
| **Blender** | **Blender open movies** | A film folder on `download.blender.org/demo/movies/`, such as Sintel. You choose resolution and format |
| **Free software** | **LibreOffice downloads** | A platform folder of a stable release, such as `win/x86_64/`. You choose the files |
| **Free software** | **VLC media player downloads** | A platform folder on VideoLAN's server, such as `win64/`. You choose the files |
| **Internet Archive** | **Internet Archive items** | An item page, `archive.org/details/<item>`, with all uploaded files |
| **Paste services** | **Pastebin pastes** | A public paste on `pastebin.com`, with every address in it |
| **Paste services** | **Rentry pages** | A public page on `rentry.co` or `rentry.org`, with every address in it |
| **Paste services** | **sourcehut pastes** | A public paste on `paste.sr.ht`, with every address in its files |

The four rules with *You choose* show you a list first. The others fetch everything. Each rule explains in its
description how it works.

## The rule list

The rules are sorted into groups. A rule works only if its own switch **and** the switch of its group are on.
Otherwise you see *The group is switched off, so this rule is not consulted*. Besides the groups above there
are names for **Boards**, **Adult**, **E-books** and **Graphics**. You can also make up your own.

Every rule belongs to you, wherever it came from. You can change, copy, export and remove it:

- **Duplicate** makes a copy that is switched off and opens it. Use this to try a change without losing a
  working rule. The copy gets a new identifier, such as `<id>-copy`.
- The pencil opens the rule for editing.
- The red bin removes the rule after a question. Export it first if you want to keep it.

A small icon shows where the rule came from:

| Icon | Origin |
| --- | --- |
| Light bulb | *Bundled*: came with rDownloader |
| File with arrow | *Imported* from a file |
| Pencil | *Written here*: created or changed in the editor |
| Robot | *Through MCP*: written or changed by an AI assistant |
| Question mark | *Origin unknown*: older than this information |

The origin changes only when you change the rule itself, not when you switch it on or off.

A rule can also know the old addresses of a site. A bookmark to an old address then still works.

### What the check found

`rdownloader doctor site-rules` tests every rule that is switched on. It runs only when you start it. See
[Diagnostics and maintenance](diagnostics-and-maintenance#doctor-site-rules). Afterwards each
tested rule has a badge. Point at it for the reason.

| Badge | What it means |
| --- | --- |
| *Working* | The rule found links |
| *Changed* | The page is there, but nothing was found. The site has probably changed, or a limit was reached |
| *Blocked* | The site refused, for example with a captcha that nobody solved |
| *Dead* | Nobody answered, or the page is gone |

A dead rule is skipped from the next start on, but not deleted. It comes back when a later check finds the
site again.

## Exporting rules

1. Tick the rules you want to pass on. Tick none to export all.
2. Click **Export**. With ticks, the button shows the number of rules.

You get a file `rdownloader-site-rules-<date>.json`. Another installation can import it as it is. The file also
says which rules are switched on.

## Importing rules

> **Rules from a file can arrive switched on.** They then read pages on the sites they name as soon as you
> paste a matching address. Rules are not signed. If you do not know the sender well, look at the sites in the
> preview first. A rule can never reach an address in your own network.

1. Click **Import** and choose the file. Nothing is saved yet.
2. Look through the list. It shows the name and sites of each rule, whether it arrives *Switched on* or
   *Switched off*, and its status.
3. If a rule would replace one of yours, tick its box to allow that. Without the tick, yours stays.
4. Click **Import**. A message counts the new, replaced and refused rules.

| Status | What it means |
| --- | --- |
| *New* | You do not have this rule. It is added |
| *Replaces one you have* | You have a rule with this identifier, but it is different or switched differently |
| *Already here* | You have exactly this rule |
| *Refused* | The rule is broken, or its identifier appears twice in the file. The others are imported |

A file of another kind is refused with *That file is not a rule export*.

## Deleting all rules and restoring the bundled ones

> **Delete all removes every rule**, also those you wrote or imported. Export them first.

- **Delete all** is in the menu **More actions** above the list. It asks first and tells you the number of
  rules. The results of the check go too, the group switches stay. The audit log records it.
- **Restore bundled rules** in the same menu brings back the thirteen rules, switched off. Rules you still have
  stay as they are, also changed ones.

Bundled rules that you deleted never come back by themselves.

## Writing a rule

<a id="a-page-with-several-releases"></a>
<a id="choose-first-then-fetch"></a>
<a id="what-a-rule-can-and-cannot-do"></a>

You can write rules for other sites in the form beside the list. How that works, and what a rule can and cannot
do, is on [Writing site rules](writing-site-rules).

## Related pages

- [Writing site rules](writing-site-rules)
- [The LinkGrabber](linkgrabber)
- [Subscriptions](subscriptions#release-pages), to watch a page for new releases
- [MCP server](mcp-server)
- [Diagnostics and maintenance](diagnostics-and-maintenance#doctor-site-rules)
- [Backup and restore](backup-and-restore)
