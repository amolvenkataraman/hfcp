# Push profile

How a server wakes a device that isn't connected, without sending any message content. The profile is optional. A server that has it lists `push` in `profiles` and gives `push.vapid_key` and `push.hosts` in discovery ([§4](../core/04-discovery.md#4-discovery)).

### 6.7 Push (Push profile)
Push wakes a device; it never carries message content. It goes only to a push distributor the server's operator runs, such as a UnifiedPush distributor (for example ntfy) on the home server, listed in discovery as `push.hosts`.

Vendor push services (Google FCM, Apple, Mozilla, Microsoft WNS and the like, which browser Web Push always uses) are never used: they would route every wake-up, and its timing and metadata, through a third party ([§1](../core/01-principles.md#1-design-principles), principle 10).

Without a configured distributor the profile is off, and clients rely on their own connection ([§8](../core/08-events.md#8-events-and-sync)) for delivery. For example, an Android client can keep a foreground connection, and a web client can notify while it is open.

#### Subscribing
- `PUT /push/subscription` `{endpoint, keys: {p256dh, auth}}` sets this device's push subscription (one per device) → `204`.
- `DELETE /push/subscription` removes it. Logging out or revoking the device removes it too.
- The endpoint MUST be on one of `push.hosts`; anything else, vendor services included, is refused with `bad_request`.
- `PUT /push/subscription` checks the endpoint (`https://`) and keys (a 65-byte P-256 point, a 16-byte auth secret) and answers `bad_request` otherwise.

**Which endpoints a server accepts.** Servers:
- MUST refuse push endpoints that aren't `https://` or aren't on `push.hosts`;
- MUST refuse to list a vendor push service as a host;
- MUST NOT send to loopback, link-local or private addresses unless the operator allows it (an operator setting, for a distributor on the home network).

#### Sending
When a message is stored, the server sends a push to every subscribed device of every member except the sender's devices. The payload is encrypted for the device (RFC 8291, `aes128gcm`) and signed with the server's VAPID key (RFC 8292). It holds only ids:

`{"v":1,"type":"msg","conv":"c_…","id":"m_…","n":42}`

- Edits, reactions and ephemeral messages don't push.
- For someone in do not disturb, every push adds `"quiet": true` and goes with `Urgency: normal` ([§6.12](presence.md#612-presence-presence-profile)).
- An `hfcp.call` message goes only to members who missed the call ([§6.9](calls.md#69-calls-calls-profile)), and calls send their own pushes.

**Headers and body**

| Part | Value |
|---|---|
| `TTL: 86400` | Always, for a message |
| `Urgency: high` | Unless the person is in do not disturb, as above |
| `Topic` | One per conversation: the first 32 characters of base64url(SHA-256(conversation id)), since RFC 8030 limits topics to 32 base64url characters. A device that was offline gets only the latest wake-up for each conversation |
| VAPID JWT | Carries a `sub` contact (`mailto:` or `https:`) set by the operator |
| Encrypted body | At most 4096 bytes |

**When the push service answers with an error**
- `404` or `410` means the subscription is gone; the server deletes it.
- Other push service errors (429, 5xx) don't retry in v0.1; a subscription that fails 50 times in a row is dropped.

#### Receiving
The client fetches the message itself (`GET /messages/{id}`, with its own token) and shows the notification. It SHOULD skip the notification when that conversation is open on screen.
