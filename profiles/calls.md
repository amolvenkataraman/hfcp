# Calls profile

Voice and video calls in a conversation: ringing, joining, media, voicemail, recording and the call log. The profile is optional. A server that has it lists `calls` in `profiles` and gives a `calls` object in discovery ([§4](../core/04-discovery.md#4-discovery)).

### 6.9 Calls (Calls profile)
A call belongs to a conversation and has at most one at a time.

Media never goes peer to peer. Every participant connects to the **HFCP server itself**, which is the call's media server (a selective forwarding unit) and relays audio and video. There is no separate media server, STUN or TURN server: everything a call needs is in the server, and nothing else is in the path. So:
- a call works through NAT and firewalls;
- members never learn each other's IP addresses;
- group calls cost each phone one upload.

Signalling (who is ringing, who joined, the call log) is plain HFCP, and so is media negotiation, over the HFCP WebSocket.

This is the Calls profile **version 2** (`calls.v` in discovery, [§4](../core/04-discovery.md#4-discovery)). Version 1, which handed out tokens for a separate media server, is withdrawn.

#### Call object
Schema: `schemas/call.schema.json`.
```json
{ "id": "k_…", "conv": "c_…", "kind": "audio" | "video", "by": "alice",
  "state": "ringing" | "active" | "ended",
  "started_at": "…", "answered_at": "…" | null, "ended_at": "…" | null,
  "participants": ["alice", "bob"],
  "declined": ["charlie"],
  "end_reason": null | "hangup" | "declined" | "missed" | "failed" }
```

| Field | Meaning |
|---|---|
| `participants` | The members whose media is connected to the server right now, by address, each once even when a member is connected from several devices |
| `declined` | The members who declined |
| `takes_voicemail: true` | There while, and after, nobody answered a call whose caller may leave a message (Voicemail, below) |
| `recording: {by, since}` | There while the call is recorded (Recording, below) |
| `recorded: true` | There from the moment the call is recorded, for good |
| `line`, `remote` | Only in a call through a bridge ([§10.11](bridges.md#1011-calls-through-a-bridge)) |
| `transfer` or `transferred_from` | Only in a call through a bridge, once transferred ([§10.11](bridges.md#1011-calls-through-a-bridge)) |

States:
- `ringing`: started, nobody else has joined yet.
- `active`: someone other than the caller has joined (two or more people have been connected).

#### Endpoints
| Method and path | Body | Result |
|---|---|---|
| `POST /conversations/{id}/call` | `{kind}` | Starts a call, or joins the one in progress (its `kind` wins) → `200 {call, media}`. `bad_request` when nobody else is in the conversation |
| `GET /conversations/{id}/call` | | `200` with the call in progress, or `null` when there is none |
| `POST /calls/{id}/join` | | `{call, media}`: answer, rejoin, or join from another device. `not_found` once the call has ended |
| `POST /calls/{id}/decline` | | `204`. Adds you to `declined`. In a direct conversation this ends the call (`declined`); in a group the call goes on, unless every other member has now declined before anyone answered, which ends it as `declined`. The caller can't decline (`bad_request`) |
| `POST /calls/{id}/leave` | | `204`. This device hung up: its media session closes. In a direct call that was answered, the call ends once one of the two has left with all their devices |
| `POST /calls/{id}/end` | | `204`. Ends it for everyone: the caller, or an owner of a group (anyone else: `forbidden`). Ending an ended call does nothing |
| `POST /calls/{id}/recording` | | `200` with the Call once it is being recorded (Recording, below). From a device in the call. `forbidden` when the admin doesn't allow it, `conflict.call` when someone may not have been told, or it is recorded already, `limit.upload_quota` when there is no room |
| `DELETE /calls/{id}/recording` | | `204`. Stops it: anyone in the call may |

`media` is `{"v": 2, "ice_servers": []}` (`schemas/call-media.schema.json`): media is negotiated on the HFCP WebSocket as below, with no ICE servers at all.

**Who may use them.**
- Members only: every call endpoint, and `call.join` on the WebSocket, answers `not_found` to someone who isn't a current member (including a held member, [§6.10](reach.md#610-reach-contact-rules-and-requests), and a former member of the conversation).
- Bots can't be in calls, and neither can bridges (`forbidden`), except a bridge an admin approved for calls, in the calls it carries and under the rules of [§10.11](bridges.md#1011-calls-through-a-bridge).

#### Media sessions
Schema: `schemas/call-signal.schema.json`. A device that started, answered or joins a call sets up its media on its HFCP WebSocket ([§8](../core/08-events.md#8-events-and-sync)). Long-polling devices can't take part in calls.

- **Every frame** carries `call` (the call id) and `sid`, a random id the device chooses for this media session (8 to 64 characters of `A-Z a-z 0-9 _ -`).
- **One session per device per call.** `call.join` with a new `sid` replaces the device's previous session (which gets `call.closed` with `replaced`). The same `sid` again re-attaches the session to this socket after a reconnect, and the server re-sends anything unanswered.
- **The server always offers.** There is one WebRTC PeerConnection per session, with unified plan, BUNDLE and rtcp-mux. A device MUST answer every `call.offer` with `call.answer`.

**What the device publishes.** The server's first offer has three `recvonly` m-lines for it, always at these mids:

| Mid | Kind | Source |
|---|---|---|
| `0` | audio | microphone |
| `1` | video | camera |
| `2` | video | screen |

The device answers them `sendonly` and attaches its tracks to those transceivers (`replaceTrack`), so turning the camera on or off or sharing the screen never needs a new offer.

**What the device receives.** Every other participant's track is a `sendonly` m-line in later offers.

**Whose track is it?** `call.offer` and `call.roster` carry `tracks`, a map from this session's mids to `{device, addr, source}` (`source`: `mic`, `camera` or `screen`).
- The server reuses a mid for another person's track when someone leaves, without a new offer, so clients look the mid up in the latest map whenever they draw.
- Clients map tracks to members through `addr`, never by display name or stream id.

**Codecs.** Opus and VP8.
- A call through a bridge ([§10.11](bridges.md#1011-calls-through-a-bridge)) carries one audio codec that the bridge's network also speaks, so nothing is transcoded: clients MUST accept Opus, PCMU, PCMA and G.722 in an offer, and an offer that changes the codec during a call.
- Header extensions the server reads: RFC 6464 audio levels and transport-wide congestion control.
- Besides them an offer may name RED for sound (`audio/red`, RFC 2198, with Opus inside) and RTX for pictures (RFC 4588): see Weak connections, below.

**Frames from client to server**

| Client → server | Fields | |
|---|---|---|
| `call.join` | `call`, `sid`, `notices?`, `small?` | Start or re-attach this device's session → `call.offer`. `notices: ["recording"]` says that this device tells its person when the call is recorded (Recording, below). `small: true` says that it can send a small copy of its camera (Weak connections, below) |
| `call.answer` | `call`, `sid`, `sdp` | The answer to the latest offer (at most 64 KiB) |
| `call.candidate` | `call`, `sid`, `candidate: {candidate, sdpMid, sdpMLineIndex}` | Optional trickled candidate (the server doesn't need them; at most 32) |
| `call.mute` | `call`, `sid`, `audio`, `video`, `screen` | What this device is sending now (booleans), for everyone's roster |
| `call.leave` | `call`, `sid` | This device hangs up its media now |
| `call.dtmf` | `call`, `sid`, `digits` | Dial-pad keys, 1 to 32 of `0-9 * # A-D`, in a call through a bridge only ([§10.11](bridges.md#1011-calls-through-a-bridge)) |
| `call.recording_ok` | `call`, `sid`, `id` | This device has told its person about the recording `id` |

**Frames from server to client**

| Server → client | Fields | |
|---|---|---|
| `call.offer` | `call`, `sid`, `sdp`, `tracks`, `small?` | A new offer: answer it. `small` is the mid for the small copy of the camera, for a device that said it can send one. Re-sent if no answer comes within 5 seconds; the session closes after 20 |
| `call.roster` | `call`, `sid`, `people: [{device, user, addr, audio, video, screen, connected}]`, `tracks` | Who is in the call's media (this device included) and what they send, whenever it changes |
| `call.speakers` | `call`, `sid`, `speakers: [device]` | Who is speaking, loudest first, whenever it changes (at most 4 times a second) |
| `call.quality` | `call`, `sid`, `you?`, `people: [{device, level}]`, `paused: [mid]`, `small: [mid]` | How well everyone is connected, whenever it changes (at most every 2 seconds, and at once when a picture is paused or comes back): Weak connections, below |
| `call.small` | `call`, `sid`, `kbps` | Send the small copy of the camera at up to this rate, or stop (`0`) |
| `call.recording` | `call`, `sid`, `id`, `state`, `by`, `since`, `reason?`, `who?` | The call is about to be recorded, or is (`on`), or no longer (`off`): see Recording |
| `call.closed` | `call`, `sid`, `reason` | The session is over, for one of the reasons below |

Reasons in `call.closed`:

| `reason` | Meaning |
|---|---|
| `ended` | The call ended |
| `replaced` | A new session of the same device took its place |
| `removed` | No longer a member, or the device was signed out |
| `failed` | The connection failed or went unanswered |
| `limit` | A limit (Limits, below) |

**Errors** come as the WebSocket's `error` frame ([§8](../core/08-events.md#8-events-and-sync)) with `call` and `sid` added:
- `not_found`: no such call or session, or not a member;
- `bad_request`;
- `forbidden`;
- `rate_limited`: the call is full, or too many sessions or ops.

The socket stays open. A session whose socket closes keeps its media for 20 seconds, waiting for a `call.join` with the same `sid`.

#### Limits
The server limits sessions per call, per user and in total, and what one published track may send. Reasonable defaults are:

| Limit | Example |
|---|---|
| Sessions per call | 12 |
| Sessions per user | 4 |
| Sessions in all | 64 |
| Audio track | 200 kbit/s |
| Camera track | 2.5 Mbit/s |
| Screen track | 4 Mbit/s |

Packets beyond a track's rate can be dropped before anyone else gets them.

The server also tells each device's encoder what to aim for (REMB): what those who receive it can take, where a weak connection doesn't count (below).

#### Weak connections
Sound comes first, a weak connection costs only the person who has it, and everything here runs between a device and the server: no other server helps.

**What a connection carries** the server works out for each device from its transport-wide feedback. Pictures wait their turn at that rate, sound never waits.

**Repeated sound.**
- While a device loses packets (for example from 3 in 100, and more from 10), the server sends it sound as RED: each packet carries the one or two before it. A device that didn't accept RED gets each packet again a little later, the same to the bit.
- In the other direction the server puts RED before Opus in its next offer, and an app whose WebRTC follows the offer's order then sends it. The server passes on, and records, plain Opus with the gaps filled.
- None of this happens on a connection that loses packets because it is full.

**Repaired pictures.** Lost picture packets are asked for again (NACK) and come over RTX. On a connection that loses many, the server sends each picture twice when both fit.

**Pictures are shared out by what fits.**
- One picture is made for everyone with a good connection (for example, room for 500 kbit/s), as good as the least of these can take, or for the best connected when nobody's is good.
- A listener whose connection can't take a picture gets the small copy of it, or none for now.
- `paused` in `call.quality` lists the mids it gets no picture on. An app SHOULD then say so over that picture ("Video paused, weak connection") rather than show a frozen one as if it were live.
- `small` lists the mids carrying the small copy.
- The picture comes back by itself.

**The small copy.** For a device that said `small: true`, the first offer has one more `recvonly` video m-line, whose mid is `small` in `call.offer`.
- The device answers it `sendonly` and leaves it without a track until `call.small` asks for it.
- It then sends its camera there too, small (for example a quarter of the width and height, 15 pictures a second) and at no more than `kbps`.
- The server asks only while someone needs it.

**Levels** are `3` good, `2` fair and `1` weak, measured by the server on each device's connection to it.
- `you` holds this device's own figures:

  | Field | Meaning |
  |---|---|
  | `level` | This device's level |
  | `loss_in` and `loss_out` | The share of packets lost to and from it, before repairs |
  | `rtt_ms` | The round-trip time |
  | `kbps` | What its connection carries, while that limits what it gets |

- A device missing from `people` isn't known yet: apps show nothing rather than "good".
- People on other servers and in XMPP apps are never in it.

#### Lifecycle
- **Starting.** Starting a call writes `call.started` with the Call. Every member's devices ring, except the caller's. When two members start at once, the second start joins the first one's call.
- **Who is connected.** The server knows because it is the media server: a device counts once its media connection (ICE and DTLS) is up, and stops when it closes or fails. A media connection from someone other than the caller answers the call, as a `join` does.
- **Updates.** The server writes `call.updated` when `participants`, `declined`, `answered_at`, `recording` or the state change, as they change; nothing is polled.
- **Client hints count at once.** A `join` by anyone but the caller sets `answered_at`, makes the call `active` and adds the joiner to `participants` immediately, before their media connects. A `leave` from the last device in the call ends it at once.
- **Losing access.** A member who leaves the conversation, is removed or held ([§6.10](reach.md#610-reach-contact-rules-and-requests)), whose account is disabled or whose device is signed out loses their media session within a couple of seconds (`call.closed` with `removed`).
- **A device that starts or reloads during a call** finds it in `GET /sync` (`calls`, [§7](../core/07-endpoints.md#7-endpoints-core-media-search)), so it can ring.

**Ending.** A call ends:
- when everyone has left (no media connected for about 10 seconds);
- when it's ended;
- when it's declined as above;
- when nobody answers within **45 seconds** (`missed`);
- when the server restarts during it (its media sessions die with it: `failed` for an answered call, `missed` otherwise).

The server writes `call.ended` and closes every media session (`call.closed` with `ended`).

**End reasons:**

| `end_reason` | When |
|---|---|
| `hangup` | An answered call |
| `missed` | Nobody but the caller ever joined, including when the caller hung up or ended it first |
| `declined` | It was declined, as above |
| `failed` | The call failed, such as an answered call during which the server restarted |

**Ringing stops** on a device:
- on `call.updated` with `state: active` where its own address is in `participants` and this device isn't in the call (another device of the same user answered);
- when its own address appears in `declined` (declined on another device);
- on `call.ended`;
- after its own `decline`.

#### Call log
Every call that ends adds a message to the conversation's history: type `hfcp.call`, no `body` (the field is absent), a `fallback`, and the Call as it ended under `call`.

- **A normal message**, sent from the caller (from the device that started the call): numbered, delivered with `msg.new`, found by search through its `fallback`, deletable by the caller or an owner (which removes `call` too), and not editable. It never carries `txn`.
- **The fallback is generic:** "Voice call · 3 min", "Video call · 1 h 5 min", "Missed voice call", "Declined video call", "Call failed"; and "Voice call · 3 min · Recorded" when it was recorded. Clients SHOULD word call rows from `call` and `by` for the viewer: for a missed call the caller sees, say, "No answer" where the others see "Missed call".
- **Unread:** the message counts as read for the caller and for every member who joined or declined (their `read_n` moves to it, with `read.updated`), so it is unread only for members who missed the call. For the same reason its message push ([§6.7](push.md#67-push-push-profile)) goes only to those members.

#### Voicemail
When a direct call between two people here goes unanswered, the caller may leave a message. The caller's own device records it and sends it to the same conversation as any other file: a `msg.file` with one audio file and `voicemail: {call, seconds}` ([§6.5](../core/06-objects.md#65-message)). So the limits, blocks and contact rules of any message apply, and nothing is recorded by the server.

- **Taking messages.** `takes_voicemail` on the Call says whether the person called takes messages: theirs to turn off (`PATCH /me` `{voicemail: false}`). It is absent for group calls, answered calls, calls through a bridge (which has its own voicemail, [§10.11](bridges.md#1011-calls-through-a-bridge)), people on other servers, and someone held ([§6.10](reach.md#610-reach-contact-rules-and-requests)).
- **Refusals.** The server refuses `voicemail` from anyone but the call's caller, and while the call is still going (`bad_request`), and when the person called doesn't take messages (`forbidden`).
- **Offering it.** Clients SHOULD offer it when the call is declined or goes unanswered, and while it still rings (hanging up first, since a call that ended is what a message belongs to).
- **Recording it.** Clients MUST have the microphone on only while a recording screen says so, let the person listen, record again and discard, and stop at 3 minutes.
- **Format.** The file SHOULD be WAV, 16-bit PCM, 16 kHz, mono: every client can write it without a codec and every platform plays it.
- **Notifying.** The callee has a missed call and then a message. Clients SHOULD show them as one notification and alert once.

**Written down.** A server MAY turn voicemails into text, when its operator has set that up. It MUST do so itself: no sound and no text goes to any service.
- The message then has `transcript: {text, lang?}` (`lang`: ISO 639-1), and `msg.transcript` tells the clients that see it.
- The text belongs to the message: the same people see and find it, and deleting the message deletes it.
- It is not sent to other servers, which make their own if they want to, and clients can't set it.
- Clients SHOULD show it with the player, never instead of it: names above all are often misheard.

#### Recording
Someone in a call can have the server record its sound. The one promise: **the server records nobody whose device hasn't confirmed that it told them**, with a tone and a mark in their app or a tone on their phone line.

The server enforces the confirmation, because a client can be old, broken or offline. It can't know that a person heard or saw it: a tab may be muted, the volume at zero, notifications off, or the app modified. And anyone in a call can record it on their own device, which no server can see; clients MUST NOT suggest otherwise.

**Starting.** `POST /calls/{id}/recording`, from a device in the call, once it was answered.
1. The server first sends every session in the call `call.recording` with `state: "on"`, an `id` for this recording, `by` (who started it) and `since`.
2. A client MUST then sound a short tone to its person, on the output the call plays on, and show the mark.
3. It answers `call.recording_ok` with that `id` only once the tone has sounded to its end and the mark is on screen (or in the ongoing-call notification, or, for a tab behind others, in its title), not when either was merely requested.
4. Nothing is recorded until every session has answered.

Servers SHOULD limit how often a person starts one, since each start sounds on every device (for example 3 in a row, then one a minute; `rate_limited`).

**Refusing.** The server MUST NOT record a call while any session in it didn't say `notices: ["recording"]` in its `call.join`, or hasn't confirmed this recording. A start then fails after 5 seconds (`conflict.call`), and everyone who saw the mark gets `state: "off"`. Clients that can't show the notice MUST NOT claim to.

**Joining later.** The mark is on the Call, so an app MUST show it on its ringing and join screens.
- A device that joins, or comes back on a new socket (`call.join` with the same `sid`), is sent `call.recording` and has to confirm.
- Until it does, the server records silence, for everyone.
- After 10 seconds without a confirmation, or at once when the device doesn't have the notice, the recording ends.
- Every device confirms for itself, also a person's second one.

**The mark** says that the call is being recorded and by whom, and stays for as long as it is: on the call screen, on the bar or window of a minimised call, in a browser tab's title (all that a tab behind others can show), and in a phone's ongoing-call notification, lock screen included.
- A client whose socket is down keeps the mark until it hears `off` or the call ends; a session that re-attaches is told `off` if that happened meanwhile.
- While `on` is unconfirmed the server repeats the frame every 2 seconds; a client answers each and sounds the tone once per `id`.

**Ending.** Anyone in the call stops it (`DELETE`). It also ends with the call, and at a limit (for example 3 hours, the starter's upload quota, or a disk that is nearly full). Everyone gets `call.recording` with `state: "off"` and `reason`:
- `stopped`, `unsupported`, `unconfirmed` or `server` (each with `who`; `server`: they are on another server, [§12.11](federation.md#1211-calls-between-servers));
- `ended`, `max_length`, `quota`, `disk`, `codec`, `transfer` or `failed`.

Clients SHOULD say why when nobody stopped it.

**What is recorded** is what people send while unmuted: sound only, mixed into one Ogg Opus file. Camera and screen are never recorded.

**Afterwards** the server adds a message to the conversation, sent from whoever started the recording: type `hfcp.recording`, no `body`, a `fallback`, `recording: {call, seconds}` and the file in `files`.
- It counts towards that person's uploads, and is deleted like any message.
- In a group, only people who had a confirmed session in the call while it was recorded get the file (`POST /calls/{id}/join` alone isn't that): for other members `files` is absent and the file is `not_found`, but they see that there is a recording.
- `recorded: true` stays on the call and on its `hfcp.call` message whatever happens to the file.
- When the server stops in the middle, what was recorded until then is added to the conversation when it is back.

**Never.** A server MUST NOT offer a way to record calls without the notice, to record every call, or to start one that nobody in the call asked for.

#### Push
`call.started` sends a push to the other members' devices:

`{"v":1,"type":"call","conv":"c_…","call":"k_…","kind":"video"}`

A client then shows a full-screen incoming-call screen (checking `GET /conversations/{id}/call` first: pushes may arrive out of order).

A second push stops the ringing:

`{"v":1,"type":"call.ended","conv":"c_…","call":"k_…"}`

It goes to a user's other devices when they answer or decline on one, and to every member's devices except the caller's when the call ends, so phones stop ringing.

Both have `Urgency: high`, `TTL: 45`, and a `Topic` per call rather than per conversation (derived from the call id as in [§6.7](push.md#67-push-push-profile)), so a phone that was offline gets only the latest of the two.

#### Transport
- **Media always goes through the server.** The HFCP server is a selective forwarding unit, so media goes device → server → devices, never device to device, and no other server is involved.
- **Encrypted on every hop.** Media is DTLS-SRTP between each device and the server, which is the trusted end, as it is for messages: the server can read call media just as it can read messages, and nobody else can. The DTLS fingerprints travel in the SDP over the HFCP WebSocket, so they are as authentic as the server's TLS.
- **No STUN or TURN.** The server is ICE-lite and offers only host candidates, at the addresses the operator configured (the server has no way to discover its public address, and doesn't try). They are on one UDP port shared by every call, and optionally ICE over TCP (for example UDP 7882 and TCP 7881).
- **Local addresses.** A server with local addresses ([§4.1](../core/04-discovery.md#41-addresses-one-server-several-ways-to-reach-it)) also offers its LAN and VPN addresses, so calls at home work without the internet.
- **An empty ICE server list.** Clients MUST pass one; they need no candidates of their own beyond their host addresses, and the server never sends them anyone else's.
- **Clients MUST NOT add public STUN or TURN servers.** They MUST drop any ICE server on a listed host ([§5.4](../core/05-third-parties.md#54-third-parties)), and MUST override any library default that would add one (some SDKs fall back to Google's STUN servers when the server offers none).
- **Later.** A TURN relay inside the server itself (TCP/TLS on 443, for networks that block everything else) may be added; its ICE servers would then come only from this server.
