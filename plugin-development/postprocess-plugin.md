# Writing a post-processing step

A post-processing step runs once a package has been downloaded, after cleanup and before a user script:
checking, converting, renaming, tagging. It is switched on globally or per category, in an ordered list.
Installing one changes nothing until somebody enables it.

| | |
| --- | --- |
| Scaffold | `rdownloader plugin new --type postprocess --out ../mystep` |
| `plugin_type` | `postprocess` |
| World | `postprocess-plugin` |
| Exports | `run` |
| Template | [`sdk/templates/postprocess`](https://github.com/degoya/rDownloader/tree/main/sdk/templates/postprocess) |
| Contract | [Interface `postprocess`](plugin-reference#interface-postprocess) |

## What the host promises

- **You never name a file.** You get a package handle and the names in `files`, and both only mean anything
  inside this invocation. `files` holds every file of the package, folders walked, as relative paths
  (`Film/film.mkv`). A file may be renamed to a bare name in the folder it is in, never over an existing one. A
  name with a path separator is refused.
- **Stopping is normal.** Check `should-stop` and return `stopped` with a checkpoint. The host stores it and
  hands it back, so a service restart resumes instead of starting over.
- **You are told what is gone on purpose.** `removed` names what post-processing removed before your step ran:
  unpacked archive volumes, PAR2 files, what the cleanup deleted. A checksum list that names one of them is not
  wrong.
- **A pass can say something.** `complete` carries `warnings` next to the checkpoint: codes from your
  `locales/`, with parameters and an English fallback. The step is shown as completed with the warning on it,
  for example "passed, but three listed files were not here".

## Permissions

The scaffold asks for nothing. Reading the package is part of the type, through `source`, which no manifest can
ask for. A step cannot reach the network: its world has no `http` interface.

`[extension] claims` stays empty: a step is switched on per category, not matched against a link.

Ask for exactly what you use. The install preview shows every grant. All of them are listed under
[Capabilities](plugin-reference#capabilities).

## Rules worth knowing first

- **Nothing to do is `skipped`, not `failed`.** A failure would fail every package in a category the step is
  switched on for.
- Something worth saying about a pass is a warning, not a failure either.
- **The checkpoint holds everything a resumed run needs**, not only an offset. The scaffold's keeps the file,
  the offset and the checksum so far.

## Step by step

<a id="1-scaffold-it"></a>
<a id="3-test-it"></a>
<a id="4-build-the-component"></a>
<a id="5-package-and-sign-it"></a>
<a id="7-publish-it"></a>

Scaffolding, testing, building, signing, installing and publishing are the same for every type. Follow
[Step by step](developing-a-plugin#step-by-step) with `--type postprocess`. What is special to this
type is below.

<a id="2-make-it-yours"></a>

### Make it yours

- `src/lib.rs` holds the work and the checkpoint. The scaffold computes a CRC-32 per file, reading in chunks and
  stopping half-way without losing what was done.
- `src/guest.rs` holds `run`.
- `manifest.toml`: `[limits] timeout_milliseconds`. A step may run for minutes.
- `locales/en.json`: the English text of every failure and warning code you report.

<a id="6-install-and-trust-it"></a>

### Try it

Once the plugin is [installed](developing-a-plugin#6-install-and-trust-it):

1. Enable the step under **Settings → Post-processing → Scripts & upload**, globally or for one category.
2. Download a package into it. See [Post-processing](post-processing#plugin-steps).

## Read next

- [Post-processing steps](plugin-reference#post-processing-steps) in the plugin reference: what the
  host does with each call, in full
- [Interface `postprocess`](plugin-reference#interface-postprocess): every function and type,
  generated from the contract
- [Developing a plugin](developing-a-plugin): the tools, translations, errors and limits
- [Packaging, signing and distribution](packaging-signing-and-distribution)
