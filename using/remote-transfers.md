# FTP, SFTP and WebDAV

rDownloader downloads files and whole folders from FTP, FTPS, SFTP and WebDAV servers. You need no other
program.

## Download from a server

1. Paste the address of a file or folder into the [LinkGrabber](linkgrabber), for example
   `sftp://files.example.com/folder/`.
2. If the server needs a sign-in, store it. For FTP and SFTP use **Settings → FTP, SFTP, WebDAV & S3 → FTP,
   SFTP & WebDAV**, see [Credentials](#credentials). For WebDAV use **Settings → Accounts → Site logins**.
3. An SFTP server you use for the first time asks you to confirm its key. See [SSH host keys](#ssh-host-keys).
4. For a folder you see all files as a tree. Tick what you want and queue it.

## Supported schemes

| Address | Protocol |
| --- | --- |
| `ftp://` | FTP, not encrypted |
| `ftps://` | FTPS, explicit (`AUTH TLS`) or implicit (port 990) |
| `sftp://` | SFTP over SSH |
| `webdav://`, `dav://` | WebDAV over HTTP, not encrypted |
| `webdavs://`, `davs://` | WebDAV over HTTPS |

**rDownloader never switches between encrypted and not encrypted.** If you enter `dav://`, the connection is not
encrypted.

WebDAV files load like any [HTTP download](download-queue#direct-http-downloads): in several parts, with your
[site login](media-downloads#private-and-age-restricted-pages), proxy, certificate authority and speed limits. A
site login with Basic or Bearer is also used to read a folder.

### A public Nextcloud or ownCloud share

Paste the address of the share, `…/s/<token>`. You see its files and folders, and the package gets the name of
the shared folder.

If the share has a password, add it after a `#`: `…/s/<token>#password`. A wrong password is reported.
rDownloader stores it encrypted as a site login under **Settings → Accounts → Site logins**, and only for this
share. The password appears in no link, API answer or log.

## Credentials

![Settings → FTP, SFTP, WebDAV & S3 on its FTP, SFTP & WebDAV tab, beside S3: the form for a stored login and the saved servers, each with Test, edit and delete](images/screenshots/40-settings-transfers.png)

These logins are for FTP, FTPS and SFTP, and for [uploads to WebDAV](post-processing-reference#webdav-and-other-plugin-destinations).
Downloads from WebDAV use a site login under **Settings → Accounts → Site logins**.

A login belongs to one server, port and user. **Test** tries it. It is stored encrypted and never shown again,
not over the API either. If you change the protocol, host or port, you have to enter the password or key again.
That way it never reaches another server. The audit log records each change to a login, without the password.

For SFTP you can choose:

- a password
- a private key, with a passphrase if it has one. Ed25519 is recommended (`ssh-keygen -t ed25519`). RSA keys work
  too, signed with SHA-2 as current servers require.
- an SSH agent, a program that keeps your keys

SFTP always needs a user name. Without one, the login is refused (`sftp.no_username`).

### Credentials pasted into a link

You can also paste a link with a sign-in: `ftp://user:password@host/…`. rDownloader stores the sign-in once and
encrypted. It removes it from the link before the link reaches the list or a log. A login you already have for
this server and user is never overwritten.

## SSH host keys

Each SFTP server has a key that proves who it is. You confirm it once.

- **Unknown server:** the download is blocked and shows the fingerprint of the key (`SHA256:…`). Compare it with
  the one your server reports, then click **Confirm key**.
- **Changed key:** the download is blocked and shows both fingerprints. rDownloader never accepts this by
  itself.
- **A key of another type**, such as RSA instead of Ed25519, counts as changed too. If the server still has the
  type you know, that one is used.

> **A changed key can mean that somebody is intercepting the connection.** It looks the same as a server that was
> set up again. Ask whoever runs the server before you confirm.

If you confirm another type, both keys are valid. Remove the old one with **Forget** under **Trusted SSH host
keys**.

For computers nobody watches there is **Trust an unknown SSH host key on first use**. It is off by default. It
only accepts servers never seen before, never a changed key.

## Browsing and queueing

A tick on a folder selects everything in it. Each file you choose becomes its own row in the queue. It can be
paused, continued and retried on its own. **Pause** and **Cancel** act at once, also while a server does not answer.

You see at most **5,000 entries**. If there are more, a message says so. Paste a link to a subfolder to see the
rest. A very large SFTP folder can be refused with `sftp.listing_too_large`. A subfolder helps here too.

## Resume

An interrupted download goes on where it stopped, but only if the file on the server is still the same.
rDownloader compares size and date.

- **The connection breaks:** what arrived is saved. The next attempt goes on there if the server confirms that the
  file is the same, or if a checksum of it is known. If neither is the case, the download starts from zero by itself.
- **The file changed:** the download stops with an error. What you already have is kept.
- **The server cannot continue downloads:** if only a broken connection had saved the progress, the download starts from
  zero by itself. Otherwise you are told that it would have to start over.
- **The checksum is wrong at the end**, after such a continuation: the partial file is deleted, and the next attempt
  starts from zero.
- **The connection ends too early:** the download fails. A file that is cut off never lands in your folder.
- **After a crash or power cut:** rDownloader goes on from the last point that is surely on the disk and loads the
  rest again. This also holds for [object storage](object-storage).

For WebDAV, a weak `ETag` (`W/"…"`) is not used for the comparison, only size and `Last-Modified`.

## Settings

Under **Transfer limits** on the same page you set **Concurrent FTP/SFTP transfers** and the **Timeout** for
connecting, signing in and waiting for data. Your [speed limits](bandwidth-and-power) apply as well.

## Uploading

This page is about downloading. To upload finished packages to a server, see
[Post-processing](post-processing#upload) and the plugin `webdav-storage` in [Bundled
plugins](bundled-plugins). It takes files up to 60 MiB. Its login is stored
[in another way](post-processing-reference#webdav-and-other-plugin-destinations) than the ones on this page.

## Switching remote transfers off

Use **Settings → Services → Remote file transfer**. New links are then refused and queued ones move to
*Blocked*. See [Switching whole services off](download-queue#switching-whole-services-off).

## Hardening

This is how rDownloader protects you from bad servers:

- **FTPS** checks the certificate against those of your system and your own certificate authority. If the file of
  your authority contains no certificate, the connection is refused.
- **WebDAV** folders can only list files inside the folder you asked for, on the same server. Answers that are
  too large or try to blow up in memory are refused.
- **Messages from a server** can contain user names and paths. They are not shown as they are. You see a
  translated message with a code that starts with `ftp.`, `sftp.` or `webdav.`.

## Related pages

- [The download queue](download-queue)
- [The LinkGrabber](linkgrabber)
- [Object storage](object-storage), for `s3://`, `az://` and `gs://`
- [Post-processing](post-processing)
- [Security and privacy](security-and-privacy)
