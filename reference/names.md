# Names on the wire

Every fixed name that carries the protocol's own name. Two implementations have to use exactly these.

The protocol was called HCP until 26 December 2026. Software written before then uses the old names, and **the two don't interoperate**: discovery is at another path, and signatures cover different text. There is no compatibility mode.

| What | Name | Before | Section |
|---|---|---|---|
| Discovery document | `/.well-known/hfcp` | `/.well-known/hcp` | [§4](../core/04-discovery.md#4-discovery) |
| Version key in discovery | `"hfcp": "0.1"` | `"hcp": "0.1"` | [§4](../core/04-discovery.md#4-discovery) |
| Address scheme | `hfcp:` | `hcp:` | [§3.2](../core/03-identifiers.md#32-addresses) |
| Network value for HFCP people and servers | `hfcp` | `hcp` | [§6.2](../core/06-objects.md#62-conversation) |
| Server-written message types | `hfcp.call`, `hfcp.recording` | `hcp.call`, `hcp.recording` | [§6.5](../core/06-objects.md#65-message), [§6.9](../profiles/calls.md#69-calls-calls-profile) |
| Pairing code for an app | `hfcppair1:` | `hcppair1:` | [§4.1](../core/04-discovery.md#41-addresses-one-server-several-ways-to-reach-it) |
| Invite between servers | `hfcpfed1:` | `hcpfed1:` | [§12.2](../profiles/federation.md#122-identity-and-pairing) |
| Bot token prefix | `hfcp_bot_` | `hcp_bot_` | [§11.1](../profiles/bots.md#111-creating-and-managing-bots) |
| Bridge token prefix | `hfcp_bridge_` | `hcp_bridge_` | [§10.2](../profiles/bridges.md#102-the-bridge-token) |
| Acting for a bridged person | `HFCP-Act-As` | `HCP-Act-As` | [§10.2](../profiles/bridges.md#102-the-bridge-token) |
| Headers between servers | `HFCP-Fed-From`, `HFCP-Fed-To`, `HFCP-Fed-Time`, `HFCP-Fed-Sig`, `HFCP-Fed-Hash`, `HFCP-Fed-As` | the same with `HCP-` | [§12.3](../profiles/federation.md#123-authentication-between-servers), [§12.7](../profiles/federation.md#127-files) |
| Call track header extension | `urn:hfcp:params:rtp-hdrext:track` | `urn:hcp:params:rtp-hdrext:track` | [§6.9](../profiles/calls.md#69-calls-calls-profile) |

## Text that is signed or hashed

| Used for | Label | Before | Section |
|---|---|---|---|
| TLS binding statement | `HFCP-TLS-v1`, `HFCP-TLS-v2` | `HCP-TLS-v1`, `HCP-TLS-v2` | [§5.4](../core/05-third-parties.md#54-third-parties) |
| Requests between servers | `HFCP-FED-v1` | `HCP-FED-v1` | [§12.3](../profiles/federation.md#123-authentication-between-servers) |
| Pairing commitment | `hfcp-fed-commit-v1` | `hcp-fed-commit-v1` | [§12.2](../profiles/federation.md#122-identity-and-pairing) |
| Pairing code people compare | `hfcp-fed-sas-v1`, `hfcp-fed-sas-v2` | `hcp-fed-sas-v1`, `hcp-fed-sas-v2` | [§12.2](../profiles/federation.md#122-identity-and-pairing) |

The [sealed transport draft](../appendix/sealed-transport.md) also uses `HFCP-SEALED-v1` and `HFCP-SEAL-KEY-v1`. They aren't part of v0.1.
