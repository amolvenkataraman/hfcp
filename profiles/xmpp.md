# XMPP profile

How existing XMPP apps sign in to an HFCP server, and how the server talks to other XMPP servers and gateways. Native XMPP interoperability is optional: a server without it is complete, and neither the core nor Federation needs it. A server that implements the profile lists `xmpp` in its discovery document, with an `xmpp` object ([§14.1](#141-turning-it-on)).

- **On a single server:** XMPP apps sign in as the server's users, with direct chats, groups as rooms, archive, carbons, file upload and calls with the server's other people. Gateways ([§14.13](#1413-components-xep-0114-are-bridges)) connect as bridges.
- **Only with open federation ([§14.10](#1410-server-to-server)):** contacts and rooms on other XMPP servers, calls with those contacts ([§14.14](#1414-calls-with-xmpp-apps)), blocking (XEP-0191), and push to XMPP app servers ([§14.9](#149-push)).

## 14. XMPP (XMPP profile)
XMPP is a second front door onto the same server, not a separate chat system. Existing XMPP apps (Conversations, Monal, Gajim, Dino) sign in as the server's own users, with the same password, and see the same conversations and history as HFCP apps.

Everything they do goes through the same messages, events, `txn` idempotency and `seq` order as an HFCP client. Someone using an XMPP app is an ordinary member: nothing in a conversation marks them differently.

### 14.1 Turning it on
- XMPP needs a domain for addresses (`user@domain`): the server domain, or an XMPP-only one. The operator turns the profile on and chooses the domain. Without a domain the profile is off.
- **Encrypted or nothing ([§5.1](../core/05-transport.md#51-encryption)) applies.** Clients connect with TLS to the server itself, in one of two ways:
  - STARTTLS on the client port (5222), which the server marks `<required/>` and before which it offers no SASL;
  - direct TLS (XEP-0368, ALPN `xmpp-client`, 5223).
- Authentication over a plaintext stream is refused with `<encryption-required/>`. Only a server in test mode without a certificate allows it.
- The server uses its own TLS certificate, so an HTTP-only reverse proxy can't carry XMPP.
- DNS for clients: `_xmpp-client._tcp.<domain>` (5222) and `_xmpps-client._tcp.<domain>` (5223) SRV records, or the app's manual host and port.
- Discovery ([§4](../core/04-discovery.md#4-discovery)) lists the `xmpp` profile and `"xmpp": {"domain": "home.example", "groups": "groups.home.example", "ports": {"starttls": 5222, "direct_tls": 5223}, "federates": false}`. With server-to-server XMPP ([§14.10](#1410-server-to-server)) `federates` is `true` and `ports` adds `server` (5269) and `server_direct_tls` (5270).

### 14.2 Accounts and sessions
**Signing in.**
- **SASL PLAIN** over TLS, checked against the account's password hash, and rate-limited by client address like `POST /auth/login`.
- `authcid` is the username, bare or as `user@domain`.
- Disabled accounts get `<account-disabled/>`.
- SCRAM is not offered: it would need SCRAM keys stored beside the argon2id hash.

**Each resource is a device.**
- Binding a resource creates (or reuses) an HFCP device named `XMPP: <resource>`, which shows in `GET /me/devices`.
- Revoking it, disabling the account or setting a new password ends the XMPP session with `<not-authorized/>`.
- A new session for the same resource replaces the old one (`<conflict/>`).

**Staying connected.**
- **Stream management** (XEP-0198 with resumption, `max` 300 s) and **client state indication** (XEP-0352) are offered, and **ping** (XEP-0199) is answered. This keeps an app that holds its own connection (the F-Droid build of Conversations, for example) cheap on battery.
- While a session waits to be resumed it keeps receiving, and on resume the server resends what wasn't acknowledged.
- A client sends XEP-0359 `origin-id` (or a stable `id`), so a resent message is the same `txn` and is stored once.

### 14.3 Addresses, roster and presence

#### Addresses
- **JIDs ↔ addresses.** A user's JID is `<username>@<domain>`; resources are devices. A member of a federated conversation from another HFCP server, or a contact on another XMPP server ([§14.10](#1410-server-to-server)), appears by their qualified address.
- **Bridged addresses** ([§3.2](../core/03-identifiers.md#32-addresses), [§10.3](bridges.md#103-bridged-users)) contain characters a JID's localpart can't. They are escaped with XEP-0106:

  | Escape | Character |
  |---|---|
  | `\20` | space |
  | `\22` | `"` |
  | `\26` | `&` |
  | `\27` | `'` |
  | `\2f` | `/` |
  | `\3a` | `:` |
  | `\3c` | `<` |
  | `\3e` | `>` |
  | `\40` | `@` |
  | `\5c` | a `\` that would start one of these |

  - `matrix/bob:matrix.org` is `matrix\2fbob\3amatrix.org@<domain>`.
  - A bridge's own user `*discord/alice` is `*discord\2falice@<domain>` (`*` needs no escaping).
  - The server undoes the escaping in JIDs on its own domain, so either form names the same user.
  - A bridged person of a component ([§14.13](#1413-components-xep-0114-are-bridges)) appears from their JID on the gateway instead.
- **Bridged people are reached through portals only.** A message from an XMPP app to a bridged person goes to the person's existing direct portal with them. With none, it is refused (`<not-allowed/>`, "open the chat from an HFCP app first"), because only a bridge opens portals ([§10.5](bridges.md#105-starting-a-chat-net-in-new-chat)). Bridged people are never reachable from other servers ([§6.11](reach.md#611-external-links-serve-the-household)), over XMPP server-to-server either.

#### Roster
The roster (`jabber:iq:roster`) is derived and not stored: roster edits are accepted and change nothing.

- **The household:** this server's people (not bots or bridged people), in the group `Household`, with `subscription="both"` and the display name.
- **Others, without a group:** direct partners you really talk to (never a held, declined or refused request) and past direct partners whose accounts were disabled. Each has `subscription="both"` when it is an XMPP contact your contact rules let in (presence flows), else `"none"`.
- Someone on another server joins it when you first exchange a message.

#### Presence among the server's people
Presence follows [§6.12](presence.md#612-presence-presence-profile). An XMPP session is one of its person's devices from its first available presence:

| The session sends | Its device is |
|---|---|
| no `<show>` (or `chat`) | in use |
| `away` or `xa` | idle |
| `dnd` | do not disturb |
| client state `inactive` (XEP-0352) | idle |
| `<presence type="unavailable"/>` while connected | hidden (invisible, for that session alone) |

XMPP apps here see every other person's combined presence (all their devices, HFCP apps included, and their chosen status) from the resource `hfcp`, as `<presence from="bob@<domain>/hfcp">`:

| Combined state | Stanza |
|---|---|
| online | no `<show>` |
| idle | `<show>away</show>` |
| do not disturb | `<show>dnd</show>` |
| offline or invisible | `type="unavailable"` |

- Probes are answered with it.
- A person's own XMPP sessions see each other's presence as sent.
- Bots, bridges' users and bridged people send none.

#### Presence to other XMPP servers
This is the combined presence too, from the resource `hfcp`, under the rules of [§6.12](presence.md#612-presence-presence-profile).

- It goes to contacts who share a direct chat with the person and whom their contact rules let in ([§6.10](reach.md#610-reach-contact-rules-and-requests)), over a lock of yellow or better, while the person's switch is on.
- Those contacts' probes are answered with it (a probe about someone whose status isn't shared with them gets no answer) and their subscription requests approved.
- An XMPP app's own presence isn't passed to them: no resource, priority, status text or time leaves.
- Presence from anyone else is dropped, as for an account that doesn't exist.
- Gateways ([§14.13](#1413-components-xep-0114-are-bridges)) get the owner's combined presence under the same rules: one with an amber or red lock gets none.
- An iq request from outside to the full address of an app here is answered `<service-unavailable/>` unless the sender may see the person as present now, so a guessed resource can't tell who is around. Replies to the app's own requests, and rooms it joined, are unaffected.

#### vCards
Reading a user's vCard (XEP-0054, `vcard-temp`) gives their display name (`FN`, `NICKNAME`). Setting your own is accepted and changes nothing: names are set in HFCP apps, and avatars aren't kept.

### 14.4 Direct conversations
- A `<message type="chat">` to `user@domain` goes to the direct conversation with that user, created on the first message.
- The server stamps every delivered message with `<stanza-id by="<your bare JID>" id="<message id>"/>` (XEP-0359).
- The message `id` attribute is the id the XMPP sender gave it (its `origin-id`, else `id`), or the message id for messages from HFCP apps.
- The server keeps the client's id beside the message, so XMPP references by either id work.
- The client's id becomes the `txn` (`xmpp:<id>`), with the session's device.

**From XMPP to HFCP**

| XMPP | HFCP |
|---|---|
| `<body>` | `msg.text` |
| `<body>` that is only one of the server's upload links, with or without OOB (XEP-0066) | `msg.file` with that file |
| Correction (XEP-0308) | Edit (`PATCH /messages/{id}`) |
| Retraction (XEP-0424, `urn:xmpp:message-retract:1` and the older fastening form) | Delete. The retraction's fallback body is not stored |
| Reactions (XEP-0444): the full set of your reactions | Reactions added and removed to match |
| Reply (XEP-0461) | `reply_to`; the quoted fallback text (XEP-0428) is dropped |
| `displayed` chat marker (XEP-0333) | Read marker up to that message |
| Chat states (XEP-0085): `composing` / others | Typing on / off (ephemeral) |

**From HFCP to XMPP.** HFCP events become the same stanzas:

| HFCP | XMPP |
|---|---|
| `msg.new` | A message. A file is its link in the body and an OOB element; extension and `hfcp.call` messages are their `fallback` |
| `msg.edited` | A correction |
| `msg.deleted` | A retraction, with a fallback body "This message was deleted." |
| `reaction.*` | The reactor's full reaction set |
| typing | Chat states |

Read markers are not sent to XMPP apps.

### 14.5 Groups as rooms
- Each group is a multi-user chat room (XEP-0045) at `<conversation id>@groups.<domain>`: members-only, non-anonymous, persistent and hidden. Only current members can join (others get `<registration-required/>`) or send.
- **Nicknames** are display names, made unique within the room by adding the username. The server assigns them whatever nickname the client asks for (status `210`).
- **Occupants.** Every member is shown as an occupant, owners with affiliation `owner`, with their real JID.
- **Administration.** Membership and title are changed in HFCP apps: room configuration and member changes from XMPP are `forbidden`. A `muc#admin` member-list query is answered.
- **Messages** are `type="groupchat"` from `room/nick`, carrying `<stanza-id by="room">` (the message id). Your own messages are reflected to you with your id. References inside groups (reactions, retractions, replies) use the stanza-id.
- **Private messages** through a room are not supported (`not-acceptable`).
- **Bookmarks:** private XML storage (XEP-0049) with `storage:bookmarks` (XEP-0048) lists your groups with `autojoin="true"`. Stored bookmarks are accepted and ignored.
- **Invitations.** When you are added to a group, connected sessions get a direct invitation (XEP-0249).
- MUC self-ping (XEP-0410) is answered.
- **History on join** is sent only when asked for with `maxstanzas` (at most 50). Clients use MAM instead.

### 14.6 Archive (MAM)
Message archive management (XEP-0313, `urn:xmpp:mam:2`) pages history with the visibility rules of [§6.4](../core/06-objects.md#64-membership-and-visibility).

- Your account's archive holds your direct conversations (filter `with` for one), and a room's archive holds its group.
- The archive supports `start`, `end`, RSM `max` (at most 100), `after` and `before` (an empty `before` gives the last page), and `before-id`/`after-id`.
- Result ids are message ids.
- Deleted messages are left out, and edited ones appear with their current text.

### 14.7 Carbons
Message carbons (XEP-0280): with carbons enabled, a message you send from another device appears as a `sent` carbon in your other XMPP sessions. That includes messages sent from an HFCP app, but not the session that sent it. Messages to you go to every session.

### 14.8 File upload
HTTP file upload (XEP-0363) is served by `upload.<domain>` over the server's HTTPS API.

- A slot is a random capability URL, `PUT` and `GET /v1/xmpp-upload/{slot}/{name}`.
- The `PUT` must arrive within 10 minutes, once, with the requested size. It stores an ordinary content-addressed file owned by the uploader ([§6.6](../core/06-objects.md#66-file)).
- Files from HFCP apps reach XMPP apps as links of the same kind.
- Like every XMPP server's upload links, these links need no token: anyone given one can download the file until the file is garbage-collected. That is the usual XMPP trade-off, and it differs from HFCP's expiring signed URLs.

### 14.9 Push
- **Push (XEP-0357)** is offered only with server-to-server XMPP ([§14.10](#1410-server-to-server)), when `urn:xmpp:push:0` appears on the account's disco#info.
- **Registering.** `enable` registers an app server JID and node for the session's device. While that device has no live connection, each new message from someone else makes the server publish a notification to the app server over server-to-server XMPP, with the app's `publish-options` form (its secret) attached.
- **The notification carries only a count** (`urn:xmpp:push:summary`, `message-count`): no sender and no text. The app wakes and fetches over its own connection.
- **Vendor relays are refused.** `enable` to an app server on a refused host ([§5.4](../core/05-third-parties.md#54-third-parties)) gets `<not-allowed/>`. The push list names:
  - the XMPP app servers that relay to Google's FCM or Apple's APNs: `p2.siacs.eu` (used by Conversations' Play Store build), `push.monal-im.org`, `push.tigase.im` and `push.chatsecure.org`;
  - the hosted UnifiedPush rewrite proxy `up.conversations.im`.
- **Self-hosted app servers pass:** Prosody's `mod_unified_push`, or the "up" rewrite proxy run by the household, with Conversations acting as a UnifiedPush distributor.
- Without server-to-server XMPP, `enable` to any other app server gets `<feature-not-implemented/>`.
- `disable` removes a registration (one node, or all of them for that app server). Revoking the device removes its registrations.
- The F-Droid build of Conversations uses no Google push: it keeps its own connection, which stream management, CSI and ping keep cheap.

### 14.10 Server to server
With open federation ([§12.1](federation.md#121-tiers-of-trust)) the server talks to other XMPP servers (RFC 6120), so its users reach contacts and rooms on jabber.org, Prosody, ejabberd and the like, and those contacts reach them.

#### Connections
- **Encrypted.** Every stream is TLS 1.2 or later: STARTTLS on 5269, which the server marks `<required/>`, or direct TLS (XEP-0368, ALPN `xmpp-server`) on 5270.
- **Authenticated.** Before any stanza the peer proves its domain, with **SASL EXTERNAL** if its certificate is valid for the domain under public CAs, else with **dialback** (XEP-0220). Dialback only ever runs inside TLS, and the server it asks to confirm a key must itself present a valid certificate for the domain (the XEP-0344 considerations).
- **Refused hosts.** Every peer domain, and every host its SRV records name, goes through the third-party list ([§5.4](../core/05-third-parties.md#54-third-parties)): refused ones are refused (`<not-allowed/>` to the sender, `<policy-violation/>` to incoming streams) and warned ones are logged.
- **Public addresses only.** Like open-tier HFCP peers ([§12.1](federation.md#121-tiers-of-trust)), the server never dials a peer at a loopback, private or other non-public address.
- **Where peers are.** `_xmpps-server._tcp` and `_xmpp-server._tcp` SRV records, else the domain on 5269. The household publishes its own records for `<domain>` and `groups.<domain>`, and its certificate must cover both.

#### Contacts on other servers
- They are remote people ([§12.8](federation.md#128-people-on-other-servers)) with `network: "xmpp"` and `trust: "open"`. A chat with one is an ordinary direct conversation with federation `on` and `federation_peers: any`, made on the first message either way.
- **Choosing the protocol.** An HFCP app chooses the protocol ([§6.10](reach.md#610-reach-contact-rules-and-requests) lookup) and names an XMPP contact `xmpp:user@domain` ([§3.2](../core/03-identifiers.md#32-addresses)).
  - A plain address means HFCP: the server first looks for an HFCP server at the domain ([§12.1](federation.md#121-tiers-of-trust)), and treats the address as an XMPP contact only when the domain clearly runs none (its discovery document is missing or has no federation key).
  - A domain whose HFCP server can't be reached right now gets the error, never an XMPP stand-in.
  - `hfcp:` never falls back.
- **HFCP first, always.** A paired HFCP server's domain ([§12.2](federation.md#122-identity-and-pairing)) is reached only over HFCP federation with its pinned key. A server MUST NOT accept stanzas over XMPP for anyone at that domain, even an address it hasn't seen before, because an XMPP stream that authenticates as the domain proves less than the pairing did.
- On any other domain the HFCP and XMPP identities of an address are separate people; an XMPP app, which can't choose, reaches the HFCP one when it is known.
- **How HFCP apps see the conversation:** like any other.
  - Its `tier` is `external` and its lock `platform` ("Another network", [§5.4](../core/05-third-parties.md#54-third-parties)).
  - Its `features` are what XMPP carries: edits, reactions, replies, read markers and files. A retraction there is only a request, so `delete` is not among them.

#### Messages, groups and rooms
- **Messages between servers use [§14.4](#144-direct-conversations)'s mapping in both directions**, with the stanza ids of [§14.4](#144-direct-conversations).
- **Delivery.** The server only takes a contact's events off the feed once their server can be reached, so a message written while that server is down is delivered when it comes back. A first message to an unknown server that can't be reached fails at once with `<remote-server-not-found/>`.
- **Groups here.** An owner adds someone on another XMPP server to a group that is open to federation with `federation_peers: any` ([§12.4](federation.md#124-conversations-across-servers)), and that a household person owns ([§6.11](reach.md#611-external-links-serve-the-household)). They get a direct invitation (XEP-0249) and join the room from their own server like any MUC.
- **Rooms elsewhere.** An XMPP app here can join rooms on other servers and talk in them: the server passes their presence, messages and queries through.
  - Those rooms are not HFCP conversations, so HFCP apps don't see them and the server keeps no copy.
  - The app's presence in such a room is its own act: people there see it. While the person is `invisible`, the server takes its `<show>`, status and priority out.
- Typing, chat states and presence (the combined one, [§6.12](presence.md#612-presence-presence-profile), [§14.3](#143-addresses-roster-and-presence)) cross between servers. So do calls ([§14.14](#1414-calls-with-xmpp-apps)).

#### Blocking
Blocking (XEP-0191) is advertised on the server's disco#info with server-to-server on. Anyone on any XMPP server can write to the household, so each user can block a person (bare JID) or a whole server (domain).

- Stanzas from them are refused with `<service-unavailable/>` (presence is dropped) and never stored.
- Messages to them fail with `<not-acceptable/>` and `<blocked xmlns="urn:xmpp:blocking:errors"/>`.
- People on this server can't be blocked this way (`<not-allowed/>`): they are household members.

#### Strangers and reach
These follow [§6.10](reach.md#610-reach-contact-rules-and-requests).

- A message from someone the recipient's contact rules don't let in is held as a request, or refused. A held request answers nothing.
- A refused message, one to an account outside its reach, and one to an account that doesn't exist all get the same `<service-unavailable/>`. Presence to them is dropped, and iq (vCard, ping) gets `<service-unavailable/>`.
- Bridged people, bots and bridges' users are accounts that don't exist ([§6.11](reach.md#611-external-links-serve-the-household)).
- Accounts below `open` reach send nothing over server-to-server XMPP (`<not-allowed/>`).
- Replies to what a person's own XMPP app sent (a room elsewhere, a query) are not first contact.

### 14.11 Not supported (yet)
- **End-to-end encryption (OMEMO, OpenPGP).** HFCP is plaintext at the server by design (TLS to the server).
  - The server advertises no PEP, so apps publish no OMEMO device lists and send plain messages.
  - A message carrying OMEMO, OpenPGP for XMPP or legacy PGP is refused with a `not-acceptable` error and a readable explanation. It is never stored as text. The same holds for messages from other servers.
- PEP and its users (XEP-0163, avatars XEP-0084, bookmarks 2 XEP-0402).
- Blocking people on this server.
- Delivery receipts (XEP-0184).
- In-band registration.
- SCRAM.
- MUC private messages.
- Outgoing chat markers.
- Stream management between servers.
- Bidirectional server streams (XEP-0288).

### 14.12 XMPP Compliance Suites
What the profile covers of XEP-0479 (XMPP Compliance Suites), and what it leaves out: Core, IM and Mobile at the Advanced Server level, for clients and between servers. It leaves some items out, so implementing this profile does not by itself make a server compliant with the suites.

**Covered**

| XEP / RFC | Suite and level | How |
|---|---|---|
| RFC 6120 core: client streams, STARTTLS, SASL, bind | Core | [§14.1](#141-turning-it-on), [§14.2](#142-accounts-and-sessions) |
| RFC 6120 core: server-to-server, SASL EXTERNAL | Core | [§14.10](#1410-server-to-server) |
| RFC 7622 addresses | Core | Localparts are HFCP usernames |
| RFC 7590 TLS | Core | TLS 1.3 for clients, 1.2 or later between servers |
| XEP-0030 Service Discovery | Core | |
| XEP-0115 Entity Capabilities | Core | Passed through in presence; people's combined presence carries the server's while calls are on ([§14.14](#1414-calls-with-xmpp-apps)) |
| XEP-0114 Component Protocol | Core | Components are bridges ([§14.13](#1413-components-xep-0114-are-bridges)); off by default, loopback or LAN only |
| XEP-0220 Server Dialback (with XEP-0344) | Core | Inside TLS only |
| XEP-0368 SRV for XMPP over TLS (direct TLS) | Core | For clients and servers |
| RFC 6121 IM (roster, presence, messages) | IM | The roster is derived ([§14.3](#143-addresses-roster-and-presence)) |
| XEP-0045 Multi-User Chat | IM | HFCP groups as rooms; rooms elsewhere joined by pass-through ([§14.10](#1410-server-to-server)) |
| XEP-0249 Direct MUC Invitations | IM | Sent when you are added to a group |
| XEP-0048 / XEP-0049 Bookmarks in private storage | IM | Derived from your groups |
| XEP-0054 vcard-temp | IM | Display names, read-only |
| XEP-0191 Blocking | IM | For people and servers elsewhere ([§14.10](#1410-server-to-server)) |
| XEP-0280 Message Carbons | IM | [§14.7](#147-carbons) |
| XEP-0313 Message Archive Management | IM (Advanced) | User and room archives |
| XEP-0359 Unique and Stable Stanza IDs | IM (Advanced) | [§14.4](#144-direct-conversations) |
| XEP-0363 HTTP File Upload | IM (Advanced) | [§14.8](#148-file-upload) |
| XEP-0410 MUC Self-Ping | IM (Advanced) | [§14.5](#145-groups-as-rooms) |
| XEP-0198 Stream Management | Mobile | For clients, with resumption; not between servers |
| XEP-0352 Client State Indication | Mobile | Chat states and typing are held back while inactive; inactive is idle in presence ([§6.12](presence.md#612-presence-presence-profile)) |
| XEP-0357 Push Notifications | Mobile (Advanced) | With server-to-server XMPP, to app servers that pass the third-party list; count only ([§14.9](#149-push)) |
| XEP-0199 Ping | (keep-alive) | [§14.2](#142-accounts-and-sessions) |
| XEP-0308, XEP-0424, XEP-0444, XEP-0461, XEP-0333, XEP-0085, XEP-0066, XEP-0428 | (outside the suites) | As mapped in [§14.4](#144-direct-conversations) |
| XEP-0166, 0167, 0176, 0320, 0338, 0353 Jingle calls | Calls | For apps signed in here and contacts on other servers ([§14.14](#1414-calls-with-xmpp-apps)) |
| XEP-0215 External Service Discovery | Calls | The server's own media port, for address lookups only |

**Left out**

| XEP / RFC | Suite and level | Why, or what happens instead |
|---|---|---|
| XEP-0163 PEP | Core (Advanced) | No PEP, so no OMEMO device lists |
| XEP-0288 Bidirectional server-to-server | Core (Advanced) | One stream each way |
| XEP-0402 / XEP-0223 PEP bookmarks and private storage | IM | Needs PEP |
| XEP-0153 / XEP-0084 / XEP-0398 avatars | IM | Avatars aren't kept ([§14.3](#143-addresses-roster-and-presence)) |
| XEP-0421 Occupant identifiers | IM (Advanced) | Rooms are non-anonymous; real JIDs are shown |
| XEP-0157 Contact addresses | IM | |

The suites and levels are those of XEP-0479's 2023 suites and have not been verified against its published text. Check them against the latest revision.

### 14.13 Components (XEP-0114) are bridges
An XMPP gateway (Slidge's slidgram for Telegram, slidgnal for Signal, matteridge for Mattermost) connects as a component. To this server it is a bridge ([§10](bridges.md#10-bridges-bridges-profile)) like any other, with one owner, a network, declared `reaches` and `features`, and a lock; its contacts are bridged users, never XMPP contacts.

#### Connecting
- **Off by default.** The component port is closed unless the operator sets it. It listens on, and accepts connections from, the loopback only; a private (LAN) address only when the operator opts in, and any address only with a further override. XEP-0114 streams are not encrypted, so the gateway belongs on the same machine.
- **Set up first.** Its owner creates the component as their bridge (`POST /me/bridges`, or an admin for them with `POST /admin/bridges`) with `"transport": "xmpp-component"` and its `domain` ([§10.1](bridges.md#101-setting-up-a-bridge)). A gateway to a refused host waits for an admin's approval like any bridge.
- **Domains.** Only a registered, enabled component's domain is accepted (`<host-unknown/>` otherwise), and no server-to-server peer may claim a subdomain of the XMPP domain.
- **Handshake.**
  1. The server sends a fresh stream `id`.
  2. The component answers `<handshake/>` with the lowercase hex SHA-1 of `id` followed by the secret, as XEP-0114 requires.
  3. The server compares it in constant time and answers `<handshake/>`, or `<not-authorized/>`.

  Failed attempts are rate-limited.
- **Storing the secret.** The server can't keep only a hash of the secret, because it must compute that digest. For example, a server can derive each secret from a key file outside the database and store only a nonce and a hash, so a database copy alone can't connect.
- **One connection.** A new connection for a domain replaces the live one (`<conflict/>`). A new secret, pausing or deleting the bridge ends it. While no gateway is connected, household members' messages wait on the bridge's feed and are sent once it is back.

#### What it may reach
- **Who it may speak for.** Every stanza from the component is from its own domain. It may address the server (service discovery, ping), the upload service ([§14.8](#148-file-upload); its files belong to the bridge's user), and the household's people, nothing else (`<not-allowed/>`).
- **Privileges.** The server advertises XEP-0356 permission to send messages as people (`message`, `outgoing`) and nothing more: the roster is derived, and there is no PEP.
- **Its owner only.** A gateway works for its owner, and only while their reach is `open` ([§10.1](bridges.md#101-setting-up-a-bridge)): nothing reaches anyone else from it, and nothing goes from anyone else to it.
  - For anyone else, and for the owner below `open` reach, the gateway gets the same `<service-unavailable/>` (with no text) as for an account that doesn't exist, for its own stanzas and for privileged ones it claims are someone's ([§6.10](reach.md#610-reach-contact-rules-and-requests)): it can't tell who is there.
  - Service discovery of the gateway is allowed, so apps can show it. An iq result or error from the gateway reaches the owner's app only when that app asked it that iq.
- **Stopping.** Pausing or deleting the bridge, or the owner's reach dropping below `open`, stops it at once:
  - nothing more is relayed (new messages in its portals get `msg.status` `failed`);
  - the gateway gets the owner's `unavailable` presence, and their presence no longer goes to it;
  - the server leaves the rooms it joined for them.
- **Presence and the lock.** A gateway whose lock is amber or red never gets the owner's presence at all ([§6.12](presence.md#612-presence-presence-profile)).
- **Contact rules.** Bridge networks let strangers in by default ([§6.10](reach.md#610-reach-contact-rules-and-requests)), and the owner's own contact rules apply, to messages, subscriptions (accepted only for a contact the rules let in) and invitations.
- **External links ([§6.11](reach.md#611-external-links-serve-the-household)).** A gateway relays only for the household: once a portal has no local owner, nothing more goes between it and the network, either way.

#### Portals
- **Opening a chat.** `bridge.open` ([§10.5](bridges.md#105-starting-a-chat-net-in-new-chat)) for a component opens the direct portal between the owner and the gateway contact whose JID localpart is the target (XEP-0106 escaped), such as `telegram/+15550100` for `+15550100@telegram.home.example`. The server answers for the gateway: it doesn't ask it whether the contact exists, so a wrong one shows as failed messages.
- **Invitations.** A gateway's invitation to a room (XEP-0249, or XEP-0045 mediated) is a portal answering an invitation (`invited_by`, [§10.4](bridges.md#104-portals-conversations-that-mirror-a-remote-chat)). The inviting contact (or, when only the gateway or the room sent it, a stranger on the network) is judged by the person's contact rules:
  - allowed: the server joins;
  - `requests`: the group portal waits in the person's Requests and the server joins the room only once they accept;
  - `refuse`: nothing is made.
- **No portal from messages alone.** A room's messages alone never make a portal: only a room the server joined for the person, from an invitation, the gateway's list of the person's rooms, or the person's own XMPP app.
- **Contacts.** A contact `+15550100@telegram.home.example` is the bridged user `telegram/+15550100`, shown to XMPP apps from the contact's gateway JID.
  - The address is `<net>/<JID localpart>`, or a readable part and a hash when the localpart doesn't fit [§10.3](bridges.md#103-bridged-users).
  - Its remote id is the JID's localpart; a participant with no JID of its own is `room/nick`.
- **Chats and rooms.** A chat is a direct portal of the owner's per contact; a room on the gateway is a group portal per room.
- **The server is the person's MUC client:** it joins the room as `<person>@<domain>`, with a resource of its own, and the person's apps see an HFCP group. An XMPP app that tries to join the gateway's room directly is told so and invited to the HFCP group. Participants join the portal when they first speak.

#### Mapping

| XMPP | HFCP |
|---|---|
| `<message type="chat">` from a contact | a message by the bridged user in the direct portal; `txn` and `origin.remote_id` from the stanza `id`; `<delay/>` gives the sent time |
| `<message type="groupchat">` from a room | a message in the group portal; the room's `<stanza-id/>` is the remote id |
| the room reflecting the server's own message | the household message's remote id (`msg.status` `sent`), so later references resolve |
| XEP-0356 privileged message from a person | the person's message, sent from the network's own app; not echoed back |
| XEP-0308 correction, XEP-0424 retraction, XEP-0444 reactions, XEP-0461 reply | edit, delete, reactions, `reply_to`, both ways, by remote id |
| XEP-0333 `displayed` | a person's read marker goes out on the newest bridged message they read |
| XEP-0184 receipt, error stanza on a relayed message | `msg.status` `sent` or `failed` |
| XEP-0363 upload to this server, XEP-0066 link | a file ([§14.8](#148-file-upload)); links to refused hosts ([§5.4](../core/05-third-parties.md#54-third-parties)) are removed with a note |
| XEP-0085 chat states | typing in, and passed through from people's XMPP apps |
| presence, `subscribe` | passed to the owner's XMPP apps; a subscription is accepted both ways when the owner's contact rules let the contact in; the owner's combined presence goes to their gateways while their reach is `open` and the gateway's lock is yellow or better ([§6.12](presence.md#612-presence-presence-profile)) |
| the gateway's own messages and commands (XEP-0077, XEP-0050) | passed between the gateway and the person's XMPP apps, not stored |

#### Rules, lock and registration
- **Portal rules.** Everything the gateway sends goes through the bridge's portal rules ([§10.4](bridges.md#104-portals-conversations-that-mirror-a-remote-chat), [§10.6](bridges.md#106-rules-that-protect-the-household)): the bridge's device, `txn` and origin, its rate limit (the server reads more slowly rather than dropping), and its `features` (what it doesn't carry is dropped both ways).
- **Only the owner's actions go out:** another member's message gets `msg.status` `failed`, because the account is theirs (a component doesn't relay the household, `relays_household: false`).
- **The lock** ([§10.7](bridges.md#107-how-apps-show-bridged-conversations)) comes from `reaches`, as for any bridge: a gateway to Signal (`signal.org`, end-to-end encrypted platform) is `middleman`, and apps say the messages are encrypted to the home server, never end to end; one to Telegram (`telegram.org`) is `compromised`.
- **Registration with the gateway.** The owner registers from their own XMPP app as usual (in-band registration or the gateway's ad-hoc commands, a chat with the gateway's JID): the server passes it through. This version gives people who use only HFCP apps no way to do that; a later version may mirror the gateway's chat into the conversation with the bridge's own user, `*<net>/<owner>`.

### 14.14 Calls with XMPP apps
An XMPP app signed in here can call, and be called by, the server's other people, whichever app they use. So can contacts on other XMPP servers ([§14.10](#1410-server-to-server)). The app's call is an ordinary call ([§6.9](calls.md#69-calls-calls-profile)): it rings the other person's HFCP and XMPP apps, it is logged, and the same rules decide who may call whom. Direct conversations only.

#### The other end is the server
- To the app, every call is with `<them>@<domain>/hfcp`, the resource their presence comes from ([§14.3](#143-addresses-roster-and-presence)).
- Its disco#info lists Jingle, RTP audio and video, ICE-UDP, DTLS and message initiation, and their presence carries the matching capabilities (XEP-0115), since apps offer calls only to a contact whose capabilities they could look up. So does the presence contacts on other servers may see.
- Sound and picture go to the server's media port, never to the other person's device, and the server decrypts them as it does every call's ([§6.9](calls.md#69-calls-calls-profile)).

#### Ringing
Ringing is Jingle Message Initiation (XEP-0353).

- **A call from an app.** An app's `<propose/>` starts the call. The server answers `<ringing/>`, then `<proceed/>` when somebody answers or `<reject/>` when they decline or nobody does.
- **A call to the person.** Each of their XMPP apps gets a `<propose/>` whose id is the call's, written as a UUID. When one of their apps answers or declines, the others get that as a carbon (XEP-0280). An app without carbons gets a `<retract/>`.
- A session-initiate without a `<propose/>` rings too, and is accepted when somebody answers.

#### The session
- The session is Jingle (XEP-0166, 0167, 0176, 0320, 0338): one Opus content, and one VP8 content for a video call. A session without a DTLS fingerprint is refused.
- The media ports are the ones of [§6.9](calls.md#69-calls-calls-profile), but the server runs full ICE here, because these apps have no way to say or learn that a peer is ICE-lite.
- **Without BUNDLE**, audio and video have a transport each. The server follows what a calling app offers. For an app it calls, it goes by the app's entity capabilities (Dino).
- **The other person's screen** takes the place of their camera, since these apps show one picture.
- **Nobody is left alone.** When the other person hangs up, the app's session ends. When they drop off without hanging up, they have 6 seconds to come back. When 40 seconds after the answer the two aren't both connected, the call ends with `connectivity-error`.

#### Addresses
- **Where an app can be.** The server takes an app's UDP candidates at any unicast address, private ones too, except loopback, link-local and broadcast ones. Names (mDNS) are not looked up.
- **Address lookups.** The server lists itself as a STUN service (XEP-0215), and its media port answers plain binding requests, and nothing else of STUN or TURN. HFCP apps never ask.
- **Why.** Some XMPP apps ask their maker's server when the user's own names none, which would tell that server of every call. Dino still does so when every address of the server is private, because it ignores private addresses. Its user can only avoid that by using another app.

#### Contacts on other XMPP servers
This applies while server-to-server XMPP and calls are on. To them, the household person is again `<username>@<domain>/hfcp`, and the call goes through the household's server, which their app reaches directly. Nothing passes through their server but the signalling.

- **One call per conversation.** Direct conversations with them list `calls` among their features ([§2.1](../core/02-profiles.md#21-versions-and-features)). Any call an app here starts to a contact, or that is started in an HFCP app, is one call in that conversation: HFCP and XMPP apps here see it, and it is logged.
- **No direct path.** Stanzas about calls are never passed on between an app here and one elsewhere, whichever resource they name, except in rooms elsewhere: the two would talk directly and tell each other where they are.
- When both call each other at once, the lower id wins (XEP-0353 [§4.1](../core/04-discovery.md#41-addresses-one-server-several-ways-to-reach-it)).
- **Who can ring.** Only a contact whose messages would be let in at once can ring ([§6.10](reach.md#610-reach-contact-rules-and-requests)). A call from a stranger, a blocked contact or to an account that doesn't exist all get the same `<service-unavailable/>`, and nothing is stored. Calling needs open reach.
- **Private addresses.** The server neither tells such an app its private addresses nor sends anything to a private address the app names. So one end must be reachable from the internet: usually this server, with a public address in its media addresses and its UDP media port forwarded (for example 7882/udp).
- The first of the contact's apps to answer is the one in the call. Stanzas from their other apps about it are ignored.
- Their `/hfcp` disco#info is answered only while a call with them is on, or if they may see the person's presence ([§6.12](presence.md#612-presence-presence-profile)).

#### Not carried in v0.1
- Group calls.
- Calls through a bridge or with someone on another HFCP server: these ring in HFCP apps only, and an app's `<propose/>` to one is rejected.
- ICE restart: an app that changes networks has to call again.
- Adding a picture to a voice call (`content-reject`).
- Recording: these apps can't show that a call is recorded, so a call with one isn't ([§6.9](calls.md#69-calls-calls-profile), `unsupported`).
