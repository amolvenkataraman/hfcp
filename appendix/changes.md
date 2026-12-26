# Changes

What changed in the protocol since the first draft. Where the date of a change was recorded, it is given.

## Appendix: changes from the first draft

### Dated changes

**26 December 2026**
- The protocol is called HFCP. It was HCP before, and every fixed name changed with it ([Names on the wire](../reference/names.md)).
- The definition stands on its own, split into files, no longer tied to one server.
- A server that implements Federation accepts other servers' bridged people in shared conversations, even without bridges of its own ([§2](../core/02-profiles.md#2-profiles), [§12.8](../profiles/federation.md#128-people-on-other-servers)). People from other servers can be added to a bridged chat under the same rules as household members ([§10.6](../profiles/bridges.md#106-rules-that-protect-the-household)).
- The exact bytes that are hashed and signed between servers are written down ([§12.2](../profiles/federation.md#122-identity-and-pairing), [§12.3](../profiles/federation.md#123-authentication-between-servers)).
- The schemas allow bridged and XMPP addresses, `thumb` on files, and `network` and `trust` on members.

**25 December 2026**
- Search ([§7](../core/07-endpoints.md#7-endpoints-core-media-search)): filters, other spellings and scripts (`similar`), `matches` with what to highlight, and pages.
- A server can write down voicemails ([§6.9](../profiles/calls.md#69-calls-calls-profile), `transcript`, `msg.transcript`).

**24 December 2026**
- Limits on `fallback` and on links and mentions ([§6.5](../core/06-objects.md#65-message)).
- A group always has an owner ([§6.4](../core/06-objects.md#64-membership-and-visibility)).
- Bridged people don't count towards the group size ([§6.1](../core/06-objects.md#61-user)).
- Disabling a person stops their bots ([§11](../profiles/bots.md#11-bots-bots-profile)).
- Pairing never replaces a key, and names come only from a person's own server ([§12](../profiles/federation.md#12-federation-federation-profile)).

**21 December 2026**
- Status outside the server ([§6.12](../profiles/presence.md#612-presence-presence-profile)): over a yellow lock or better, to people with an accepted chat, with a per-person switch (`/me/status-sharing`). Before, presence never left the server.
- `POST /fed/presence` ([§12.10](../profiles/federation.md#1210-presence-between-servers)) and the feature `presence` between servers.
- `GET /bridge/owner/presence` ([§10.3](../profiles/bridges.md#103-bridged-users)).
- XMPP contacts elsewhere and gateways get the combined presence instead of an app's own ([§14.3](../profiles/xmpp.md#143-addresses-roster-and-presence), [§14.13](../profiles/xmpp.md#1413-components-xep-0114-are-bridges)).

### Changes without a recorded date

**Principles and identity**
- Principle 10, a secure channel and not a wiretap ([§1](../core/01-principles.md#1-design-principles)): no third party inside the protocol. The Push profile goes only to the operator's own distributor (`push.hosts`), never to vendor push services, so browsers no longer use Web Push. Clients pass no ICE servers at all ([§6.9](../profiles/calls.md#69-calls-calls-profile)).
- The server domain is optional; bare usernames mean local users; conversation IDs never carry a domain ([§3](../core/03-identifiers.md#3-identifiers)).
- Servers and clients are separate: servers are API-only and support CORS; clients find a server from the address the user types ([§4](../core/04-discovery.md#4-discovery), [§5.2](../core/05-transport.md#52-web-clients-and-cors)).

**Transport and accounts**
- Encryption is required: TLS at the server, or at a trusted reverse proxy that says so; plain HTTP only in an explicit test mode ([§5.1](../core/05-transport.md#51-encryption)).
- Third parties ([§5.4](../core/05-third-parties.md#54-third-parties)): a shared list (`third-party-hosts.json`) with `refuse` categories, enforced like plaintext with `transport.third_party`, and `warn` categories (operator-chosen cloud, hosting, tunnels and proxies) shown to people via discovery `warnings`; `GET /blocked-hosts` and admin additions. Calls route all media through the server itself, with no STUN or TURN ([§6.9](../profiles/calls.md#69-calls-calls-profile)).
- Revoked sessions are signalled by WebSocket close 1008 and 401, not a `session.revoked` event ([§5.3](../core/05-transport.md#53-accounts-and-tokens)).
- A wrong current password is `403`, so `401` always means a bad token.
- The Push and Admin profiles ([§6.7](../profiles/push.md#67-push-push-profile), [§6.8](../profiles/admin.md#68-administration-admin-profile)), account self-service ([§5.3](../core/05-transport.md#53-accounts-and-tokens)), thumbnails and EXIF orientation ([§6.6](../core/06-objects.md#66-file)), `avatar_url`, and `push` in discovery. Login through an identity provider (OpenID Connect) is deferred.

**Messages, history and sync**
- `seq` order is guaranteed ([§8](../core/08-events.md#8-events-and-sync)), and message events carry current state, so deleted and edited text doesn't survive in the log.
- `GET /sync` gives new devices a starting point.
- Deleting purges revisions; ephemeral messages can't carry files and reach WebSocket clients only.
- History is a per-conversation setting: `joined` (default, members see messages from when they joined) or `shared` (members see the whole conversation).
- Signed media URLs, shared ownership of identical uploads, and garbage collection of unreferenced files.
- Group limit 50 by default; reaction keys up to 64 bytes; substring search; new error codes `conflict.username`, `federation.no_domain` and `internal`.
- Client conveniences: `txn` on your own messages, `GET /messages/{id}`, the new member in `member.added`, and `registration` in discovery.

**Presence**
- Presence ([§6.12](../profiles/presence.md#612-presence-presence-profile)): online, idle, do not disturb, invisible and offline among the people on one server, Discord's model.
  - A stored status with an expiry; `mobile` when only phones are in use.
  - A `presence` WebSocket op and ephemeral `presence` and `presence.snapshot` events; `GET /presence`, `GET` and `PUT /me/status`.
  - Quiet pushes in do not disturb.
  - XMPP apps as devices and the combined presence from the resource `hfcp`; bridges' `connected`.
- `GET /users` and `GET /admin/users` no longer list bridges' own users or bridged people.

**Calls**
- The Calls profile ([§6.9](../profiles/calls.md#69-calls-calls-profile)). Version 2: the server is the media server, media is negotiated on the HFCP WebSocket (`call.*` frames), and presence comes from the media connections; version 1's media-server tokens (LiveKit) are withdrawn.
- Media tokens per device with `addr` and `user` participant attributes.
- `declined` on the Call, calls in progress in `GET /sync`, and `GET …/call` answers `null` when there's none.
- The `hfcp.call` log message (no `body`, read for those who took part, searchable by `fallback`).
- Per-call push topics, the `k_` id prefix and `schemas/call.schema.json`.

**Federation**
- Federation is a per-conversation state, `off` by default and one way, with `locked` to go local only again ([§6.3](../core/06-objects.md#63-federation-state-of-a-conversation)).
- The Federation profile ([§12](../profiles/federation.md#12-federation-federation-profile)), replacing the outline:
  - two tiers: paired servers with pinned keys and a comparison code, and open servers known by their domain's published key;
  - Ed25519-signed requests and responses over TLS;
  - one host per conversation with replicas elsewhere, a pull feed (`/fed/events`) with a saved cursor, and forwarded writes with idempotency ids;
  - files uploaded to and fetched from the host;
  - `federation_peers` per conversation, and the errors `federation.unpaired`, `federation.peer_not_allowed` and `federation.unavailable`.
- Versions and features ([§2.1](../core/02-profiles.md#21-versions-and-features)): `version` and `features` in discovery, and per-conversation `features` as what every party supports.
- Conversation `tier` and `security`, and the five lock levels (`local`, `secure`, `platform`, `middleman`, `compromised`, [§5.4](../core/05-third-parties.md#54-third-parties)).
- "Later profiles" is now [§13](../profiles/later.md#13-later-profiles-outline-only).

**Bridges and bots**
- The Bridges ([§10](../profiles/bridges.md#10-bridges-bridges-profile)) and Bots ([§11](../profiles/bots.md#11-bots-bots-profile)) profiles, written so anyone can build one: both reuse the client API and event feed, connect in rather than being called, and read only what they're part of.
- Bridges act as their users, and keep remote IDs on the server (lookups, `txn` from remote IDs, backfill, delivery status). They were originally admin-registered, owning an address prefix, and acting for people who allowed them; now each has one owner ([§10.9](../profiles/bridges.md#109-moving-from-the-address-range-model)).
- Bots have owners, commands, buttons, private answers and webhooks, and read only mentions unless they declare more.
- User `kind`, conversation `bridges`, the per-conversation lock, and `retry_after` on `rate_limited`.
- Bridges declare the `features` they carry; `GET /bridge` and `PATCH /bridge`; a bridge's feed includes its portals from creation; exact responses for the `/bridge` endpoints, grants and backfill; which endpoints a bridge can use acting as a person; federated bridges name each remote server as a party.

**XMPP**
- The XMPP profile ([§14](../profiles/xmpp.md#14-xmpp-xmpp-profile)): XMPP apps as clients of the same core (JIDs map to addresses, groups to members-only rooms, MAM to history, carbons and uploads); TLS required; no OMEMO.
- Server-to-server XMPP with open federation (SASL EXTERNAL or dialback inside TLS, contacts as remote people with `network: "xmpp"`, conversations `external`).
- XEP-0357 push to self-hosted app servers only, count-only, with the vendor relays (`p2.siacs.eu` and others) on the push list.
- A table of what the profile covers of XEP-0479 ([§14.12](../profiles/xmpp.md#1412-xmpp-compliance-suites)).
