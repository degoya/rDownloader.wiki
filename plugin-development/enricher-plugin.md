# Writing a metadata enricher

An enricher adds fields to a link that has just resolved, for example a season and an episode read from a
release name, or a rating looked up at a service. What it adds is stored beside the core fields with the name of
the plugin. It shows on the candidate in the LinkGrabber and on the package and the queue row it becomes.

| | |
| --- | --- |
| Scaffold | `rdownloader plugin new --type enricher --out ../myenricher` |
| `plugin_type` | `enricher` |
| World | `enricher-plugin` |
| Exports | `enrich` |
| Template | [`sdk/templates/enricher`](https://github.com/degoya/rDownloader/tree/main/sdk/templates/enricher) |
| Contract | [Interface `enricher`](plugin-reference#interface-enricher) |

## What the host promises

- **Your fields are added, never substituted.** A name that collides with something the core already resolved is
  dropped and counted, so you cannot rewrite a file name or a size. Prefix every name with your slug and it
  never collides.
- **You are only asked once the person has switched enrichment on.** It is off by default, because an enricher
  may reach outwards.
- **What reaches you is filtered.** Credentials in the indexer's attributes are dropped or redacted before
  `known` is handed over.

## Permissions

The scaffold asks for nothing: it reads the file name it is handed. An enricher that looks something up adds
`net_http` with exactly the hosts it calls.

An enricher runs without an account, so no `{{secret:…}}` is expanded for it. A service that wants an API key
cannot be reached from one.

`[extension] claims` narrows which links it is offered. Empty means every link.

Ask for exactly what you use. The install preview shows every grant. All of them are listed under
[Capabilities](plugin-reference#capabilities).

## Rules worth knowing first

- An empty list means nothing to add, not a failure. Most links have nothing for any given enricher.
- A source that is silent, slow or talking nonsense should leave the row exactly as the online check left it.

## Step by step

<a id="1-scaffold-it"></a>
<a id="3-test-it"></a>
<a id="4-build-the-component"></a>
<a id="5-package-and-sign-it"></a>
<a id="7-publish-it"></a>

Scaffolding, testing, building, signing, installing and publishing are the same for every type. Follow
[Step by step](developing-a-plugin#step-by-step) with `--type enricher`. What is special to this type
is below.

<a id="2-make-it-yours"></a>

### Make it yours

- `src/lib.rs` reads the name. Replace it with what your enricher knows.
- `src/guest.rs` holds `enrich`.
- `manifest.toml`: `[extension] claims`, and `net_http` if you look something up.

<a id="6-install-and-trust-it"></a>

### Try it

Once the plugin is [installed](developing-a-plugin#6-install-and-trust-it):

1. Switch on **Ask enricher plugins about links** under **Settings → Post-processing → Scripts & upload**.
2. Paste a link your plugin is offered. Your fields show as chips on the candidate.

## Read next

- [Metadata enrichers](plugin-reference#metadata-enrichers) in the plugin reference: what the host
  does with each call, in full
- [Interface `enricher`](plugin-reference#interface-enricher): every function and type, generated
  from the contract
- [Developing a plugin](developing-a-plugin): the tools, translations, errors and limits
- [Packaging, signing and distribution](packaging-signing-and-distribution)
