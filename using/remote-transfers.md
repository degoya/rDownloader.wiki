# FTP, SFTP and WebDAV

rDownloader downloads from FTP, FTPS, SFTP and WebDAV servers natively — no external client. A
directory is reviewed as a file tree before anything is queued, and each selected file becomes its
own queue row, so it resumes and retries on its own.

Credentials and SSH host keys are managed under **Settings → FTP, SFTP, WebDAV & S3**.

## Supported schemes

| Scheme | Protocol |
| --- | --- |
| `ftp://` | FTP |
| `ftps://` | FTPS — explicit (`AUTH TLS`) and implicit (port 990) |
| `sftp://` | SFTP over SSH |
| `webdav://`, `dav://` | WebDAV over plain HTTP |
| `webdavs://`, `davs://` | WebDAV over HTTPS |

**The secure and insecure aliases are never silently swapped for one another.** If you ask for
`dav://`, you get plain HTTP; nothing quietly upgrades or downgrades it behind your back.

WebDAV shares resolve through `PROPFIND` and then download over the ordinary HTTP engine, so they
inherit parallel chunks, checkpoints, `Range`/`ETag` resume, authentication profiles, proxy,
custom CA and the bandwidth limits — none of it is reimplemented.

### A public Nextcloud or ownCloud share

Such a share is not a server login: paste the `…/s/<token>` address and the folder is listed with
its names, sizes and subfolder structure, the shared folder's own name suggesting the package. A
share protected by a password takes it as the part of the address after a `#` —
`…/s/<token>#password` — and a wrong one says so instead of reporting an empty folder.

**A protected share is deliberately not an account.** It becomes an *authentication profile*
scoped to that host and to the longest path every found file shares — never to a whole host — with
its secret held encrypted. The password appears in no candidate address, no API answer and no log
line. Authentication profiles live under **Settings → Network**.

## Credentials

![Settings → FTP, SFTP, WebDAV & S3: the form for a stored login and two saved servers, each with Test, Edit login and Delete](images/screenshots/40-settings-transfers.png)

**Settings → FTP, SFTP, WebDAV & S3.** A stored login is keyed on server, port and user,
has a live **Test** action, lives in the encrypted secret store and is **never returned by any
API**.

SFTP authenticates with a password, a private key (with an optional passphrase), or an SSH agent.

### Credentials pasted into a link

A link of the form `ftp://user:password@host/…` is accepted, because that is how such a location
is normally shared. What happens then:

- The credential is stored **encrypted, once**.
- The link is rewritten to its bare form **before** it reaches the queue, an event or a log line.
- An existing login for the same server and user is **never silently overwritten**.

## SSH host keys

An SSH host key is confirmed once by a person and stored per server, port and algorithm.

- An **unknown** server is blocked, showing its `SHA256:` fingerprint so you can compare it.
- A server whose key **later changes** is blocked, showing both fingerprints, and is **never**
  accepted automatically. A rebuilt server and an intercepted connection are indistinguishable
  from the client side, so this is not a decision rDownloader will make for you.

Optional **first-use trust** exists for unattended setups. It is off by default and covers only a
first sighting — it never accepts a changed key.

## Browsing and queueing

A directory listing is presented as a file tree with folder **tri-state selection**. Pick what you
want; each selected file becomes its own queue row.

## Resume

**Resume is validated, not assumed.** Size and modification time are recorded on the first
attempt and rechecked before continuing. If either moved, the partial file is **kept** and the
transfer is **refused** rather than corrupted.

- An FTP server that refuses `REST`, or a WebDAV server without `Accept-Ranges`, reports that a
  restart would be needed instead of silently appending to what is already on disk.
- A transfer that ends early **fails** instead of promoting a truncated file into the destination.
- Weak `ETag` validators (`W/"…"`) are treated as absent everywhere — they permit the body to
  change while the tag stays the same — and the resume check falls back to size and
  `Last-Modified`.

## Hardening

**FTPS** trusts the platform certificate store augmented by your custom CA. A CA bundle that
parses to nothing is **refused** rather than falling back to the public roots.

**WebDAV parsing** is hardened against hostile servers:

- A `DOCTYPE` is refused rather than expanded — no entity expansion, no external entities.
- Nesting depth and body size are bounded.
- Every `href` must resolve inside the requested collection and on the same origin.

**Server replies never reach the queue verbatim.** They routinely quote user names and full remote
paths, so failures carry rDownloader's own text under stable `ftp.*`, `sftp.*` and `webdav.*`
codes that the interface translates.

## Settings

Concurrent transfers and the connect/login/read timeout are configurable on the same page. Both transports honour
the scoped [bandwidth limits](bandwidth-and-power).

## Uploading

This page is about **downloading from** remote servers. Uploading finished packages **to** a
remote destination is a storage-plugin concern — see [Post-processing](post-processing) and the
bundled `webdav-storage` plugin in [Bundled plugins](bundled-plugins).

## Switching remote transfers off

**Settings → Services → Remote file transfer**. Matching links are refused at intake and anything queued moves
to *Blocked*.

## Related pages

- [The download queue](download-queue)
- [The LinkGrabber](linkgrabber)
- [Security and privacy](security-and-privacy) — the encrypted secret store
- [Post-processing](post-processing) — uploading what finished
- [Object storage](object-storage) — `s3://`, `az://` and `gs://` links and uploads to buckets
