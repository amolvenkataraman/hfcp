# Identifiers

This file defines usernames, the server domain, addresses and object IDs.

## 3. Identifiers

### 3.1 Usernames and the server domain
- A **username** (localpart) is lowercase `[a-z0-9._-]{1,64}`, and not only dots (`..` means another folder in a URL path). It never contains `/` or `*`: those mark bridged addresses ([§3.2](#32-addresses)), which therefore can't collide with a username.
- The **server domain** is optional. A server without one is fully local: it works on its own, and none of its addresses carry a domain.
- A domain is needed only to open conversations to federation, and for XMPP ([§14.1](../profiles/xmpp.md#141-turning-it-on)).
- The domain is the server's **identity**: paired servers MAY verify it when they pair, by fetching `https://<domain>/.well-known/hfcp` once, and open-tier servers are known by it ([§12.1](../profiles/federation.md#121-tiers-of-trust)).
- The domain is **not** necessarily how the server is reached: server-to-server traffic MAY run entirely over a VPN, and the domain need not resolve to the server.
- A server MAY add, change or remove its domain only while none of its conversations has ever had federation turned on. After that the domain is fixed, because paired servers know the server and its users by it.

### 3.2 Addresses
- A **bare address** (`alice`) is a user of the server you are talking to.
- A **qualified address** (`alice@home.example`) names the user's server.
- A server MUST accept a bare address as one of its own users, and MUST accept its own users' qualified addresses when it has a domain. It MUST reject an address qualified with another domain unless it implements Federation.
- **Which form a server sends:**
  - Outside any conversation (`/v1/me`, the user directory, login): bare.
  - Inside a conversation whose federation is `off`: bare.
  - Inside a conversation whose federation is `on` or `locked`: qualified, for every member, including local ones.
- **Comparing addresses:** clients compare canonical forms. To canonicalize a bare address, append `@` and the server's domain from discovery; if the server has no domain, the bare form is canonical. People are shown by display name, so the two forms rarely matter to users.
- Mapping to other networks (once the server has a domain): XMPP `alice@home.example`, Matrix `@alice:home.example`.
- **Bridged addresses.**
  - A person reached through a bridge ([§10.3](../profiles/bridges.md#103-bridged-users)) is `<net>/<id>`: the bridge's network code, a `/`, and how that network names them, such as `matrix/bob:matrix.org`, `discord/80351110224678912` or `whatsapp/+15551234567`.
  - A bridge's own user is `*<net>/<owner>`, such as `*discord/alice` ([§10.1](../profiles/bridges.md#101-setting-up-a-bridge)).
  - Both are users of this server, and qualify like any other (`matrix/bob:matrix.org@home.example`: the server's domain after the last `@`).
  - They are case-insensitive; the `id` is opaque to the server, and may contain `/` and `:` but not `@` or whitespace.
  - **To parse one**, whether or not the server has bridges (a server that implements Federation has to, [§2](02-profiles.md#2-profiles)):
    1. Split at the last `@`. What follows is the domain of the server the user belongs to; what precedes is the local part. A bare address has no `@` and is all local part.
    2. If the local part starts with `*`, it is a bridge's own user. Drop the `*` and split at the first `/`: the network code, then the owner's username.
    3. Otherwise, if it contains a `/`, it is a bridged person. Split at the first `/`: the network code, then the `id`, which may contain more `/`.
    4. Otherwise it is not a bridged address: it is a username ([§3.1](#31-usernames-and-the-server-domain)), which never contains `/` or `*`, or it carries another network's scheme, such as `xmpp:` (below).

    | Address | Network | `id` or owner | Domain |
    |---|---|---|---|
    | `matrix/bob:matrix.org@home.example` | `matrix` | `id` `bob:matrix.org` | `home.example` |
    | `*discord/alice@home.example` | `discord` | owner `alice` | `home.example` |
  - **In URLs** an address is one path segment, so its `/` is percent-encoded: `DELETE /conversations/{id}/members/matrix%2Fbob%3Amatrix.org`. Clients encode every address they put in a path.
  - **In XMPP** they are escaped with XEP-0106 ([§14.3](../profiles/xmpp.md#143-addresses-roster-and-presence)): `matrix\2fbob\3amatrix.org@home.example`, `*discord\2falice@home.example`.
  - **Typed by a person** in New chat, `<net>/<text>` asks the person's own bridge for that network to open the chat ([§10.5](../profiles/bridges.md#105-starting-a-chat-net-in-new-chat)).
- **People on other networks** are named by a network-qualified address: the network's URI scheme and their address, such as `xmpp:bob@example.com` (RFC 5122).
  - People on HFCP servers keep the plain qualified form, so the same address can be both an HFCP and an XMPP contact, two separate people records.
  - Servers accept `hfcp:bob@example.com` as input meaning HFCP only.
  - Apps show the address without the scheme, next to the network's name ([§6.2](06-objects.md#62-conversation) `network`).

### 3.3 Object IDs
- An object ID is a type prefix plus a UUIDv7 in lowercase hex without dashes:

  | Prefix | Object |
  |---|---|
  | `u_` | User |
  | `d_` | Device |
  | `c_` | Conversation |
  | `m_` | Message |
  | `k_` | Call |
  | `b_` | Bridge |
  | `i_` | Interaction ([§11.5](../profiles/bots.md#115-commands)) |
  | `w_` | Webhook ([§11.9](../profiles/bots.md#119-webhooks-for-simple-scripts)) |
  | `o_` | A request to open a bridged chat ([§10.5](../profiles/bridges.md#105-starting-a-chat-net-in-new-chat)) |

- **Conversation IDs never carry a domain.** UUIDv7 makes them globally unique, and the hosting server is the conversation's `host` field. Adding a domain later changes no ID.
- **File content IDs:** `sha256:<64 hex>`.
- **Event sequence:** `seq` is a positive 64-bit integer, strictly increasing per server. Clients MUST treat it as opaque except for ordering.
