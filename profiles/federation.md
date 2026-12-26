# Federation profile

How HFCP servers pair, authenticate each other, and share conversations, files, presence and calls. This profile is optional: the base protocol is one server on its own, and a server without this profile is complete. A server that implements it lists it in discovery ([§4](../core/04-discovery.md#4-discovery)), where `federation` gives its key and fingerprint, the URL other servers reach it at, the tiers it allows and the features it carries across servers.

## 12. Federation (Federation profile)
Federation lets people on different HFCP servers share conversations. It keeps the core's rules:
- one server hosts each conversation and numbers its messages (principle 4);
- people's apps talk only to their own server;
- servers sync with the same "everything after N" feed that apps use (principle 3);
- nothing but the two servers is in the path (principle 10).

### 12.1 Tiers of trust
A server chooses which tiers it allows. This is an operator setting: off, closed only, open only, or both. Off is a reasonable default. Federation needs a server domain ([§3.1](../core/03-identifiers.md#31-usernames-and-the-server-domain)).

**Paired (the closed tier).** The two servers' admins pair them once ([§12.2](#122-identity-and-pairing)). Each server pins the other's key, and the admins compare a six-digit code. The whole channel between the servers is verified end to end. A conversation federated only with paired servers is `secure` ([§5.4](../core/05-third-parties.md#54-third-parties)).

**Open.** Any HFCP server that allows the open tier MAY federate with another that does, without pairing, the way mail and XMPP servers do.
- The server is identified by its domain. Its key is `federation.key` in `https://<domain>/.well-known/hfcp` ([§4](../core/04-discovery.md#4-discovery)), fetched over TLS with a certificate valid for that domain from a public CA, and its URL is `federation.url`.
- Servers cache an open peer's key for at most an hour. A request whose signature fails with a cached key makes the receiver fetch the key again, once.
- Looking up an unknown server means a request to a domain the caller chose, so a receiver SHOULD limit how many an address can cause (for example 20, then one every 10 seconds).
- Anyone who controls the domain's web server can act as that server. So a conversation with an open-tier server is `platform` ("Unverified server", [§5.4](../core/05-third-parties.md#54-third-parties)).
- A server MUST NOT connect to an open-tier peer at a loopback, private, link-local, CGNAT or other non-public address, judged on the resolved address after DNS. Otherwise anyone with a domain could point it at the household's own network. Paired servers may use private addresses (a LAN or VPN), and so may the URL in an invite an admin pasted.

**Upgrading.** Pairing with a server already known through the open tier upgrades it to paired in place. Conversations, people and the feed cursor stay as they are.

**Third parties ([§5.4](../core/05-third-parties.md#54-third-parties)) apply to peers.**
- A peer whose domain or URL is on a refused host is refused (`transport.third_party`).
- A peer reached through a warned host (a tunnel, cloud hosting) is allowed. It is listed in discovery `warnings` with `about: "peer"`, and its conversations are `middleman`. So is a peer whose answers show a third-party proxy in front of it.

**Tiers and peers no longer allowed.**
- A server also stops pulling ([§12.5](#125-the-feed)) from servers of a tier it no longer allows, and a removed peer's address loses its permission to be private.
- A server answers a request from a tier it doesn't allow, or from a peer an admin disabled, with `federation.unpaired`.

### 12.2 Identity and pairing

#### Identity
- Each server has one long-term Ed25519 key. Discovery publishes it as `federation.key` (`ed25519:` plus the base64url public key) with a `fingerprint`: the first 16 bytes of its SHA-256, in groups of four hex digits. Key rotation comes later.
- **The domain is identity, not routing** ([§3.1](../core/03-identifiers.md#31-usernames-and-the-server-domain)). A peer record holds the peer's domain, URL and key. The URL is the peer's API base, `https://…/v1`. It MAY be a VPN or LAN address.
- For paired servers, checking the domain is optional, except when pairing with an older server (step 5). A server that checks it fetches `https://<domain>/.well-known/hfcp` and compares the key; this can be an operator setting. The comparison code is the trust anchor.

#### Pairing
Pairing is for admins only. Server A makes the invite and server B uses it.

1. **A makes an invite.** The admin of server A calls `POST /admin/federation/invites` → `201 {invite, url, domain, fingerprint, expires_at}`.
   - The invite is one string: `hfcpfed1:` plus base64url(JSON `{url, domain, key, secret}`).
   - The secret is 32 random bytes. The invite is valid once, for 24 hours. A keeps only a hash of the secret.
   - The admin gives it to B's admin by any means.
2. **B asks.** B's admin calls `POST /admin/federation/peers` `{invite}` on B. B checks the invite's domain and URL against [§5.4](../core/05-third-parties.md#54-third-parties), then calls A's `POST /fed/pair` `{v: 2, secret, domain, url, key}` with its own domain, URL and key, signed with that key ([§12.3](#123-authentication-between-servers)).
3. **A commits.** A checks the signature against the key in the body and that the invite is known, unused and not expired (`forbidden` otherwise). It answers `{v: 2, domain, url, key, commit}`, signed with its own key, and stores nothing yet.
   - `commit` is the base64url SHA-256 over `hfcp-fed-commit-v1`, A's public key, B's public key and A's **nonce**.
   - The nonce is 16 bytes that nobody else can predict, the same for this invite and key until the invite is spent.
4. **B sends its nonce, and A reveals its own.**
   - B checks that the answer is signed by the key in the invite and names the same domain.
   - Only now B picks its own random 16-byte nonce, and calls `POST /fed/pair` again with the same body plus `nonce` (base64url).
   - A spends the invite, stores B, and answers `{domain, url, key, nonce}` with the nonce it committed to.
   - B checks it against `commit` (`forbidden` if it differs) and stores A → `201` peer.
5. **The admins compare.** Both admins now see the same **comparison code** (`sas`), six digits such as `482 913`.
   - The code is SHA-256 over `hfcp-fed-sas-v2`, A's public key, B's public key, the secret, A's nonce and B's nonce, its first four bytes as a big-endian number modulo 1,000,000.
   - Each side adds a nonce, and A is bound to its own before it sees B's. So someone who intercepted the invite must settle on their keys and nonces before they can know a code, and has one chance in a million for both servers to show the same one.
   - The admins read it to each other by phone or in person. Different codes mean someone in the middle used the invite: remove the peer and pair again.
   - **Older servers** know only one exchange: B's first request has no `v`, A answers it with `{domain, url, key, nonce}`, and the code is SHA-256 over `hfcp-fed-sas-v1`, the two public keys in byte order, the secret and that nonce. One side alone picks the nonce, so that code doesn't protect B.
   - A server that meets an older one, on either side, therefore also requires that `https://<domain>/.well-known/hfcp` publishes the older server's key, and refuses to pair otherwise (`forbidden`). Servers that are paired already are not affected.
6. **Pairing never replaces a key.** When either side already has a paired peer at that domain with another key, pairing fails (`forbidden`), so an invite can't be used to take over a known server's name. An admin removes the old peer first. A server checks that an invite is known and unused before it makes any request to the URL in the caller's body.

#### Inputs to the hashes
The inputs of `commit` and of both comparison codes are joined with nothing between them:
- the label (such as `hfcp-fed-sas-v2`) as ASCII;
- each public key as its raw 32 bytes, not the `ed25519:` text;
- the secret as its raw 32 bytes, and each nonce as its raw 16 bytes.

The comparison code is shown with leading zeros, as two groups of three digits: `004 217`.

#### Managing peers
- `GET /admin/federation/peers` → `[{domain, url, key, fingerprint, sas, trust, status, version, features, via, cursor, last_ok, last_error, warning?}]`. `trust` is `paired` or `open`; `via` names a third-party proxy seen in front of the peer.
- `PATCH /admin/federation/peers/{domain}` `{status: "paired" | "disabled"}` pauses or resumes a peer. A disabled peer's requests get `federation.unpaired`, and it isn't pulled.
- `DELETE /admin/federation/peers/{domain}` forgets a peer. Replicas of the conversations it hosts stay readable but stop changing, and writes in them fail.

Without a domain, the invite and peer endpoints answer `federation.no_domain`. With federation off, or pairing outside the server's tiers, they answer `forbidden`.

### 12.3 Authentication between servers

#### Connections
- Server-to-server traffic is always TLS ([§5.1](../core/05-transport.md#51-encryption)), even when a server runs its client side in test mode. Anything else gets `transport.insecure`.
- Peers' certificates are checked normally. A server MAY trust extra roots for peers on private addresses, as an operator setting.
- Servers never follow redirects between each other.

#### Signed requests
**Every request is signed** with the sender's federation key. The signature is Ed25519 over these lines:

```
HFCP-FED-v1 request
<method>
<path and query>
<sender's domain>
<receiver's domain>
<Unix time>
<hex SHA-256 of the body>
```

The request carries these headers:

| Header | Value |
|---|---|
| `HFCP-Fed-From` | The sender's domain |
| `HFCP-Fed-To` | The receiver's domain |
| `HFCP-Fed-Time` | The Unix time |
| `HFCP-Fed-Sig` | The signature, base64url |
| `HFCP-Fed-Hash` | The last line: the hex SHA-256 of the body |

**Exact form.** Both sides have to build the same bytes:
- the lines are joined with a single line feed, with none after the last line;
- the path and query are exactly as sent, from the first `/` and including the API's own prefix (`/v1/…`), so a proxy that rewrites the path breaks the signature;
- the domains are lowercase, the time is Unix seconds in decimal, and the hash is lowercase hex;
- base64url has no padding, here and everywhere else in [§12](#12-federation-federation-profile).

**Checking a request.**
- The receiver refuses a time more than 5 minutes from its own, another receiver's domain, an unknown sender, or a bad signature, with `federation.unpaired`.
- It checks the headers and, with `HFCP-Fed-Hash`, the signature before reading the body, and MAY close the connection without reading it. A body with another hash is `bad_request`.
- Older servers don't send `HFCP-Fed-Hash`: the receiver then checks the signature once it has read the body (without a body, at once), and SHOULD limit how many files it takes in at a time that way.
- An unknown sender and a bad signature get the same answer, and nothing else is said before the signature is checked, so nobody can ask which servers or people a server knows.

**Body size.** Bodies are at most 1 MiB, except `POST /fed/media` (up to `limits.upload_bytes`, streamed and checked against the signed hash once read); larger ones get `413`. Because the signature covers the body's hash, a receiver can stream a file to disk, and a sender can stream a file it has hashed first.

#### Signed responses
**Every response is signed** too, in `HFCP-Fed-Sig`, over `HFCP-FED-v1 response`, the request's signature, the status and the hex SHA-256 of the body, one per line. The caller checks it with the same key. The request's signature is the text of its `HFCP-Fed-Sig` header, the status is decimal, and the lines are joined as in a request. An answer can't be forged, or replayed for another request.

**Answers have limits too.** A caller reads at most 32 MiB of `GET /fed/events`, a file up to its own `limits.upload_bytes`, and 4 MiB of any other answer. It asks for no compression, so what is counted is what arrives. A larger answer counts as a failed request.

#### Why signatures and not mutual TLS
TLS often ends at a reverse proxy in front of the server ([§5.1](../core/05-transport.md#51-encryption)), where a client certificate never reaches it. Signatures pass through the proxy and bind every message to the server's key.

### 12.4 Conversations across servers

#### One host
A conversation is hosted by the server where it was created. The host assigns `n` and `ts.recv`, applies every rule (membership, owners, senders), and is the truth. Each other server with members keeps a **replica**: the same conversation id, `host` set to the host's domain ([§6.2](../core/06-objects.md#62-conversation)), and messages with the host's ids and `n`.

#### Who can join
- Only a conversation whose federation is `on` ([§6.3](../core/06-objects.md#63-federation-state-of-a-conversation)) accepts people from other servers (`forbidden` otherwise), and only from servers its host federates with (`federation.unpaired` otherwise).
- `federation_peers` ([§6.2](../core/06-objects.md#62-conversation)) chooses the tiers. Anyone it doesn't admit gets `federation.peer_not_allowed`.
  - `paired` (the default) admits only people on paired HFCP servers.
  - `any` also admits open-tier servers and other networks, such as XMPP contacts.
- An owner changes it with `PATCH /conversations/{id}` `{"federation_peers": …}`, which emits `conv.updated`. A family can keep "Family" paired-only while a hobby group is open to any server.
- External links serve the household ([§6.11](reach.md#611-external-links-serve-the-household)).

**Reach and contact rules** apply too ([§6.10](reach.md#610-reach-contact-rules-and-requests)).
- A host refuses to add someone outside a current local member's reach.
- Someone from another server adding a local person is subject to that person's contact rules, so it can be a request.
- A server whose member is in a replica where the host admits a party outside that member's reach makes the member leave (`remove_member`).
- The same holds when a server first sees a replica: it checks each of its people's reach against every member already in it.
- Its people's contact rules then apply to whoever brought them in: the event's `by` when it names a member from another server, else the host's owner. A `by` that names one of the server's own people counts only if that person is an unheld member of the replica.

#### What a replica may be
- A server makes a replica only of a conversation with at least one member on the host's own server.
- A direct replica is exactly one of its people with one person on the host.
- A replica never holds the server's bridged people, bots or bridges' users ([§6.11](reach.md#611-external-links-serve-the-household)).
- A replica never claims a pair's direct conversation unless its host is the other person's server. Starting a direct chat never reuses one that does.

#### Starting and locking
- **Direct conversations** with someone on another server start `on`, hosted by the server of the person who started it, with `federation_peers` matching the other server's tier.
- **Groups.** A new group can't name people on other servers (`bad_request`). Create it, open it, then add them.
- **Locking** a conversation (`locked`) removes every remote member, each with `member.removed`. Nobody from another server can be added until it is `on` again.
- **Addresses** in these conversations are qualified for everyone ([§3.2](../core/03-identifiers.md#32-addresses)).

#### Apps talk only to their own server
- In a replica, apps use the normal API for every write: sends, edits, deletes, reactions, read markers, adding and removing members, renaming and settings.
- Their server forwards the write to the host ([§12.6](#126-writes-to-the-host)), waits until the host's feed has brought the result back ([§12.5](#125-the-feed)), then answers as it would for a local conversation.
- Events reach apps as ordinary local events with their own server's `seq`. Apps need no federation code.
- **When the host can't be reached**, the write fails with `federation.unavailable` (503) after a few quick retries, and the app retries later. A send retried with the same `txn` never duplicates ([§12.6](#126-writes-to-the-host)).

Calls cross servers as [§12.11](#1211-calls-between-servers) says. Typing and ephemeral messages stay on one server in v0.1: an ephemeral message reaches only the members on the sender's server.

### 12.5 The feed

#### Serving it
`GET /fed/events?after=N&timeout=0..60` → `{next, events}`.
- **What it serves.** A server serves another the events of conversations it hosts, written while at least one member on the caller's domain belonged ([§6.4](../core/06-objects.md#64-membership-and-visibility), applied to the caller's users together). An edit or deletion of a message from before the first of them joined isn't served, in a `shared` history too ([§12.9](#129-not-yet-supported)).
- **Types.** `conv.created`, `conv.updated`, `member.added`, `member.removed`, `msg.new`, `msg.edited`, `msg.deleted`, `reaction.added`, `reaction.removed`, `read.updated`, `call.started`, `call.updated` and `call.ended`.
- **Batches.** It long-polls like `GET /events` and returns at most 500 events (a caller refuses more), or fewer when they are large. `next` moves past events the caller can't see too.
- **Message events** carry the message's current state ([§8](../core/08-events.md#8-events-and-sync)), without signed URLs. Deleted means gone here too.
- **Call events** carry the call's current state too, so a server that was away never rings for a call that is over.

#### After a restore
After the host is restored from a backup ([§8](../core/08-events.md#8-events-and-sync)):
- A caller whose `after` is from the lost history gets `"restored": true` beside `next` and `events`, at once.
- A position past the host's latest `seq` gets `events.resync` (409): the host doesn't know yet that it was restored, and its admin must act.
- The host's message numbers `n` jump too in conversations with members on other HFCP servers (for example by 2^20), because replicas still hold the lost messages under the numbers that came next.
- The caller, before it applies the events, fetches `GET /fed/conversations/{id}` for each replica from that host and takes over its settings and members. It keeps messages the host lost.
- A conversation the host no longer has stays readable, and no longer stands in the way of a new direct conversation between the same two people.
- Servers that don't know `restored` still get everything written after the restore.

#### Pulling
Each server pulls from each server it federates with, in a loop, and applies the events in order.
- It stores the peer's cursor in the same transaction as each event it applies, so a restarted server resumes exactly where it stopped: nothing missed, nothing applied twice.
- Disabled and removed peers aren't pulled.
- After an answer that brought nothing new, it asks again a second after the last request at the earliest.
- **Open-tier servers** may be anyone. A server MAY stop pulling from one that shares no conversation with it (a declined request doesn't count) some time after the last contact, and MAY forget it. For example, it stops after 10 minutes, pulls from at most 100 such servers at once, and remembers 1,000.
- A signed request from the server, or adding one of its people, starts it again. So a server that adds someone on another server MUST also send that server a request, such as the next pull, when it already knew the person.

#### Applying events
- **Unknown conversations.** An event for a conversation it doesn't know makes the server fetch `GET /fed/conversations/{id}` (the conversation, if a current member is on the caller's domain). It creates the replica from it and writes a local `conv.created` for its members.
- **Only the host's events.** A server accepts events only for conversations the sending server hosts.
- **Senders.** Anything not allowed here is forged and dropped.
  - A new message's sender must be on the host's server.
  - It may be one of the receiving server's own people only for a message that server forwarded ([§12.6](#126-writes-to-the-host)).
  - In a group, a current member on a third server may also send.
- **Own people's words.** What one of the receiving server's own people said is what they sent and edited there, not what the host repeats.
  - Their new message is stored with the host's id, `n` and `ts.recv`, and its type, body, `fallback`, reply and files as they sent them.
  - An `msg.edited` for a message of theirs changes it only when that server forwarded that very edit.
  - The host may still delete the message, and says which reactions and read markers there are.
- **Requests.** A replica whose local members are all held stores at most 20 messages per request ([§6.10](reach.md#610-reach-contact-rules-and-requests)). Declined and refused ones store none.
- **Storing changes.** Messages are upserted by id.
  - `msg.new` stores the message with the host's `n` (a tombstone if it is already deleted).
  - `msg.edited` replaces the body, except of a message by one of the receiving server's own people ("Own people's words", above).
  - `msg.deleted` purges the body, files, reactions and revisions.
  - Membership, reactions and read markers are mirrored.
  - Every change writes a local event, so apps see it.
- **Names.** What a person is called comes from their own server. A name another server gives them is used only when the person isn't known here yet.
- **The limits of [§6.5](../core/06-objects.md#65-message) hold here too:** the type, `body`, `fallback` (also in an edit), and the files' count, names and sizes. `origin` is dropped. The type and size of a file the server has are what it found itself, not what the host says.
- **An event that can't be applied** (malformed, or outside the limits of [§6.5](../core/06-objects.md#65-message)) is skipped and logged, so one bad event never holds up those after it. A failure on the receiving side, such as its database being away, is retried.

#### Version and features
`GET /fed/info` → `{version, features}`: the server's protocol version and the features it carries across servers ([§2.1](../core/02-profiles.md#21-versions-and-features)). Pulling servers fetch it when they start pulling and refresh it regularly (for example every 6 hours).

### 12.6 Writes to the host

#### Sending a message
`POST /fed/conversations/{id}/messages` `{as, txn, type, body?, fallback?, reply_to?, files?, sent?, later?}` → `201` `{message, seq}`, or `200` with the original on a retry.
- `as` is the sender's username on the calling server, and they must be a current member.
- `later: true` is a message sent at a chosen time ([§7.1](../core/07-endpoints.md#71-send-later)): it leaves their read marker alone.
- `txn` is the idempotency id. The calling server derives it from the sending device and its `txn`, so a retry after any failure, even a restart, returns the original. For example: `f` plus hex of the first 20 bytes of SHA-256(device id, newline, txn).

#### Every other write
`POST /fed/conversations/{id}/actions` `{id, as, op, …}` → `{seq}`. The operations and their other fields:

| `op` | Fields |
|---|---|
| `edit` | `{message, body}` |
| `delete` | `{message}` |
| `react` and `unreact` | `{message, key}` |
| `pin` and `unpin` | `{message}` |
| `read` | `{n}` |
| `add_member` and `remove_member` | `{addr}`, a qualified address |
| `update` | `{title?, federation?, history?, federation_peers?}` |
| The `call_` operations | See [§12.11](#1211-calls-between-servers) |
| A card's operations ([§6.5](../core/06-objects.md#65-message)) | `{op, message, args}`: `args` is the JSON body of the endpoint that does the same ([§7](../core/07-endpoints.md#7-endpoints-core-media-search)). Each kind names its operations |

`id` (1 to 128 bytes) makes retries safe. The host answers a repeated `id` with its first answer, for 7 days.

#### Checks and errors
The host checks each write as it would for its own users, and answers with the usual errors ([§9](../core/09-errors.md#9-errors)). It refuses `origin` and `actions` on a message (`bad_request`), as those belong to bridges and bots, which don't cross servers.

**The host's errors, passed on.** The calling server gives its app only codes about the request itself, with their own HTTP status:
- **Passed on as they are:** `bad_request`, `not_found`, `forbidden`, `policy.restricted`, `reach.denied`, `rate_limited`, `limit.*`, `conflict.txn`, `conflict.call`, `bot.not_allowed`, `federation.unpaired` and `federation.peer_not_allowed`.
- **Turned into `federation.unavailable`:** a 401, an `auth.*` code, `events.resync` or a 5xx, so no other server can end a session.
- **Turned into `bad_request`:** any other code.

Texts from another server (errors, version, features) are cut to a sensible length and to one line.

#### Waiting for the result
`seq` is the host's event `seq` for the write, or 0 when nothing changed. The calling server pulls until its cursor reaches it before it answers its app.

### 12.7 Files
Files flow to the host by upload, and from the host by fetch.

**Upload.** Before it forwards a message with files, the sender's server uploads each one with `POST /fed/media`: the raw bytes, their `Content-Type`, and `HFCP-Fed-As: <username>` → File.

**Fetch.** A server that receives a message with files fetches each one that this host hasn't given it before with `GET /fed/media/{id}`, also when it has the same file from elsewhere, so the host can't tell. The files of its own people's messages it has already.
- The host allows it when a user on the caller's domain uploaded the file or can see a message that carries it.
- The server checks the hash, stores the file, and serves it to its own apps, which only ever download from their own server.
- When the host doesn't have the file, refuses it, or sends other bytes, the message is kept without it: its file reference stays, without a `url`, and apps show that the file isn't available.
- A request's files aren't fetched until it is accepted ([§6.10](reach.md#610-reach-contact-rules-and-requests)). The server then fetches those of the messages it holds, and its apps get `msg.edited` with each message's current state. Declined and refused ones fetch none.
- A server limits how much the files of one other server may take up. For example, an open-tier server gets as much as one local account's upload quota, and a paired one ten times that. Past the limit, messages are kept without their files.

### 12.8 People on other servers
- A server keeps one record for each remote person, made when they first appear (added to a conversation, or in a peer's feed). It holds:
  - their qualified address;
  - their display name;
  - the `network` that reaches them (`hfcp`, or `xmpp` for XMPP server-to-server contacts);
  - their server's `trust` (`paired` or `open`).
- Remote people can't sign in and aren't listed in `GET /users`. In conversations they are members, senders and reactors like anyone.
- An XMPP contact's record is keyed `xmpp:<jid>` ([§3.2](../core/03-identifiers.md#32-addresses)), separate from an HFCP person with the same address.

**Looking someone up.** `GET /fed/users/{username}?as=<qualified address>` → `{addr, display_name}` lets a server check that someone can be reached, on behalf of `as` (a person on the calling server), before adding them.
- Unknown, disabled, out-of-reach and refusing accounts answer the same `not_found` ([§6.10](reach.md#610-reach-contact-rules-and-requests)). So do bridged people, bots and bridges' users ([§6.11](reach.md#611-external-links-serve-the-household)).
- An `as` with a scheme (`:`) is `bad_request`.
- Every answer takes at least a small fixed time (for example 25 ms), so a missing account can't be told from a refusing one by its speed.

**Adding someone here from another server** (`add_member`, [§12.6](#126-writes-to-the-host)):
- An account the adder can't reach gets the same `not_found` a missing user gets, with nothing written. That covers refused, out-of-reach, disabled and bridged accounts and bots.
- Adding people from third servers makes the host ask servers the adder chose, so the host MAY limit it (`rate_limited`; for example 20 for each asking server, then one every 10 seconds).
- A stranger's add is a held request that nobody else sees until it is accepted.
- A conversation hosted here that stores messages only for full requests takes no more sends from other servers (`forbidden`). A server holds a stranger's first contact as a request on its side, whatever the calling server did.

#### Bridged addresses
A server that implements Federation MUST parse bridged addresses ([§3.2](../core/03-identifiers.md#32-addresses)), even if it implements no bridges:

| Form | Names |
|---|---|
| `<net>/<id>@domain` | A bridged person of the server at that domain |
| `*<net>/<owner>@domain` | A bridge's own user on the server at that domain |

It MUST recognise them as such, and MUST NOT mistake one for a username or for a malformed address.

**In shared conversations.** A group can hold a server's bridged people and people from other servers at the same time ([§6.11](reach.md#611-external-links-serve-the-household), [§10.6](bridges.md#106-rules-that-protect-the-household)). For example, Alice's server bridges Matrix. Her group has Bob, who is on Matrix, and Charlie, who is on his own server. Charlie's server sees Bob as `matrix/bob:matrix.org@home.example`. So a server that implements Federation, for a conversation hosted elsewhere:
- MUST accept the host's bridged people as members, senders and reactors, like anyone else. It MUST NOT refuse the conversation, or drop an event, because one is in it.
- MUST give them to its apps with their display name and, as `network`, the network code from the address ([§6.2](../core/06-objects.md#62-conversation)), so that apps can show them as people on that network. The conversation's `tier` is `external`.
- needs no bridge for that network, and doesn't need to know the network code.

**Not reachable directly.** Being in the same conversation doesn't make a bridged person reachable. Someone on another server can't start a direct conversation with them, look them up or add them anywhere: they are `not_found` ([§6.11](reach.md#611-external-links-serve-the-household)). Apps SHOULD NOT offer to message them.

A bridged person is only ever in conversations that their own server hosts, so the domain in the address is the host's.

Running bridges ([§10](bridges.md#10-bridges-bridges-profile)) and speaking XMPP ([§14](xmpp.md#14-xmpp-xmpp-profile)) are not required for federation.

### 12.9 Not yet supported
- Typing and ephemeral messages between servers, and recording a call between servers ([§12.11](#1211-calls-between-servers)).
- Earlier history for people who join a `shared` group from another server: they see messages from when they joined.
- Avatars of remote people.
- Search of remote content beyond the local replica.
- Rotating a server's federation key, and moving a conversation to another host.

### 12.10 Presence between servers
A server that lists `presence` in `GET /fed/info` takes the status of the other server's people ([§6.12](presence.md#612-presence-presence-profile)). It is an optional feature between servers only, and doesn't narrow a conversation's `features` ([§2.1](../core/02-profiles.md#21-versions-and-features)).

`POST /fed/presence` `{people: [{as, state, to: [username]}]}` → `204`, signed like every request ([§12.3](#123-authentication-between-servers)), at most 500 people and 500 names each.
- `as` is one of the sender's own people (`user@domain`); anyone else's is `bad_request`, and nothing of the request is applied.
- `state` is `online`, `idle`, `dnd` or `offline`. The sender never says more, not even that `offline` may mean invisible.
- `to` names the people on the receiving server who may see it. The receiver shows it only to those of them who share an accepted conversation with `as`, and ignores the others without saying so.

**Sending.** Only to a `paired` server, by the rules of [§6.12](presence.md#612-presence-presence-profile). A state others hold is repeated every few minutes (for example every 4), since the receiver drops it after 10 minutes. A failed send is retried with the latest state.

**Receiving.** In memory only. Pausing or removing a peer drops everything it reported.

### 12.11 Calls between servers
Everyone in a call uses only their own server, for signalling and for media ([§6.9](calls.md#69-calls-calls-profile)). The servers pass the call on to each other. A server that can lists `calls` in `GET /fed/info`; a conversation's `features` has `calls` when every server in it does, and a call is refused (`bad_request`) when one doesn't.

#### The host holds the call
The conversation's host creates it, says who is in it, and ends it. Every other server keeps a copy from the feed ([§12.5](#125-the-feed)) and gives its apps ordinary call events. The rules of a copy:
- The caller is a member on the host's server, one on a third server in a group, or one of the receiving server's own people who just asked to call through it. Anything else is forged and dropped.
- Its times are by the copying server's own clock, since its apps count from them.
- An ended call stays ended.
- The log message (`hfcp.call`) is written by the host and arrives as a message: one for each call, and what it says is what the receiving server's copy of the call says, whatever the host wrote.
- A server whose copy goes on without a media link asks `GET /fed/calls/{id}` (→ the Call; `not_found` without a member in the conversation) from time to time. It ends the copy itself when the host doesn't know the call, or can't be reached for a while (for example 90 seconds).

#### Asking the host
Apps use the endpoints of [§6.9](calls.md#69-calls-calls-profile) as always. Their server sends the host an action ([§12.6](#126-writes-to-the-host)): `call_start` `{kind}`, and `call_join`, `call_decline`, `call_leave`, `call_end` and `call_voicemail` `{call}`. The answer has `call` beside `seq`.
- `call_leave` is sent when the person's last device here left.
- `call_voicemail` is sent by the server of the person being called in a direct call, when they take voicemail ([§6.9](calls.md#69-calls-calls-profile)). The host then sets `takes_voicemail`. The voicemail is an ordinary message.

#### The media link
While someone on another server is in the call, that server has one WebRTC PeerConnection to the host. It carries each track once, however many people receive it. There are no links between two servers when neither is the host: the host passes everyone's tracks on.

- **Setup.** The server sends `POST /fed/calls/{id}/link` `{sdp}`, an offer with all its candidates, and gets `{sdp}`, the answer. Both requests and answers are signed ([§12.3](#123-authentication-between-servers)), which binds the DTLS fingerprints in them to the servers' keys. It isn't renegotiated. A new link from the same server replaces the old one.
- **Reachability.** Both ends run full ICE with host candidates only, on their media port, over UDP. **One of the two being reachable by the other is enough.** There is no STUN and no TURN ([§6.9](calls.md#69-calls-calls-profile)).
- **Addresses.** At most 16 candidates are used, and only IP addresses, never names. With an open-tier server neither end tells or uses an address that isn't public, for the reason in [§12.1](#121-tiers-of-trust).
- **Slots.** The offer has 12 audio and 16 video transceivers, all `sendrecv`: Opus and VP8, as in [§6.9](calls.md#69-calls-calls-profile). A track takes a free slot of its kind.
- **Marks.** Every RTP packet carries the header extension `urn:hfcp:params:rtp-hdrext:track`: two bytes, the number its sender gave that track, never 0. A receiver drops packets of a track that hasn't been announced, so a slot that changes hands never passes one person's sound off as another's.
- **Who is in it** crosses on the data channel the offerer opens, as JSON text: `{"op": "people", "people": [{id, addr, connected, audio, video, screen, tracks: [mic, camera, screen]}]}`.
  - It is always the full list, sent when it changes. Only the newest list matters, and a server that floods the other with them loses the link.
  - `id` is a number for each media session, `tracks` holds marks (0: none).
  - `{"op": "bye"}` closes the link; unknown operations are ignored.
  - Device ids never cross.
- **Who may be in it.** The host takes only addresses on the sending server's domain, the others only addresses on other servers than their own, and both only current members of the conversation.
- **When media flows.** The host sends no media over a link until someone who may be in the call is `connected` to it at the other end, so a server never listens without its person showing as a participant. It closes the link when that server has nobody left in the conversation.
- **Bandwidth.** A server passes keyframe requests on, and tells the other how much of each video track its receivers can take, as for a device (REMB for that track). Sound and pictures are repeated and shared out over a link as they are to a device ([§6.9](calls.md#69-calls-calls-profile), Weak connections), without small copies.
- **A broken link** is set up again while someone is in the call. When that fails for a while (for example 30 seconds), the people there leave it, with `call.closed` `failed`.

#### Recording
A server can't ask the apps on another one to show that a call is recorded ([§6.9](calls.md#69-calls-calls-profile)), so in v0.1 a call with someone on another server isn't recorded. Starting it is `conflict.call`, and a recording in progress stops, with the reason `server`, when someone on another server joins.
