# Writing a remote job plugin

A remote job is work that happens at a provider and outlives the call that started it. A magnet handed to a
debrid account answers with an identifier, not a file. It runs for minutes or hours, may stop until a person has
said which files they want, and stays in the account afterwards. Write this type for a debrid or cloud-download
provider. The files it finishes are then fetched like any other download.

Seven short calls carry a job, and none of them waits. Two more answer whether the provider's cache already
holds a source.

| | |
| --- | --- |
| Scaffold | `rdownloader plugin new --type remote-job --out ../myjobs` |
| `plugin_type` | `remote-job` |
| World | `remote-job-plugin` |
| Exports | `claims`, `identify`, `submit`, `adopt`, `poll`, `choose`, `discard`, `cache-kinds`, `check-cached` |
| Template | [`sdk/templates/remote-job`](https://github.com/degoya/rDownloader/tree/main/sdk/templates/remote-job) |
| Contract | [Interface `remote-job`](plugin-reference#interface-remote-job) |

## What the host promises

- **Nothing here waits.** Every call returns on the provider's next answer. The waiting lives on a row in the
  host's database, which costs no fuel and survives a restart.
- **You remember nothing.** A guest is instantiated fresh for every call. Whatever the next one needs goes into
  `remote-handle.job-state`, which the host stores verbatim and hands back.
- **The host prevents the duplicate.** `identify` gives it a content key derived locally, and the host writes
  that down before it calls `submit`. `adopt` closes the one gap left: a crash between the request leaving and
  the identifier coming back.
- **You never see a credential.** The account's token reaches a request only as `{{secret:<reference>}}`,
  towards the domains the manifest declares.

## Permissions

The scaffold asks for:

- `secrets`: the one vault slot the account's token lives in
- `net_http` with the provider's API. A remote-job manifest without at least one `net_http` domain is refused

`job-context` is granted by the type.

`[extension] claims` names the provider slug whose account the jobs run on. The host looks the account up and
expands the secret for it.

`[extension] containers` names the files the provider takes as a container: any of `torrent`, `nzb`, `dlc`,
`rsdf`. Leave it out for a provider that takes no file.

- rDownloader reads it without running the plugin, to decide which accounts the LinkGrabber offers an NZB import
  to.
- `identify` still decides when a file actually arrives, so the two should agree.
- Only a remote-job manifest may declare it. An unknown or repeated format is refused at install.

Ask for exactly what you use. The install preview shows every grant. All of them are listed under
[Capabilities](plugin-reference#capabilities).

## Rules worth knowing first

1. **`identify` never makes a request and never invents a key.** A key that changed between two calls, or that
   needed a request, would defeat the guard against duplicates.
2. **An unknown state waits.** It must not fail a job that is going well.
3. **Only a provider that keeps the answer may ask.** After `choose`, the next poll has to read the selection
   back from the provider. A job that asks a second time is ended.
4. **`discard` is called only from an explicit, confirmed request of the person.** rDownloader never removes
   anything from an account on its own.

The scaffold's `cache-kinds` returns an empty list, and then `check-cached` is never called. A provider whose
cache can be asked gives exactly one answer per query, in the order given, and only reads. See
[The cache question](plugin-reference#the-cache-question).

## Step by step

<a id="1-scaffold-it"></a>
<a id="3-test-it"></a>
<a id="4-build-the-component"></a>
<a id="5-package-and-sign-it"></a>
<a id="7-publish-it"></a>

Scaffolding, testing, building, signing, installing and publishing are the same for every type. Follow
[Step by step](developing-a-plugin#step-by-step) with `--type remote-job`. What is special to this
type is below.

<a id="2-make-it-yours"></a>

### Make it yours

- `src/source.rs` derives the content key of a magnet or a `.torrent` locally. `src/digest.rs` writes SHA-1 out,
  so the only dependency stays `wit-bindgen`.
- `src/reply.rs` maps your provider's state vocabulary.
- `src/guest.rs` holds the calls against your provider's API.
- `manifest.toml`: `secrets`, `[capabilities.net_http] domains`, `[extension] claims` and
  `[extension] containers`. The scaffold sets `["torrent"]`; name the files your provider takes, or remove the
  line.

<a id="6-install-and-trust-it"></a>

### Try it

Once the plugin is [installed](developing-a-plugin#6-install-and-trust-it):

1. Add an account for your provider under **Settings → Accounts**.
2. Open [Remote jobs](remote-jobs), enter a **Magnet address**, choose the account and click **Hand
   over**.

The job shows there with its progress.

## Read next

- [Remote jobs](plugin-reference#remote-jobs) in the plugin reference: what the host does with each
  call, in full
- [Interface `remote-job`](plugin-reference#interface-remote-job): every function and type, generated
  from the contract
- [Developing a plugin](developing-a-plugin): the tools, translations, errors and limits
- [Packaging, signing and distribution](packaging-signing-and-distribution)
