# Open issues

Gaps and contradictions found while turning the first draft into this standalone definition (26 December 2026). The text still says what it said before on each of these. They need a decision before v1.0.

## Needed for two implementations to work together

- [ ] **Test vectors** for the pairing commitment, both comparison codes, and the request and response signatures ([§12.2](profiles/federation.md#122-identity-and-pairing), [§12.3](profiles/federation.md#123-authentication-between-servers)).
- [ ] **Pairing answers** ([§12.2](profiles/federation.md#122-identity-and-pairing)). The success status of `POST /fed/pair` isn't given. Nothing says what happens when A has stored B but B never gets A's last answer.
- [ ] **TLS binding** ([§5.4](core/05-third-parties.md#54-third-parties)). The signed lines don't say whether a line feed ends the last one, or whether the host includes the port.
- [ ] **Unsigned headers** ([§12.3](profiles/federation.md#123-authentication-between-servers), [§12.7](profiles/federation.md#127-files)). `HFCP-Fed-As` and `Content-Type` aren't covered by the signature, so a proxy that ends TLS could change who an upload is for.
- [ ] **Too large** ([§12.3](profiles/federation.md#123-authentication-between-servers)). A `413` has no error code.

## Bridged people in shared conversations

- [ ] **The lock** ([§5.4](core/05-third-parties.md#54-third-parties), [§10.7](profiles/bridges.md#107-how-apps-show-bridged-conversations), [§12.8](profiles/federation.md#128-people-on-other-servers)). How a member's server learns the security level of a bridged chat hosted elsewhere isn't defined, so it can't show the right lock.
- [ ] **`federation_peers`** ([§12.4](profiles/federation.md#124-conversations-across-servers)). `paired` admits only people on paired servers, "other networks" need `any`. Whether a portal with `paired` may hold its own bridged people should be said outright.
- [ ] **`kind` and `bridged`** ([§6.1](core/06-objects.md#61-user)). Whether a server passes these fields on for another server's bridged people.

## Contradictions

- [ ] **Leaving a group** ([§6.4](core/06-objects.md#64-membership-and-visibility), [§6.11](profiles/reach.md#611-external-links-serve-the-household)). [§6.4](core/06-objects.md#64-membership-and-visibility) hands ownership to another local person when the last local owner leaves. [§6.11](profiles/reach.md#611-external-links-serve-the-household) forbids that owner to leave while people from outside remain.
- [ ] **Media** ([§2](core/02-profiles.md#2-profiles), [§2.1](core/02-profiles.md#21-versions-and-features)). `files` is a base feature, but the Media profile is only a SHOULD.
- [ ] **Child calls across servers** ([§6.13](profiles/policy.md#613-childrens-accounts-policy-profile), [§12.6](profiles/federation.md#126-writes-to-the-host)). Remote callers should get `calls.not_allowed`, but [§12.6](profiles/federation.md#126-writes-to-the-host) doesn't pass that code on.
- [ ] **Voicemail** ([§6.9](profiles/calls.md#69-calls-calls-profile), [§12.11](profiles/federation.md#1211-calls-between-servers)). `takes_voicemail` is said to be absent for people on other servers, yet the host sets it for them.
- [ ] **Bots elsewhere** ([§6.11](profiles/reach.md#611-external-links-serve-the-household), [§11.3](profiles/bots.md#113-joining-conversations), [§12.4](profiles/federation.md#124-conversations-across-servers)). [§11.3](profiles/bots.md#113-joining-conversations) keeps only bots with `reaches` out of conversations hosted elsewhere. The other two keep out all bots.
- [ ] **Command choices** ([§11.5](profiles/bots.md#115-commands)). The text allows text, integer and number. The schema also allows booleans.
- [ ] **Later profiles** ([§13](profiles/later.md#13-later-profiles-outline-only)). The call recording outline is out of date since [§6.9](profiles/calls.md#69-calls-calls-profile), and `line` overlaps [§10.11](profiles/bridges.md#1011-calls-through-a-bridge).

## Unclear or missing

- [ ] **Profile names** ([§2](core/02-profiles.md#2-profiles)). Policy and Lines have no name for discovery.
- [ ] **Discovery** ([§4](core/04-discovery.md#4-discovery)). `server`, `push.hosts`, `limits.upload_bytes` and `limits.upload_quota_bytes` appear in the example but aren't described, and the example has `federation` and `xmpp` objects without listing those profiles.
- [ ] **Endpoint list** ([§7](core/07-endpoints.md#7-endpoints-core-media-search)). `/tls-binding`, `/blocked-hosts` and the `q=` form of `GET /lookup` ([§6.10](profiles/reach.md#610-reach-contact-rules-and-requests)) are missing, and `GET /addresses` lacks `api`.
- [ ] **`conv.updated`** ([§6.2](core/06-objects.md#62-conversation), [§8](core/08-events.md#8-events-and-sync)). [§8](core/08-events.md#8-events-and-sync) lists fewer reasons for it than [§6.2](core/06-objects.md#62-conversation) gives.
- [ ] **`X-Filename`** ([§5.2](core/05-transport.md#52-web-clients-and-cors)). Allowed by CORS, defined nowhere.
- [ ] **`duration_ms`** on files ([§6.6](core/06-objects.md#66-file)). In the schema, not in the text.
- [ ] **Pins** ([§6.14](core/06-objects.md#614-pinned-messages)). No error code for a bot that tries to pin.
- [ ] **Calls** ([§6.9](profiles/calls.md#69-calls-calls-profile)). `limit` and `failed` in `call.closed` aren't fully defined. The recording reason `server` is missing from the schema, and the schema's `left` from the text. [§9](core/09-errors.md#9-errors) mentions `conflict.call` only for [§10.11](profiles/bridges.md#1011-calls-through-a-bridge).
- [ ] **Bridge calls** ([§10.11](profiles/bridges.md#1011-calls-through-a-bridge)). When `busy` applies to incoming calls, which form of the line id each place uses, and when `transfer.state` becomes `done`.
- [ ] **Bridge upkeep** ([§10.1](profiles/bridges.md#101-setting-up-a-bridge), [§10.2](profiles/bridges.md#102-the-bridge-token)). `PATCH /bridge` leaves out `lines`, and the name a deleted bridge's own user takes is only in the schema.
- [ ] **XMPP read markers** ([§14.4](profiles/xmpp.md#144-direct-conversations), [§14.10](profiles/xmpp.md#1410-server-to-server), [§14.11](profiles/xmpp.md#1411-not-supported-yet)). Whether they are sent to contacts on other XMPP servers.
- [ ] **XMPP sign-in** ([§14.2](profiles/xmpp.md#142-accounts-and-sessions), [§14.12](profiles/xmpp.md#1412-xmpp-compliance-suites)). Only SASL PLAIN is offered. Check that against what RFC 6120 requires. The compliance table was written without checking the current XEPs.
- [ ] **Sealed transport** (draft). Padding doesn't fit the largest frame, large bodies have no fragmentation, and the certificate's time format isn't given.
