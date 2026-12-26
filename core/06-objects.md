# Objects

The objects that servers and clients exchange: users, conversations, messages and files, with the rules for membership, visibility and pinned messages. The endpoints that use them are in [§7](07-endpoints.md#7-endpoints-core-media-search), and their JSON Schemas are in [JSON Schemas](../reference/schemas.md).

## 6. Objects

### 6.1 User
Schema: [`user.schema.json`](../reference/schemas.md#userschemajson).

`{ "id": "u_…", "addr": "alice", "display_name": "Alice", "avatar": "sha256:…" | null }`

| Field | Type | Meaning |
|---|---|---|
| `id` | string | `u_` and a UUIDv7 ([§3.3](03-identifiers.md#33-object-ids)) |
| `addr` | string | The address, in the form for its context ([§3.2](03-identifiers.md#32-addresses)) |
| `display_name` | string | The name people are shown by |
| `avatar` | string or `null` | A file id ([§6.6](#66-file)) |
| `avatar_url` | string or `null` | A signed thumbnail URL. The server adds it wherever it returns a User, and clients show avatars with it |
| `kind` | string | `person`, `bot` ([§11](../profiles/bots.md#11-bots-bots-profile)) or `bridged` ([§10](../profiles/bridges.md#10-bridges-bridges-profile)). Absent means `person` |
| `bot` | object | A bot adds `bot: {owner, about, public, reads, reaches}` |
| `bridged` | object | A bridged user adds `bridged: {net, remote}` |

- `GET /me` adds `admin` (bool), `reach` ([§6.10](../profiles/reach.md#610-reach-contact-rules-and-requests)) and `child: true` for a child's account ([§6.13](../profiles/policy.md#613-childrens-accounts-policy-profile)).
- Conversation members carry `avatar` and `avatar_url` too.
- Apps mark bots and bridged people wherever they show a name.

### 6.2 Conversation
Schema: [`conversation.schema.json`](../reference/schemas.md#conversationschemajson).

```json
{ "id": "c_0193b0c4…", "type": "direct" | "group",
  "title": "Family" | null,
  "host": null,
  "federation": "off" | "on" | "locked",
  "history": "joined" | "shared",
  "federation_peers": "paired" | "any",
  "tier": "hfcp" | "external",
  "features": ["edit", "delete", "reactions", "replies", "read", "files", "shared_history", "ephemeral", "search"],
  "security": { "level": "local", "parties": [] },
  "members": [ { "addr": "alice", "display_name": "Alice", "role": "owner" | "member", "read_n": 41 } ],
  "last_n": 42, "created_at": "2026-12-14T19:00:00Z" }
```

| Field | Type | Meaning |
|---|---|---|
| `id` | string | `c_` and a UUIDv7 ([§3.3](03-identifiers.md#33-object-ids)) |
| `type` | string | `direct` or `group`, described below |
| `title` | string or `null` | A group's title (optional). A direct conversation has none |
| `host` | string or `null` | The hosting server's domain, or `null` when the server you are talking to hosts it |
| `federation` | string | `off`, `on` or `locked` ([§6.3](#63-federation-state-of-a-conversation)) |
| `history` | string | What members can read: `joined` (default) means messages from when they joined; `shared` means the whole conversation. See [§6.4](#64-membership-and-visibility) |
| `federation_peers` | string | Which servers a conversation open to federation admits people from: `paired` (default) or `any` ([§12.4](../profiles/federation.md#124-conversations-across-servers)) |
| `tier` | string | `hfcp` or `external`, described below |
| `features` | array of strings | What every party in the conversation supports ([§2.1](02-profiles.md#21-versions-and-features)). Apps show a feature only when it is listed |
| `security` | object | The conversation's lock ([§5.4](05-third-parties.md#54-third-parties)), described below |
| `members` | array | The current members, described below |
| `last_n` | integer | The number (`n`) of the latest message |
| `created_at` | string | When it was created (RFC 3339) |
| `bridges` | array | On a bridge's portal ([§10.4](../profiles/bridges.md#104-portals-conversations-that-mirror-a-remote-chat)), or a conversation with a bridge's own user ([§10.7](../profiles/bridges.md#107-how-apps-show-bridged-conversations)) |
| `calls_only` | bool | `calls_only: true` marks a direct chat with a bridged person that has calls and their log but no messages ([§10.11](../profiles/bridges.md#1011-calls-through-a-bridge)) |
| `pins` | array of strings | The pinned messages' ids ([§6.14](#614-pinned-messages)) |
| `last_message` | Message | Only in `GET /v1/conversations`: the latest message the viewer can see, possibly a tombstone |
| `unread` | integer | Only in `GET /v1/conversations`: the unread count ([§6.5](#65-message)) |

#### Direct conversations and groups
- A **direct** conversation has exactly two members, no title, and is unique per pair: creating it again returns the existing one. Both members are owners.
- A **group** has a title (optional) and at most `limits.group_size` members. Bridged people don't count, so a large room on another network can be a portal. The creator is its owner.

#### Members
`members` lists current members, with each one's display name and read marker. Clients show people by display name, looking up a message's `from.addr` among the members.

| Field | Meaning |
|---|---|
| `addr` | The member's address |
| `display_name` | The member's name |
| `role` | `owner` or `member` |
| `read_n` | The member's read marker ([§6.5](#65-message)) |
| `avatar`, `avatar_url` | As on a User ([§6.1](#61-user)) |
| `kind` | The member's `kind` ([§6.1](#61-user)), absent for people |
| `bridged` | On bridged members: their `{net, remote}` ([§6.1](#61-user)) |
| `network` | On a remote member ([§12.8](../profiles/federation.md#128-people-on-other-servers)): `hfcp`, `xmpp`, or a bridge's `net` |
| `trust` | On a remote member ([§12.8](../profiles/federation.md#128-people-on-other-servers)): `paired` or `open` |

#### Tier
- `tier` is `hfcp` when everyone is on this server or on an HFCP server federating natively ([§12](../profiles/federation.md#12-federation-federation-profile)), paired or open, whatever version it runs.
- It is `external` when anyone is reached through another network: XMPP server-to-server, a bridge ([§10](../profiles/bridges.md#10-bridges-bridges-profile)) or Matrix.
- A person on this server who uses an XMPP app is a member like any other and doesn't make a conversation external.

Apps MUST mark external conversations, subtly: a tint or a small mark on the conversation and its messages, quieter than the blue and green bubbles some phones use. They SHOULD name the networks in the conversation's details.

For example, an app can use these four marks together, none of them in a lock colour:
1. **Your own bubbles** come in three tones:
   - the full accent;
   - a slightly discoloured step when the conversation is still `local` or `secure` but lacks features your server offers (an older server, [§6.2](#62-conversation) `features`);
   - a much more discoloured step, signalling a potential security risk, whenever `security.level` is not `local` or `secure`.
2. **A small network badge** sits on each external person's avatar (never on yours), and a group's avatar counts them.
3. **The subtitle** names the network ("on XMPP · frank@jabber.org", "3 people · on XMPP and WhatsApp too"), and list previews start with it.
4. **The send button** carries the same badge, named "Send over XMPP".

#### Security
`security` is the conversation's lock ([§5.4](05-third-parties.md#54-third-parties)), computed by the server: `{level, parties: [{kind, name, host?, level, why}]}`.

| Field | Meaning |
|---|---|
| `level` | `local`, `secure`, `platform`, `middleman` or `compromised`: the worst of its parties' levels (`local` with none) |
| `parties[].kind` | `server` (an HFCP server), `network` (another network's server), `bridge`, `bot` or `proxy` |
| `parties[].name` | The server's domain, or the bridge's or bot's name |
| `parties[].host` | Where it is reached |
| `parties[].level` | This party's own level |
| `parties[].why` | A sentence apps can show |

#### When these change
The server recomputes `tier`, `features` and `security` whenever membership or a peer changes. Any change to them emits `conv.updated`: a membership change, or a peer that is paired, or that reports a different version or features.

### 6.3 Federation state of a conversation
Every conversation is local only when created. Opening it to federation is a deliberate, per-conversation choice.

| State | Remote members | Address form | Can move to |
|---|---|---|---|
| `off` (default) | Impossible | Bare | `on` |
| `on` | Allowed (servers the host federates with, [§12.4](../profiles/federation.md#124-conversations-across-servers)) | Qualified | `locked` |
| `locked` | Removed, can't be added | Qualified (kept) | `on` |

- Only an owner can change the state, with `PATCH /v1/conversations/{id}` `{"federation": …}`. In v0.1 only groups can change state; a direct conversation with a remote user starts as `on` (Federation profile).
- `off` → `on` requires a server domain; without one the server answers `federation.no_domain`.
- There is no way back to `off`: once addresses have been shared with a domain, they keep it. `locked` makes the conversation local only again while keeping qualified addresses: every remote member is removed ([§12.4](../profiles/federation.md#124-conversations-across-servers)).
- Each change emits `conv.updated`.

### 6.4 Membership and visibility

#### Joining and leaving
- Founding members join at the `seq` of `conv.created`. Added members join at the `seq` of their `member.added`, and leave at the `seq` of their `member.removed`.
- Any member can add members and rename a group. An owner can remove anyone; anyone can remove themselves.
- `member.removed` is delivered to the removed user and is the last event they get for that conversation.
- A new member's read marker starts at the conversation's current `last_n`.
- **A group always has an owner here.** When its last owner on this server leaves or is removed, the person on this server who has been in it longest becomes one, and a `conv.updated` says so. Bridged people, bots and people on other servers don't inherit it.

#### Which events a user receives
- A user receives an event only if they were a member when it was written. A new member's event stream starts at their `member.added`, whatever the history setting.
- An edit or deletion (`msg.edited`, `msg.deleted`) carries a whole message, so it also needs that the user can see that message under the rules below.

#### Which messages a user can see
This covers history, search, `last_message`, file access, replying and reacting. It follows the conversation's `history` setting:

| `history` | A member sees |
|---|---|
| `joined` (default) | Messages sent while they were a member |
| `shared` | Every message sent up to the time they left (all of them, while they are still a member), including messages from before they joined |

- Past members can still page the history they could see, but nothing sent after they left. They see those messages as they are now: an edit, a reaction or a deletion made later shows for them too.
- An owner changes the setting with `PATCH /v1/conversations/{id}` `{"history": …}`. It applies to the whole history at once (switching to `shared` reveals earlier messages to current members) and emits `conv.updated`.
- Direct conversations ignore the setting.

### 6.5 Message
Schema: [`message.schema.json`](../reference/schemas.md#messageschemajson). Example:
```json
{
  "id": "m_0193b0c5…",
  "conv": "c_0193b0c4…",
  "n": 912,
  "from": { "addr": "alice", "device": "d_0193b0a1…" },
  "ts": { "sent": "2026-12-14T19:02:11Z", "recv": "2026-12-14T19:02:11.284Z" },
  "type": "msg.text",
  "body": { "text": "Dinner at 7? @Dave",
            "spans": [ { "t": "mention", "s": 13, "e": 18, "addr": "dave" } ] },
  "reply_to": null,
  "files": [ { "id": "sha256:…", "mime": "image/jpeg", "size": 183224, "name": "IMG_2041.jpg",
               "w": 1600, "h": 1200, "url": "https://chat.home.example/v1/media/sha256:…?exp=…&sig=…&u=…" } ],
  "persist": true,
  "origin": null,
  "edited": false,
  "deleted": false,
  "reactions": { "👍": ["bob"] },
  "txn": "k3f9"
}
```

#### Fields

| Field | Type | Meaning |
|---|---|---|
| `id` | string | `m_` and a UUIDv7 ([§3.3](03-identifiers.md#33-object-ids)) |
| `conv` | string | The conversation's id |
| `n` | integer | The message's number. Assigned by the host, it starts at 1 per conversation and has no gaps, except one jump when the host was restored from a backup ([§12.5](../profiles/federation.md#125-the-feed)). Deleted messages keep their `n`. Ephemeral messages have `0` |
| `from` | object | `{addr, device}`: the sender's address and device |
| `ts` | object | `ts.recv` is authoritative; `ts.sent` is the client's claim |
| `type` | string | See "Types" below |
| `body` | object | `{text, spans}`, see "Text and spans" below |
| `fallback` | string | Plain text for apps that don't know the type. At most 16,000 code points |
| `reply_to` | string or `null` | The id of a message in the same conversation that the sender can see |
| `files` | array | At most 20 files ([§6.6](#66-file)) |
| `persist` | bool | `false` for an ephemeral message |
| `origin` | object or `null` | Set on bridged messages, see below |
| `edited` | bool | `true` once the sender has edited it |
| `deleted` | bool | `true` on a tombstone |
| `reactions` | object | Each reaction key, with the addresses of the people who put it there |
| `txn` | string | The sending device's own id for the send ([§7](07-endpoints.md#7-endpoints-core-media-search)), see below |

Some messages carry more:

| Field | On | Meaning |
|---|---|---|
| `poll` | `msg.poll` | The poll, below |
| `list` | `msg.list` | The shared list, below |
| `voicemail` | `msg.file` | `{call, seconds}`, below |
| `transcript` | Voicemail | What was said ([§6.9](../profiles/calls.md#69-calls-calls-profile)) |
| `call` | `hfcp.call` | The call as it ended ([§6.9](../profiles/calls.md#69-calls-calls-profile)) |
| `recording` | `hfcp.recording` | The call it is a recording of ([§6.9](../profiles/calls.md#69-calls-calls-profile)) |
| `actions` | A bot's messages | Buttons ([§11.6](../profiles/bots.md#116-buttons)) |
| `interaction` | A bot's answers to commands | `{id, by, command?}` ([§11.7](../profiles/bots.md#117-answering-an-interaction)) |
| `private` | A bot's private answers | `private: true`: an ephemeral message delivered only to the person who asked |
| `undelivered` | Messages a bridge couldn't deliver | The reason, only for the sender ([§10.4](../profiles/bridges.md#104-portals-conversations-that-mirror-a-remote-chat)) |

- **`txn`** appears only on the viewer's own messages (any of their devices), wherever messages are served: the send response, events, history and `GET /messages/{id}`. A client matches it with `from.device` to replace its pending copy. Other members never see it.
- **`origin`** is `{ "net": "tel" | "xmpp" | "matrix" | "whatsapp" | …, "remote_id": "…", "remote_from": "…", "line": "+91…", "imported": true }` (`imported` only on backfilled messages, [§10.4](../profiles/bridges.md#104-portals-conversations-that-mirror-a-remote-chat)).
- **`voicemail`** `{call, seconds}` marks a `msg.file` with one audio file as left when that call, in the same conversation, went unanswered. Bridges set it ([§10.11](../profiles/bridges.md#1011-calls-through-a-bridge)), and so do apps for calls here ([§6.9](../profiles/calls.md#69-calls-calls-profile), Voicemail). Apps show it with the missed call.

#### Types

| `type` | Needs |
|---|---|
| `msg.text` | A non-empty `body.text` |
| `msg.file` | At least one file. `body` is an optional caption |
| `msg.poll`, `msg.list` | A card's own field, below |
| A namespaced extension type such as `org.example.poll` | MUST include `fallback` (plain text) |
| `hfcp.call`, `hfcp.recording` | Written by the server ([§6.9](../profiles/calls.md#69-calls-calls-profile)), with no `body` |

Types starting with `hfcp.` are reserved for messages the server writes. Clients can't send or edit them (`bad_request`).

#### Text and spans
- `body.text` is at most 16,000 code points. No HTML anywhere.
- `body.spans` marks parts of the text. Each span has `t` (its type), `s` (start) and `e` (end). Offsets count Unicode code points in `body.text`, and `e` is exclusive.
- All the `href`s and `addr`s of a message together are at most 64 KiB.

| Span type (`t`) | Extra field |
|---|---|
| `bold`, `italic`, `code` | None |
| `link` | `href`: an `http`, `https` or `mailto` URL |
| `mention` | `addr`: the address of the person mentioned |

#### Cards
Cards are messages with parts that people change together. Each kind has its own `type`, a field of the same name with its parts, a feature ([§2.1](02-profiles.md#21-versions-and-features)) and its own endpoints ([§7](07-endpoints.md#7-endpoints-core-media-search)).

- The server writes a card's `fallback`, and writes it again with every change, so an app or server that doesn't know the kind shows text that is right. A `fallback` the sender gives is ignored.
- Each change is made under a lock on the message, one after the other, and emits `msg.edited` with the message as it is now. `edited` stays `false`: nobody rewrote it. `PATCH /messages/{id}` is `bad_request`.
- Cards have no `body` or `files`, and are always stored (`bad_request` otherwise). They are deleted like any message, with everything in them.
- Any current member may change a card, unless its kind says otherwise. A change that changes nothing, such as a retry, writes no event.

#### Polls
Polls (`msg.poll`, feature `polls`) are cards.

- **Sent with** `poll: {question, options: [text], multiple?}`: a question of at most 300 characters and 2 to 12 different options of at most 100, one line each.
- **Served as** `poll: {question, options: [{text, votes: [addr]}], multiple, closed}`. Votes are open, like reactions: everyone sees who chose what.
- **Voting.** `POST /messages/{id}/vote` `{options: [0]}` sets the caller's whole choice, by the options' places from 0: more than one only with `multiple`, `[]` to take it back. Bots don't vote.
- **Closing.** The sender or an owner closes it for good. A closed poll keeps its result and takes no votes (`forbidden`).
- **Between servers** ([§12.6](../profiles/federation.md#126-writes-to-the-host)): `poll_vote` and `poll_close`.

#### Shared lists
Shared lists (`msg.list`, feature `lists`) are cards.

- **Sent with** `list: {title, items?: [text]}`: a title of at most 100 characters and up to 200 items of at most 200, one line each.
- **Served as** `list: {title, items: [{id, text, done}]}`, in the order they were added.
- Changes name items, never the whole list, so people editing at the same time don't undo each other.
- **Changing or adding.** `POST /messages/{id}/items` `{item, text?, done?}` changes what it names. An `item` the list doesn't have is added when `text` is there: the client chooses its id (1 to 64 letters, digits, `-`, `_`), so a retry adds nothing.
- **Removing.** `POST /messages/{id}/items/remove` `{items: [id], done?}` removes items. With `done: true` it takes only those still ticked: "clear ticked" leaves what someone has just unticked.
- The host remembers removed ids, without their text, so an add that arrives late doesn't bring one back.
- **Between servers** ([§12.6](../profiles/federation.md#126-writes-to-the-host)): `list_put` and `list_remove`.

#### Ephemeral messages
- Ephemeral messages (`persist: false`) are delivered to the conversation's devices connected over WebSocket (except the sending device). They are never stored, returned by history or search, or numbered (`n: 0`).
- In v0.1 they MUST NOT carry `files` (`bad_request`), because an uploaded file is already stored.
- `txn` still applies, held in memory for a short window, for example 2 minutes: a retry within it returns the original message (`200`) without delivering it again, and the same `txn` with other content gives `conflict.txn`.

#### Edits and deletion
- **Edits** (sender only) replace `body` and set `edited: true`. The server keeps earlier bodies as revisions, which clients can't read.
- **Deleting** (sender or an owner) purges the content: the server MUST discard `body`, `fallback`, `files`, `reactions` and every revision, and returns a tombstone (`deleted: true`, with those fields absent). Deleted means gone, not hidden.

#### Read markers and unread counts
- A member's `read_n` never decreases. Sending a message advances the sender's own `read_n` to it.
- `unread` counts messages above `read_n`, sent by others, not deleted, and visible to the member.

### 6.6 File
Schema: [`file.schema.json`](../reference/schemas.md#fileschemajson).

A file reference, as served in a message's `files`:

| Field | Type | Meaning |
|---|---|---|
| `id` | string | `sha256:` and the hash of the content ([§3.3](03-identifiers.md#33-object-ids)) |
| `mime` | string | The file's type |
| `size` | integer | Its size in bytes |
| `name` | string | Optional, given by the sender |
| `w`, `h` | integer | An image's displayed width and height |
| `url` | string | A signed download URL |
| `thumb` | string | A signed URL of the thumbnail, for images the server can decode |
| `blocked` | bool | `true` instead of `url` and `thumb` on a file the viewer's account may not open ([§6.13](../profiles/policy.md#613-childrens-accounts-policy-profile), [§6.15](../profiles/policy.md#615-account-limits-policy-profile)) |

#### Upload
`POST /v1/media` with the raw bytes as the body and a `Content-Type` header → `{ id: "sha256:…", mime, size, w?, h? }`.

- The same bytes give the same id, whoever uploads them.
- The server sniffs the type and trusts the declared one only if the sniff is inconclusive and the declared type can't be active content.
- It records width and height for PNG, JPEG, GIF and WebP.
- Files over `limits.upload_bytes` give `limit.upload_size`.
- A server MAY cap the bytes of files one account holds (`limits.upload_quota_bytes`, `0` for no cap; a file the account already holds costs nothing more). An upload past it gives `limit.upload_quota`.

#### Use in a message
A message lists files by id (and an optional `name`). The sender must have uploaded the file or be able to see a message that carries it; the server fills in `mime`, `size`, `w` and `h`.

#### Download
- `GET /v1/media/{id}` with a bearer token, if the user uploaded the file or can see a message that carries it. Avatars can be read by any user on the server.
- **Signed URLs.** Browsers can't send a bearer token from `<img>`, so whenever the server returns a file reference inside a message it adds `url`, a signed download URL (an HMAC over the file id, the variant, the viewing user and an expiry, valid 6 to 12 hours). A request with a valid signature needs no token. Signed URLs are generated when served and never stored.
- **Blocked files.** A file the viewer's account may not open ([§6.13](../profiles/policy.md#613-childrens-accounts-policy-profile), [§6.15](../profiles/policy.md#615-account-limits-policy-profile)) has `blocked: true` instead of `url` and `thumb`, and its download is `not_found`.
- **Headers.** Downloads are served with `X-Content-Type-Options: nosniff`, a sandboxing `Content-Security-Policy`, and `Content-Disposition: inline` for images, `attachment` otherwise.

#### Thumbnails and orientation
- For images the server can decode (JPEG, PNG, GIF, WebP) a file reference also carries `thumb`, a signed URL for `GET /v1/media/{id}?variant=thumb`.
- A thumbnail is at most 640 px on the longest side, JPEG for opaque images and PNG for transparent ones, the first frame of an animation.
- Servers make thumbnails on first request and keep them. Images over 50 megapixels get no thumbnail.
- `w` and `h` are the displayed size, after the JPEG EXIF orientation is applied; thumbnails are already rotated. The original file is served unchanged.

#### Garbage collection
Files that no message references are deleted 24 hours after their last upload.

### 6.14 Pinned messages
Optional; feature `pins` ([§2.1](02-profiles.md#21-versions-and-features)). Any current member pins a message for everyone in the conversation, or unpins it: an address, a Wi-Fi password, a timetable.
- `PUT /messages/{id}/pin` and `DELETE /messages/{id}/pin` → `204`. Bots can't. At most 20 per conversation (`bad_request`). The same again changes nothing.
- The Conversation has `pins`: the messages' ids, newest pin first, left out when there are none. Each change emits `conv.updated`.
- `GET /conversations/{id}/pins` → `{messages}`, in the same order: only those the caller can read ([§6.4](#64-membership-and-visibility)), so someone who joined later may see fewer than `pins` lists.
- Deleting a message unpins it, without another event: clients drop it when they see `msg.deleted`.
- **Across servers** the host keeps the pins. A replica takes them from `conv.updated`, leaving out messages it doesn't have.
