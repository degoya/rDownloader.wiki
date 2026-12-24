# Writing a notification destination

A notification destination delivers rDownloader's messages to one more service: a chat, a push service or a
server of the person's own. It delivers one message and reports how it went. Retries, backoff and quiet hours
belong to the application.

| | |
| --- | --- |
| Scaffold | `rdownloader plugin new --type notifier --out ../mynotifier` |
| `plugin_type` | `notifier` |
| World | `notifier-plugin` |
| Exports | `deliver` |
| Imports beyond `host` and `http` | `destination-settings` |
| Template | [`sdk/templates/notifier`](https://github.com/degoya/rDownloader/tree/main/sdk/templates/notifier) |
| Contract | [Interface `notifier`](plugin-reference#interface-notifier) |

## What the host promises

- **Retrying is not your decision.** Report a failure and say what kind it is. The delivery hub applies its own
  backoff and quiet hours, the same ones the built-in webhook uses.
- **A secret reaches your request without reaching you.** Put `{{secret}}` in a header, a query value or the
  body, and the host substitutes the destination's token on the way out.
- **Only a few headers are sent at all**: `authorization`, `content-type`, `accept` and a handful more. Anything
  else goes in the query or the body.

## Permissions

The scaffold asks for `net_http` with the service's API. A destination that may live on a server of the person's
own adds `*` beside the services it names. The host then narrows every delivery to the host its destination
names, and requires `https` outside the person's own network.

`[extension] claims` stays empty: a destination is chosen by name when a notification target is created.

Ask for exactly what you use. The install preview shows every grant. All of them are listed under
[Capabilities](plugin-reference#capabilities).

## Settings of a target

A destination can let each target choose among fixed values, as ntfy does with its priority per severity, or
take free text, such as the path mapping of the media-server destinations. Declare each setting in the manifest:

```toml
[[extension.settings]]
name = "priority_info"                  # a-z, 0-9 and _
choices = ["1", "2", "3", "4", "5"]     # every value offered, in this order
default = "2"                           # optional; without it the setting may stay unset
```

A setting without `choices` is free text:

```toml
[[extension.settings]]
name = "path_mapping"
multiline = true                        # a text area; without it a one-line field
```

- **Length**: one line of at most 256 characters, or with `multiline = true` several lines of 4096 characters
  together. No control character but the line breaks. A default follows the same rule.
- **Number**: at most 16 settings, each with 1 to 32 choices or none.
- **In the target editor**, choices become a select, free text a field or a text area.
- **Labels** are codes of your own in `locales/*.json`: `<slug>.setting.<name>`, an optional hint
  `<slug>.setting.<name>.description`, and `<slug>.choice.<value>` for each value. Without them the name and the
  value are shown.
- **When a target is saved**, a name you did not declare, a value you do not offer and free text outside the
  rule are refused. An empty value leaves the setting at its default.

During `deliver`, ask the host through the interface `destination-settings`:

```rust
use rdownloader::plugin::destination_settings;

let priority = destination_settings::setting("priority_info"); // Option<String>
```

You get the target's value, otherwise your default, otherwise `None`. Read `None` and anything unexpected as
"use the default" and do not fail the delivery.

## The finished package's folder

For `package_completed`, `notification.package-path` names the folder of the finished package as rDownloader
sees it: its destination, where post-processing left the files. It is `none` for every other event and for a
test message. A retry names the same folder, after a restart too.

Its last segments are a release name someone else wrote, so the host makes its braces inert, like those of the
title. A path that held a brace is no longer the folder on disk. A plugin that maps the path onto another server
should not use it then. The bundled Plex, Jellyfin and Emby destinations map it through their free-text
`path_mapping` setting onto the path the media server sees.

## Step by step

<a id="1-scaffold-it"></a>
<a id="3-test-it"></a>
<a id="4-build-the-component"></a>
<a id="5-package-and-sign-it"></a>
<a id="7-publish-it"></a>

Scaffolding, testing, building, signing, installing and publishing are the same for every type. Follow
[Step by step](developing-a-plugin#step-by-step) with `--type notifier`. What is special to this type
is below.

<a id="2-make-it-yours"></a>

### Make it yours

- `src/lib.rs` builds the address and the JSON body and decides how an answer is treated: delivered, retry,
  unauthorised or refused.
- `src/guest.rs` holds `deliver`.
- `manifest.toml`: `[capabilities.net_http] domains`.

<a id="6-install-and-trust-it"></a>

### Try it

Once the plugin is [installed](developing-a-plugin#6-install-and-trust-it):

1. Create a target of the kind **Plugin destination** under [Notifications](notifications), with your
   destination and its token.
2. [Send a test](notifications#testing).

## Read next

- [Notification destinations](plugin-reference#notification-destinations) in the plugin reference:
  what the host does with each call, in full
- [Interface `notifier`](plugin-reference#interface-notifier): every function and type, generated
  from the contract
- [Developing a plugin](developing-a-plugin): the tools, translations, errors and limits
- [Packaging, signing and distribution](packaging-signing-and-distribution)
