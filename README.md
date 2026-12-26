# HFCP: Household Federated Communication Protocol

An open protocol for chat and calls between people who run their own server at home. One server holds the messages, and phones and laptops are views onto it. Servers can stand alone or connect to each other.

**Status:** draft v0.1. Anything here can still change.

This repository is only the definition: Markdown files, no code. It doesn't depend on any one server or app, and it should be enough to write either from scratch.

## What you have to implement

The protocol is modular, in the way XMPP is. The base is one server on its own.

| Part | Needed? |
|---|---|
| **Core**: accounts, conversations, messages, events and sync, discovery | Always |
| **Media** and **Search** | Recommended |
| **Federation**: talking to other HFCP servers | Optional |
| **Handling other servers' bridged people**, such as `matrix/bob:matrix.org@home.example`, in shared chats | Required with Federation, even without bridges |
| **Bridges**: mirroring chats from other networks | Optional |
| **XMPP**: XMPP apps and servers talking to yours directly | Optional |
| **Calls, Push, Presence, Bots, Policy, Admin** | Optional |

A server announces what it implements, and the other side does without the rest. [§2](core/02-profiles.md#2-profiles) has the exact rules.

## Where to start

- **Writing a server:** read the core files in order, then add profiles one at a time.
- **Writing an app:** [§4](core/04-discovery.md#4-discovery) (discovery), [§5](core/05-transport.md#5-transport-and-authentication) (transport and sign-in), [§6](core/06-objects.md#6-objects) (objects), [§7](core/07-endpoints.md#7-endpoints-core-media-search) (endpoints), [§8](core/08-events.md#8-events-and-sync) (events).
- **Connecting servers:** [§12](profiles/federation.md#12-federation-federation-profile), after the core.
- **Connecting another network:** [§10](profiles/bridges.md#10-bridges-bridges-profile).

## Contents

Section numbers are the same everywhere, whatever file a section is in.

### Core
| File | Section |
|---|---|
| [Design principles](core/01-principles.md) | [§1](core/01-principles.md#1-design-principles) |
| [Profiles, versions and features](core/02-profiles.md) | [§2](core/02-profiles.md#2-profiles) |
| [Identifiers](core/03-identifiers.md) | [§3](core/03-identifiers.md#3-identifiers) |
| [Discovery](core/04-discovery.md) | [§4](core/04-discovery.md#4-discovery) |
| [Transport and authentication](core/05-transport.md) | [§5.1](core/05-transport.md#51-encryption) to [§5.3](core/05-transport.md#53-accounts-and-tokens) |
| [Third parties](core/05-third-parties.md) | [§5.4](core/05-third-parties.md#54-third-parties) |
| [Objects](core/06-objects.md) | [§6.1](core/06-objects.md#61-user) to [§6.6](core/06-objects.md#66-file), [§6.14](core/06-objects.md#614-pinned-messages) |
| [Endpoints](core/07-endpoints.md) | [§7](core/07-endpoints.md#7-endpoints-core-media-search) |
| [Events and sync](core/08-events.md) | [§8](core/08-events.md#8-events-and-sync) |
| [Errors](core/09-errors.md) | [§9](core/09-errors.md#9-errors) |

### Optional profiles
| File | Section |
|---|---|
| [Push](profiles/push.md) | [§6.7](profiles/push.md#67-push-push-profile) |
| [Admin](profiles/admin.md) | [§6.8](profiles/admin.md#68-administration-admin-profile) |
| [Calls](profiles/calls.md) | [§6.9](profiles/calls.md#69-calls-calls-profile) |
| [Reach, contact rules and requests](profiles/reach.md) | [§6.10](profiles/reach.md#610-reach-contact-rules-and-requests), [§6.11](profiles/reach.md#611-external-links-serve-the-household) |
| [Presence](profiles/presence.md) | [§6.12](profiles/presence.md#612-presence-presence-profile) |
| [Policy: children's accounts and account limits](profiles/policy.md) | [§6.13](profiles/policy.md#613-childrens-accounts-policy-profile), [§6.15](profiles/policy.md#615-account-limits-policy-profile) |
| [Bridges](profiles/bridges.md) | [§10](profiles/bridges.md#10-bridges-bridges-profile) |
| [Bots](profiles/bots.md) | [§11](profiles/bots.md#11-bots-bots-profile) |
| [Federation](profiles/federation.md) | [§12](profiles/federation.md#12-federation-federation-profile) |
| [Later profiles](profiles/later.md) | [§13](profiles/later.md#13-later-profiles-outline-only) |
| [XMPP](profiles/xmpp.md) | [§14](profiles/xmpp.md#14-xmpp-xmpp-profile) |

### Reference
- [JSON Schemas](reference/schemas.md) of the objects
- [Third-party host list](reference/third-party-hosts.md), the data behind [§5.4](core/05-third-parties.md#54-third-parties)
- [Names on the wire](reference/names.md): every fixed name, and what it was called before

### Appendices
- [Changes](appendix/changes.md)
- [Sealed transport](appendix/sealed-transport.md): a draft idea, not part of v0.1

## Conventions

The key words MUST, MUST NOT, SHOULD, SHOULD NOT and MAY are as in RFC 2119. Numbers introduced with "for example" or "a reasonable default" are guidance, not requirements.

## Licence

- The text is under [CC BY 4.0](LICENSE.md).
- The JSON Schemas and the third-party host list are under [MIT](LICENSE-MIT.md).
