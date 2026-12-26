# Events and sync

How clients stay up to date: the event log, the sync snapshot, long-polling and the WebSocket. The endpoints are listed in [§7](07-endpoints.md#7-endpoints-core-media-search).

## 8. Events and sync
An event: `{ "seq": 48211, "type": "msg.new", "conv": "c_…", "at": "…", "data": { … } }`. Schema: [`event.schema.json`](../reference/schemas.md#eventschemajson).

| Field | Meaning |
|---|---|
| `seq` | The event's position in this server's log ([§3.3](03-identifiers.md#33-object-ids)) |
| `type` | One of the types below |
| `conv` | The conversation's id, or `null` for user-scoped events |
| `at` | When it was written (RFC 3339) |
| `data` | Depends on the type |

### Event types

**Conversations and members**

| Type | `data` |
|---|---|
| `conv.created` | Conversation (as created) |
| `conv.updated` | Conversation (as updated: title, federation, history or pins) |
| `member.added` | `{addr, by, display_name, role}` |
| `member.removed` | `{addr, by}` |
| `read.updated` | `{addr, n}` |

**Messages**

| Type | `data` |
|---|---|
| `msg.new` | Message (current state) |
| `msg.edited` | Message (current state) |
| `msg.deleted` | Tombstone |
| `msg.transcript` | Message (current state): its `transcript` is there now ([§6.9](../profiles/calls.md#69-calls-calls-profile)) |
| `msg.status` | `{message, bridge, status, reason?}`: a bridge's delivery report ([§10.4](../profiles/bridges.md#104-portals-conversations-that-mirror-a-remote-chat)) |
| `reaction.added` / `reaction.removed` | `{message, key, addr}` |

**Calls and bots**

| Type | `data` |
|---|---|
| `call.started` / `call.updated` / `call.ended` | Call ([§6.9](../profiles/calls.md#69-calls-calls-profile)) |
| `commands.updated` | `{bot}`: a bot in the conversation changed its commands ([§11.5](../profiles/bots.md#115-commands)) |
| `interaction.new` | Interaction ([§11.5](../profiles/bots.md#115-commands)–11.6), to the bot only |

**User-scoped**

| Type | `data` |
|---|---|
| `later.updated` | `{}`, user-scoped: the person's messages to send later changed ([§7.1](07-endpoints.md#71-send-later)) |
| `lines.updated` | `{}`, user-scoped: the lines the person may call from changed ([§10.11](../profiles/bridges.md#1011-calls-through-a-bridge)) |
| `request.new` | `{conv, from}`: user-scoped, a held first contact ([§6.10](../profiles/reach.md#610-reach-contact-rules-and-requests)), without message text |
| `request.removed` | `{conv, accepted}`: user-scoped; an accepted request is followed by `conv.created` for that person |
| `approval.new` | `{child}`: user-scoped, to a child's guardians: someone new waits for them ([§6.13](../profiles/policy.md#613-childrens-accounts-policy-profile)) |
| `child.updated` | `{child}`: user-scoped, to the child and its guardians: read the settings and approvals again ([§6.13](../profiles/policy.md#613-childrens-accounts-policy-profile)) |
| `bridge.open` | `{id, target, addr, by, expires_at, shared?}`, user-scoped, to the bridge only: its owner asks it to open a chat ([§10.5](../profiles/bridges.md#105-starting-a-chat-net-in-new-chat)) |
| `bridge.request` | `{conv, addr, accepted}`, user-scoped, to the bridge only: a person answered a portal's invitation ([§10.4](../profiles/bridges.md#104-portals-conversations-that-mirror-a-remote-chat)) |

### Visibility, order and content
- **Visibility:** as in [§6.4](06-objects.md#64-membership-and-visibility).
- **Ordering guarantee:** events become visible in `seq` order. Once a client has seen `seq` N, no event with a lower `seq` appears later, so "everything after N" never misses anything. For example, a server can take `seq` from a counter that stays locked until the event is committed.
- **Message events carry current state.** `msg.new`, `msg.edited` and `msg.deleted` deliver the message as it is when the event is served, not as it was when written. Replaying old events can show a `msg.new` that is already edited or a tombstone, and clients MUST upsert messages by `id`. This keeps edited and deleted text out of the log.
- **The server's clock:** `now`, beside `events` and in the sync snapshot, is the server's time when it answered (RFC 3339). It can be far from the client's, above all without internet, so a client measures how old something is (whether a call that started is still ringing, [§6.9](../profiles/calls.md#69-calls-calls-profile)) against it and not against its own clock. Older servers don't send it.

### Starting and starting again
**Starting point.** A new or wiped device calls `GET /sync` and follows from the `seq` it returns, rather than replaying from 0. The snapshot is consistent: everything up to that `seq` is in it, and nothing after.

**A position from another history.** A server restored from a backup has lost what came after it, and goes on from there. If `after` is a position from the lost part, or past the server's latest `seq`, the server answers `events.resync`:
- to the long-poll, with status 409;
- to `sync` on a WebSocket, as an `error` frame, and then sends nothing more until the next `sync`.

The client MUST then call `GET /sync`, replace what it holds, and follow from the returned `seq`.

**Restoring a server.**
- A server restored from a backup MUST NOT give a `seq` out a second time: before it serves anything it raises its counter past every `seq` it can have given out, and remembers the jump.
- A position inside the jump then belongs to the lost history, whichever client or server brings it, so nothing more is needed from them than the `seq` they already keep.
- `seq` stays below 2^53, exact in JavaScript. For example, a server can jump to the time in seconds times 2^20.
- A server may notice a restored database dump by itself when it starts. After a disk snapshot it may need its operator to say so, for example with a command run once.

### Long-poll
`GET /events?after=N&timeout=30` returns at once if events exist after N, or holds until one arrives or the timeout passes (then `events: []`).

- `next` is the `seq` to use next time (the last returned, or N when there are none).
- It returns at most 500 events, and MAY return fewer than there are, so that huge messages don't make a huge answer. A server can, for example, end a batch at about 4 MB.
- A client goes on from `next` until a batch is empty. A WebSocket sends such a rest at once, in further `events` frames.

### WebSocket
Frames are JSON text.

**Client → server**

| Frame | Meaning |
|---|---|
| `{"op":"auth","token":"…"}` | Sign in: the first frame, unless the token was passed in the URL ([§5.3](05-transport.md#53-accounts-and-tokens)) |
| `{"op":"sync","after":N}` | Follow events from N |
| `{"op":"typing","conv":"…","on":true}` | Typing started or stopped |
| `{"op":"presence",…}` | Presence ([§6.12](../profiles/presence.md#612-presence-presence-profile)) |
| `{"op":"ping"}` | Answered with `pong` |
| `call.join`, `call.answer`, `call.candidate`, `call.mute`, `call.dtmf`, `call.recording_ok`, `call.leave` | The Calls profile's ops ([§6.9](../profiles/calls.md#69-calls-calls-profile)) |

**Server → client**

| Frame | Meaning |
|---|---|
| `{"op":"events","next":N,"now":"…","events":[…]}` | Events, with `next` and `now` as in the long-poll |
| `{"op":"ephemeral","event":{…}}` | An ephemeral event, below |
| `{"op":"pong"}` | The answer to `ping` |
| `{"op":"error","error":{…}}` | An error ([§9](09-errors.md#9-errors)) |
| `call.offer`, `call.roster`, `call.speakers`, `call.quality`, `call.small`, `call.recording`, `call.closed` | The Calls profile's ops ([§6.9](../profiles/calls.md#69-calls-calls-profile)), to the socket that joined the call's media |

**After `sync`** the server sends everything after N (in batches, then one frame even if empty, so the client knows it's current), and then pushes new events as they commit.

**Op limits.**
- A server MAY limit how fast a socket sends ops. Past the limit it answers with a `rate_limited` error frame (not one per op), MAY drop `typing` ops silently (they are advisory), and MAY close a socket that keeps flooding.
- Reasonable defaults are bursts of 120 ops and 30 a second, and for `typing` ops bursts of 10 and 1 a second.
- Apps send `typing` at most every few seconds per conversation.

### Ephemeral events
Ephemeral events have no `seq` and are never stored. Long-poll clients never receive them.

| Event | Sent to |
|---|---|
| `{"type":"typing","conv":…,"at":…,"data":{"addr","on"}}` | The other members |
| `{"type":"msg.new","conv":…,"at":…,"data":Message}` | For `persist: false` messages ([§6.5](06-objects.md#65-message)) and private bot answers ([§11.7](../profiles/bots.md#117-answering-an-interaction)) |
| `{"type":"interaction.updated",…,"data":{id, state}}` | The person who invoked a bot ([§11.7](../profiles/bots.md#117-answering-an-interaction)) |
| `presence` and `presence.snapshot` (`conv: null`) | Sockets that watch presence ([§6.12](../profiles/presence.md#612-presence-presence-profile)) |

### Push
See [§6.7](../profiles/push.md#67-push-push-profile). Push payloads carry ids only, never content; the device fetches what it needs.
