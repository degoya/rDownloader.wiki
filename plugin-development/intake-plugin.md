# Writing an intake parser

An intake parser teaches the LinkGrabber a format it does not understand: a link list, a page layout, a
container. It is shown pasted text and URLs and proposes the links it finds, grouped into packages where the
text says so. It may also tidy an address into its canonical form.

For a parser that also knows every mirror of a file and its hashes, see
[intake parser with mirrors](intake-mirrors-plugin).

| | |
| --- | --- |
| Scaffold | `rdownloader plugin new --type intake --out ../myparser` |
| `plugin_type` | `intake` |
| World | `intake-plugin` |
| Exports | `claims`, `parse`, `normalize` |
| Template | [`sdk/templates/intake`](https://github.com/degoya/rDownloader/tree/main/sdk/templates/intake) |
| Contract | [Interface `intake`](plugin-reference#interface-intake) |

## What the host promises

- **You propose; the application decides.** Everything you return goes through the LinkGrabber review, the
  domain blocklist and the routing rules, as a pasted link does. A package hint is a suggestion, not a package.
  A parser cannot queue anything.
- **You are asked before you are shown anything.** `claims` runs for every paste in the application, so it has
  to be cheap and claim narrowly.
- **A rewrite from `normalize` is discarded if it changes the host or the scheme.** A normaliser tidies an
  address; it cannot redirect one.

## Permissions

The scaffold asks for nothing: a parser reads the text it is handed. Add `net_http` with the exact domains only
if your parser has to fetch something to find the links.

The `[extension]` section carries its `slug` and `claims`, the domain patterns it is offered for. Empty means
that it decides per input in `claims`.

Ask for exactly what you use. The install preview shows every grant. All of them are listed under
[Capabilities](plugin-reference#capabilities).

## Step by step

<a id="1-scaffold-it"></a>
<a id="3-test-it"></a>
<a id="4-build-the-component"></a>
<a id="5-package-and-sign-it"></a>
<a id="7-publish-it"></a>

Scaffolding, testing, building, signing, installing and publishing are the same for every type. Follow
[Step by step](developing-a-plugin#step-by-step) with `--type intake`. What is special to this type
is below.

<a id="2-make-it-yours"></a>

### Make it yours

- `src/lib.rs` claims, reads and normalises. The scaffold finds `https://files.example.com/d/<id>` links
  anywhere in the text and groups them under a `[Package name]` line. Replace `PREFIX` and the reading with your
  format's.
- `src/guest.rs` translates the three calls into the contract's types.
- `manifest.toml`: `[extension] slug` and `claims`.

<a id="6-install-and-trust-it"></a>

### Try it

Once the plugin is [installed](developing-a-plugin#6-install-and-trust-it):

Paste text in your format into the LinkGrabber. Your candidates appear for review like any other.

## Read next

- [Intake parsers](plugin-reference#intake-parsers) in the plugin reference: what the host does with
  each call, in full
- [Interface `intake`](plugin-reference#interface-intake): every function and type, generated from
  the contract
- [Developing a plugin](developing-a-plugin): the tools, translations, errors and limits
- [Packaging, signing and distribution](packaging-signing-and-distribution)
