# Third parties

This file says which outside companies may be in the path between people and their servers, how servers and clients enforce that, the security lock people see, and how a client detects TLS that ends before its server.

### 5.4 Third parties
Principle 10 is enforced with a shared list and two actions, `refuse` and `warn`.

#### The list
[third-party host list](../reference/third-party-hosts.md) (MIT) names hosts by category. An entry matches that domain and every subdomain, and the most specific entry wins. Each category has an action and a level.

**`refuse`** is enforced like plaintext, and no setting turns it off. Its categories are:

- vendor push;
- hosted messaging and SMS APIs;
- `platforms`: messaging platforms run by one company that are big tech, or whose chats aren't end-to-end encrypted, such as WhatsApp, Telegram, Discord, Bluesky's chat service;
- `platforms-e2ee`: messaging platforms run by one company that are end-to-end encrypted, such as Signal, Wire, Threema, and matrix.org, the big public Matrix server run by one organisation;
- public STUN/TURN and hosted media (LiveKit Cloud included);
- telemetry and ads;
- code, font and avatar CDNs;
- hosted AI and translation;
- big-tech services.

Their level is `compromised`, except `platforms-e2ee`, which is `middleman`. A server never contacts those hosts either, but a bridge to one, a member's bridged account on one, or a bridged chat with people on one is amber, because the company sees who talks to whom and not what is said.

**That holds only while the chat is end-to-end encrypted:** a bridged chat on such a host that isn't is `compromised`, because the company can then read it ([§10.7](../profiles/bridges.md#107-how-apps-show-bridged-conversations)). In short, one company is allowed when the chat is end-to-end encrypted (amber), and red when it isn't.

**`warn`** is allowed but shown to people. Its `level` says how much the provider can see, and so which lock it sets. **Anything that decrypts is red; a managed tunnel that keeps the encryption end to end is amber.**

| Category | Level | What the provider can see | Examples |
|---|---|---|---|
| `relay` | `middleman` (amber) | Who connects, when and how much; not what's said. TLS passes through to the server | Tailscale (Funnel included), ZeroTier, NetBird, ngrok TCP endpoints (`tcp.ngrok.io`), bore |
| `cloud` | `middleman` (amber) | The same, and it runs the hardware | AWS machines, Azure, DigitalOcean, Backblaze |
| `relay-decrypting` | `compromised` (red) | Every message: it terminates TLS | Cloudflare Tunnel (`trycloudflare.com`, `cfargotunnel.com`), ngrok HTTP endpoints, localtunnel, Serveo, Pinggy |
| `cloud-decrypting` | `compromised` (red) | Every message: it terminates TLS | Cloudflare's proxy (orange cloud), CloudFront, Akamai, Fastly, Azure Front Door, AWS load balancers |
| `hosting` | `compromised` (red) | Every message to a server hosted there; for a web client, it serves (and could change) the code | GitHub Pages, Vercel, Netlify, Fly.io, Heroku |

- A warned category without a level is treated as `compromised` (fail closed).
- A rented VPS that passes TLS through by SNI is the operator's own machine on a `cloud` host, so it is amber. The same VPS terminating TLS (Caddy or Pangolin in front) belongs at red, and the checks below catch it.

**`proxy_headers`** lists request headers added by third-party proxies and tunnels that terminate TLS in front of a server.

- A proxy that decrypted the request adds them, so their action is `warn` and their level `compromised`.
- Any client can send them too, so a server counts them only on authenticated requests, and reports a proxy only when at least two devices, or one device repeatedly (three sightings over at least a minute), came through it within the hour.
- A deployment with its own reverse proxy SHOULD strip these headers from incoming requests. A CDN in front of that proxy is then caught by the TLS-binding check below.

#### Changing the list
- A server MAY add entries, for example from its administration screen, and MUST NOT remove built-in ones.
- An added entry never softens the built-in list: when a built-in entry for the host or a parent domain refuses, or shows red where the added one would show amber, the built-in one wins. A server MAY refuse to store such an entry (`forbidden`).
- An added entry whose category the server doesn't know refuses (fail closed).

#### Matching
Hosts are compared lowercase, without a port or trailing dots, with IDNA applied:

- the ideographic and full-width dots (`。`, `．`, `｡`) are dots;
- compatibility forms such as full-width letters are their plain ones;
- a Unicode label matches its `xn--` form.

#### Endpoints
- `GET /blocked-hosts` (no token needed) returns `{version, categories: {name: {action, level, why}}, hosts: [{host, category, action, level, custom?}]}`.
- Admins use `PUT /admin/blocked-hosts/{host}` `{category, note?}` and `DELETE /admin/blocked-hosts/{host}`; built-in entries answer `forbidden`.
- `GET /tls-binding` (no token needed) is the server's signed statement of where the TLS of *this* connection ended (below). Responses carry `Cache-Control: no-store`.

Discovery carries `"third_party": {"refused": true, "list_version": "…", "hosts": N, "warnings": [{about, host?, listed?, provider?, category, level, detected?, why}]}`. In a warning:

- `about` is one of:
  - `server`, `media` or `push` for the server's own configured hosts;
  - `peer` for a federated server reached through a warned host ([§12.1](../profiles/federation.md#121-tiers-of-trust));
  - `proxy` when requests arrive through a third-party proxy or tunnel.
- `level` is `middleman` or `compromised`.
- A `proxy` warning has category `cloud-decrypting`, level `compromised`, and `detected`: the request headers that showed it (`["Cf-Ray"]`).

Clients take the worse of the warning's `level` and the level their own list gives its category, so a rewritten discovery document can't soften a category they know.

#### What servers must do
Servers MUST:

- never connect to a refused host. That covers push endpoints ([§6.7](../profiles/push.md#67-push-push-profile)), federated servers ([§12.1](../profiles/federation.md#121-tiers-of-trust)), and every redirect.
- refuse to start when their public URL is on a refused host.
- refuse with `transport.third_party` (403) any request whose `Origin` is on a refused host.
- report warned hosts and detected proxies in discovery `warnings`, with their level, and SHOULD log them.
- answer `GET /tls-binding`.

#### What clients must do
Clients MUST:

- refuse to sign in to a server on a refused host.
- refuse every request or socket to anything other than their server's origin (call media goes to the same server's media ports), and refuse refused hosts even then.
- drop refused ICE servers ([§6.9](../profiles/calls.md#69-calls-calls-profile)).
- enforce the union of the built-in list they ship with and the server's `GET /blocked-hosts`.
- before signing in to a server on a warned host, show who is in the path, and keep a visible indicator afterwards. The same applies to discovery `warnings`, and to a web client served from a warned host. When the provider decrypts, say so plainly: it can read every message, the password at sign-in and every file. It stays allowed, because the operator chose it.
- **show a security lock** wherever someone is signed in (the conversation list and every conversation, and during calls), as described next.

Web clients SHOULD also narrow their content security policy to the server's origin once it is known.

#### The security lock
The lock has five levels. Tapping it explains the level and names every party in the path. Colour is never the only signal: each level has its own shape and label, so it reads without colour.

| Level | Colour | Label | Shape | When |
|---|---|---|---|---|
| `local` | Dark green | Local only | A home mark | Everyone in the conversation is on this server, with no bridges and no bots that reach other hosts |
| `secure` | Green | Secure | A closed lock | Encrypted to the person's own server (calls included), and federated only with paired HFCP servers ([§12.1](../profiles/federation.md#121-tiers-of-trust)) |
| `platform` | Yellow | Another network | A lock with a globe or link mark | Members on another network (XMPP, Matrix), a bridge to a network that isn't big tech, an unverified (open-tier) HFCP server, or a bot that sends to other hosts |
| `middleman` | Amber | Third party in the path | A lock with a warning mark | Someone can see metadata, but not messages. A warned third party at level `middleman` in the path (a tunnel or cloud host that keeps TLS end to end): discovery `warnings`, a warned server or media host, or a federated server reached through one; or a bridge, account or remote server on an end-to-end encrypted service run by one company (`platforms-e2ee`: Signal, matrix.org) in a chat that is end-to-end encrypted. It sees who talks or connects, and when, not what's said |
| `compromised` | Red | Not secure | An open lock | No encryption (a server in test mode, [§5.1](05-transport.md#51-encryption)), a refused third party, a bridge to a big-tech platform, a bot or bridge that reaches refused hosts, a one-company service (`platforms-e2ee`) in a bridged chat that isn't end-to-end encrypted ([§10.7](../profiles/bridges.md#107-how-apps-show-bridged-conversations)), or a warned third party at level `compromised`: anything in the path that decrypts (a TLS-terminating tunnel, CDN or proxy, app hosting, a detected proxy, or the client's own check finding TLS terminated before the server). The decrypting ones stay allowed |

- **The worst level wins:** `compromised`, then `middleman`, `platform`, `secure`, `local`.
- **The account's lock** (the conversation list) comes from the client's own connection: `secure`, `middleman` (amber warnings, a user-installed certificate authority on the device) or `compromised` (a warning that decrypts, a failed TLS check, plaintext, a refused host).
  - Since clients refuse plaintext and refused hosts, red for those normally appears on the refusal screen itself; a client that is somehow connected that way MUST stay red until it is not.
  - Red through a provider that decrypts is a working session: the lock names the provider ("Not secure · Cloudflare") and its sheet says it can read every message.
- **A conversation's lock** is the worse of the account's lock and the conversation's `security` ([§6.2](06-objects.md#62-conversation)), which the server computes from the conversation's parties: other servers and networks ([§12](../profiles/federation.md#12-federation-federation-profile)), bridges ([§10.7](../profiles/bridges.md#107-how-apps-show-bridged-conversations)) and bots ([§11.8](../profiles/bots.md#118-how-apps-show-bots)). A red conversation doesn't turn the rest of the app red.

**Loopback test-mode display exception.** A client MAY show a server in test mode ([§5.1](05-transport.md#51-encryption), `"insecure": true`) as a normal secure connection, with no test-mode banner and no red for the plain HTTP, when both of these hold:

- the server address's host, parsed from the URL and matched exactly, is a loopback address: `localhost`, `127.0.0.0/8` or `::1` (`[::1]`);
- the discovery `api` is on loopback too (or https).

Look-alike names (`localhost.example.com`, `127.0.0.1.nip.io`), `0.0.0.0` and URLs with userinfo never count.

Loopback traffic never leaves the device (a phone can reach a laptop's server through `adb reverse` over the USB cable), which is why browsers also treat localhost as a secure context. This is a testing aid, not a security claim:

- the server still needs its explicit test mode;
- clients that refuse plain HTTP keep refusing it;
- there is no TLS for the client's own check (below) to examine;
- every other reason the lock drops (third parties, refusals, other parties in the conversation) still applies.

#### Detecting TLS termination
Discovery passes through any proxy in front of the server, which could rewrite it, so the server signs what it knows with its long-term Ed25519 key (the federation key, [§12.2](../profiles/federation.md#122-identity-and-pairing); a server makes one whether or not federation is on).

`GET /tls-binding` → `{v: 1, key, fingerprint, host, tls, binding?, spki, time, sig}`

| Field | Meaning |
|---|---|
| `tls` | Who ended this connection's TLS. `server`: the server itself. `proxy`: a trusted reverse proxy on the operator's own machine ([§5.1](05-transport.md#51-encryption)). `none`: test mode. On a `pinned` local address ([§4.1](04-discovery.md#41-addresses-one-server-several-ways-to-reach-it)) it is `server` |
| `binding` | With `server`, the connection's TLS 1.3 channel binding (RFC 9266 `tls-exporter`: label `EXPORTER-Channel-Binding`, empty context, 32 bytes), base64url. Never with TLS 1.2 (a server that terminates TLS itself speaks only TLS 1.3) |
| `spki` | `sha256/<base64>` hashes of the SubjectPublicKeyInfo of the certificates the server or its own proxy serves. With `proxy` it MUST NOT be empty. On a `pinned` local address it lists that address's own certificate |
| `host` | The Host the request named |
| `time` | The server's Unix time. With `host`, it keeps a statement from being replayed for another host or later |
| `sig` | Ed25519, base64url, over the lines below |

```
HFCP-TLS-v1
<host, lowercased, as the request named it>
<tls>
<binding, or ->
<spki, sorted, comma-separated, or ->
<Unix time>
```

**Nonce.** A client SHOULD add `?nonce=`, 16 to 64 random base64url characters, new for each request. The server returns it as `nonce`, with `nonce_sig`: Ed25519 over the same lines with `HFCP-TLS-v2` as the first and the nonce added as the last. `sig` stays as it is, so older clients notice nothing; an older server ignores the parameter. A nonce that isn't in this form is `bad_request`.

**Clocks.** The server's clock can be years off: a small board without a battery clock starts in the past after a power cut, and without internet nothing sets it, which is when local access is needed. So a client accepts a statement as current when any of these holds:

- its `binding` equals the client's own;
- `nonce_sig` is valid for the nonce it just sent;
- on a `pinned` address ([§4.1](04-discovery.md#41-addresses-one-server-several-ways-to-reach-it)), the certificate it saw has a pin it already held and the statement lists it.

Only failing all of them does it compare `time` with its own clock.

**Which key.** The client checks `sig` against a key it **already holds**: one pinned from a QR code on the admin's screen, or a fingerprint the person compared (verified), or failing that the key from its first successful check (first use). It never trusts `key` in the response on its own.

**Once it holds a key, the check fails closed.** Any statement it can't account for is `compromised` ("TLS ends before your server"), never unchecked:

- a missing or invalid `sig`, a `host` other than the one it asked (ports and case aside), or, when nothing under "Clocks" shows that it is current, a `time` more than 5 minutes from its own clock;
- `server` when its own connection isn't TLS 1.3, or without a `binding`;
- `proxy` with an empty `spki` (or an empty pin in it), or when it asked over plain HTTP;
- `none` when it asked over TLS (the server got plain HTTP from something in between), or an unknown `tls`.

**Reading the result.**

- `server`: the client computes the binding of its own connection.
  - **Equal** means one TLS session from the device to the server: nothing in between decrypted it.
  - **Different** means two sessions, so something terminated TLS: the lock is `compromised` ("TLS ends before your server").
  - A device that can't read its own connection's binding stays unchecked.
- `proxy`: the client compares its leaf certificate's SPKI with `spki`.
  - A different key means someone else terminated TLS: `compromised`.
  - The same key is consistent with the operator's own proxy, but not proof (the operator may have given that key to a provider).
- A statement whose `key` isn't the pinned key is `compromised` ("server key changed") until the person checks the fingerprint again or signs in afresh.
- Only a match against a **verified** key may lower a host the list marks as decrypting to `middleman` for that device (an ngrok TLS endpoint on an `ngrok.app` name passes TLS through). A first-use key can raise the lock to red, never lower it: if the first contact already went through a decrypting proxy, the pinned key may be the proxy's own.

#### Limits of the check
- Browsers expose neither the certificate nor the TLS exporter to scripts, so web clients can't run this check; they rely on the list and on the server's `proxy_headers` detection. A web client loaded through a decrypting proxy can't defend itself at all: the proxy serves its code.
- Android exposes the exporter from Android 10 (API 29), for the platform's TLS sockets only; older devices compare nothing for `server` and fall back to the list.
- Behind the operator's own reverse proxy there is no binding, only the SPKI comparison, which a provider holding the operator's own certificate key passes.
- A proxy can block `GET /tls-binding`; that leaves the device unchecked, not green. A proxy can't forge a passing answer without the server's key.
- `proxy_headers` detection is a heuristic: a provider might strip its headers, and a signed-in device (or two) can still send them, making everyone's lock red for up to an hour; an unauthenticated request never counts. It never makes a lock better.
- A server behind its own proxy that doesn't publish that proxy's pins (`spki` empty) makes every device's check fail closed: the operator must configure them.
- The host list only knows provider names. An orange-cloud Cloudflare hostname is the operator's own domain; only the headers and the binding check reveal it.
- None of this hides metadata from an amber provider: who connects, when and how much stay visible.

#### Bridges and bots
**Bridges** ([§10](../profiles/bridges.md#10-bridges-bridges-profile)) are the bounded exception. A bridge MAY reach the network it bridges (WhatsApp's servers for a WhatsApp bridge) and nothing else on the list. Apart from a built-in bridge ([§10.10](../profiles/bridges.md#1010-built-in-bridges)), the server itself never does; a built-in bridge's connections are confined to the hosts in its `reaches`, refused ones only with an admin's approval, as for any bridge. Conversations through a bridge are marked as outside this guarantee.

**Bots** ([§11](../profiles/bots.md#11-bots-bots-profile)) are a second, smaller exception: a bot is a program its owner runs, and it may send what it reads to the hosts its owner declares (`reaches`). A bot that declares a refused host needs an admin's approval to join conversations, and those conversations show it.
