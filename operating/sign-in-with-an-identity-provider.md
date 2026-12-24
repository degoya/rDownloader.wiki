# Sign in with an identity provider

An identity provider is a service that signs you in to several programs with one account. If you run one, such
as **Authentik**, **Authelia**, **Keycloak** or **Pocket ID**, you can use it for rDownloader too. Any provider
with OpenID Connect works. This is optional and off until you set it up.

There is still **one administrator**. You link exactly one account at the provider, and every other one is
refused. The password stays as the way back.

In short: [register rDownloader at the provider](#setting-up-the-provider), enter its data in
[rDownloader](#configuring-rdownloader), then [link your account](#linking-your-account).

## What you need

- **An external URL** under **Settings → Security → Reachability & reverse proxy**. The provider sends your
  browser back to this address. Without it, the provider cannot be switched on. See
  [Reverse proxy](reverse-proxy).
- **A provider reachable over `https`** (plain `http` only on the same machine), offering the
  authorization code flow with **PKCE (S256)** and signing its ID tokens with **RS256, PS256, ES256
  or EdDSA**. rDownloader is a *confidential* client: it gets a client ID and a client secret.
- If the provider's certificate comes from your own CA, add the CA under
  **Settings → Network → Proxies & TLS** (custom CA).

## The redirect URI

Open **Settings → Security → Sign-in → Sign in through an identity provider**. The card shows the
**redirect URI**, the address you register at the provider. It is always

```text
<external URL>/api/v1/auth/oidc/callback
```

for example `https://downloads.example.com/api/v1/auth/oidc/callback`, or
`https://example.com/downloads/api/v1/auth/oidc/callback` below a path. If you change the external URL later,
register the new address at the provider too.

## Setting up the provider

Create one client (an *application*, a *provider*) for rDownloader at your provider. Whatever it
is called there, you need three things back: the **issuer**, the **client ID** and the **client
secret**.

### Authentik

1. **Applications → Providers → Create → OAuth2/OpenID Provider.**
2. **Client type: Confidential.** **Redirect URIs/Origins:** *Strict*, the redirect URI above.
3. **Signing Key:** choose a certificate (the self-signed one is fine). Without one Authentik signs
   with the client secret (HS256), which rDownloader never accepts.
4. Create an **Application** for the provider and note its slug. The issuer is
   `https://auth.example.com/application/o/<slug>/` — **with** the trailing slash.

### Authelia

Add a client under `identity_providers.oidc.clients`:

```yaml
- client_id: rdownloader
  client_name: rDownloader
  client_secret: '$pbkdf2-sha512$...'   # the hash; rDownloader gets the plain secret
  public: false
  authorization_policy: two_factor
  require_pkce: true
  pkce_challenge_method: S256
  redirect_uris:
    - https://downloads.example.com/api/v1/auth/oidc/callback
  scopes: [openid, profile, groups]
  grant_types: [authorization_code]
  response_types: [code]
  token_endpoint_auth_method: client_secret_basic
```

The issuer is Authelia's own address, `https://auth.example.com` — **without** a trailing slash.

### Keycloak

1. **Clients → Create client**, type **OpenID Connect**, a client ID such as `rdownloader`.
2. **Client authentication: On**, **Standard flow: On**; nothing else is needed.
3. **Valid redirect URIs:** the redirect URI above.
4. **Advanced → Proof Key for Code Exchange Code Challenge Method: S256.**
5. The secret is on the **Credentials** tab. The issuer is
   `https://keycloak.example.com/realms/<realm>`.

For a group condition, add a client scope named `groups` with a *Group Membership* mapper (token
claim name `groups`, *Full group path* off) and assign it to the client.

### Pocket ID

1. **OIDC Clients → Add OIDC Client**, a name, the redirect URI as **Callback URL**.
2. Leave **Public client** off; PKCE is used either way.
3. Copy the client ID and secret. The issuer is Pocket ID's own address, `https://id.example.com`.

## Configuring rDownloader

In the card, fill in:

- **Issuer** — exactly as the provider states it; the trailing slash is part of it. rDownloader
  reads `<issuer>/.well-known/openid-configuration` and refuses a document that names another
  issuer.
- **Client ID** and **Client secret.** The secret goes into the encrypted secret store and is
  never shown again; leave the field empty later to keep it.
- **Name on the sign-in button** — *Authentik*, *Pocket ID*, whatever you recognise.
- **Group claim** and **Group** (optional) — see below.
- **Sign out at the provider too** (optional) — see below.

Type the **password** and press **Save**. rDownloader asks the provider at once. If something does not fit, you
see the reason now and not at your first sign-in.

### Linking your account

Saving is not enough. The provider has to show once which account is yours:

1. Type the password and press **Link an account**. Your browser goes to the provider.
2. Sign in there with the account that should be the administrator. You come back and see *Account linked*.

From then on, the sign-in screen offers **Sign in with <name>**. If your session in rDownloader ends in between,
nothing is linked.

rDownloader remembers the permanent identifier of the account, not its name or email address, because those can
change. **If you change the issuer or the client ID, the link ends.** Link the account again afterwards.

### A group condition

With **Group claim** `groups` and **Group** `rdownloader-admins`, the linked account must *also*
be in that group at the provider. If you remove it from the group, it can no longer sign in here. **A group alone
never makes anybody the administrator.** rDownloader asks for the claim's name as a scope. That fits Authelia,
Authentik and Pocket ID. In Keycloak, give the client scope the same name.

### Signing out at the provider too

Off by default: signing out of rDownloader then ends only the session here, and your other
services stay signed in. Switched on, signing out also sends the browser to the provider's sign-out
page; some providers ask before they end their own session.

## Signing in

Press **Sign in with <name>** on the sign-in screen, sign in at the provider, and you land where
you were. The session is rDownloader's own, with the limits under **Settings → Security → Sessions**. Nothing the
provider issues is kept. You are not asked for rDownloader's authenticator code; the provider's own second
factor counts.

If somebody signs in at the provider with another account, the sign-in screen says that this
account is not the administrator and names the account the provider reported, so you can tell
which one it was.

## Switching the password sign-in off

> **If the provider fails, only a passkey or a [command on the computer itself](#the-way-back) lets you in
> again.**

Once the provider works, you can remove the password from the sign-in screen:

1. Sign in **through the provider**. This proves that it works; from another session it is not possible.
2. Press **Switch password sign-in off** in the card and type the password.

While it is off:

- Signing in works through the provider and with a **passkey**.
- The password still confirms changes in the settings.
- Removing the provider, changing its issuer, client ID or group condition, and unlinking are
  refused, because each would leave you without the provider.

## The way back

Only the computer rDownloader runs on can turn the password sign-in back on. There is no button for it, so that
no stolen session or token can do it:

```sh
rdownloader auth password-login on
```

It works while rDownloader is running and while it is stopped; then it counts from the next start. Add
`--database` if your database is not in the usual place.

- **Docker:** `docker exec rdownloader rdownloader auth password-login on`
- **Windows (installed):** run it from the installation folder, like `rdownloader stop`.

Use it when the provider is down, its certificate expired, or the client was deleted. The audit
log records it as *Password sign-in switched*.

## When it does not work

| The message says | What to check |
| --- | --- |
| *needs the external URL* | Set the external URL under **Security → Reachability & reverse proxy**. |
| *speaks for another issuer* | The issuer field: copy it from the provider's discovery document, trailing slash and all. |
| *does not offer PKCE with S256* | Switch PKCE (S256) on for the client at the provider. |
| *signs with no algorithm rDownloader accepts* | Give the client a signing key (Authentik: *Signing Key*); HS256 is never accepted. |
| *could not be reached* | The provider's address from the rDownloader host; a private CA under **Network → Proxies & TLS**. |
| *did not accept the sign-in code* | The client ID and secret, and that the redirect URI registered is exactly the one shown. |
| *did not pass the checks* | The rDownloader host's clock, and that the token is meant for this client. The service log names which check failed. |
| *has expired or was started in another browser* | Start the sign-in again from the same browser, within ten minutes. |
| *is not the administrator* | You are signed in at the provider with another account — sign out there first. |

Every sign-in through the provider, accepted or refused, is in the **audit log** (*Audit log* in
the sidebar), by the step that refused it. No code, token or other account's identifier ever is.

## What rDownloader checks

- The redirect URI comes only from the external URL you set, never from what a request says.
- The provider's discovery document names the configured issuer byte for byte, and every address
  in it is `https` (or on this machine).
- The authorization code is redeemed once, with the PKCE verifier and the client secret, and only
  for the browser that started the sign-in — a sign-in link opened in another browser, or one from
  the history, is refused.
- The ID token is signed with RS256, PS256, ES256 or EdDSA by a key the provider publishes, never
  with `none` or an HMAC; it names the issuer, this client and this sign-in's nonce, and its times
  are current within a minute either way.
- The account is the linked one, and in the group when a group condition is set.
- A provider that rotates its keys needs no restart; an unknown key makes rDownloader fetch the key
  set again at most once every five minutes.

## Related pages

- [Accounts, sessions and permissions](accounts-sessions-and-permissions)
- [Reverse proxy](reverse-proxy)
- [Security and privacy](security-and-privacy)
