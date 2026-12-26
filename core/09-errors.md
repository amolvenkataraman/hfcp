# Errors

The shape of an error answer, and every error code with its HTTP status.

## 9. Errors
HTTP status plus `{"error":{"code":"…","message":"…"}}`. On a WebSocket, the same error comes in an `error` frame ([§8](08-events.md#8-events-and-sync)).

### Requests and the server

| Code | HTTP | Meaning |
|---|---|---|
| `bad_request` | 400 | Malformed or invalid input |
| `not_found` | 404 | Unknown object, or not visible to you |
| `forbidden` | 403 | Not allowed (not the sender, not an owner, registration closed) |
| `rate_limited` | 429 | Slow down. The error carries `retry_after` (seconds), and the response a `Retry-After` header |
| `internal` | 500 | Server error |

### Connection and sign-in

| Code | HTTP | Meaning |
|---|---|---|
| `transport.insecure` | 403 | The connection wasn't encrypted ([§5.1](05-transport.md#51-encryption)) |
| `transport.third_party` | 403 | A refused third party is in the path, such as a web client served by a big-tech service ([§5.4](05-third-parties.md#54-third-parties)) |
| `auth.required` | 401 | Missing or bad token |
| `auth.invalid` | 401 | Wrong username or password at login (`403` for a wrong current password, [§5.3](05-transport.md#53-accounts-and-tokens)) |
| `auth.disabled` | 403 | The account is disabled |

### Account restrictions

| Code | HTTP | Meaning |
|---|---|---|
| `policy.restricted` | 403 | Blocked by account trust policy (Policy profile) |
| `reach.denied` | 403 | Would put an account in a conversation with someone outside its reach ([§6.10](../profiles/reach.md#610-reach-contact-rules-and-requests)) |
| `account.limited` | 403 | An admin limited the account, and this is outside it ([§6.15](../profiles/policy.md#615-account-limits-policy-profile)) |
| `approval.needed` | 403 | A child's guardians have to approve this person first; they have been asked ([§6.13](../profiles/policy.md#613-childrens-accounts-policy-profile)) |
| `quiet.hours` | 403 | A child's quiet hours stop this ([§6.13](../profiles/policy.md#613-childrens-accounts-policy-profile)) |
| `calls.not_allowed` | 403 | A child's guardians, or an admin's limits, don't allow this call ([§6.13](../profiles/policy.md#613-childrens-accounts-policy-profile), [§6.15](../profiles/policy.md#615-account-limits-policy-profile)) |
| `files.not_allowed` | 403 | A child's guardians don't allow this attachment ([§6.13](../profiles/policy.md#613-childrens-accounts-policy-profile)) |

### Limits and conflicts

| Code | HTTP | Meaning |
|---|---|---|
| `limit.group_size` | 409 | The group would exceed the server's size limit |
| `limit.upload_size` | 413 | File too large |
| `limit.upload_quota` | 413 | The account's files would pass the server's per-account cap ([§6.6](06-objects.md#66-file)) |
| `conflict.username` | 409 | Username taken |
| `conflict.txn` | 409 | `txn` reused for a different request |
| `conflict.later` | 409 | A message to send later is being sent, was sent, or was tried already ([§7.1](07-endpoints.md#71-send-later)) |
| `conflict.call` | 409 | The person is on another call, or the conversation has one in progress ([§10.11](../profiles/bridges.md#1011-calls-through-a-bridge)) |
| `conflict.import` | 409 | Backfill is only possible before the portal's first live message ([§10.4](../profiles/bridges.md#104-portals-conversations-that-mirror-a-remote-chat)) |
| `events.resync` | 409 | The event position is not in this server's history (it was restored from a backup): call `GET /sync` and follow from its `seq` ([§8](08-events.md#8-events-and-sync)) |

### Federation

| Code | HTTP | Meaning |
|---|---|---|
| `federation.no_domain` | 409 | Opening a conversation to federation needs a server domain |
| `federation.unpaired` | 403 | Not a server this one federates with: unknown, disabled, outside the allowed tiers, or a bad signature ([§12.1](../profiles/federation.md#121-tiers-of-trust), [§12.3](../profiles/federation.md#123-authentication-between-servers)) |
| `federation.peer_not_allowed` | 403 | The conversation's `federation_peers` doesn't admit people from that server or network ([§12.4](../profiles/federation.md#124-conversations-across-servers)) |
| `federation.unavailable` | 503 | The conversation's host can't be reached right now; retry ([§12.4](../profiles/federation.md#124-conversations-across-servers)). A server that just failed to reach that host SHOULD answer at once rather than wait again |

### Bridges and bots

| Code | HTTP | Meaning |
|---|---|---|
| `bridge.act_as` | 403 | A bridge tried to act as someone other than its owner or its network's bridged users, or outside its own portals ([§10.2](../profiles/bridges.md#102-the-bridge-token)) |
| `bridge.none` | 404 | You have no bridge for that network ([§10.5](../profiles/bridges.md#105-starting-a-chat-net-in-new-chat)) |
| `bridge.pending` | 403 | The bridge waits for an admin to approve the refused hosts it reaches ([§10.1](../profiles/bridges.md#101-setting-up-a-bridge)) |
| `bridge.offline` | 503 | Your bridge is paused, or didn't answer in time ([§10.5](../profiles/bridges.md#105-starting-a-chat-net-in-new-chat)) |
| `bridge.login` | 400 | The network refused the login, such as a wrong password ([§10.10](../profiles/bridges.md#1010-built-in-bridges)) |
| `bridge.not_found` | 404 | Your bridge found no such person or chat on its network ([§10.5](../profiles/bridges.md#105-starting-a-chat-net-in-new-chat)) |
| `bridge.not_allowed` | 403 | Your bridge's network, or the person there, doesn't allow that chat ([§10.5](../profiles/bridges.md#105-starting-a-chat-net-in-new-chat)) |
| `bridge.unreachable` | 502 | Your bridge can't reach its network right now ([§10.5](../profiles/bridges.md#105-starting-a-chat-net-in-new-chat)) |
| `bot.not_allowed` | 403 | You can't add this bot here, or it may not join yet ([§11.1](../profiles/bots.md#111-creating-and-managing-bots), [§11.3](../profiles/bots.md#113-joining-conversations)) |
