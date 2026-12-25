# Writing site rules

This page is for people who want to teach rDownloader a new site. To switch on, import or export finished
rules, see [Site rules](site-rules).

A rule says which sites it is for, how to read a page there and how to name the package. It is only data, not
a program. You should know regular expressions, which are search patterns for text, and be able to read the
source text of a web page.

## Your first rule

The easiest start is a rule that works: click **Duplicate** on a bundled one, for example **Debian
installation images**, and change it. Its description explains the steps.

To start from nothing:

1. Open **Settings → Site rules**. The form is **Write a rule**.
2. Fill in **Identifier**, **Name**, **Group**, one entry under **Hosts** and a **Probe address**.
3. Click **Add step** and choose *Fetch a page*. Leave the address empty: the rule then fetches the page you
   pasted and puts its text into the variable `page`.
4. Add the step *Apply a pattern*. Read from `page`, enter a pattern that finds the links, tick **Take every
   match** and write into `links`. Put the part you want in parentheses, for example `href="(.+?)"`. Without
   parentheses you get everything the pattern matches.
5. Choose where the **Package name** comes from.
6. Click **Run the rule** under **Trial run** and check the result. Nothing is saved by this.
7. Click **Create rule**.

A variable is a named place for text. **The links of a rule are what is in `links` at the end.**

## The fields

| Field | What to enter |
| --- | --- |
| **Identifier** | Lowercase letters, digits and hyphens. It must be unique and cannot be changed later |
| **Name** and **Description** | Shown in the list |
| **Group** | An existing group or a new one. A new name has lowercase letters, digits and hyphens: *Link Protector* becomes `link-protector` |
| **Revision** | Raise it when you change the rule |
| **Hosts** | One per line. `*.example.org` stands for everything below it. The first entry must be a full host |
| **Path patterns** | One regular expression per line. Empty means every page of the site |
| **Former hosts** | Old addresses of the site. They are changed to the first host |
| **Probe address** | A real page for the rule. The check and the trial run use it |
| **Package name** | From the page title, a pattern or a variable |
| **The links are copies of one file** | Tick this if the page offers one file at several hosters |
| **Consult this rule right away** | Whether the rule is switched on when you save it |

## The steps

Steps run from top to bottom. You can move them up and down. There are seven kinds:

| Step | What it does |
| --- | --- |
| *Fetch a page* | Loads a page. `${name}` in the address inserts a variable |
| *Fetch JSON* | Loads data from an interface of the site |
| *Apply a pattern* | Finds text with a regular expression |
| *Decode a value* | Decodes Base64, hexadecimal, ROT13, percent encoding or JavaScript text |
| *Submit a form* | Sends form fields. **Send the fields as JSON** sends them as data instead |
| *Follow a redirect* | Finds out where an address leads |
| *Answer a captcha* | Has a captcha solved by you or your [solver service](hosters-and-accounts#captchas) |

A form may go to the page you just read. If the site passes the form on (status 307 or 308), the fields go along,
but only to the rule's own hosts and never from https to http.

If the address of a fetch step contains a variable with a list, the step runs once for each entry and keeps
the answers in order. Only one list per address is allowed.

## The trial run

Enter a real address, or leave the field empty for the probe address. The trial run shows:

- the links it found and the package name
- how many requests it needed
- links that would be dropped, because they lead to a web page and not to a file
- with several packages, one block for each, and the mirror number of each link

## A page with several releases

Some pages list many releases, for example every season of a series. Tick **One package per entry**:

1. Let the normal steps collect **one entry per release** in a variable. Name it under **Entries from
   variable**.
2. Add the **Steps per entry**. They run once for each entry. The entry is in the variable `entry`, unless you
   choose another name. At the end, the links of this release must be in `links`.
3. Set the **Package name per entry**. If none is found, the name of the page is used.
4. Choose under **Mirrors** which links are the same file: **Same position at every hoster** (the first link at
   each hoster is the same file, the second too, and so on), **Every link is the same file** or **No mirrors**.

In the LinkGrabber you get one package per release. A release without links is left out. A link that appears in
two releases stays with the first. **The links are copies of one file** cannot be combined with this.

In an exported file, this part looks like this:

```json
"groups": {
  "from": "releases",
  "steps": [
    { "kind": "regex", "from": "entry", "pattern": "(\"https?:[^\"]+\")", "into": "quoted", "all": true },
    { "kind": "decode", "encoding": "js-string", "from": "quoted", "into": "links" }
  ],
  "package": { "from": "regex", "pattern": "\"title\":\"([^\"]+)\"", "source": "entry" },
  "mirrors": "by-host"
}
```

## Choose first, then fetch

If a page has many releases, or a captcha before each one, let the user choose first. Tick **One package per
entry**, otherwise the field is not shown. Then fill in **Choose first, then fetch** with one line per attribute in the form `name=pattern`. Usual names are season, episode,
resolution, language and hoster. The rule then only lists the releases. The links are fetched for what
somebody [chooses in the LinkGrabber](linkgrabber#choose-before-fetching).

For the captcha step you can give the **Page of the captcha** and say that it is an **Invisible widget**. The
trial run only lists the entries and asks for no captcha.

This is how the bundled rule **Blender releases** does it:

```json
"groups": {
  "from": "files",
  "pick": { "attributes": {
    "version": "^blender-([0-9]+\\.[0-9]+\\.[0-9]+)",
    "platform": "-(linux|macos|windows)-",
    "format": "\\.(zip|tar\\.xz|dmg|msi|msix)$"
  } },
  "steps": [ { "kind": "regex", "from": "entry", "pattern": "(.+)", "into": "links" } ],
  "package": { "from": "regex", "pattern": "^(.+?)\\.(?:zip|tar\\.xz|dmg|msi|msix)$", "source": "entry" }
}
```

The steps before it put the file names of the folder into `files`. Each name is one entry and is also the
link, seen from the address of the folder.

## What a rule can and cannot do

- **It runs no JavaScript and uses no browser.** A page that builds its links with a program, or that blocks
  everything but browsers, does not work. The check calls it *Blocked*.
- **It never reaches an address in your own network**, whoever wrote it.
- **Each run has limits** for the depth, the number of requests, links and matches, the time, the length of an
  address, the size of the answers and the data it keeps. The requests for a list and for all entries count too. A run that repeats a request
  it already made ends there.
- **A rule has at most 32 steps**, and 32 more per entry.
- **A pattern has at most 1,024 characters** and must not become too large inside. `\w{60}` is refused because
  `\w` stands for very many characters. `[A-Za-z0-9_]{60}` works.

## Related pages

- [Site rules](site-rules)
- [The LinkGrabber](linkgrabber)
- [MCP server](mcp-server), to let an AI assistant write rules
- [Diagnostics and maintenance](diagnostics-and-maintenance#doctor-site-rules)
