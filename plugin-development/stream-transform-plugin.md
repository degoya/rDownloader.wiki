# Writing a stream transform

A few providers encrypt every file on the client and keep the key out of their own reach. It rides in the link's
fragment, and the storage server only ever sees ciphertext. A plain download would be a file of the right length
full of rubbish.

A stream transform is a resolver for them. `resolve` answers with the address *and* a description of how its
bytes become the file. The host applies it while writing and checks the provider's integrity value before the
file is finished.

| | |
| --- | --- |
| Scaffold | `rdownloader plugin new --type stream-transform --out ../mystream` |
| `plugin_type` | `stream-transform` |
| World | `stream-transform-plugin` |
| Exports | `claims-url`, `resolve` |
| Template | [`sdk/templates/stream-transform`](https://github.com/degoya/rDownloader/tree/main/sdk/templates/stream-transform) |
| Contract | [Interface `stream-transform`](plugin-reference#interface-stream-transform) |

## What the host promises

- **The plugin describes, the host computes.** You name a primitive the host implements (`aes-128-ctr` today)
  and its parameters. You never see a byte of the file. A name the host does not know is refused, not guessed
  at.
- **The key is a secret from the moment you return it.** The host vaults it and keeps it out of every row, log
  line and answer.
- **Nothing survives between calls.** A download that resumes asks `resolve` again and gets a fresh address and
  a fresh description.

## Permissions

The scaffold asks for `net_http` with the provider's API and the storage hosts the download address lies on.

It also declares `secret_fragment_domains`: the hosts whose link fragment is key material. Intake strips the
fragment off every other address before a LinkGrabber row exists. **Without this line the key is gone before the
plugin is ever asked.** It is a top-level key and has to stand above the first `[table]` header.

A stream transform may also ask for `secrets` and `key_derivation`. It alone among the extension types may carry
a `[provider]` section beside `[extension]`, for a provider whose requests are signed with an account.

Ask for exactly what you use. The install preview shows every grant. All of them are listed under
[Capabilities](plugin-reference#capabilities).

## Rules worth knowing first

- **The key never goes into a request.** The provider is the one party that must never learn it.
- A wrong key produces a file of exactly the right length under exactly the right name. That is why a mismatch
  of the integrity value fails the attempt and keeps the partial file.

## Step by step

<a id="1-scaffold-it"></a>
<a id="3-test-it"></a>
<a id="4-build-the-component"></a>
<a id="5-package-and-sign-it"></a>
<a id="7-publish-it"></a>

Scaffolding, testing, building, signing, installing and publishing are the same for every type. Follow
[Step by step](developing-a-plugin#step-by-step) with `--type stream-transform`. What is special to
this type is below.

<a id="2-make-it-yours"></a>

### Make it yours

- `src/link.rs` reads the address and the key in its fragment.
- `src/reply.rs` reads the provider's answer.
- `src/guest.rs` holds `claims-url` and `resolve`.
- `manifest.toml`: `secret_fragment_domains`, `[capabilities.net_http] domains`.

<a id="6-install-and-trust-it"></a>

### Try it

Once the plugin is [installed](developing-a-plugin#6-install-and-trust-it):

Paste a link with its fragment into the LinkGrabber and download it. The file is decrypted as it is written.

## Read next

- [Stream transforms](plugin-reference#stream-transforms) in the plugin reference: what the host does
  with each call, in full
- [Interface `stream-transform`](plugin-reference#interface-stream-transform): every function and
  type, generated from the contract
- [Developing a plugin](developing-a-plugin): the tools, translations, errors and limits
- [Packaging, signing and distribution](packaging-signing-and-distribution)
