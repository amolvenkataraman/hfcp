# Discovery

This file defines the discovery document, how a client finds a server, and how one server can be reached at several addresses, local ones included.

## 4. Discovery
`GET /.well-known/hfcp`

```json
{ "hfcp": "0.1", "version": "0.1", "api": "https://chat.home.example/v1",
  "server": { "name": "example-server", "version": "0.1.0" },
  "domain": null,
  "registration": "closed",
  "push": { "vapid_key": "BN3x…", "hosts": ["ntfy.home.example"] },
  "profiles": ["core", "media", "search", "admin", "push", "calls", "bridges", "bots"],
  "calls": { "v": 2, "udp": 7882, "tcp": 7881, "recording": "anyone" },
  "third_party": { "refused": true, "list_version": "2026-12-15.1", "hosts": 289, "warnings": [] },
  "bots": { "create": "admins" },
  "xmpp": { "domain": "home.example", "groups": "groups.home.example", "ports": { "starttls": 5222, "direct_tls": 5223 }, "federates": false },
  "features": ["edit", "delete", "reactions", "replies", "read", "files", "shared_history", "ephemeral", "search", "calls", "bots"],
  "federation": { "key": "ed25519:9a3F…", "fingerprint": "3f1a:…", "url": "https://chat.home.example/v1",
                  "tiers": ["paired"], "features": ["edit", "delete", "reactions", "replies", "read", "files"] },
  "limits": { "group_size": 50, "upload_bytes": 26214400, "upload_quota_bytes": 2147483648 } }
```

| Field | Meaning |
|---|---|
| `version` | The protocol version (the same as `hfcp`) |
| `api` | The absolute URL that every later request goes to |
| `domain` | The server domain, or `null` for a fully local server |
| `registration` | `open` or `closed` (accounts made by the admin). See below |
| `push.vapid_key` | The server's Web Push application server key ([§6.7](../profiles/push.md#67-push-push-profile)), present when the Push profile is |
| `profiles` | The profiles the server implements ([§2](02-profiles.md#2-profiles)) |
| `calls` | Present when the Calls profile is on ([§6.9](../profiles/calls.md#69-calls-calls-profile)). `v` is the profile version (2: media through this server, negotiated on the WebSocket). `udp` and `tcp` are the media ports, for information (the addresses come in each offer). `recording` is who may record a call: `anyone` in it, its `starter`, or `off` |
| `third_party` | Described in [§5.4](05-third-parties.md#54-third-parties) |
| `bots` | Bots profile: who may create bots ([§11.1](../profiles/bots.md#111-creating-and-managing-bots)) |
| `xmpp` | XMPP profile: the XMPP domain, the groups service, and the ports XMPP apps (and, when `federates` is true, other XMPP servers) connect to ([§14.1](../profiles/xmpp.md#141-turning-it-on)) |
| `features` | The features the server implements ([§2.1](02-profiles.md#21-versions-and-features)) |
| `federation` | Federation profile: the server's federation key and its fingerprint, the URL other servers reach it at, the tiers it allows (`paired`, `open`) and the features it carries across servers ([§12](../profiles/federation.md#12-federation-federation-profile)) |
| `limits.group_size` | The largest group, set by the admin (default 50) |
| `insecure` | `"insecure": true` is added by a server in test mode ([§5.1](05-transport.md#51-encryption)). Clients MUST show a persistent warning when they see it |
| `tls` | Added by a server behind its own TLS-terminating proxy. See below |

- **Registration.** Clients hide sign-up when `registration` is `closed`. Servers SHOULD default to `closed`. A server MAY refuse to start with it `open` on an address others can reach unless its operator opts in explicitly.
- **Proxy pins.** A server behind its own TLS-terminating proxy adds `"tls": {"proxy_pins": "ok"|"missing"|"unreadable"}`. Anything but `ok` means `GET /tls-binding` carries no `spki` for the proxy, so clients will show TLS as ending before the server (red, [§5.4](05-third-parties.md#54-third-parties)). They SHOULD say it is the server's configuration (the proxy's certificate isn't pinned) rather than a third party.
- **Bridges** belong to one person each, so discovery doesn't list them: a person's own are in `GET /me/bridges` ([§10.1](../profiles/bridges.md#101-setting-up-a-bridge)).

**Finding a server.** A client starts from the address the user types, such as `chat.home.example` or `https://chat.home.example:8443`.

1. Without a scheme it uses `https://`, and it MUST NOT fall back to `http://` on its own.
2. It fetches `/.well-known/hfcp` from that origin.
3. It sends every later request to the absolute `api` URL. The WebSocket is `api` with `https` replaced by `wss`, plus `/ws`.

### 4.1 Addresses: one server, several ways to reach it
A server in someone's home should keep working for the people in that home when the internet is down. So a server MAY be reachable at several addresses at once: its public one, and **local** ones on the LAN or a VPN.

They all lead to the same server, with the same accounts, tokens, events and `seq`. What makes them the same server is its long-term Ed25519 key ([§5.4](05-third-parties.md#54-third-parties), [§12.2](../profiles/federation.md#122-identity-and-pairing)), which signs `GET /tls-binding` on every address.

Federation and bridges may be down without the internet; they fail on their own and never hold up local chats.

**Learning them.** `GET /addresses` (a person's token; bots and bridges get `forbidden`):

```json
{ "key": "ed25519:9a3F…", "fingerprint": "3f1a:…",
  "public": "https://chat.home.example", "api": "https://chat.home.example/v1",
  "addresses": [
    { "kind": "pinned", "url": "https://192.168.1.10:8443", "spki": ["sha256/…"], "cert_sha256": "4F:0A:…" },
    { "kind": "public_cert", "url": "https://chat.home.example", "connect": "192.168.1.10:443" } ] }
```

| Field | Meaning |
|---|---|
| `key`, `fingerprint` | The server's identity |
| `public` | The origin others reach the server at, or `null` when it has none (a loopback or test address) |
| `api` | Discovery's `api` at the public address, the prefix of file URLs. A server without a public address still gives `api`, because its file URLs begin with it, though nobody can connect there |
| `addresses` | The server's local addresses, each with a `kind` and a `url` |

- **`pinned`:** the server itself listens there with TLS 1.3 and its own certificate, normally self-signed, so no name, DNS or certificate authority is needed.
  - `spki` lists the certificate's public-key hashes (the form of [§5.4](05-third-parties.md#54-third-parties)).
  - `cert_sha256` is the SHA-256 of the whole certificate, as browsers show it, for a person to compare.
  - The server terminates this TLS itself, so the channel-binding check ([§5.4](05-third-parties.md#54-third-parties)) works in full.
- **`public_cert`:** the server's normal name and publicly trusted certificate, reached at a local IP address (`connect`, `ip:port`).
  - The client connects to that IP address, but keeps the name in `url` for SNI, `Host` and the whole certificate check, as if a local DNS server had answered.
  - When `connect`'s port isn't the one in `public`, `url` carries it.
- **A VPN address is an address like any other.** A server MAY have no address that works from the public internet at all: its public name resolves only to a LAN or VPN address, or it has only `pinned` ones, and people sign in for the first time at home or on the VPN. Nothing in this protocol needs a forwarded port, except other servers reaching this one ([§12](../profiles/federation.md#12-federation-federation-profile)).
- **`via`** (optional): the third-party list's entry ([§5.4](05-third-parties.md#54-third-parties)) for the company that runs the VPN an address belongs to (`"ts.net"`). While a client uses such an address it shows the lock of that entry's category. A VPN the operator runs themselves (WireGuard) is not a third party: no `via`, and no change to the lock.
- **`via_unknown`** (optional, `true`): the address is in `100.64.0.0/10`, which Tailscale and others use, and the server can't tell whose VPN it is (it runs in a container, for example).
  - The lock is then `middleman`, and the client says that it is unknown, not that a company is there.
  - A server that has the address on an interface of its own knows, and its operator can say that the VPN is their own.
- A client also goes by the address itself: a host name on its own third-party list (`box.tail1234.ts.net`) counts as `via` whatever the server says, and an address in `100.64.0.0/10` that the list doesn't have (typed at sign-in, say) counts as `via_unknown`.
- **Never in public.** Local addresses describe the inside of someone's home, so a server MUST NOT put them in discovery, `GET /tls-binding` or any other answer that needs no token.
  - That includes the TLS handshake: a certificate the server makes for its own listener names no address, and doesn't depend on SNI.
  - The listener answers only connections made to a local address it hands out (or, in a container, to a private one), never those to a public address of the same machine.
- **Keeping the list.** Clients SHOULD read the list after signing in and on every reconnect, and replace what they kept.
  - A client that signed in at an address with the server's own certificate takes `public` as the server's address once the list names the key it holds, whether or not the list has the address it used (a name on the router).
  - It keeps that address as well, because it works.

**Discovery on a local address** answers with an `api` that works on that same address (`https://192.168.1.10:8443/v1` when asked at `https://192.168.1.10:8443`), so a client can sign in there with no internet.

**File URLs.** The server writes signed file URLs ([§6.6](06-objects.md#66-file)) with its public address. A client connected elsewhere replaces that prefix (`api` in `GET /addresses`) with the `api` it is using; the path and query are what is signed, not the host. It MUST do this only for the server's own prefix.

**Trusting a `pinned` address.** A client MUST NOT accept a self-signed certificate merely because it was offered, and MUST NOT offer "continue anyway". It trusts one only when the public key matches a value obtained in one of these ways:

1. **Already signed in:** the `spki` in `GET /addresses`, read over a connection it already trusts.
2. **A pairing code**, shown by a device already signed in, on the account or admin screen, as a QR code or text to paste: `hfcppair1:` and the base64url (no padding) JSON `{"url", "key", "name"?}`, where `url` is an address of the server and `key` its long-term key.

   This holds only for a code the person pasted or scanned inside the client. One that arrives from outside it (a link, another app, the camera app) may come from anyone: the client MUST show the host and ask before it contacts it, and takes only `url` from it, as if typed.
3. **A person compared the fingerprint** of the server's key with the one shown on a device already signed in, or in the server's log at start.

In cases 2 and 3 the certificate is checked through the key, so there is one thing to compare and it is the same at every address. The client:

1. reads the certificate's SPKI in a handshake that it then abandons;
2. connects again accepting only that SPKI;
3. fetches `GET /tls-binding` and requires a statement signed by the key, with `tls: "server"`, a `spki` that lists the certificate and, where the client can read it, an equal channel binding;
4. only then sends a username, password or token.

It computes the fingerprint from the key itself, never from `fingerprint` in the answer. A key from case 2 or 3 is **verified** ([§5.4](05-third-parties.md#54-third-parties)).

**Using them.** A signed-in client that knows several addresses:

- **Checks a local address first.** Before it sends its token to a local address it has not checked on this network, it MUST ask `GET /tls-binding` there (no token) and run the check of [§5.4](05-third-parties.md#54-third-parties) against the key it holds.
  - A different key, a failed check or an unexpected certificate means that address isn't its server **here** (the same private IP address is someone else's printer on another network): it MUST NOT use the address, and doesn't treat it as the server having changed.
  - On a `pinned` address the statement's `spki` MUST list the certificate it saw.
  - When a `pinned` address shows another certificate than the list said, the client MAY find out whether it is the same server with a renewed one, by the steps of cases 2 and 3 above against the verified or first-use key it already holds, and use the address if they succeed.
  - The same check goes for moving back to the public address: when the statement there names another key, the client stays off it.
- **Keeps its key.** It MUST NOT add an address without a pinned server key, and MUST NOT replace its pinned key because of what an address answered.
- **Picks by itself:** a local address that answers quickly first, the public one otherwise. It switches when the connection fails or the network changes, without signing out. It follows events from the last `seq` it applied ([§8](08-events.md#8-events-and-sync)) and repeats unanswered sends with the same `txn` ([§7](07-endpoints.md#7-endpoints-core-media-search)), so nothing is lost or doubled.
- **Never moves to a less protected kind of connection:** every address is `https` with a pinned key or a full certificate check. Being unable to reach the better one is no reason to accept anything else.
- **Tries local addresses where they can work.** It SHOULD try them only on networks that can be local (Wi-Fi, Ethernet, a VPN), and keep using a Wi-Fi network that has no internet for them, calls' media ([§6.9](../profiles/calls.md#69-calls-calls-profile)) included, even when the system prefers another network.
  - With a VPN up as well, it tries the Wi-Fi network directly first: when the internet at home is down, a tunnel that also carries the home's own addresses leads nowhere.
  - A system or VPN that forbids going around it is no error of the server's: the client says that the VPN is in the way.
- **Keeps a call's media session across a switch** ([§6.9](../profiles/calls.md#69-calls-calls-profile): `call.join` with the same `sid`), whose candidates cover the LAN and the VPN alike. When media can't move, the call ends with a clear message rather than in silence.
- **Keeps showing discovery's warnings** ([§5.4](05-third-parties.md#54-third-parties)) while on a local address: a provider in front of the public address still carries what other people's devices send. Switching never makes those better.

**Browsers** can neither pin a certificate nor choose the IP address for a name. A web client can only use a `pinned` address after the person has opened it in a tab and accepted its certificate in the browser, which then remembers that exact certificate. The web client:

- MUST show `cert_sha256` to compare first;
- MUST check the signature of `GET /tls-binding` against the server's key before sending the token;
- shows amber on that address unless the person said they compared the certificate, since it can't see for itself who ends TLS.

The better way at home is a local DNS record for the public name, which needs nothing from the client.
