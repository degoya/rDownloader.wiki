# Writing a transfer backend

A transfer backend carries the bytes of a protocol rDownloader does not speak itself. Links with the URL schemes
it declares are routed to it. It runs in the same queue, under the same speed limit and with the same resume
rules as the built-in HTTP, FTP and SFTP transfers. The plugin moves bytes. The application decides where they
land and whether the download counts as finished.

| | |
| --- | --- |
| Scaffold | `rdownloader plugin new --type transfer --out ../myprotocol` |
| `plugin_type` | `transfer` |
| World | `transfer-plugin` |
| Exports | `probe`, `run` |
| Template | [`sdk/templates/transfer`](https://github.com/degoya/rDownloader/tree/main/sdk/templates/transfer) |
| Contract | [Interface `transfer`](plugin-reference#interface-transfer) |

## What the host promises

- **You never see a path and never promote a file.** `sink` writes into this transfer's own part file, and the
  length is checked against `probe` without you.
- **`sink.committed()` is the truth about what reached the disk.** Resume from it, not from your checkpoint. The
  checkpoint is your notes, and it may lag behind after a crash.
- **A connection is a number the host owns.** Every socket is closed when the invocation ends, so a leaked
  handle costs nothing. Closing early frees a slot. Reads are paced by the transfer's bandwidth limit before the
  bytes reach you.

## Permissions

The scaffold asks for `net_stream`: raw TCP or TLS to the hosts and ports it lists. There is no wildcard port,
because a backend free to reach any port would be a port scanner. `sink` is granted by the type itself. Add
`net_http` for a protocol that needs a side channel over HTTPS.

The manifest carries a `[transfer]` section: its `slug` (the namespace of its messages) and the `schemes` whose
links it serves. A `[provider]` section is refused for this type.

Ask for exactly what you use. The install preview shows every grant. All of them are listed under
[Capabilities](plugin-reference#capabilities).

## Rules worth knowing first

- **Check `should-stop` between reads.** Otherwise the execution budget stops you without a checkpoint.
- **Report `resumable: false` when your protocol cannot continue a file.** The host then starts over instead of
  trusting a resume.
- The host records size and modification time on the first attempt and refuses a continuation whose file
  changed.
- A checkpoint is readable only by the plugin version that wrote it. An upgrade of the backend takes effect the
  next time a job starts.

## Step by step

<a id="1-scaffold-it"></a>
<a id="3-test-it"></a>
<a id="4-build-the-component"></a>
<a id="5-package-and-sign-it"></a>
<a id="7-publish-it"></a>

Scaffolding, testing, building, signing, installing and publishing are the same for every type. Follow
[Step by step](developing-a-plugin#step-by-step) with `--type transfer`. What is special to this type
is below.

<a id="2-make-it-yours"></a>

### Make it yours

- `src/lib.rs` reads your addresses, your protocol's reply lines and the checkpoint. The scaffold speaks a
  deliberately small line protocol over TLS. Replace it with yours.
- `src/guest.rs` holds `probe` (size and modification time, asked before the first byte) and `run` (connect,
  resume from `sink.committed()`, write, stop on request).
- `manifest.toml`: `[transfer] schemes`, `[capabilities.net_stream] hosts` and `ports`,
  `max_concurrent_downloads`.

<a id="6-install-and-trust-it"></a>

### Try it

Once the plugin is [installed](developing-a-plugin#6-install-and-trust-it):

Queue a link with your scheme, for example through the LinkGrabber. The transfer shows in the download queue
like any other.

## Read next

- [Transfer backends](plugin-reference#transfer-backends) in the plugin reference: what the host does
  with each call, in full
- [Interface `transfer`](plugin-reference#interface-transfer): every function and type, generated
  from the contract
- [Developing a plugin](developing-a-plugin): the tools, translations, errors and limits
- [Packaging, signing and distribution](packaging-signing-and-distribution)
