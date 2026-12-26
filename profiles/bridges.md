# Bridges profile

This file defines bridges: programs that mirror one person's chats, and optionally calls, on another network in HFCP. A server that implements the profile lists `bridges` in `profiles` in its discovery document ([§4](../core/04-discovery.md#4-discovery)).

Bridges are optional: a server without them is complete, and a server may federate or speak XMPP without them. A server that implements Federation still has to parse bridged addresses ([§3.2](../core/03-identifiers.md#32-addresses), [§12.8](federation.md#128-people-on-other-servers)), even with no bridges of its own.

## 10. Bridges (Bridges profile)
A bridge connects one person's account on another network (WhatsApp, Signal, Discord, Matrix, SMS through a phone, IRC or anything else) to HFCP. It is usually a separate program, in any language; a server MAY also build bridges in ([§10.10](#1010-built-in-bridges)). Either way a bridge is set up for **one owner**: a person on this server.

A bridge uses the same client API ([§7](../core/07-endpoints.md#7-endpoints-core-media-search)) and event feed ([§8](../core/08-events.md#8-events-and-sync)) as any app, with a few additions: it acts as its owner and as the people it brings in from its network, and the server remembers which remote chat, person and message each HFCP object stands for.

Design goals, so that a bridge is easy to write and hard to get wrong:
- **Nothing new to learn.** An HFCP client library is most of a bridge library. There is no second event format.
- **The bridge connects in; the server never connects out.** A bridge reads events after its last `seq`, like any client. A bridge that crashes resumes exactly where it stopped, and it can run behind NAT or on another machine. The server keeps no retry queues for it and opens no connections on its behalf ([§5.4](../core/05-third-parties.md#54-third-parties)).
  - A built-in bridge ([§10.10](#1010-built-in-bridges)) is the one exception: the server runs it, and it connects out to its network, only to the hosts in its `reaches`, while still talking to the server through this same API.
- **Nearly stateless.** The server stores each object's `remote_id`, so a bridge looks things up instead of keeping its own tables. A send's `txn` derived from the remote message ID makes every retry safe.
- **One owner.** A bridge is installed and set up for one person and works only for them. It sees, reads and writes only that person's chats on its network (its portals) and its own conversation with them, nothing else of the household. Consent is implicit: the owner set it up.
- **Later: many-to-many.** A bridge that serves several people, or one portal that several people's accounts share, is future work. Today each person runs their own bridge, and two household members in the same remote chat each have their own portal.

### 10.1 Setting up a bridge

#### Creating a bridge
- **The owner creates it:** `POST /me/bridges` `{net, name, federated, reaches?, about?, features?, transport?, domain?, allow_refused?}` → `201` `{bridge, token}`.
  - The token is shown once.
  - Only people on this server can create one (not bots, bridges or remote users), and only with `open` reach ([§6.10](reach.md#610-reach-contact-rules-and-requests); `reach.denied` otherwise).
  - `federated` is required.
- **One bridge per network and person.** A person has at most one bridge for each `net`; a second is `conflict.username`, because its own user's address (below) is taken. Deleting the bridge frees it.
- **An admin can set one up for someone:** `POST /admin/bridges` `{owner, net, name, federated, …}` → `201` `{bridge, token}`. `owner` (a person on this server, with `open` reach) is required and becomes the bridge's owner.
- A server MAY also let its operator register bridges in a configuration file.

#### Refused hosts need an admin
A bridge whose `reaches` include a refused host ([§5.4](../core/05-third-parties.md#54-third-parties): `platforms`, `platforms-e2ee`, `bigtech`, …) is allowed, because bridges are the bounded exception of [§5.4](../core/05-third-parties.md#54-third-parties), but only once an admin approves it. Until then the Bridge object has `needs_approval: true` and its token gets `bridge.pending` (403) for every request.
- An admin approves with `PATCH /admin/bridges/{id}` `{allow_refused: true}`. Setting it back to `false` pauses such a bridge again.
- An admin who creates a bridge approves it by doing so: `POST /admin/bridges`, or their own with `POST /me/bridges` and `allow_refused: true` (apps confirm first and name the refused hosts). `allow_refused` from anyone else is `forbidden`.
- An owner who isn't an admin and changes `reaches` clears `allow_refused`: a refused host needs approval again.

#### Approval for calls
`allow_calls` says whether an admin approved the bridge for calls ([§10.11](#1011-calls-through-a-bridge)). Default `false`.
- `PATCH /admin/bridges/{id}` `{allow_calls}` sets it, and so does `allow_calls: true` when an admin creates a bridge; from anyone else it is `forbidden`.
- An owner who isn't an admin and changes `reaches` clears it, as with `allow_refused`.

#### Managing it
For the owner:

| Request | Result |
|---|---|
| `GET /me/bridges` | `[Bridge]`: the caller's bridges (not deleted ones) |
| `PATCH /me/bridges/{id}` `{name?, about?, reaches?, features?, disabled?}` | Bridge. `disabled: true` pauses it: its token stops working until it is `false` again |
| `POST /me/bridges/{id}/token` | `{bridge, token}`: a new token. The old one stops working at once; the device stays the same |
| `DELETE /me/bridges/{id}` | `204` (below) |

Another person's bridge is `not_found`.

**Admin oversight.** These work on any bridge:

| Request | Result |
|---|---|
| `GET /admin/bridges` | Every bridge, deleted ones included (`deleted: true`) |
| `PATCH /admin/bridges/{id}` `{name?, reaches?, about?, disabled?, features?, allow_refused?, owner?}` | As for the owner, plus approval and `owner` |
| `POST /admin/bridges/{id}/token` | As for the owner |
| `DELETE /admin/bridges/{id}` | As for the owner |

`owner` can be set only on a bridge that has none (one the migration left without, [§10.9](#109-moving-from-the-address-range-model)), and it must not already have a bridge for that `net`.

**Deleting** a bridge (`DELETE /me/bridges/{id}` or `/admin/bridges/{id}`) → `204` removes its users from its portals and its own user from every conversation (each with `member.removed`, and `conv.updated` where the lock changes). Messages already sent stay. Bridged users themselves stay, because other bridges may share them ([§10.3](#103-bridged-users)).

**Changes.** A change to a bridge's `name`, `reaches`, `features` or approval recomputes its conversations' `tier`, `features` and `security`, and emits `conv.updated` where they change.

#### The Bridge object
`schemas/bridge.schema.json`: `{id: "b_…", net, name, about, owner, user, federated, reaches: [{host, category, action, level}], features, level, relays_household, disabled, allow_refused, needs_approval, note?, deleted?, created_at, transport, component?, connected}`, plus `allow_calls` and `lines` for calls, `builtin` for a built-in bridge ([§10.10](#1010-built-in-bridges)), and `device` when the bridge reads its own ([§10.2](#102-the-bridge-token)).

| Field | Meaning |
|---|---|
| `net` | The network's code, lowercase `[a-z0-9-]{1,32}`: `whatsapp`, `signal`, `discord`, `matrix`, `telegram`, `tel`, `irc`. It is the first part of the addresses of the network's people ([§10.3](#103-bridged-users)), messages carry it in `origin.net`, and contact rules are kept per `net` ([§6.10](reach.md#610-reach-contact-rules-and-requests)) |
| `owner` | The owner's address (`null` only for a bridge the migration left without one, [§10.9](#109-moving-from-the-address-range-model)) |
| `user` | The bridge's own user (below) |
| `federated` | Whether the network is federated (Matrix, XMPP: each person chooses their server) or centralised (WhatsApp, Signal, Discord: one operator carries everything). It decides how apps show the conversation ([§10.7](#107-how-apps-show-bridged-conversations)) |
| `reaches` | The hosts the bridge connects to (below) |
| `features` | What the bridge carries across to its network (below) |
| `level` | The lock ([§5.4](../core/05-third-parties.md#54-third-parties)) a new portal on it starts with, before the bridge reports a chat's servers and encryption: the same value as lookup's `bridge.level` ([§10.5](#105-starting-a-chat-net-in-new-chat)), so apps don't work it out from `reaches` and `federated` |
| `relays_household` | Whether the bridge carries messages from household members other than its owner in its portals, labelled with their names ([§10.6](#106-rules-that-protect-the-household)). The bridge declares it ([§10.2](#102-the-bridge-token)); default `false` |
| `needs_approval`, `allow_refused` | Approval of refused hosts (above) |
| `allow_calls` | Approval for calls (above) |
| `lines` | The lines it calls from, with the people who may use each ([§10.11](#1011-calls-through-a-bridge)) |
| `note` | Why an admin must act on it |
| `transport`, `component` | How the bridge connects (below) |
| `connected` | Whether the bridge is running now: its feed or component connection is live (the presence of its own user, [§6.12](presence.md#612-presence-presence-profile)) |

**`transport`** is one of:
- `"http"` (the default): the client API with its token.
- `"xmpp-component"`: an XMPP gateway on the component port (XEP-0114, [§14.13](xmpp.md#1413-components-xep-0114-are-bridges)). It also needs `domain`, its own subdomain of the XMPP domain (such as `telegram-alice.home.example`).
  - A component's creation answers `201` `{bridge, secret}` instead of a token, the secret shown once. A new token for it answers `{bridge, secret}` with a new one and drops the live connection.
  - The Bridge object carries `transport`, and for a component `component: {domain, connected}`.

**`features`** are what the bridge carries across to its network ([§2.1](../core/02-profiles.md#21-versions-and-features)), such as `["edit", "delete", "reactions", "replies", "files"]` for a network without read receipts.
- Its conversations' `features` are narrowed to them (`search` excepted: it runs here).
- Default: `edit`, `delete`, `reactions`, `replies`, `read` and `files`.
- They are set at creation, and the bridge can declare them itself ([§10.2](#102-the-bridge-token)).

**`reaches`** lists the hosts the bridge connects to. Wildcards such as `*.whatsapp.net` are allowed, and so are names without a dot and addresses (`localhost`, a homeserver on the LAN). The server checks each one against [§5.4](../core/05-third-parties.md#54-third-parties) and fills in its category, action and level (all `null` for an unlisted host).
- The bridge is a separate process, so the server can't verify this list. It is the owner's (or admin's) statement, and apps say so.
- For a federated network, `reaches` lists the servers the bridge itself connects to: the homeserver (or XMPP server) where the owner's account lives. It does not list every server taking part in a chat: a portal names those in `servers` ([§10.4](#104-portals-conversations-that-mirror-a-remote-chat)), and each becomes its own party in the lock ([§10.7](#107-how-apps-show-bridged-conversations)).

#### The bridge's own user
The bridge's own user is `*<net>/<owner>`, for example `*discord/alice` ([§3.2](../core/03-identifiers.md#32-addresses)), with `kind: "bot"` and the bridge's `name` as its `display_name`. The owner talks to it to log the bridge in to the network and give it commands, in a direct conversation.
- It is a bot ([§11](bots.md#11-bots-bots-profile)) driven by the bridge token, `bot: {owner, about, public: false, reads: "all", reaches}`.
- It exists only for its owner: for anyone else, adding it or starting a chat with it is `not_found`.
- `GET /users` doesn't list it, even to its owner: apps reach it from their bridge settings (Settings › Bridges) and the existing chat with it.

#### Messages for people
Errors and `why` texts about bridges are full sentences. They name the network by its label ("Matrix", "Discord"; the bridge's `name` for a network the server doesn't know) and point to the app's bridge settings ("Settings › Bridges").

Apps may replace the messages of `bridge.none`, `bridge.pending` and `bridge.offline` with their own and show the others as they are. A bridge's own `message` in an open-chat answer ([§10.5](#105-starting-a-chat-net-in-new-chat)) is shown as it is, so bridges write full sentences too.

### 10.2 The bridge token
The bridge calls the API with `Authorization: Bearer <token>`. The server creates one device for it (`d_…`). Bridge tokens start with `hfcp_bridge_`, so secret scanners can spot them. A paused bridge, one waiting for approval (`bridge.pending`), or one whose owner's account is disabled can't use it.

**What a bridge sees.** Exactly:
- its **portals** ([§10.4](#104-portals-conversations-that-mirror-a-remote-chat)), while its owner is a current member, from their creation until the owner leaves. A portal held as the owner's pending request ([§10.4](#104-portals-conversations-that-mirror-a-remote-chat)) counts: the bridge posts the stranger's messages into it;
- the conversations its own user is in (the owner's chat with it);
- the events addressed to it: `bridge.open` ([§10.5](#105-starting-a-chat-net-in-new-chat)) and `bridge.request` ([§10.4](#104-portals-conversations-that-mirror-a-remote-chat)).

Nothing else: not its owner's other conversations, nothing of other people's, and not another bridge's portals, even those with the same bridged people ([§10.3](#103-bridged-users)). To the bridge, anything else doesn't exist (`not_found`).

That holds for the feed (`GET /sync`, `GET /events`, `/ws`), `GET /conversations`, `GET /conversations/{id}`, history, `GET /messages/{id}` and search, with the visibility of [§10.6](#106-rules-that-protect-the-household). Acting as someone doesn't change it.

**Acting as someone.** The header `HFCP-Act-As: <addr>` makes a request act as:
- its **owner**, or
- a **bridged user of its `net`** ([§10.3](#103-bridged-users)).

Anyone else is `bridge.act_as` (403). The rules:
- It works only in requests about one of the bridge's portals where its owner is a current, unheld member (acting as a bridged user, also one held as the owner's pending request), and in `POST /media`. Anything else is `bridge.act_as`.
- Acting as its owner, only these: `POST /conversations/{id}/messages`, `POST /conversations/{id}/read`, adding and removing members, `PATCH /conversations/{id}`, `PATCH` and `DELETE /messages/{id}`, reactions, and `POST /media`. Anything else is `bridge.act_as`.
- The header on `GET /sync`, `GET /events` and the `/bridge/…` endpoints is ignored: they always act as the bridge.
- Without the header, requests act as the bridge's own user.
- Another token sending the header gets `bridge.act_as`.

**Endpoints a bridge can't use**, with or without the header (`forbidden`): `/auth/*`, `/me/password`, `/me/devices`, `/me/bridges`, `GET /users`, `GET /lookup`, the Push, Admin and Calls endpoints ([§10.11](#1011-calls-through-a-bridge) has the few call endpoints an approved bridge gets). It can't list or look up people.

**What a bridge may put in a conversation.** Whoever it acts as, a bridge can create conversations with, add and remove only its owner, bridged users of its `net` and its own user (`bridge.act_as` otherwise). Household members other than the owner are the owner's to add ([§10.6](#106-rules-that-protect-the-household)). It can rename a conversation but not change its `federation`, `federation_peers` or `history` (`forbidden`).

**Files.** A bridge uploads with `POST /media` as itself, and may then send those files as anyone it acts as.

**Its own object.** `GET /bridge` returns the bridge's own Bridge object plus `device`, the device its token signs in as (so it learns its `net`, `owner`, `user` and the `from.device` of its own sends). `PATCH /bridge` `{features?, relays_household?}` declares what it carries ([§10.1](#101-setting-up-a-bridge)) → the same.

**Echoes.** Messages sent through the bridge have `from.addr` set to the acted-as user and `from.device` set to the bridge's device. That is how a bridge recognises its own echoes in the event feed. The bridge also sees `txn` on every message sent through its device ([§6.5](../core/06-objects.md#65-message)).

**Rate limits.** Per-person limits don't apply to a bridge. A server SHOULD apply its own per-bridge limit, answering `rate_limited` with `retry_after` ([§9](../core/09-errors.md#9-errors)) and a `Retry-After` header. A reasonable default is bursts of 300 requests, then 50 a second, both operator settings.

### 10.3 Bridged users
**Addresses.** A person on a bridged network is the user `<net>/<id>` ([§3.2](../core/03-identifiers.md#32-addresses)): `matrix/bob:matrix.org`, `discord/80351110224678912`, `whatsapp/+15551234567`.
- The bridge chooses `id`: a stable way its network names the person. It is opaque to the server: 1 to 200 characters after the first `/`, with no whitespace, control characters or `@`. A leading `@` is dropped, so Matrix IDs lose theirs (`matrix/@bob:matrix.org` is accepted and means `matrix/bob:matrix.org`).
- Addresses are case-insensitive: the server keeps them in lowercase. A network whose IDs are case-sensitive keeps the exact ID in `remote_id`.
- Usernames never contain `/` or `*` ([§3.1](../core/03-identifiers.md#31-usernames-and-the-server-domain)), so these addresses can't collide with people, bots or bridges' own users.

**One person, one address.** A bridged user is shared by every bridge for that `net` on the server. When Alice and Dave each run a Matrix bridge, `matrix/bob:matrix.org` is the same user in Alice's portals and in Dave's.
- A bridge acts as them only in its own portals ([§10.2](#102-the-bridge-token)), so Dave's bridge can't post as Bob in Alice's chats, or see them.
- Their profile (`display_name`, `avatar`, `remote`) is shared too: the last bridge to set it wins. Setting it writes no event, so it changes nothing else in another owner's conversations.
- Which `remote_id` means them is **each bridge's own**. No bridge can point another owner's contact at someone else.
- **A bridge knows only the people it wrote down** (`PUT`), or that its owner's earlier bridge for the `net` did. Anyone else is to it as if they didn't exist, also when another owner's bridge knows them: `not_found` when it looks, `bridge.act_as` when it acts as them or puts them in a portal.

**Writing one down.** `PUT /bridge/users/{addr}` `{display_name, avatar?, remote?, remote_id?}` creates or updates a bridged user → User: `201` when they are new to this bridge, else `200`. A bridge puts a person before it uses them, whoever else may have.
- `addr` is `<the bridge's net>/<id>` (`bad_request` otherwise). In a URL path its `/` is percent-encoded: `/bridge/users/matrix%2Fbob%3Amatrix.org`.
- `remote_id` is the stable ID on the other network, by default the `id` part as sent. It is unique per bridge: `conflict.username` when the bridge gave it to another address.
- `remote` is how people recognise them there, such as `+91 98765 43210` or `@bob:matrix.org`.
- `avatar` is a file the bridge uploaded (`POST /media`).

**Finding one.** `GET /bridge/users/{addr}` → User, and `GET /bridge/users?remote_id=` → User, find one person the bridge knows (`not_found` otherwise). There is no list: a bridge can't learn other owners' contacts.

**Their presence.** `PUT /bridge/users/{addr}/presence` `{state, mobile?}` → `204` reports what the network says about a bridged person's presence ([§6.12](presence.md#612-presence-presence-profile)).
- `state` is `online`, `idle`, `dnd` or `offline`; `mobile` only with `online`.
- The server keeps it in memory only and forgets it (the person shows nothing again) when the bridge's feed stops or after 10 minutes without a repeat, so a bridge repeats a state it still believes every few minutes.
- Per-bridge rate limits apply ([§10.2](#102-the-bridge-token)).

**The owner's presence.** `GET /bridge/owner/presence?known=&timeout=` → `{state}` is all a bridge learns of its owner's presence: `online`, `idle`, `dnd`, or `offline`, also when they are invisible, when they don't share their status, or when the bridge's lock doesn't allow it ([§6.12](presence.md#612-presence-presence-profile)); the answer doesn't say which. With `known` (the state the bridge has) it waits until the state differs or `timeout` seconds pass (at most 55).

A bridge MAY show it on the owner's own account on its network, and then:
- shows no time, device or status text with it;
- shows `offline` when it stops, loses touch with the server, or gets an error;
- never learns or shows anyone else's presence.

**What they are.** Bridged users have `kind: "bridged"` and `bridged: {net, remote}` ([§6.1](../core/06-objects.md#61-user)).
- They can't sign in, and have no devices or push.
- `GET /users` doesn't list them, and nobody but a bridge adds them to a conversation ([§10.5](#105-starting-a-chat-net-in-new-chat)).
- Other servers and networks can't reach them ([§6.11](reach.md#611-external-links-serve-the-household)).
- Apps show the network's name next to theirs.

### 10.4 Portals: conversations that mirror a remote chat

#### Creating and finding a portal
`POST /bridge/conversations` `{type, title?, members, remote_id, invited_by?, open?}` (`open`: [§10.5](#105-starting-a-chat-net-in-new-chat)) creates a conversation that mirrors one of the owner's remote chats.
- Its owner is the bridge's owner. An `owner` field, if sent, must name them (`bridge.act_as` otherwise).
- `members` are bridged users of the bridge's `net`, and the owner (listed or not).
- A `direct` portal pairs the owner with one bridged user. A direct conversation that already exists between them becomes the portal.
- `remote_id` is unique per bridge. Creating a portal returns `201` Conversation; creating it again with the same `remote_id` returns the existing conversation (`200`). Two people's bridges each have their own portal for a remote chat both are in.

`GET /bridge/conversations?remote_id=` → Conversation looks a portal up (with `request` while the owner's membership is held).

#### Invitations
When the remote chat began as an invitation to the owner's account (a Matrix invite, a message request), the bridge names the inviter, one of the portal's bridged members, in `invited_by`, and the owner's contact rules for the bridge's `net` decide ([§6.10](reach.md#610-reach-contact-rules-and-requests)):
- **Let in:** an ordinary portal.
- **`strangers: requests`:** the portal is created, but the owner's membership is held as a request from the inviter (`request.new`, `GET /requests`).
  - The bridge sees the portal with `request: "pending"`, can post its bridged users' messages into it (held, like any request's) and can't act as the owner in it.
  - When the owner answers, the bridge receives `bridge.request` `{conv, addr, accepted}`, user-scoped to it. A declined portal shows `request: "declined"` and leaves the bridge's view.
  - Only then should the bridge accept the invitation on the remote network.
  - As with any request, the inviter learns nothing from a decline: the bridge leaves the remote invitation unanswered rather than rejecting it.
- **Refused:** `reach.denied`, and nothing is created.

Without `invited_by`, a portal with a stranger in it is created only if the owner's rules let them in (`reach.denied` otherwise).

#### Membership
The bridge keeps a portal's membership in step with the remote chat through the usual member endpoints, acting as the right user. It can add and remove only bridged users of its `net` and its owner.

#### Remote servers and encryption
`PUT /bridge/conversations/{id}/servers` `{servers: ["matrix.org", "sam.example"], encrypted: true}` → Conversation reports which remote servers take part in a portal, and whether its remote chat is end-to-end encrypted.
- A Matrix bridge reports the room's servers, the owner's own homeserver included, and the room's `m.room.encryption` state, again whenever either changes.
- A bare list (`["matrix.org", "sam.example"]`) reports servers only and leaves `encrypted` unsaid.
- The portal's bridge entry in `bridges` carries `servers` and `encrypted` (absent when unsaid). Apps name the servers ([§10.7](#107-how-apps-show-bridged-conversations)), and changes emit `conv.updated`.
- A bridge to a network where encryption is chosen per chat (Matrix) MUST report `encrypted` for each portal, and MUST say `false` unless it knows the chat is end-to-end encrypted.

#### Messages arriving from the remote network
`POST /conversations/{id}/messages` with `HFCP-Act-As` and:
- a `txn` derived from the remote message ID (for example `wa:3EB0C1…`), so retries never duplicate;
- `origin: {net, remote_id, remote_from?, line?}`. The server checks that `origin.net` is the bridge's network (`bad_request` otherwise); `remote_id` is unique per conversation, and reusing it with another `txn` is `conflict.txn`. Only bridges send `origin` (`bad_request` from anyone else), and only backfill sets `imported`;
- `sent`: the remote network's timestamp;
- `reply_to` may be any message in the conversation that the bridge can read, even one from before the acting user joined: the remote sender saw it relayed.

`GET /bridge/messages?conv=&remote_id=` → Message finds the HFCP message for a remote one, for replies, edits, reactions and deletes: a bridged message by its `origin.remote_id`, or a household message by the `remote_id` its delivery status reported.

#### Backfill
`POST /bridge/conversations/{id}/import` `{messages: [{as, txn, type, body?, files?, origin, sent, reply_to?}]}` appends past messages in order, at most 100 per call → `{messages: [Message]}`, in the same order.
- This works only while the conversation contains imported messages and nothing else. After that it fails with `conflict.import`.
- `as` is a current member the bridge may act as. Each message needs `origin` with the bridge's `net`.
- Imported messages are numbered like any others, emit `msg.new`, carry `origin.imported: true`, and don't push or count as unread.
- A `txn` already imported returns the original, so a retried batch is safe.

#### Messages people send in a portal
They reach the bridge as ordinary events, and it relays them to the remote network: the owner's as the owner's, other household members' labelled ([§10.6](#106-rules-that-protect-the-household)). Edits, deletes, reactions and read markers work the same way.

#### Delivery status
A bridge reports what happened to a relayed message with `POST /bridge/messages/{id}/status` `{status: "sent" | "failed", reason?, remote_id?}` → `204`, for a message it can read.
- This emits `msg.status` to the conversation, so the sender's app can show "Not delivered to WhatsApp".
- After `failed`, the message carries `undelivered` (the reason, possibly empty) for its sender, until a later `sent`; apps show it.
- With `"sent"`, `remote_id` is the ID the message got on the remote network. The server keeps it per bridge, so the bridge can look the message up later (`GET /bridge/messages`) without its own table.
- `remote_id` is set once: the same ID again is fine. Another ID for the message, an ID another message in the conversation already has, or one for a message that came from the remote network is `conflict.txn`.

#### Moderation
When the remote network removes a bridged user's message (a Matrix moderator's redaction, a group admin's delete), the bridge deletes it as itself: `DELETE /messages/{id}` without `HFCP-Act-As` works for a message from a bridged user in one of its own portals (`forbidden` for anything else, which follows the usual rules for the bridge's own user). A household member's message is never deleted this way.

### 10.5 Starting a chat: `net/…` in New chat
A person starts a bridged chat by typing a bridged address, such as `discord/80351110224678912` or `matrix/bob:matrix.org`, where they would type any address. The `/` is special: the part before it names the network, and the person's own bridge for that network owns what comes after it. The server asks that bridge to find the person or chat and open a portal. The text after the `/` is opaque to the server: the bridge decides what it means (a user, a channel, a phone number).

#### Lookup
`GET /lookup?addr=matrix/bob:matrix.org` ([§6.10](reach.md#610-reach-contact-rules-and-requests)) answers with one option for the network: `{network: "matrix", addr: "matrix/bob:matrix.org", trust: "bridge", level, available, preferred?, why, code?, bridge?: {id, name, net, user, level}}`.
- `bridge` is the person's bridge for that `net`, and `level` the lock ([§5.4](../core/05-third-parties.md#54-third-parties)) a new portal on it starts with: before the bridge reports a chat's servers and encryption, so a federated network fails closed ([§10.7](#107-how-apps-show-bridged-conversations)). Apps show it before the person sends, such as "via your Matrix bridge · amber".
- `available: false` comes with a `code`:

  | `code` | Meaning |
  |---|---|
  | `bridge.none` | No bridge for that network |
  | `bridge.pending` | Waiting for an admin |
  | `bridge.offline` | Paused |
  | `reach.denied` | The account's reach is below `open` |

- Lookup doesn't ask the bridge, so it never says whether the remote person exists.

#### Opening
`POST /conversations` `{target: "matrix/bob:matrix.org"}` → `200` Conversation:
1. **The server checks.** It finds the caller's bridge for the `net` (`bridge.none`, 404, when there is none; `bridge.pending`, 403; `bridge.offline`, 503, when it is paused) and checks the caller's reach (`reach.denied`). A `target` that isn't `<net>/<text>` with 1 to 200 characters of text is `bad_request`.
2. **The server asks the bridge.** It writes `bridge.open` `{id: "o_…", target: "bob:matrix.org", addr: "matrix/bob:matrix.org", by: "alice", expires_at}` to the bridge's feed (user-scoped to the bridge) and waits for the answer, up to 20 seconds. `target` is the text after the `/` exactly as typed. (`shared: true` asks on behalf of someone allowed on one of its lines, [§10.11](#1011-calls-through-a-bridge).)
3. **The bridge answers.** It resolves `target` on its network, finds or creates the portal (`POST /bridge/conversations`, with `open` as below), and answers `POST /bridge/opens/{id}` → `204` with either `{conv: "c_…"}` or `{error: {code, message}}`. `message` is shown to the person.
4. **The person gets the result:** the Conversation, the bridge's error, or `bridge.offline` (503) when no answer came in time.

The bridge's error `code` is one of:

| `code` | Status for the person | Meaning |
|---|---|---|
| `bridge.not_found` | 404 | No such person or chat there |
| `bridge.not_allowed` | 403 | The network or the person doesn't allow it, or the bridge can't open this kind of chat |
| `bridge.unreachable` | 502 | The bridge can't reach its network now |
| `reach.denied` | 403 | As in [§9](../core/09-errors.md#9-errors) |
| `bad_request` | 400 | The text means nothing on that network |

**Naming the request.** The bridge creates the portal with `open: "o_…"`, the id of the request it answers, in `POST /bridge/conversations`. The owner asked, so their contact rules for who may reach them ([§6.10](reach.md#610-reach-contact-rules-and-requests)) don't apply, and the portal is an ordinary one even when they hold or refuse strangers on that network (their reach must still be `open`). `open` must name a waiting request of this bridge (`bad_request` otherwise) and can't be combined with `invited_by`. A portal made without it follows the rules as in [§10.4](#104-portals-conversations-that-mirror-a-remote-chat).

**Answers.**
- `conv` must be a portal of this bridge with the owner a current, unheld member (`bad_request` to the bridge otherwise).
- `{addr}` answers a `shared` request instead of `{conv}` ([§10.11](#1011-calls-through-a-bridge)).
- An answer to an unknown or expired request is `not_found`.
- A bridge SHOULD skip a `bridge.open` past `expires_at`: the person already had an answer.

**By members.** `POST /conversations` `{type: "direct", members: ["<net>/<id>"]}` from a person means the same as `target`. Otherwise people never put bridged users into conversations themselves (`forbidden`): only the bridge does, in its portals.

### 10.6 Rules that protect the household
- **No past messages.** A bridge and its users always see a conversation's history as `joined`, whatever the `history` setting ([§6.4](../core/06-objects.md#64-membership-and-visibility)). A WhatsApp contact added to the family group never receives the family's earlier messages.
- **External links serve the household ([§6.11](reach.md#611-external-links-serve-the-household)).** A bridged person is in a conversation only when it is hosted here and is either a direct conversation with a household person or a group (or portal) that a household person owns. People on other servers can't reach bridged people.
- **Other household members in a bridged chat.** The owner can add household members (with `open` reach) to their group portals, when the bridge relays them (`relays_household`, [§10.1](#101-setting-up-a-bridge); `forbidden` otherwise).
  - The bridge never acts as them: their messages go out through the owner's account, **labelled with their name**: on Discord the webhook's username, on Matrix a `**Name**: text` prefix sent by the owner's account.
  - The bridge reports `msg.status` for them as for any message.
  - Apps MUST warn before adding someone to a portal that from then on their messages also go to that network, under the owner's account.
  - Direct portals stay between the owner and one bridged user.
- **People from other HFCP servers in a bridged chat.** The owner can also add people from other servers to a group portal, when its federation is `on` and the usual rules let them in ([§12.4](federation.md#124-conversations-across-servers)).
  - The rules for household members above apply to them too: only when the bridge relays them (`relays_household`; `forbidden` otherwise), labelled with their name, and with a warning first.
  - They see the bridged people by name and can talk to them in that chat, but can't reach them outside it ([§12.8](federation.md#128-people-on-other-servers)).
- **Bounded reading.** A bridge reads only its own portals and its chat with its owner ([§10.2](#102-the-bridge-token)). It can't list people, search other conversations, or act as anyone but its owner and the bridged users of its network.
- **Deletes.** Deleting a message in HFCP asks the bridge to delete it remotely where the network allows. Apps say that a remote copy may remain.

### 10.7 How apps show bridged conversations
A bridge's portal, or the conversation with a bridge's own user, carries `bridges`: `[{id, net, name, federated, reaches, servers?, encrypted?, relays_household}]` ([§6.2](../core/06-objects.md#62-conversation)), and its messages carry `origin.net`.
- `servers` and `encrypted` appear on the portal's own bridge.
- `relays_household` ([§10.6](#106-rules-that-protect-the-household)) lets any member's app explain why other household members can't be added to a portal.
- The conversation's `features` are narrowed to what each of those bridges carries ([§10.1](#101-setting-up-a-bridge)).
- Apps show the network on the conversation and beside bridged people's names.

**The conversation's lock** ([§5.4](../core/05-third-parties.md#54-third-parties)) is at least `platform`: messages leave the household's server for another network. Its `security.parties` ([§6.2](../core/06-objects.md#62-conversation)) list the bridge with `kind: "bridge"`, and the conversation's `tier` is `external`. The account's own lock is unaffected. Only that conversation changes.

**Centralised network.** When the bridge reaches a refused host, that host's level:
- `middleman` for a platform whose chats are end-to-end encrypted (`platforms-e2ee`: Signal, Wire, Threema; the company sees metadata, not messages);
- `compromised` for any other (big tech such as WhatsApp's Meta, or chats the company can read, such as Telegram or Discord).

A red host beats an amber one. `platform` when it reaches no refused host.

**Federated network.** `platform`, naming the remote servers from [§10.4](#104-portals-conversations-that-mirror-a-remote-chat), because each person chose their server. Each server is its own party (`kind: "network"`), at the level of the list entry it falls under:
- `compromised` for big tech and for a one-company platform whose chats aren't end-to-end encrypted (`platforms`: `discord.com`, `slack.com`) or any other refused host;
- `middleman` for an end-to-end encrypted one (`platforms-e2ee`: `signal.org`, `matrix.org`).

The bridge itself takes the level of the refused hosts it `reaches` in the same way: the homeserver where the owner's account lives counts, as well as the room's servers.

**Chats that aren't end-to-end encrypted.** A `platforms-e2ee` host is `middleman` only in a portal known to be end-to-end encrypted.
- In a portal whose bridge reported `encrypted: false`, or a federated bridge's portal that hasn't reported `encrypted` (fail closed: encryption there is chosen per chat), every `platforms-e2ee` host in its parties, the bridge's `reaches` and the remote servers alike, is `compromised`: that company can read every message.
- A centralised bridge's portal without `encrypted` keeps the category's level (`platforms-e2ee` platforms always encrypt).
- The conversation with the bridge's own user keeps the list's level.

**The phone network** (`net: "tel"`) is always `compromised`, whatever the bridge says it reaches: carriers on both ends can hear every call and read every text, and nothing there is end-to-end encrypted.

**A bridge reached through a warned host** takes that host's level ([§5.4](../core/05-third-parties.md#54-third-parties)): `compromised` when the host decrypts the traffic (Cloudflare Tunnel, ngrok HTTP, hosting), `middleman` when it only passes encrypted traffic through (Tailscale, TCP tunnels). The same goes for a remote server on a warned host.

### 10.8 Writing a bridge

#### Main loop
1. Call `GET /bridge` once to learn its `net` and `owner`, then `GET /sync`, then follow events after its last `seq`, storing that `seq` after handling each batch.
2. For each event in a portal that the bridge didn't send itself, relay it to the remote network (the owner's as theirs, others' labelled, [§10.6](#106-rules-that-protect-the-household)) and report its status.
3. For each remote event, look up or create the bridged user ([§10.3](#103-bridged-users)) and portal ([§10.4](#104-portals-conversations-that-mirror-a-remote-chat)). Then send with `HFCP-Act-As`, a `txn` from the remote ID, and `origin`.
4. For each `bridge.open`, resolve the target, open the portal and answer ([§10.5](#105-starting-a-chat-net-in-new-chat)).
5. On `rate_limited`, wait `retry_after` seconds and retry the same request (same `txn`).

#### Catching up after a gap
When the bridge, the server or the network's connection was down, a bridge SHOULD fetch the remote messages it missed and relay them in order, but no further back than a configured window (for a built-in bridge, the admin's `catchup_max_age`, [§10.10](#1010-built-in-bridges)) and up to a per-chat limit.

If it stops early because of the window or the limit, it SHOULD say so once in the portal (for example "Some Matrix messages from 3 Mar 2027 10:00 UTC to 3 Mar 2027 14:30 UTC weren't brought over (catch-up limit)"), so nobody mistakes a gap for silence.

While the server is unreachable, a bridge holds what it received from the network and doesn't mark it as handled there until the server accepted it.

#### Mapping a network
These examples show how some networks can map to HFCP. They are not requirements.
- **Discord** (`discord`): the bridge runs as a Discord bot account, never a user account, because self-bots break Discord's terms. A linked channel is a group portal, and HFCP messages reach it through a channel webhook under the sender's name. A direct chat is a DM portal with the bot, where messages come from the bot with the sender's name in front.
- **Matrix** (`matrix`): the bridge is a client device of the owner's ordinary Matrix account, built in ([§10.10](#1010-built-in-bridges)) or as a separate program.
- **XMPP gateways**: existing ones such as Slidge plug in as bridges through the component port ([§14.13](xmpp.md#1413-components-xep-0114-are-bridges)).
- **Real phone numbers** (`net: "tel"`): calls over SIP, and texts, through a phone provider ([§10.11](#1011-calls-through-a-bridge)).

#### Testing
A bridge can be tested against a real server with the remote side driven by a script, skipping the features the bridge doesn't declare. A loopback bridge to an imaginary network can serve as a small example to copy from.

### 10.9 Moving from the address-range model
This section matters only to a server with data from an earlier draft of this profile. A new implementation has nothing to move and can skip it.

In that draft, admins registered bridges that owned an address range (a `prefix` such as `mx.` or `dc.`) and acted for every person who allowed them (`PUT /me/bridges/{id}`, `bridge.link`). A server moving to this model:
- **Bridged users:** renames each to `<net>/<id>`, the `id` being its `remote_id` (without a leading `@`, in lowercase). A second user of the same network with the same address keeps its own with `~2`, `~3` appended.
- **Owners:** gives each bridge an owner: the one person who allowed it.
  - A bridge that nobody, or more than one person, allowed is paused with a `note`, until an admin names its owner (`PATCH /admin/bridges/{id}` `{owner, disabled: false}`).
  - A person who allowed two bridges for one network keeps the first; the second is paused the same way.
- **Bridges' own users:** renames each to `*<net>/<owner>` (`*<net>/!<bridge id>` while it has none).
- **Approval and grants:** treats bridges an admin registered as approved (`allow_refused: true`), and drops the grants.

### 10.10 Built-in bridges
A server MAY build bridges in, so that a household needs one program only. Which networks it builds in is its choice; every other network stays an external bridge. The examples below use Matrix (`net: "matrix"`): the owner's ordinary Matrix account as a client device, with end-to-end encryption always on.

A built-in bridge is the same thing as any other: one owner, a Bridge object, a bridge token, portals, bridged users and every rule of [§10.1](#101-setting-up-a-bridge)–[§10.8](#108-writing-a-bridge), approval of refused hosts included. The rest of this section is what differs.

#### The server runs it
- It talks to the server through the bridge API of this section, for example over a private local channel, never through the database.
- What one account's network server sends MUST NOT stop, or change anything for, another account: encryption state (devices, trust, room members, sessions) is never shared between accounts, and a fault in one account stops or slows only that one.
- How it runs is up to the server. For example, one supervised worker process per network can serve everyone, with one account, sync loop and encryption store per person inside it, restarted with backoff and paused after repeated crashes. The `worker` field and the restart endpoint below report and control it.

#### Off until an admin turns it on
`GET /admin/bridges/builtin` → `[{net, name, federated, about, mode, people, catchup_max_age, catchup_max_events, worker, bridges, unavailable?}]`. `PATCH /admin/bridges/builtin/{net}` `{mode?, people?, catchup_max_age?, catchup_max_events?}` → the same entry.
- `mode` is `off` (the default: nobody can set it up, and existing ones stop), `everyone`, or `chosen` (only `people`, a list of addresses of people on this server).
- Turning someone off stops their bridge without forgetting its account: the Bridge object's `builtin.state` is `off` and its token gets `bridge.offline`. Turning them back on resumes it without a new login.
- `catchup_max_age` (seconds, 0 to 2592000; default 259200, 72 hours) and `catchup_max_events` (0 to 10000 a chat; default 1000) bound catching up after a gap ([§10.8](#108-writing-a-bridge)). 0 turns catching up off: the portal then only says that messages were missed.
- `unavailable` says, to admins, why built-in bridges aren't there at all (a failed start, for example). The rest of the server works without them.
- `worker` is `{state: idle | starting | running | paused, restarts, note?, since, crypto?}`. `POST /admin/bridges/builtin/{net}/restart` → the entry restarts a paused or stuck worker.

#### A person sets it up in their app, never in chat
`GET /me/bridges/builtin` → `[{net, name, federated, about, available, why?, bridge}]` says whether the admin turned it on for the caller and gives their Bridge, or `null`.

**Creating.** `POST /me/bridges` `{builtin: "matrix", account: "@alice:example.org", homeserver?}` creates it (`201` `{bridge}`, no token: the server keeps it).
- `reaches` comes from the account (its server name, the client API host discovery finds, and `homeserver` if given). A refused host needs an admin's approval as usual ([§10.1](#101-setting-up-a-bridge)), and an admin creating their own approves it.
- `features`, `reaches` and `token` can't be changed by hand (`forbidden`).

**Signing in.** `POST /me/bridges/{id}/login` `{password, homeserver?, recovery?}` → `{bridge, warning?}` signs the account in as a new device.
- Only when that has worked and is saved does the bridge change over and sign its previous device out, so a wrong password leaves a working bridge working.
- The password is used for that one request and kept nowhere.
- `recovery` (a recovery key or passphrase) verifies the device with the account's other devices; without it, `warning` says the device is unverified.
- A wrong password is `bridge.login` (400).
- The network's homeserver must use HTTPS.
- An account on a host refused at the `compromised` level ([§5.4](../core/05-third-parties.md#54-third-parties)) is `bridge.not_allowed` (403), never `transport.third_party`, which apps read as the server itself being refused.

**Signing out.** `POST /me/bridges/{id}/logout` → `{bridge}` signs the device out and forgets its keys; the portals stay. If the network can't be told, the answer is an error and the bridge goes on as before. `DELETE /me/bridges/{id}` signs out if it can and forgets everything the bridge kept either way.

**Chat commands** to the bridge's own user ([§10.1](#101-setting-up-a-bridge)) are limited to help and status; anything that looks like a login there is refused with a pointer to Settings › Bridges.

#### The `builtin` field
On the Bridge object: `{module, account, server, device, state, note?, verified}`. `note` says why in a sentence, and `state` is one of:

| `state` | Meaning |
|---|---|
| `off` | The admin turned it off for the owner |
| `paused` | The worker is paused |
| `pending` | Waiting for approval |
| `logged_out`, `starting`, `running`, `error` | As named |

#### Secrets, encryption and delivery
- **Secrets** (the network's access token and the key protecting the bridge's encryption store) are sealed at rest with a key the server keeps, for example in its data directory, bound to the bridge, and never logged or returned.
- **Encryption.** A built-in Matrix bridge refuses to run without end-to-end encryption.
  - A message it can't decrypt yet appears as a placeholder that becomes the message when the key arrives; it doesn't move its sync position past a message still waiting for a key.
  - A file whose key arrives late is posted as a new message, and the placeholder says so.
  - Before it encrypts into a room it knows the room's whole member list; if it can't get it, it doesn't send.
- **Partial delivery.** When only some files of a message reach the network, the status is `failed` with a reason that says how many did; files that failed for a passing reason are retried first, without sending any twice.

### 10.11 Calls through a bridge
A bridge to a network that has voice calls (the phone network) can carry them, so people take and make those calls in the same app. The server knows nothing about phones: it lets one more party into the call's media, passes its audio through, and keeps track of who may use which line.

#### Lines
A line is something the bridge can call from and be called on, such as a phone number. The bridge declares its lines with `PATCH /bridge` `{lines: [{id, label}]}`:
- `id`: 1 to 64 of `a-z 0-9 + _ -`;
- `label`: what people see, up to 100 characters;
- at most 20 lines.

A line belongs to **one person**, the bridge's owner: its incoming calls and everything else on that network are theirs. A person's lines are named `<bridge id>/<line id>` everywhere else.

#### Who and where
A bridge may take part in a call only when all of this holds, checked again for as long as the call lasts:
- an admin approved it for calls (`allow_calls`, [§10.1](#101-setting-up-a-bridge)) and it declares the feature `calls`;
- the call is on one of its lines, in a **direct** conversation between a bridged person of its `net` and either its owner or someone allowed on that line (below);
- it takes part **as that bridged person**, never as its owner, itself or anyone else.

Everything else about calls stays closed to bridges (`forbidden`). A bridge sees `call.*` events only of the calls it carries. The feature `calls` appears in a bridged conversation only when its household member has a line to call from. Calls there are `audio` only (`bad_request` for `video`).

A leaked bridge token therefore can't join a household call and can't place a call: only a person's own device starts a call to the far side. A bridge MUST dial out only for a `call.started` whose `by` isn't the bridged person.

#### People allowed on a line ("calls only")
An admin can let other household members call from a line. They can place calls from it and take calls transferred to them, nothing else: no texts, no incoming calls of the line, none of its owner's chats or call log.
- `PUT /admin/bridges/{id}/lines/{line}/people/{addr}` `{minutes_per_day?}` → Bridge, for a person here with `open` reach. Only an admin adds people; `minutes_per_day` (1 to 1440, or absent for no limit) caps their time on the line in any 24 hours.
- `DELETE` on the same path, or on `/me/bridges/{id}/lines/{line}/people/{addr}` for the line's owner, → Bridge. It applies at once: a call the person has on the line ends.
- The Bridge object, which only its owner, admins and the bridge see, has `lines: [{id, label, people: [{addr, minutes_per_day, since}]}]`.
- `GET /me/lines` → `[{id, net, label, owner, own, available, why?, minutes_per_day?, minutes_left?, people?}]` lists the lines the caller may call from, their own first (`people` only on their own). The user-scoped event `lines.updated` `{}` says to fetch it again.

**Their own chat.** Someone allowed on a line opens a chat with an address there as anyone does (`POST /conversations` `{target}`, [§10.5](#105-starting-a-chat-net-in-new-chat)). When they have no bridge of their own for the network:
1. The server asks the line's bridge with `shared: true` in `bridge.open`.
2. The bridge resolves the address, creates the bridged person (`PUT /bridge/users`), but no portal, and answers `{addr: "<net>/<id>"}`.
3. The server then makes a conversation of theirs with that person that is **calls only** (`calls_only: true` on the Conversation): sending in it is `forbidden`, and the bridge reads nothing in it but its calls.

The line's owner isn't in that conversation and can't see it, and it isn't the owner's own portal with the same address: two conversations, two call logs. If the person later sets up their own bridge for the network, their calls-only chats become its portals.

**Shared profiles.** A bridged person's profile is shared by everyone here ([§10.3](#103-bridged-users)), so a bridge MUST NOT put anything private to its owner in it, such as the name in the owner's address book.

#### Usage
`GET /me/bridges/{id}/usage?days=` (its owner) and `GET /admin/bridges/{id}/usage?days=` → `[{day, line, addr, calls, seconds, cost?, currency?}]`: totals a day (UTC) for each person and line, at most 90 days. `GET /me/lines/usage?days=` → the caller's own.

The bridge reports what a call cost, as an estimate, with `PUT /bridge/calls/{id}/cost` `{amount, currency}` → `204`, during or after the call.

**Who can learn the numbers.** The totals don't say whom anyone called, but that isn't a secret from whoever runs the bridge: the bridge gets each number to dial it, and the network at the other end keeps its own records and bill.
- A server gives a bridge no more than it needs: `GET /bridge/calls` has no addresses, and once a call is over, its `call.*` events in the bridge's feed leave out the far side (`remote.addr` is `""`, and `by` and `participants` don't name it) unless the call was the owner's.
- Apps MUST tell someone allowed on a line, and the admin who adds them, that its owner and admins see these totals, that whoever runs the bridge can find the numbers, and that the phone company has them.

#### The Call object
In these calls it also has:
```json
{ "line":   { "id": "b_…/main", "label": "+1 415 555 0100" },
  "remote": { "addr": "tel/+14155550123", "state": "ringing", "reason": "…" },
  "transfer":         { "to": "bob", "call": "k_…", "mode": "ask", "state": "ringing" },
  "transferred_from": { "by": "alice", "call": "k_…", "mode": "ask", "state": "asking", "returned": false } }
```

`remote.state` is `calling` in a call the far side started and `voicemail` while it leaves a message (below); the others are for calls someone here placed.

#### Endpoints for the bridge
With its token; no `HFCP-Act-As`.

| Method and path | Body | Result |
|---|---|---|
| `POST /bridge/conversations/{id}/call` | `{line, missed?}` | An incoming call, in one of its portals: starts it as the bridged person, so the owner's devices ring → `200 {call, media}`. More below |
| `POST /bridge/calls/{id}/progress` | `{state, reason?}` | `204`. How a call someone placed is going, or that the caller is leaving a voicemail (below) |
| `POST /bridge/calls/{id}/end` | `{reason?}` | `204`. The far side hung up or gave up. Ending an ended call does nothing |
| `GET /bridge/calls` | | `[{id, state, line, started_at}]`: the calls in progress that it carries. A bridge that restarts ends the ones it no longer holds |

For an incoming call:
- **The owner is already on a call:** the call comes back already `ended` (`missed`, `remote.state: "busy"`). The bridge gives the caller a busy signal, or takes a voicemail.
- **The portal waits in the owner's requests** ([§6.10](reach.md#610-reach-contact-rules-and-requests)): the same, but `remote.state` stays `calling`. Nothing rings, and the missed call and a voicemail wait there with it.
- **`missed: true`:** the call is only logged, for a call the bridge can't take.
- **Errors:** `not_found` when the owner declined the portal. `conflict.call` when this conversation has a call in progress.
- **Rate limits** are per bridge, separately for calls that ring and calls that are only logged: a flood of missed calls MUST NOT keep the next one from ringing. A bridge logs missed calls apart from ringing ones, and merges repeated ones from the same person.

#### Calling out
`POST /conversations/{id}/call` `{kind: "audio", line?}` starts the call.
- Without `line` it is the one last used in this conversation, else the caller's own, else the first they may use.
- `bridge.offline` (503) at once when its bridge isn't running, `forbidden` when the caller may not use the line or is out of minutes.
- `remote.state` starts as `dialing`. The bridge sees `call.started`, dials, and reports with `progress`:

| `state` | Meaning |
|---|---|
| `ringing` | The far side is ringing |
| `answered` | It picked up. The call becomes `active` and `answered_at` is set. Only this answers it: the bridge's media connection by itself doesn't, so a bridge can connect early (and pass on a ringing tone or an announcement) |
| `busy` | The call ends as `missed` |
| `no_answer` | The call ends as `missed` |
| `refused` | The call ends as `declined` |
| `failed` | The call ends as `failed` |

`reason` is a sentence for the caller, such as "This number isn't in service" (at most 200 characters). It stays in `remote.reason`, on the ended call too.

A bridge that reports nothing within 15 seconds has lost the call: it ends as `failed`. Nobody answering ends it after 90 seconds.

#### Being called
The bridge starts the call and connects its media while the owner's devices ring. It learns the outcome from the call's events: `active` (answer the far side), or `call.ended` with `declined` or `missed`.

#### Voicemail
A bridge can take a message when a call isn't answered.
- After its own ring time it reports `progress` `{state: "voicemail"}`: `remote.state` becomes `voicemail`, devices stop ringing, and the call stays `ringing` for up to 15 minutes from its start, so the person can still pick up while the caller talks (they join as usual, and the bridge drops the recording).
- When the caller is done, the bridge ends the call, which is then `missed`.
- After a `declined` call, or one that came back `ended` (the owner was busy, or hasn't accepted this person yet), it can take a message as well; there is no call to pick up then.
- The bridge posts the recording as the bridged person: a `msg.file` with one audio file and `voicemail: {call, seconds}` ([§6.5](../core/06-objects.md#65-message)). Its `txn` MUST come from the call's id, so a retry never posts it twice. It MUST keep a finished recording until the server has it.
- The caller MUST be told they are being recorded. A bridge records only voicemail, never a call someone answered.

#### Recording a call
When a call through a bridge is recorded ([§6.9](calls.md#69-calls-calls-profile)), the server records, and the bridge tells the person on the phone, who has no app.
- A bridge that can do so puts `notices: ["recording"]` in its `call.join`; without it such a call can't be recorded.
- On `call.recording` with `state: "on"` it MUST play a short tone to the far side, and answer `call.recording_ok` only once the tone has been sent in full.
- It repeats the tone every `tone_every` seconds (a field only bridges get: 15) until `off` or the end of the call. After it reconnects it plays the tone again before confirming.
- A bridge MUST NOT confirm while the far side can't hear it: not answered yet, on hold, or handed to another call.
- A call whose far side uses G.722 can't be recorded (`codec`).
- A transfer ends the recording (`transfer`), since the person who takes over wasn't told, and none can start until it is settled.

#### Hanging up
The call ends when either side is gone:
- at once on the `leave` of the person's last device, their `end` (here they may end a call the far side started), or the bridge's `end`;
- after the usual 10 seconds when the media of either side is lost, so a crashed phone never leaves a paid call running.

#### Transferring
The line's owner can hand a call in progress to someone allowed on that line; that person can hand it back to whoever gave it to them. Nobody else can be given a call (`forbidden`).

`POST /calls/{id}/transfer` `{to, mode}` → Call. `conflict.call` when they are on another call, `bad_request` when the call isn't active, already has a transfer under way or was only lent by an `ask` that isn't complete.

It starts a second call in **their** conversation with the same bridged person (made if needed, calls only), started by that bridged person, with `transferred_from`, so their devices ring and show who is calling and who passed it on.
- **`mode: "now"`:** the first call ends right away (`transfer.state: "sent"`). When nobody answers, or they decline or their app never connects, a new call rings the person who transferred it (`transferred_from.returned: true`, and `transfer.state: "returned"` on the one nobody took). A returned call that nobody answers ends like any other.
- **`mode: "ask"`:** the first call goes on, with the far side on hold.
  - Once the other person answers (`transfer.state: "talking"`), the two household members talk.
  - Then `POST /calls/{id}/transfer/complete` → `204` hands the call over and ends the first (as does simply leaving it), or `DELETE /calls/{id}/transfer` → `204` takes it back and ends the second.
  - When they don't answer, decline or hang up, the first call just goes on (`transfer.state`: `no_answer`, `declined`, `failed`; `taken_back` after `DELETE`).

`transferred_from.state` is `asking` while the two talk, `done` once the call is theirs.

**The bridge** keeps its connection to the far side through all of this and moves the audio between the calls:
- It joins the second call's media too (matched by `transferred_from.call`), and with `ask` passes audio between the two calls while the far side hears a hold tone.
- The far side MUST hear something, not silence, whenever nobody is connected to it.
- The two calls use the same `codec`.
- A bridge drops the far side only when no call carries it any more, waiting 5 seconds for a returned call when the last one was a transfer that nobody took.

#### Media
The bridge joins on its WebSocket with `call.join`, as any device does, and may add `codec`: `opus`, `G722`, `PCMU` or `PCMA`, the one its network's side of the call uses (`PCMU` until it says). The server offers only that audio codec to everyone in the call, sends new offers when it changes, and forwards the packets unchanged. In rosters and tracks the bridge's session appears as the bridged person.

#### Dial pad
`call.dtmf` from a person's device goes to the bridge's session as `{"op":"call.dtmf","call":"k_…","sid":"<the bridge's>","digits":"12#"}`; `not_found` when the bridge isn't in the call.

#### Emergency numbers
Apps MUST NOT offer to call or text emergency numbers (911, 112, 999 and the like) through a bridge and MUST say to use a phone instead: such a call may not carry a location or reach the right centre. A phone bridge MUST refuse them too.
