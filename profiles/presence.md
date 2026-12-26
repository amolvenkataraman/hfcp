# Presence profile

Whether a person is online, idle, in do not disturb or offline, and who may see it. The profile is optional. A server lists the profiles it implements in discovery ([§4](../core/04-discovery.md#4-discovery)).

### 6.12 Presence (Presence profile)
Presence says whether a person is around: online, idle ("Away"), do not disturb, or offline, as on Discord. Everyone on this server sees it. Outside, only people you have an accepted chat with do, only over a connection whose lock is yellow or better, and only while your switch for it is on ("Outside this server", below).

#### States and devices
- **States** others see: `online`, `idle`, `dnd` and `offline`. There is no "last seen" time, ever: only the current state.
- **Devices.** A device counts while it is connected: an HFCP app's WebSocket ([§8](../core/08-events.md#8-events-and-sync)), an XMPP session that sent available presence ([§14.3](xmpp.md#143-addresses-roster-and-presence)), or a bridge's feed (below). Long-polling apps don't count.
- **In use or idle.** Each device is *in use* or *idle*: an app reports idle after 10 minutes with no input on that device, or as soon as it is in the background or the screen is locked, and in use again on input. A device starts in use.
- **Platform.** `POST /auth/login` takes `platform`: `mobile`, `desktop` or `web`. The presence op can set it for one socket. XMPP sessions are desktop. `GET /me/devices` returns each device's `platform`, or `null`.
- **The chosen status** (`status`) is stored per account and survives restarts and devices: `auto` (online or idle from activity, the default), `idle`, `dnd` or `invisible`, with an optional expiry `until`, after which it is `auto` again. Apps offer "for 30 minutes", "1 hour", "8 hours", "until tomorrow" and "until I change it".
- **Combining devices** gives what others see:
  - `offline` when no device is connected, or the status is `invisible`;
  - else `dnd` when the status is `dnd` or a device says so (an XMPP app's `dnd`);
  - else `idle` when the status is `idle` or no device is in use;
  - else `online`, with `mobile: true` when every device in use is a phone. Idle carries no phone mark.
- **Invisible** shows as offline to everyone, here and outside, and nothing sent anywhere tells the two apart, while the person still sees everyone and everything works.

#### Who has presence, and who sees it
**The household.** Every person on this server sees the presence of every other person on this server, the same set the directory (`GET /users`) and the XMPP roster ([§14.3](xmpp.md#143-addresses-roster-and-presence)) list. Bots never see presence, and a held request learns nothing ([§6.10](reach.md#610-reach-contact-rules-and-requests)). Household members are never held, blocked or refused, so there are no exceptions among them; anyone can hide with `invisible`.

**Bridges' own users** (`*<net>/<owner>`, [§10.1](bridges.md#101-setting-up-a-bridge)) have presence too, seen only by their owner: `online` while the bridge is running, `offline` otherwise. Running means its feed is live (a WebSocket, or a long-poll in progress or ended less than a minute ago) or its component is connected ([§14.13](xmpp.md#1413-components-xep-0114-are-bridges)). The Bridge object's `connected` says the same.

**Bridged people** ([§10.3](bridges.md#103-bridged-users)) have presence when their bridge reports it (`PUT /bridge/users/{addr}/presence`): only the network's state, as the bridge last said, for at most 10 minutes without a repeat and only while the bridge runs.
- It goes only to the bridge's owner and the people on this server who share a portal with them, in the same `presence` events and snapshot, under their `<net>/<id>` address; never on to other servers.
- Many networks (and Matrix servers with presence off) report nothing: then apps show nothing, not offline.
- When two bridges report the same person, the most present state wins.

**People on other HFCP servers** have presence when their server reports it ([§12.10](federation.md#1210-presence-between-servers)): shown only to the people here it named who share an accepted conversation with them, in the same events and snapshot, under `user@domain`, for at most 10 minutes without a repeat. Unlisted, apps show nothing for them, not offline.

**No presence:** bots have none, nor do XMPP contacts elsewhere in HFCP apps (XMPP apps here see it, [§14.3](xmpp.md#143-addresses-roster-and-presence)). Apps show nothing for them, not offline.

#### Outside this server
A person's status also shows to people they talk to elsewhere, under rules the server applies afresh before anything is sent:
- **Over what.** Only a connection whose lock ([§5.4](../core/05-third-parties.md#54-third-parties)) is `platform` (yellow) or better, never `middleman` (amber) or `compromised` (red):
  - an HFCP server: paired, answering `presence` in `GET /fed/info`, and yellow or better;
  - an XMPP server ([§14.3](xmpp.md#143-addresses-roster-and-presence));
  - a bridge or gateway, by the lock a new portal of it starts with (`level`, [§10.1](bridges.md#101-setting-up-a-bridge)). It is told only its owner's status ([§10.3](bridges.md#103-bridged-users)), and only while it runs.
- **To whom.** Only people the person shares an accepted conversation with (neither side held, declined or gone) and whom their contact rules ([§6.10](reach.md#610-reach-contact-rules-and-requests)) let in; on XMPP, only direct contacts. The lock of that conversation (`security.level`) must be yellow or better too: a chat with an amber or red path never makes the status go anywhere. Someone in another chat that qualifies still sees it.
- **Networks that choose the audience themselves** (a bridge: Matrix shows presence to everyone in a shared room): one portal with an amber or red lock, or one whose servers aren't known yet, stops the status for the whole network.
- **What.** One word: `online`, `idle`, `dnd` or `offline`, combined over all devices. Never `mobile`, a time, a device, the chosen status or its expiry. Someone invisible and someone offline look the same, whatever is asked.
- **When it stops** (the lock worsens, the switch goes off, the chat ends, the contact is blocked, the bridge is paused): whoever was told a status is told `offline` once, then nothing. If the first `offline` can't be delivered the server retries it for a bounded time (for example one hour).
- **The switch** is per person, on by default. `GET /me/status-sharing` also lists where the status goes and why not.
- **Storage.** Nothing about it is stored except the switch. After a restart a server SHOULD first tell those who may still hold an old status `offline`, unless the person is back.

#### Endpoints
Schema: `schemas/presence.schema.json`.

| Method and path | Body | Result |
|---|---|---|
| `GET /presence` | | `{people: [{addr, state, mobile?}], me}`: everyone you may see who isn't offline (a person on this server who isn't listed is offline), and yourself |
| `GET /me/status` | | `me`: `{addr, state, mobile?, status, until}`, where `state` is what others see now and `until` is `null` without an expiry |
| `GET /me/status-sharing` | | `{enabled, connections: [{kind: "hfcp" \| "xmpp" \| "bridge", name, net?, level, shared, why?}]}`: the switch, and each server and bridge the person is connected to, with its lock, whether the status goes there now, and if not, why (a sentence for people) |
| `PUT /me/status-sharing` | `{enabled}` | the same |
| `PUT /me/status` | `{status, until?}` | `me`. `until` (RFC 3339) must be in the future and at most a year ahead (`bad_request`); it is ignored with `auto` |

Bots and bridges get `forbidden` from all of them.

#### WebSocket
On the HFCP WebSocket ([§8](../core/08-events.md#8-events-and-sync)):

**Client → server:** `{"op":"presence", "active"?: bool, "platform"?: "mobile" | "desktop" | "web", "status"?: …, "until"?: …}`.
- `active` says whether this device is in use.
- `status` and `until` set the chosen status as `PUT /me/status` does.
- Clients send only changes: the server allows 20 at once, then one every 3 seconds (`rate_limited` with `retry_after`).
- Other errors: `bad_request`, and `forbidden` for bots and bridges. The socket stays open.

**Watching.** A socket receives presence only after it has sent a `presence` op (any, even `{"op":"presence"}`), so apps that don't show presence cost nothing.
- It first gets `presence.snapshot`, whose `data` is what `GET /presence` returns, then `presence` events.
- A snapshot replaces everything the app knew.
- Apps send a presence op after every (re)connect, with their current `active` and `platform`.

**Events** are ephemeral ([§8](../core/08-events.md#8-events-and-sync)): no `seq`, never stored, `conv: null`. `{"type":"presence","data":{addr, state, mobile?}}` goes to everyone who may see the change; about yourself it adds `status` and `until`, and your own devices get it at once when you change your status.

**Cheap.**
- A change is sent only when what others see changes, after a short debounce (for example 1 second), and going offline waits a little longer (for example 8 seconds), so a reconnect shows nothing.
- Presence costs nothing per message.
- Nothing about it is in the event log, `seq`, history or the database, except the chosen status.
- Long-poll clients read `GET /presence` when they need it.

#### Do not disturb
When your `status` or `state` is `dnd`:
- The server still wakes your devices, but every push carries `"quiet": true` and goes with `Urgency: normal` ([§6.7](push.md#67-push-push-profile)). A quiet push makes the app sync; it shows no notification, plays no sound, and a call doesn't ring.
- Apps play no sounds and show no notifications. Incoming calls don't ring: they appear in the app, in the conversation, to join; missed calls appear as usual ([§6.9](calls.md#69-calls-calls-profile)).
- Unread counts don't change: mentions still count, silently.
- XMPP apps' own push ([§14.9](xmpp.md#149-push)) is unchanged.

#### XMPP
XMPP apps take part as devices and see the combined presence ([§14.3](xmpp.md#143-addresses-roster-and-presence)).
