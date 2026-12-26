# Endpoints

The HTTP endpoints of the Core, Media and Search profiles and some of the optional ones, with the rules for sending and searching, and the optional send-later feature. The objects they take and return are in [§6](06-objects.md#6-objects), and the error codes in [§9](09-errors.md#9-errors).

## 7. Endpoints (Core, Media, Search)
All under the `api` base from discovery. Bodies are JSON unless noted. Push and Admin endpoints are in [§6.7](../profiles/push.md#67-push-push-profile) and [§6.8](../profiles/admin.md#68-administration-admin-profile).

In the tables, `?` after a name marks an optional field or parameter, and an empty cell means there is none. An address in a path is percent-encoded ([§3.2](03-identifiers.md#32-addresses)).

### Accounts and devices

| Method and path | Body / query | Result |
|---|---|---|
| `POST /auth/register` | `{username, password, display_name?}` | `201` User |
| `POST /auth/login` | `{username, password, device_name?, platform?, known_device?}` | `{token, device, user}`. `platform` is `mobile`, `desktop` or `web` ([§6.12](../profiles/presence.md#612-presence-presence-profile)) |
| `POST /auth/logout` | | `204` |
| `GET /me` | | User, plus `admin` |
| `PATCH /me` | `{display_name?, avatar?, voicemail?}` | User |
| `POST /me/password` | `{old, new}` | `204`; every other session of the account ends (its devices are revoked, XMPP sessions included), as after an admin's reset; a wrong `old` is `403` `auth.invalid` |
| `GET /me/devices` | | `[{id, name, created_at, last_seen, current, platform}]` (`platform`: as declared at login, or `null`) |
| `DELETE /me/devices/{id}` | | `204` |
| `GET /addresses` | | `{key, fingerprint, public, addresses}`: the server's local addresses ([§4.1](04-discovery.md#41-addresses-one-server-several-ways-to-reach-it)); people only |

### People and presence

| Method and path | Body / query | Result |
|---|---|---|
| `GET /users` | `q=` (prefix of username or name) | `[User]`, at most 50: this server's people and the bots you may use ([§11.1](../profiles/bots.md#111-creating-and-managing-bots)); never bridged people or bridges' own users, yours included |
| `GET /lookup` | `addr=` | `{addr, options}` ([§6.10](../profiles/reach.md#610-reach-contact-rules-and-requests)) |
| `GET /presence` | | `{people, me}`: presence ([§6.12](../profiles/presence.md#612-presence-presence-profile)) |
| `GET /me/status` | | Your chosen status ([§6.12](../profiles/presence.md#612-presence-presence-profile)) |
| `PUT /me/status` | `{status, until?}` | Your chosen status ([§6.12](../profiles/presence.md#612-presence-presence-profile)) |
| `GET /me/status-sharing` | | Where your status shows outside this server ([§6.12](../profiles/presence.md#612-presence-presence-profile)) |
| `PUT /me/status-sharing` | `{enabled}` | The switch for it ([§6.12](../profiles/presence.md#612-presence-presence-profile)) |
| `GET /requests` | | `[{conv, from, at, count, preview}]` ([§6.10](../profiles/reach.md#610-reach-contact-rules-and-requests)) |
| `POST /requests/{conv}/accept` | `{allow?: "addr" \| "domain"}` | Conversation |
| `POST /requests/{conv}/decline` | | `204` |
| `GET /approvals`, `POST /approvals`, `GET /children`, `GET /me/child`, … | | Children's accounts ([§6.13](../profiles/policy.md#613-childrens-accounts-policy-profile)) |

### Sync and events

| Method and path | Body / query | Result |
|---|---|---|
| `GET /sync` | `limit=50` (messages per conversation, max 200) | `{seq, now, conversations, messages: {conv: [Message]}, calls: [Call]}` |
| `GET /events` | `after=seq&timeout=0..60` | `{next, now, events: [Event]}` ([§8](08-events.md#8-events-and-sync)) |
| `GET /ws` | WebSocket upgrade | see [§8](08-events.md#8-events-and-sync) |

For `GET /sync`:
- `now` is the server's clock ([§8](08-events.md#8-events-and-sync)).
- `calls` are the calls in progress in your conversations (Calls profile).
- A server MAY give fewer messages than `limit`, one at least, when they are large: page back for the rest.

### Conversations

| Method and path | Body / query | Result |
|---|---|---|
| `POST /conversations` | `{type, members: [addr], title?}` | `201` Conversation, or `200` with the existing direct one |
| `GET /conversations` | | `[Conversation + last_message + unread]`, most recent activity first |
| `GET /conversations/{id}` | | Conversation |
| `PATCH /conversations/{id}` | `{title?, federation?, history?, federation_peers?}` | Conversation |
| `POST /conversations/{id}/members` | `{addr}` | Conversation |
| `DELETE /conversations/{id}/members/{addr}` | | Conversation, or `204` when you removed yourself |
| `POST /conversations/{id}/read` | `{n}` | `204` (never decreases) |
| `GET /conversations/{id}/pins` | | `{messages: […]}`, newest pin first |

### Messages

| Method and path | Body / query | Result |
|---|---|---|
| `POST /conversations/{id}/messages` | `{txn, type, body?, fallback?, reply_to?, files?, persist?, sent?}`, or a card's own field ([§6.5](06-objects.md#65-message)) | `201` Message; `200` with the original on a retry of the same `txn` |
| `GET /conversations/{id}/messages` | `before=n&limit=50` (max 200) | `{messages: […], more: bool}`, ascending by `n`; fewer than `limit` when they are large (`more` is then `true`) |
| `GET /messages/{id}` | | Message, if visible to you ([§6.4](06-objects.md#64-membership-and-visibility)); else `not_found`. Refreshes expired signed URLs and loads reply quotes |
| `PATCH /messages/{id}` | `{body}` | Message |
| `DELETE /messages/{id}` | | Tombstone |
| `PUT /messages/{id}/reactions/{key}` | | `204` |
| `DELETE /messages/{id}/reactions/{key}` | | `204` |
| `PUT /messages/{id}/pin`, `DELETE /messages/{id}/pin` | | `204` ([§6.14](06-objects.md#614-pinned-messages)) |

### Polls and shared lists

| Method and path | Body / query | Result |
|---|---|---|
| `POST /messages/{id}/vote` | `{options: [n]}` | Message: your choice in a poll ([§6.5](06-objects.md#65-message)) |
| `POST /messages/{id}/close` | `{}` | Message: the poll, closed |
| `POST /messages/{id}/items` | `{item, text?, done?}` | Message: the list with that item changed or added ([§6.5](06-objects.md#65-message)) |
| `POST /messages/{id}/items/remove` | `{items: [id], done?}` | Message: the list without them |

### Messages to send later

| Method and path | Body / query | Result |
|---|---|---|
| `POST /conversations/{id}/later` | `{txn, at, type, body?, reply_to?, files?}` | `201` Later, or `200` on a retry ([§7.1](#71-send-later)) |
| `GET /me/later` | | `{later: [Later]}` ([§7.1](#71-send-later)) |
| `PATCH /later/{id}` | `{at?, body?}` | Later ([§7.1](#71-send-later)) |
| `DELETE /later/{id}` | | `204` ([§7.1](#71-send-later)) |

### Media and search

| Method and path | Body / query | Result |
|---|---|---|
| `POST /media` | raw bytes | File |
| `GET /media/{id}` | bearer token, or `exp`, `sig`, `u` | bytes |
| `GET /search` | `q=&conv=?&from=?&has=?&after=?&before=?&similar=?&cursor=?&limit=20` (max 50) | `{messages: […], matches: […], next?}`, newest first |

### Idempotent sends
`txn` (1–128 bytes) is chosen by the client. The pair (device, `txn`) is unique:
- a retry with the same request returns the original message (`200`);
- reusing a `txn` for a different request gives `conflict.txn`.

### Reactions
`{key}` is one grapheme (normally one emoji), URL-encoded, at most 64 bytes. ZWJ sequences such as 👨‍👩‍👧‍👦 are 25 bytes. One person puts at most 20 different ones on a message (`bad_request` beyond).

### Search
**What it matches.** Search looks in a message's `body.text`, its `fallback` and its `transcript` ([§6.9](../profiles/calls.md#69-calls-calls-profile)), only in messages the viewer can see. It matches:
- whole words (full-text, with no language-specific stemming, so names and mixed languages work, Devanagari included), or
- any substring (for partial words and transliterated spellings).

Deleted and ephemeral messages are never found, and neither are the words a message had before an edit.

**Short and unspaced searches.**
- A search with no three letters or digits in a row ("ok", "le") finds words that begin with it instead of any substring.
- Scripts written without spaces (Chinese, Japanese, Thai) match anywhere.
- A search for punctuation only MAY look through the newest messages only.

**Filters.** Each is optional, and so is `q` once there is one:

| Filter | Value |
|---|---|
| `conv` | A conversation |
| `from` | An address or `me` (someone unknown has written nothing) |
| `has` | `image`, `video`, `audio`, `file` (any file that isn't only pictures), `link` or `voicemail` |
| `after` | From this time on: RFC 3339, by `ts.recv` |
| `before` | Before this time: RFC 3339, by `ts.recv` |

**Other spellings.** With `similar=true`, exact matches come first and are followed by messages with words that sound or are written nearly the same, or the same in another script: "mysoer" finds Mysore, "dadaji" finds दादाजी, "schluessel" finds Schlüssel. How near is up to the server.
- Words in quotes, or a word left out with `-`, turn this off.
- An index for it MUST NOT hold words a person could read, and MUST lose a message's entries when it is deleted or edited.

**The answer.**
- `matches` has one object for each message, in the same order:
  - `similar: true` on those written another way;
  - `marks`, what matched, as `[start, end)` pairs in code points of the text shown: `body.text`, or else `transcript.text`, or else `fallback`.
- `next`, when there is more, goes into `cursor` with the same search for the next page. A page can be short, or empty, and still have a `next`.

### 7.1 Send later
Optional; feature `later` ([§2.1](02-profiles.md#21-versions-and-features)). A person writes a message now and their own server sends it at a chosen time, whether their devices are on or not. Until then only its author sees it. It needs nothing of other servers, networks or apps: at its time it is an ordinary message.

#### The Later object
`{id, conv, at, state, error?, created_at, type, body?, reply_to?, files?}`

| `state` | Meaning |
|---|---|
| `waiting` | Its time hasn't come |
| `sending` | The server is sending it |
| `failed` | It wasn't sent; the reason is in `error` |

A retry of the request may also find it `sent` or `cancelled`, without its content.

#### Endpoints
- `POST /conversations/{id}/later` `{txn, at, type, body?, reply_to?, files?}` → `201` Later, or `200` with the first on a retry of the same `txn`. Only `msg.text` and `msg.file`, always stored; `at` is at most a year ahead; at most 100 waiting per person. Bots and bridges can't.
- `GET /me/later` → `{later: [Later]}`: what the caller has waiting, soonest first.
- `PATCH /later/{id}` `{at?, body?}` → Later. A time that has passed sends it now, also a `failed` one. Once sending was tried, `body` can't change (`conflict.later`): the host may have the message already.
- `DELETE /later/{id}` → `204`.
- While it is `sending`, or after it was sent, both `PATCH` and `DELETE` are `conflict.later`.

Each change writes the user-scoped event `later.updated` `{}`: fetch the list again. It never says what the message is.

#### Sending
- **Sent once.** The server sends it as the author's device, with the `txn` `later:` + its id ([§6.5](06-objects.md#65-message)), so trying again after a crash or a lost answer finds the message that is there. Clients don't start their own `txn` with `later:`.
- **It moves no read marker.** Sending a message normally says that its author has read the chat ([§6.5](06-objects.md#65-message)); this one doesn't. Between servers, the send to the host carries `later: true` ([§12.6](../profiles/federation.md#126-writes-to-the-host)).
- **When it can't be sent.** Trouble that may pass (the host is away) is tried again, less and less often. A refusal (the author has left the chat) makes it `failed`, and so does being a day late, for instance because the server was off: the author then decides.
- **Deleted means gone:** the server drops the content once the message was sent or cancelled.
