# Writing an intake parser with mirrors

A mirror list names the same file at several addresses, ranked, with the hashes it must match. A plain
[intake parser](intake-plugin) proposes one link per file and loses the rest. This one does two things:

- `parse` proposes the best address, as every parser does.
- `sets` states every other source with its priority and location, the whole-file hash and the piece hashes. One
  transfer then fetches chunks from several sources at once and checks what it got.

It is not a type of its own. The manifest says `plugin_type = "intake"`. The world in `Cargo.toml`,
`intake-mirrors-plugin`, adds the `mirror-sets` export the host looks for.

| | |
| --- | --- |
| Scaffold | `rdownloader plugin new --type intake-mirrors --out ../mymirrors` |
| `plugin_type` | `intake` |
| World | `intake-mirrors-plugin` |
| Exports | `claims`, `parse`, `normalize` and `sets` |
| Template | [`sdk/templates/intake-mirrors`](https://github.com/degoya/rDownloader/tree/main/sdk/templates/intake-mirrors) |
| Contract | [Interface `mirror-sets`](plugin-reference#interface-mirror-sets) |

## What the host promises

- **You propose, the application decides.** What `parse` returns goes through the same review, blocklist and
  routing as a pasted link. A set is kept beside its candidate, and only when the candidate survives.
- **A set is matched by its primary address.** `sets` names each file by the address `parse` proposed for it. A
  set whose `primary-url` no candidate carries is dropped.
- **Every field is checked**: a known scheme, no password in an address, at most 32 sources, hex of the right
  width, a piece list that covers the stated size exactly. A field that fails is refused, so state only what the
  document actually said.

## Permissions

The scaffold asks for nothing: the list carries every address it needs. Add `net_http` only if your format has
to be fetched to be read.

`claims` in the `[extension]` section is empty, because the format is recognised from the text in the function
`claims`, not from where it came from.

Ask for exactly what you use. The install preview shows every grant. All of them are listed under
[Capabilities](plugin-reference#capabilities).

## Step by step

<a id="1-scaffold-it"></a>
<a id="3-test-it"></a>
<a id="4-build-the-component"></a>
<a id="5-package-and-sign-it"></a>
<a id="7-publish-it"></a>

Scaffolding, testing, building, signing, installing and publishing are the same for every type. Follow
[Step by step](developing-a-plugin#step-by-step) with `--type intake-mirrors`. What is special to
this type is below.

<a id="2-make-it-yours"></a>

### Make it yours

- `src/list.rs` reads the scaffold's made-up format: one file per line, sources in order of preference. Replace
  it with your format's reader.
- `src/guest.rs` has `parse` for the LinkGrabber and `sets` for the transfer.
- `Cargo.toml` keeps `world = "intake-mirrors-plugin"`, and `manifest.toml` keeps `plugin_type = "intake"`.

<a id="6-install-and-trust-it"></a>

### Try it

Once the plugin is [installed](developing-a-plugin#6-install-and-trust-it):

Paste a mirror list into the LinkGrabber and queue a file. The transfer shows how many sources it fetches from.

## Read next

- [Intake parsers](plugin-reference#intake-parsers) in the plugin reference: what the host does with
  each call, in full
- [Interface `mirror-sets`](plugin-reference#interface-mirror-sets): every function and type,
  generated from the contract
- [Developing a plugin](developing-a-plugin): the tools, translations, errors and limits
- [Packaging, signing and distribution](packaging-signing-and-distribution)
