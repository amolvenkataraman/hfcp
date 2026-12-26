# Reach, contact rules and requests

Who an account may be in contact with, how first contact from strangers is held, and what external links may carry. [§6.10](#610-reach-contact-rules-and-requests) is part of the Policy profile ([§2](../core/02-profiles.md#2-profiles)), which is optional. A server lists the profiles it implements in discovery ([§4](../core/04-discovery.md#4-discovery)).

### 6.10 Reach, contact rules and requests

#### Reach
An admin sets a reach per account ([§6.8](admin.md#68-administration-admin-profile)). Each step holds the ones before it, and the default is `open`:

| Reach | Who the account may be in contact with |
|---|---|
| `local` | People on this server |
| `verified` | Also people on paired HFCP servers ([§12.2](federation.md#122-identity-and-pairing)) |
| `servers` | Also open-tier HFCP servers and XMPP, but no bridged networks |
| `open` | Bridged networks too |

It limits both directions: an account is never in a conversation with a party outside its reach.
- **Outbound actions** that would break it get `reach.denied` (403): starting a chat, adding a member (either way round), letting a bridge act for the account, a bridge portal with it. The message names the account when the caller is a household member.
- **Inbound contact** from outside it is treated exactly like contact for an account that doesn't exist ([§12.8](federation.md#128-people-on-other-servers), [§14.10](xmpp.md#1410-server-to-server)): the same status, code and message, with nothing written.
- **Lowering it** makes the account leave the conversations outside it.
- **Replicas.** A server whose member is in a replica where the host admits a party outside that member's reach makes the member leave ([§12.4](federation.md#124-conversations-across-servers)).

#### Contact rules
Contact rules, per person and per network (`hfcp`, `xmpp`, or a bridge's `net`), decide who outside the household may start a conversation with them or add them to one. They are applied in this order:
1. Anyone on their list (an address, or an exact domain).
2. People they already talk to (`contacts`, default true).
3. People on paired servers (`paired`, HFCP only, default true).
4. Then `strangers`:

| `strangers` | Meaning |
|---|---|
| `requests` | Held as a request (below). The default for `hfcp` and `xmpp`. On a bridge network, an invitation the bridge reports with `invited_by` is held as a request ([§10.4](bridges.md#104-portals-conversations-that-mirror-a-remote-chat)) |
| `refuse` | As if the account didn't exist |
| `allow` | Bridge networks only, and their default: the person set up that bridge themselves |

- A bridge's `net` appears in a person's rules once they have a bridge for it ([§10.1](bridges.md#101-setting-up-a-bridge)).
- Household members are never subject to contact rules, and nothing a household member does goes through them.

#### Requests
A stranger's first contact is held: the conversation exists, but the person's membership is a request. A held membership is not a membership to the API: no events, pushes, unread counts, calls or list entry, and reads and writes in it are `not_found`.

- **The person** sees it in `GET /requests`, with a short text preview, and accepts or declines it.
- **The stranger**, until they accept, learns nothing that differs from a delivered, unread message: no read markers, typing, presence ([§6.12](presence.md#612-presence-presence-profile)), profile or answer.
- **Limits.** A request holds at most 20 messages, and a person at most 50 pending requests (the oldest are declined).
- **Nobody else** sees a held membership either: it is missing from member lists and snapshots ([§12.5](federation.md#125-the-feed)), and a stranger adding the person to a conversation writes nothing anyone else sees until they accept (then `member.added`). Typing, ephemeral messages and calls neither reach a held member nor come from one.
- **Accepting checks reach again:** a request with someone outside the person's reach can't be accepted, and lowering reach refuses such pending requests.

#### Looking someone up
**It says nothing about others.** An address finds only people on this server, public bots, the caller's own bots and bridges, and whomever the caller has shared a conversation with. Anyone else, such as another member's contact on a bridged network or their private bot, answers exactly as if nobody had that address. That holds for `GET /lookup`, for adding people, and for removing them (`not_found` for anyone who isn't a member).

**Choosing the protocol.** `GET /lookup?addr=` (or `q=`) → `{addr, options: [{network, addr, trust, level, available, preferred?, display_name?, why?, code?, bridge?}]}` lists how an address can be reached.
- A bridged address (`<net>/<text>`) has a single option, through the person's own bridge for that network (`trust: "bridge"`, [§10.5](bridges.md#105-starting-a-chat-net-in-new-chat)). Otherwise: `hfcp` first, then other networks.
- An option that can't be used says why (`code`: `reach.denied`, `not_hfcp`, `not_found`, `federation.unpaired`, `federation.unavailable`, `paired`, …).
- `preferred` marks the first available one.
- A paired server's domain is HFCP only.
- Apps let the person choose when more than one is available and send the chosen option's `addr`.
- A plain qualified address means HFCP, falling back to XMPP only when the domain clearly runs no HFCP server ([§14.10](xmpp.md#1410-server-to-server)).
- A bridge, itself or acting for someone, can't look up (`forbidden`).
- Lookups are rate-limited per account.

#### Endpoints
- `GET /me/contact-rules` → `{reach, networks: [{network, label, strangers, contacts, paired?, bridge?, reachable}], allow: [{network, match, created_at}]}`
- `PATCH /me/contact-rules` `{networks: {<network>: {strangers?, contacts?, paired?}}}`
- `PUT` and `DELETE /me/contact-rules/allow` `{network, match}` → `204` (at most 500 entries)
- `GET /requests` → `[{conv, from: {addr, display_name, network, trust}, at, count, preview}]`, newest first
- `POST /requests/{conv}/accept` `{allow?: "addr" | "domain"}` → Conversation, plus an allowlist entry with `allow`
- `POST /requests/{conv}/decline` → `204`

### 6.11 External links serve the household
External links are HFCP federation ([§12](federation.md#12-federation-federation-profile)), XMPP server to server ([§14.10](xmpp.md#1410-server-to-server)), bridges ([§10](bridges.md#10-bridges-bridges-profile)), components ([§14.13](xmpp.md#1413-components-xep-0114-are-bridges)) and gateways built on them. They carry conversations only for the household.
- **The rule.** A conversation with an external party is allowed only when it is hosted here and is either:
  - a direct conversation between one person on this server and that party, or
  - a group with an owner who is a person on this server (unheld, or with a pending request).

  An external party is someone on another server or network, or a bridged person. Such a group may hold several external parties, and they may talk to each other in it: a friend on Matrix and a brother on his own server can both be in your group ([§10.6](bridges.md#106-rules-that-protect-the-household), [§12.8](federation.md#128-people-on-other-servers)).
- **What it rules out.** The server never carries:
  - a direct conversation between two external parties;
  - its own bridged people, bots or bridges' users in a conversation hosted elsewhere;
  - a group, hosted or owned elsewhere, that would relay between external parties through it.
- **Everywhere.** Every path that creates a conversation or adds a member enforces the rule. A household member gets `forbidden`, with the reason. An external party gets that path's answer for a missing user or room (`not_found`, `<service-unavailable/>`, `<item-not-found/>`).
- **Owners.** A group changes owner only when an owner leaves.
  - The last owner from this server can't leave while external members remain (`forbidden`). They lock the group ([§6.3](../core/06-objects.md#63-federation-state-of-a-conversation)) or remove those members first.
  - When lowered reach makes that owner leave ([§6.10](#610-reach-contact-rules-and-requests)), the external members are removed with them.
- **Unreachable accounts.** Bridged people, bots and bridges' own users can't be reached from any other server or network. To HFCP federation ([§12.8](federation.md#128-people-on-other-servers)) and XMPP ([§14.10](xmpp.md#1410-server-to-server)) they are accounts that don't exist.
