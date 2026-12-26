# Policy profile: children's accounts and account limits

Rules that guardians set for a child's account ([§6.13](#613-childrens-accounts-policy-profile)), and limits an admin sets on any account ([§6.15](#615-account-limits-policy-profile)). The profile is optional, and also covers reach and requests ([§6.10](reach.md#610-reach-contact-rules-and-requests)). A server lists the profiles it implements in discovery ([§4](../core/04-discovery.md#4-discovery)).

### 6.13 Children's accounts (Policy profile)
An admin can mark an account as a child's and name its **guardians**, one to six people on this server. They decide who from outside the child may talk to, and when it is quiet. The child reads the same rules. All of it is enforced by the server at the same places as reach ([§6.10](reach.md#610-reach-contact-rules-and-requests)), so it holds for HFCP, other servers, XMPP and bridges alike, whatever app the child uses.

**Who, not what.** This section restricts an account; it never logs or reports what the child does.
- It gives nobody the text of a message, and tells the guardians no times and no counts: approvals name the person, the network and a group's title, never what was written, how much or when.
- The log below holds changes to the settings only.
- A server's admin can read everything on it, as for every account; apps MUST NOT tell a child otherwise.

#### Stages
The stage sets the defaults, and a guardian can change each one:

| `stage` | Someone new from outside (`new_people`) | `group_people` | `paired` | `links` | `calls` | `files` | Quiet hours |
|---|---|---|---|---|---|---|---|
| `family` | nobody: refused, and nobody is asked | no | no | no | `close` | `close` | 20:00 to 07:00 |
| `approved` | the guardians are asked (`guardians`) | no | no | no | `everyone` | `everyone` | 21:00 to 07:00 |
| `groups` | the guardians are asked | yes | no | no | `everyone` | `everyone` | 22:00 to 07:00 |
| `near_adult` | the child decides (`child`), by their own contact rules ([§6.10](reach.md#610-reach-contact-rules-and-requests)) | yes | yes | yes | `everyone` | `everyone` | none |

- `group_people`: people in a group the guardians approved may write to the child, and new people may join those groups.
- `paired`: people on paired servers ([§12.2](federation.md#122-identity-and-pairing)) need no approval.
- `links`: the child may make bots ([§11](bots.md#11-bots-bots-profile)) and bridges ([§10.1](bridges.md#101-setting-up-a-bridge)).

Choosing a stage sets the rules to its defaults; quiet hours change with it only while they are still the old stage's.

**While it is a child's account:**
- This policy takes the place of the account's `reach`, which can't be set, and the account can't be an admin or a guardian.
- People on this server are the household and always allowed. For that reason a server with a child's account takes no self-registration: `registration` in discovery is `closed`, whatever the setting.
- When it ends, the account gets the reach it had before.

#### Someone new
**Who counts as new:** people on other servers and networks; a bot that reaches other hosts ([§11.1](bots.md#111-creating-and-managing-bots)) or that a child runs. A grown-up household member's bot that reaches no host is that person's. The same address on HFCP and XMPP is one person to the policy.

**Someone new contacting the child** is held like a request ([§6.10](reach.md#610-reach-contact-rules-and-requests)), but for the guardians: it isn't in the child's `GET /requests`, the child can't accept it, and learns only that someone waits (`waiting`). The sender learns nothing either. This applies to a direct chat, to being added to a group elsewhere, and to a bridge's portal, invited or not ([§10.4](bridges.md#104-portals-conversations-that-mirror-a-remote-chat)).

**The child contacting someone new**, or anyone adding someone new to a conversation with the child (or the child to a conversation with someone new), gets `approval.needed` (403), and the guardians are asked.
- The child's server contacts no other server or bridge about the address first; `GET /lookup` answers with one option, not available, with that code.
- Someone on another server learns no more than reach would tell them ([§6.10](reach.md#610-reach-contact-rules-and-requests)).

**Someone new joining a conversation hosted elsewhere**, which this server can't prevent, hides the conversation from the child (as when removed, `member.removed`) until the guardians answer or the person is gone. Calls through a shared phone line ([§10.11](bridges.md#1011-calls-through-a-bridge)), transfers included, are held to the same rule.

#### Approvals
`GET /approvals` → `[{child: {addr, display_name}, kind, conv?, title?, people: [{addr, display_name, network, trust}], asked_by?}]`, newest first, for the guardians, and for the admins when a child has no guardian left.

| `kind` | What is asked |
|---|---|
| `person` | A person |
| `group` | A group |
| `paused` | Someone joined |
| `trusted` | The child asks for a trusted adult |

`POST /approvals` `{child, conv | addr, kind?, decision: "approve" | "later" | "block"}` → `204`.
- Approving a group approves the people in it.
- `later` refuses for now: the child may ask again a day later, a stranger can't.
- Answering twice changes nothing.
- At most 50 questions a child wait at once.

**Changing the rules** takes effect at once in the conversations the child already has: one with someone no longer allowed is hidden, and asked about, or left when they are blocked.

#### Calls
`calls` says who the child may have calls with, on every network; messages are untouched.

| `calls` | Who |
|---|---|
| `everyone` | Whoever they may write to |
| `close` | People on this server and people marked `always` |
| `off` | Nobody |

Guardians and the trusted adult can always call the child and be called, whichever is set.
- **With several people.** In a conversation with several people, a call is for the child when a guardian or the trusted adult started it, or when everyone else in the conversation is allowed. Otherwise the child can't start or join it (`calls.not_allowed`, 403), and it doesn't ring and isn't pushed or shown to their devices; the others' phones ring as usual.
- **Calling the child alone** answers `calls.not_allowed`. Someone on another server reads only that they can't take calls right now, for quiet hours too.
- **On the child's own phone line** ([§10.11](bridges.md#1011-calls-through-a-bridge)) such a call is logged as missed and voicemail can take it; a call can't be passed to the child either.
- **XMPP apps** can call each other directly in a room on another server, where this server isn't in the call. Unless `calls` is `everyone`, it doesn't pass the child's part of that on.
- A call already going on goes on when the setting changes.

#### Attachments
`files` takes the same three values, for photos, voice messages and files alike; text is untouched. The child can't send one to a conversation that a call would not be allowed in (`files.not_allowed`, 403).
- One from someone outside the setting arrives as part of its message with `blocked: true` and without `url` ([§6.6](../core/06-objects.md#66-file)), and its download answers `not_found`. Apps SHOULD show that there is one and that it is blocked.
- What guardians and the trusted adult send always opens.
- Changing the setting back opens them again.
- Voicemails and recordings of the child's own calls belong to the call, not to this setting.

#### Quiet hours
Quiet hours are in the household's time zone (`time_zone` in `GET /admin/settings`, an IANA name), with other times for Friday and Saturday nights if wanted.

During them:
- The child's account can't send, edit, react, press a bot's buttons or start or join a call (`quiet.hours`, 403), and nothing rings or is pushed to its devices, whatever app or server is used.
- Messages to the child are stored and there to read; deleting stays possible.
- Calling the child alone answers `quiet.hours` (`calls.not_allowed` to someone on another server); in a group the others ring and the child isn't told.
- A call already going on goes on.

What they don't stop, and exceptions:
- **Never stopped:** guardians, the trusted adult and people marked `always`, both ways, and conversations in which everyone else is one of these.
- A guardian can lift them until the end of the night (`stay_up`).
- **Emergencies:** no HFCP server calls emergency numbers ([§10.11](bridges.md#1011-calls-through-a-bridge)). Apps SHOULD say so where they show quiet hours.
- A message the child writes in another network's own app, relayed by a bridge, was sent already and isn't stopped.

#### The trusted adult
Guardians can name up to two people as `trusted`: a grandparent, an aunt, a teacher. From then on nothing else silences them, so that it can't happen by accident or quietly: quiet hours, stages, `PUT` and `DELETE …/people`, an answer to an approval, and ending the child's account and starting it again leave them as they are (`forbidden` where a request asks for it).
- **Removing one** is an act of its own: a guardian or an admin sends `DELETE /children/{addr}/trusted`, and it works at once. Someone from outside is blocked, and a call with them ends for the child; someone on this server is an ordinary member of the household again.
- **The child is always told** who did it and when: `child.updated`, an entry in the log that later changes don't push out, and `trust_removed` in `GET /me/child` until there is a new trusted adult. Apps MUST show it without the child having to look for it.
- **The child** can also remove them (`DELETE /me/child/trusted`), after which they are an ordinary approved person, and can ask for someone (`POST /me/child/trusted`): the guardians get an approval of kind `trusted`, answered with `kind: "trusted"` and `approve` or `later`. Someone blocked can't be asked for.
- Their messages are not secret from the server's admin. An admin who unpairs or blocks a whole server, or disables an account, still cuts them off.

#### No secrets
`GET /me/child` gives the child the stage, the rules, quiet hours, the guardians, who is approved, the answers to their own questions, and a log of who changed what and when. Blocks of strangers the child never heard of appear in it without a name.

#### Endpoints
For people only (never bots or bridges). Someone who isn't a guardian or an admin gets `not_found`.

- `GET /children` → `[Child]`: the viewer's children; an admin gets all, with `mine` saying which are theirs.
- `PUT /children/{addr}` `{stage, guardians: [addr], time_zone?}`, admins only: marks the account, or changes its stage and guardians. `time_zone` is kept when the server has none yet.
- `PATCH /children/{addr}` `{stage?, new_people?, group_people?, paired?, links?, calls?, files?, quiet?, stay_up?, time_zone?}` and `DELETE /children/{addr}`, guardians and admins.
- `PUT /children/{addr}/people` `{addr, state, always?, trusted?}` and `DELETE` with `{addr}` (they are new again).
- `DELETE /children/{addr}/trusted` `{addr}`, guardians and admins: removes a trusted adult.
- `GET /me/child`; `POST` and `DELETE /me/child/trusted` `{addr}`; `GET /me` has `child: true`.

**Child object:** `{addr, display_name, avatar_url?, stage, rules: {new_people, group_people, paired, links, calls, files}, quiet: {hours: {from, to, weekend?: {from, to}} | null, time_zone, now, until?, off_until?}, guardians: [{addr, display_name}], mine, people: [{addr, display_name, network, state, always?, trusted?, asked_by?, decided_by?, at?}], groups: [{conv, title, state}], waiting, trust_asks?: [{addr, display_name, network, state}], trust_removed?: {addr, display_name, by, at}, log: [{at, by, what, data}]}`. A person's `state` is `asked`, `approved`, `later` or `blocked`.

### 6.15 Account limits (Policy profile)
An admin can take things away from any account, a grown-up's too. It is for people who aren't family: a friend's account sends from this server's address and name, and both suffer when it is used for spam. With reach ([§6.10](reach.md#610-reach-contact-rules-and-requests)) an admin says who the account can talk to; with `limits` what it may do. The server enforces them for every app and network.

`limits` is an object on the account ([§6.8](admin.md#68-administration-admin-profile)). A key that is missing limits nothing:

| Key | Values | Meaning |
|---|---|---|
| `calls` | `home`, `off` | Calls only in conversations where everyone is on this server, or none |
| `files` | `home`, `off` | Attachments the same way, sent and opened |
| `links` | `off` | No bots ([§11](bots.md#11-bots-bots-profile)) or bridges ([§10.1](bridges.md#101-setting-up-a-bridge)) of their own; the ones they have stop working until the limit is gone |
| `new_per_day` | 0 to 100000 | People outside this server they may write to first, or bring into a group, in 24 hours. 0: they can only answer |
| `per_hour` | 0 to 100000 | New messages in an hour to conversations that leave this server: someone elsewhere is in it, or it is hosted elsewhere or a bridge's. 0: none |

`everyone` for `calls` and `files`, and `on` for `links`, are accepted and mean no limit.

- **Refusals** are `account.limited` (403) with a sentence for the person; past `per_hour` it is `rate_limited` (429) with `Retry-After`. An app shows the server's sentence. A message sent later ([§7.1](../core/07-endpoints.md#71-send-later)) is counted when it goes out, not when it is written.
- **New** means: no direct conversation with them, and not counted before. Someone who wrote first isn't new once their request is accepted. The server counts before it asks another server or a bridge about the address, so probing addresses costs the same as writing.
- **Calls** that a limit stops can't be started or joined (`account.limited`). They don't ring the account's devices, and aren't pushed or shown to them; the others in a group ring as usual. Calling the account alone answers `calls.not_allowed`; someone on another server reads only that they can't take calls right now. A call already going on goes on.
- **Attachments** a limit stops arrive as `blocked` ([§6.6](../core/06-objects.md#66-file), [§6.13](#613-childrens-accounts-policy-profile)).
- **Bots and children.** A bot's messages count as its owner's. A child's rules ([§6.13](#613-childrens-accounts-policy-profile)) come on top of limits: both must allow it. Limits don't bend for guardians.
- **They are visible to the person:** `GET /me` has `reach`, and `limits` when there are any, and apps SHOULD show them. Like children's rules they restrict and never report: a server MUST NOT offer an admin a count or a list of what a limited account did because of this section.
- **Changes** take effect at once and nothing is removed: messages, chats and files stay. Lowering reach is different ([§6.10](reach.md#610-reach-contact-rules-and-requests)).
