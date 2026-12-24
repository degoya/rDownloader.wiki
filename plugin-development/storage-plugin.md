# Writing an upload destination

An upload destination takes finished packages somewhere else, such as a server or a cloud store, as the last
step of post-processing. `put` uploads one file and returns the destination's own identifier for it. `verify`
asks, separately, whether the destination really holds it.

| | |
| --- | --- |
| Scaffold | `rdownloader plugin new --type storage --out ../myuploads` |
| `plugin_type` | `storage` |
| World | `storage-plugin` |
| Exports | `put`, `verify` |
| Template | [`sdk/templates/storage`](https://github.com/degoya/rDownloader/tree/main/sdk/templates/storage) |
| Contract | [Interface `storage`](plugin-reference#interface-storage) |

## What the host promises

- **Nothing local is deleted until `verify` says the destination holds the object.** That is why the check is a
  call of its own: an upload that returned success and lost the file would otherwise take the only copy with it.
- **You read the package through a handle, never a path**, and only the file the job names. A file inside one of
  the package's folders is named by its relative path (`Film/film.mkv`). The destination is expected to keep
  that path and to create the folders it needs.
- **A password never reaches you.** Credentials come from the stored remote logins, matched on the destination's
  host and port. You get the user name; the password reaches the request as `{{secret}}`, or together with the user name as
  `{{basic}}` in the `Authorization` header. A login that is switched off or meant for another protocol is not used.

## Permissions

The scaffold asks for `net_http` with `*`, because where somebody runs their server is not knowable in advance.
What applies to an upload is the host of the destination that upload is for, and nothing else. A plugin for one
hosted service names that service's hosts instead.

`source` is granted by the type. A storage plugin alone may send `PUT`, `MKCOL` and `DELETE`. `PROPFIND` only
reads, so every plugin with `net_http` may send it. `net_stream` is available for a destination that is not
HTTP.

`[extension] claims` stays empty: a destination is chosen by name in the post-processing settings.

Ask for exactly what you use. The install preview shows every grant. All of them are listed under
[Capabilities](plugin-reference#capabilities).

## Rules worth knowing first

- `verify` answers `false` for a missing object. An error is for a check that could not be made.
- Confirm a file in `verify` only if the destination names exactly its size. Put what the check needs into the identifier
  that `put` returns, because `verify` learns nothing else.
- The `handle` is the package's id. Use it if two packages of the same name must not land in one folder.
- A failure code in your plugin's own namespace is shown in the person's language, with the file name as `file`.
- If you send a file in one request, it has to fit the memory limit. Refuse a larger one before you send anything.
- `source.progress(done, total)` moves the upload's percentage. Report per chunk; the host throttles it.

## Step by step

<a id="1-scaffold-it"></a>
<a id="3-test-it"></a>
<a id="4-build-the-component"></a>
<a id="5-package-and-sign-it"></a>
<a id="7-publish-it"></a>

Scaffolding, testing, building, signing, installing and publishing are the same for every type. Follow
[Step by step](developing-a-plugin#step-by-step) with `--type storage`. What is special to this type
is below.

<a id="2-make-it-yours"></a>

### Make it yours

- `src/lib.rs` holds the destination, the checkpoint and the reading of answers. The scaffold uploads in
  resumable chunks: open, send each chunk at its offset, complete.
- `src/guest.rs` holds `put` and `verify`.
- `manifest.toml`: `[capabilities.net_http] domains`, `[limits] timeout_milliseconds`.

<a id="6-install-and-trust-it"></a>

### Try it

Once the plugin is [installed](developing-a-plugin#6-install-and-trust-it):

Set the upload target under **Settings → Post-processing → Scripts & upload** to
`plugin:<plugin-id>/<destination>`. *Use a plugin destination* next to the field fills it in. Everything after
the first slash is your plugin's own vocabulary. See [Post-processing](post-processing#upload).

## Read next

- [Upload destinations](plugin-reference#upload-destinations) in the plugin reference: what the host
  does with each call, in full
- [Interface `storage`](plugin-reference#interface-storage): every function and type, generated from
  the contract
- [Developing a plugin](developing-a-plugin): the tools, translations, errors and limits
- [Packaging, signing and distribution](packaging-signing-and-distribution)
