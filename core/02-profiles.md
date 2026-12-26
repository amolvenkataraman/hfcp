# Profiles, versions and features

HFCP is modular: a small base that every server implements, and optional parts on top. This file lists the profiles a server can implement, the protocol version, and the named features that servers and conversations advertise.

## 2. Profiles
| Profile | Contents | Required |
|---|---|---|
| Core | Accounts, devices, conversations, messages, edits, deletes, reactions, read markers, event log, sync, discovery | Yes |
| Media | Uploads, content-addressed files, signed download URLs, thumbnails | SHOULD |
| Search | Server-side full-text and substring search | SHOULD |
| Push | Wake-ups with no message content, sent only to a push distributor the operator runs (UnifiedPush), never a vendor's push service | MAY |
| Admin | Account administration and server settings | MAY |
| Federation | A server domain, per-conversation federation, paired and open servers, one host per conversation, server-to-server sync ([§12](../profiles/federation.md#12-federation-federation-profile)) | MAY |
| Calls | Voice and video calls in a conversation: ringing, joining, a call log; media through the server itself (version 2) | MAY |
| Lines | Phone numbers as first-class objects (relay phone or provider) | MAY |
| Bridges | A separate program, set up for one person, mirrors their chats on another network ([§10](../profiles/bridges.md#10-bridges-bridges-profile)) | MAY |
| Bots | Accounts driven by programs: commands, buttons, webhooks; read only what they need ([§11](../profiles/bots.md#11-bots-bots-profile)) | MAY |
| Policy | Account trust levels, requests inbox ([§6.10](../profiles/reach.md#610-reach-contact-rules-and-requests)), children's accounts ([§6.13](../profiles/policy.md#613-childrens-accounts-policy-profile)), account limits ([§6.15](../profiles/policy.md#615-account-limits-policy-profile)) | MAY |
| Presence | Online, idle, do not disturb and invisible, among the people on one server, and to people they chat with elsewhere over a yellow lock or better ([§6.12](../profiles/presence.md#612-presence-presence-profile)) | MAY |
| XMPP | XMPP apps sign in as the server's users: chats, groups as rooms, archive, carbons, uploads; with open federation, contacts and rooms on other XMPP servers ([§14](../profiles/xmpp.md#14-xmpp-xmpp-profile)) | MAY |

A server lists the profiles it implements in its discovery document, by these names: `core`, `media`, `search`, `push`, `admin`, `federation`, `calls`, `bridges`, `bots`, `presence` and `xmpp`. Policy and Lines have no name yet.

### What an implementation must support
- **The base is one server on its own:** the Core profile and the base features ([§2.1](#21-versions-and-features)). It needs no domain, federation, bridges or XMPP. Everything else is optional and announced in discovery ([§4](04-discovery.md#4-discovery)).
- **Nothing optional is assumed.** An implementation never assumes that the other side has an optional profile or feature. It reads discovery, a conversation's `features` and, between servers, `GET /fed/info` ([§12.5](../profiles/federation.md#125-the-feed)), and does without what isn't there.

Some optional profiles bring something with them:

| If a server implements | Then |
|---|---|
| Federation | It needs a server domain ([§3.1](03-identifiers.md#31-usernames-and-the-server-domain), [§12.1](../profiles/federation.md#121-tiers-of-trust)). It MUST be able to parse bridged addresses (`<net>/<id>@domain` and `*<net>/<owner>@domain`, [§3.2](03-identifiers.md#32-addresses)), and accept other servers' bridged people in shared conversations ([§12.8](../profiles/federation.md#128-people-on-other-servers)), even if it implements no bridges itself. Running bridges and XMPP stay optional |
| XMPP | It needs a domain: the server domain, or an XMPP-only one ([§14.1](../profiles/xmpp.md#141-turning-it-on)). XMPP apps can sign in without federation; reaching other XMPP servers needs open federation ([§14.10](../profiles/xmpp.md#1410-server-to-server)) |
| Bridges | It adds the bridge endpoints to the client API and event feed that bridges use like any app ([§10](../profiles/bridges.md#10-bridges-bridges-profile)). A bridge is usually a separate program; building bridges in is optional ([§10.10](../profiles/bridges.md#1010-built-in-bridges)) |
| Push | It needs a push distributor the operator runs. Without one the profile is off ([§6.7](../profiles/push.md#67-push-push-profile)) |
| Calls | The server relays the media itself ([§6.9](../profiles/calls.md#69-calls-calls-profile)). Between servers, calls are a feature of their own: `calls` in `GET /fed/info` ([§12.11](../profiles/federation.md#1211-calls-between-servers)) |
| Presence | Between servers, presence is a feature of its own: `presence` in `GET /fed/info` ([§12.10](../profiles/federation.md#1210-presence-between-servers)) |

Sharing a conversation with a bridged person isn't reaching them. A group hosted on another server may have that server's bridged people as members, and everyone in it sees them and talks to them there. Outside it, bridged people and bridges' own users can't be reached from any other server ([§6.11](../profiles/reach.md#611-external-links-serve-the-household)).

### 2.1 Versions and features
Discovery ([§4](04-discovery.md#4-discovery)) carries the protocol `version` (`0.1`) and `features`, the features the server implements. Feature names are stable: new features get new names, and names are never reused or renamed.

| Feature | Covers | Required |
|---|---|---|
| `edit` | Editing your own messages | Base |
| `delete` | Deleting messages, purged everywhere | Base |
| `reactions` | Emoji reactions | Base |
| `replies` | Replies (`reply_to`) | Base |
| `read` | Read markers and unread counts | Base |
| `files` | Attachments | Base |
| `shared_history` | The `shared` history setting ([§6.4](06-objects.md#64-membership-and-visibility)) | Base |
| `ephemeral` | Messages that are never stored (`persist: false`) | Base |
| `later` | Messages sent at a chosen time ([§7.1](07-endpoints.md#71-send-later); this server only) | Optional |
| `search` | Server-side search | Optional |
| `pins` | Pinned messages ([§6.14](06-objects.md#614-pinned-messages)) | Optional |
| `calls` | Voice and video calls ([§6.9](../profiles/calls.md#69-calls-calls-profile)) | Optional |
| `polls` | Polls (`msg.poll`, [§6.5](06-objects.md#65-message)) | Optional |
| `bots` | Bots ([§11](../profiles/bots.md#11-bots-bots-profile)) | Optional |
| `lists` | Shared lists (`msg.list`, [§6.5](06-objects.md#65-message)) | Optional |

- Every server implements the base features. Optional features are the ones not every server can afford, such as calls, which relay media.
- **Per conversation.** A conversation's `features` ([§6.2](06-objects.md#62-conversation)) are what every party in it supports:
  - this server's `features`;
  - narrowed by each HFCP server with members in it, to what that server carries across servers (`GET /fed/info`, [§12.5](../profiles/federation.md#125-the-feed)). An older server lacks newer features, so a newer server degrades to what an older one supports. Federation v0.1 doesn't carry `ephemeral` or `shared_history`; it carries `calls` between servers that both list it ([§12.11](../profiles/federation.md#1211-calls-between-servers));
  - narrowed by each other network in it. XMPP: `edit`, `reactions`, `replies`, `read` and `files`, and in direct conversations `calls` ([§14.14](../profiles/xmpp.md#1414-calls-with-xmpp-apps)). Each bridge declares what it carries ([§10.1](../profiles/bridges.md#101-setting-up-a-bridge)); Matrix is a bridge.
  - `search` runs on this server's copy of the conversation, so other parties don't narrow it.
- Apps show a feature only when the conversation lists it. A new optional feature, or a new optional transport, slots into the same list.
