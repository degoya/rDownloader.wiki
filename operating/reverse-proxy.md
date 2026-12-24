# Reverse proxy

A reverse proxy is a program that stands in front of rDownloader and encrypts the connection. You need one
to reach rDownloader from outside your home network. At home you do not need it.

> **Never open rDownloader's port 8710 to the internet.** rDownloader has no encryption of its own. Without
> a proxy, your password would travel in plain text.

## In three steps

1. Set up one of these in front of rDownloader:
   - [Caddy](#caddy): the simplest. It gets the certificate by itself
   - [nginx](#nginx)
   - [Traefik](#traefik)
   - [Cloudflare Tunnel](#cloudflare-tunnel): you open no port at all
   - DSM's own proxy on a Synology: see [Synology NAS](synology#4-access-from-outside-the-nas)
2. Open **Settings → Security → Reachability & reverse proxy** in rDownloader and enter:
   - **External URL**: the address you type from outside, for example `https://rd.example.com`
   - **Trusted proxies**: the address of the proxy. On the same machine that is `127.0.0.1`,
     [in Docker](#in-docker) the container network
3. Open the address from outside, for example from a phone on mobile data. You should see the login page.
   Under **Settings → Security → Sessions** stands the address of the phone, not that of the proxy.

**Before you go online**, set a strong administrator password and a second factor: a passkey or an
authenticator app. See [Accounts, sessions and permissions](accounts-sessions-and-permissions).

If something is wrong, look under
[What goes wrong when it is not configured](#what-goes-wrong-when-it-is-not-configured).

## Caddy

Put this into the `Caddyfile`:

```caddyfile
rd.example.com {
    reverse_proxy 127.0.0.1:8710 {
        flush_interval -1   # do not buffer the live updates
    }
}
```

In rDownloader: **External URL** `https://rd.example.com`, **Trusted proxies** `127.0.0.1`.

### DynDNS and Let's Encrypt with Caddy

At home your internet address usually changes. A DynDNS name always points at the current one. Caddy gets a
free certificate from Let's Encrypt for this name and renews it.

1. **Get a DynDNS name**, for example `rd.example.dyndns.org`. Most routers keep it up to date. On a
   FRITZ!Box it is under *Internet → Permit Access → DynDNS*, or use its MyFRITZ! name. Otherwise your
   DynDNS provider has a small program for it.
2. **Forward two ports in the router** to the machine with Caddy. On a FRITZ!Box this is under *Internet →
   Permit Access → Port Sharing*. Never forward port 8710.
   - TCP **443** for the encrypted connection
   - TCP **80**, because Let's Encrypt checks the name there. Caddy sends everything else on to the
     encrypted address
3. **Start Caddy** with the `Caddyfile` above and your DynDNS name in it. On Linux the package `caddy` runs
   as a service. On Windows, run `caddy run` in the folder of the file, or install it as a service.
4. **Enter the address in rDownloader**: **External URL** `https://rd.example.dyndns.org` and **Trusted
   proxies** `127.0.0.1`. If Caddy runs on another machine, enter the address of that machine.
5. **Test it from outside**, as in [step 3 above](#in-three-steps).

**If port 80 is blocked** by your provider, Caddy can prove the name over DNS. For that you need a Caddy
with the module of your DNS provider, an API token from it, and the line `tls { dns <provider> … }`. Not
every DynDNS service offers this.

**If you have no public IPv4 address** (DS-Lite or carrier-grade NAT), port forwarding does not work with
IPv4. Then either

- use IPv6: the name needs an AAAA record, and the router has to open the port for the machine's IPv6
  address, or
- use a [Cloudflare Tunnel](#cloudflare-tunnel).

## nginx

```nginx
server {
    listen 443 ssl;
    server_name rd.example.com;

    location / {
        proxy_pass http://127.0.0.1:8710;
        proxy_set_header Host              $host;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;   # not read; the scheme comes from external_url

        # The live updates are one long answer. Without these lines they arrive in bursts,
        # or the connection is closed after 60 seconds.
        proxy_buffering off;
        proxy_read_timeout 1h;
        proxy_http_version 1.1;
    }
}
```

In rDownloader: **External URL** `https://rd.example.com`, **Trusted proxies** `127.0.0.1`.

### Under a path

rDownloader can also run at an address such as `https://rd.example.com/downloads`. The proxy has to **pass
the path on unchanged**:

```nginx
location /downloads/ {
    proxy_pass http://127.0.0.1:8710;   # no path at the end: the prefix is passed through
    # …the same headers as above
}
```

Enter the **External URL** with the path: `https://rd.example.com/downloads`. Everything then works below
this path, the API, the live updates and the MCP address included.

## Traefik

```yaml
http:
  routers:
    rdownloader:
      rule: "Host(`rd.example.com`)"
      service: rdownloader
      tls: {}
  services:
    rdownloader:
      loadBalancer:
        servers:
          - url: "http://127.0.0.1:8710"
        responseForwarding:
          flushInterval: "1ms"   # the live updates again
```

In rDownloader: **External URL** `https://rd.example.com`, **Trusted proxies** the address Traefik connects
from.

## In Docker

If rDownloader runs in a container, requests come from the **container network**, not from `127.0.0.1`.
Enter `172.16.0.0/12` as trusted proxy. From a trusted proxy, rDownloader accepts who the visitor is. The range
covers Docker's usual networks. `docker network inspect` shows the exact range, and the proxy's log shows
the address of each request.

## Cloudflare Tunnel

The program `cloudflared` connects from your machine to Cloudflare. You open no port, and Cloudflare takes
care of the encryption.

1. Point the public name at rDownloader. Either in the tunnel's configuration file:

   ```yaml
   ingress:
     - hostname: rd.example.com
       service: http://127.0.0.1:8710
     - service: http_status:404
   ```

   or in the Zero Trust dashboard, with the service `HTTP` and `127.0.0.1:8710`.
2. Open rDownloader **not** through the tunnel, but at `http://127.0.0.1:8710` on its own machine or at its
   address in your network. Through the tunnel you still see *rDownloader does not answer to this host
   name*.
3. Under **Settings → Security → Reachability & reverse proxy**, enter:
   - **External URL** `https://rd.example.com`. If you already use another address there, put
     `rd.example.com` under **Allowed host names** instead.
   - **Trusted proxies** `127.0.0.1`. If `cloudflared` runs in a container, enter its
     [container network](#in-docker).

Without the trusted proxy, all visitors have the same address in the session list and share one limit for
failed sign-ins. You always sign in through the tunnel, even if the login is switched off for this computer.

**A second lock:** with *Cloudflare Access*, visitors sign in at Cloudflare first. A stranger then never
sees rDownloader's login page. rDownloader's password is still needed. Programs such as the browser
extension, Sonarr, Radarr or the command line cannot sign in there. Give them an Access service token if
they can send one, or let them use the address in your network.

## The settings

![Settings → Security on its Reachability & reverse proxy tab, beside Sign-in and Sessions: the web interface port with its restart note, the external URL, the allowed host names and the switch that accepts local network names](images/screenshots/75-settings-security-reverse-proxy.png)

All of them are under **Settings → Security → Reachability & reverse proxy** and apply as soon as you save.
Only **Web interface port**, on the same card, waits for a restart.

| Setting | What to enter |
| --- | --- |
| **External URL** (`external_url`) | The address from outside, with `https://` and the path if there is one |
| **Trusted proxies** (`trusted_proxies`) | Addresses or ranges of your proxies: `127.0.0.1`, `10.0.0.0/8`, `fd00::/8`. Empty by default |
| **Allowed host names** (`allowed_hosts`) | Further names you open rDownloader by, see [below](#allowed-host-names) |
| **Session cookie** (`cookie_security`) | **Automatic** is almost always right |

**Trusted proxies:** a proxy tells rDownloader in the header `X-Forwarded-For` who the visitor is.
rDownloader believes this only from the addresses you list. **List only your own proxies.** Anyone else in
the list could pretend to have any address.

**Session cookie:** the cookie keeps you signed in. The setting decides whether the browser sends it only
over encrypted connections.

- **Automatic** (`auto`) follows the external URL.
- **Always Secure** (`always`) is for a proxy that encrypts although the external URL says `http`.
- **Never Secure** (`never`) is for plain `http` in your home network. With *Always Secure*, the browser
  would drop the cookie there.

`rdownloader doctor` shows the settings in force and warns if something is missing.

### Allowed host names

rDownloader answers only to names it knows. This protects you from websites that try to reach rDownloader
through your browser (*DNS rebinding*). These always work:

- an **IP address**, such as `http://192.168.1.20:8710`
- **`localhost`** and names that end in `.localhost`
- **names that exist only at home**: without a dot (`nas`, or the Docker service name `rdownloader`), or
  with `.local`, `.home.arpa` or `.internal` at the end
- the name in the **external URL**

Any other name, such as `nas.lan` or `downloads.example.org`, is refused with `403` and
`request.host_not_allowed`. To allow it:

1. Open rDownloader by its IP address.
2. Enter the name under **Allowed host names**, one per line, without `http://` and without a port.

In the browser, a refused name shows a short page that explains this.

Another device in your network could pretend to have a name that exists only at home. If you do not want to
trust these names, switch off **Accept local network names**. You then have to allow each of them. The
switch is on by default.

### The login behind a proxy

If you switch the administrator login off, that applies **only on the machine rDownloader runs on**. Through
a proxy and from other devices you always sign in.

> **The proxy on the same machine has to send `X-Forwarded-For`.** Without it, rDownloader takes every
> visitor for you. If the login is switched off, everybody who comes through the proxy is then the
> administrator.

The proxies above all send it. **Settings → Security** warns you while the login is off and a proxy or an
external URL is set. The safe way is to leave the login on.

### Passkeys need the external URL

A passkey belongs to one address and works only there.

- **Without an external URL, passkeys work only at `http://localhost:<port>`**, not at
  `http://127.0.0.1:8710`.
- **If you change the external URL, the old passkeys stop working.** A new subdomain, or `https` instead of
  `http`, counts as a change too. Sign in with your password and add them again.

## What goes wrong when it is not configured

| What you see | What to do |
| --- | --- |
| All devices have the same address in the session list, and failed sign-ins block everybody | Enter the proxy under **Trusted proxies** |
| After signing in, the login page comes back | The connection is plain `http`, but the cookie needs `https`. Correct the external URL or **Session cookie** |
| The page is blank under a path | Enter the external URL with the path |
| `403` with `request.host_not_allowed` | [Allow the name](#allowed-host-names) |
| `403` with `request.cross_site_refused` | See [Changes from another site's page](#changes-from-another-sites-page) |

### Changes from another site's page

rDownloader refuses changes that a page of another website sends through your browser. That stops a foreign
page from installing a plugin, for example. The code is `request.cross_site_refused`.

If this hits you on your own address, your browser is probably old, or you use a port other than 80 or 443.
Set the **external URL**, or let the proxy pass the name on (`proxy_set_header Host $host`). Scripts and
command-line programs are not affected.

<a id="what-is-deliberately-not-supported"></a>

## What does not work

- **Signing in at the proxy instead of in rDownloader** (forward-auth). Whoever reaches rDownloader past the
  proxy would then be in without a password. If you want to sign in with the same account everywhere, use
  [an identity provider](sign-in-with-an-identity-provider).
- **Removing the path in the proxy.** Pass the path on and enter it in the external URL.

## Technical notes

- rDownloader listens only on `127.0.0.1` by default. In the container it listens on every address.
- It sets no time limit for a client to send its headers. This is another reason for a proxy, which does.
- If a request has several `X-Forwarded-For` or `Forwarded` lines, they are read as one list.
- The live updates are Server-Sent Events, not WebSockets.
- Notifications on a phone (Web Push) need `https`.

## Related pages

- [Accounts, sessions and permissions](accounts-sessions-and-permissions)
- [Sign in with an identity provider](sign-in-with-an-identity-provider)
- [Docker and NAS](docker-and-nas)
- [Security and privacy](security-and-privacy)
- [Diagnostics and maintenance](diagnostics-and-maintenance#rdownloader-doctor)
