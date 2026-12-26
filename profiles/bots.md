# Bots profile

Accounts driven by programs, with commands, buttons, private answers and webhooks. This profile is optional: a server that implements it lists `bots` in discovery's `profiles`, and says who may create bots in `bots.create` ([§4](../core/04-discovery.md#4-discovery)).

## 11. Bots (Bots profile)
A bot is an account driven by a program. Examples: a weather lookup, a shared grocery list, reminders, or announcements from home automation. Anyone on the server can make one, if the admin allows it. Bots can be added to conversations and can offer commands and buttons. They use the client API and event feed, so any language and any HTTP library will do.

### 11.1 Creating and managing bots

#### Creating a bot
`POST /bots` `{username, display_name, about?, public?, reads?, reaches?}` → `201` `{bot, token}`.
- The caller owns the bot. Only people on this server make bots (not bots, bridges or remote users).
- `username` follows [§3.1](../core/03-identifiers.md#31-usernames-and-the-server-domain) and shares the namespace of people: a taken name is `conflict.username`.
- Bot tokens start with `hfcp_bot_` and are shown once.
- A server MAY limit how many bots one person keeps (for example 25).

**Who can make bots** is discovery's `bots.create`, which is `everyone`, `admins` (the default: a bot's webhook is a public URL) or `off`. The admin sets it with `PATCH /admin/settings` `{bots}`. Existing bots keep working.

#### The Bot object
- A bot is a User with `kind: "bot"` and `bot: {owner, about, public, reads, reaches}` ([§6.1](../core/06-objects.md#61-user)).
- **A Bot object** (`GET /bots`, `GET /admin/bots`, and `bot` above) is the bot's User ([§6.1](../core/06-objects.md#61-user)) plus `{disabled, allow_refused, needs_approval, commands, created_at, deleted?}`. `needs_approval` is true while it reaches a refused host and no admin has set `allow_refused`.
- **`public`.** `false` (the default) means only the owner can add the bot to conversations or start a direct conversation with it. `true` means anyone on the server can.
- **`reads`** is described in [§11.2](#112-what-a-bot-reads).
- **`reaches`** lists hosts the bot sends what it reads to, such as a weather API, in the form of [§10.1](bridges.md#101-setting-up-a-bridge) (wildcards, names without a dot and addresses allowed). It is the owner's statement; the server can't check it, and apps say so. The server fills in each host's `category`, `action` and `level` from [§5.4](../core/05-third-parties.md#54-third-parties).
  - A bot that reaches a refused host (a hosted AI service, say) can't join conversations until an admin sets `allow_refused` (`bot.not_allowed`, naming the host).
  - If a bot already in conversations comes to reach a refused host without that approval, it leaves all of them, and the answer lists them in `left: [{id, title}]` (as when an account's reach is lowered, [§6.8](admin.md#68-administration-admin-profile)).
  - Its conversations are then red ([§11.8](#118-how-apps-show-bots)).

**Finding bots.** `GET /users` lists public bots and your own bots, never other people's private ones.

#### Managing a bot
Owner only; anyone else gets `not_found`.
- `GET /bots` lists your bots.
- `PATCH /bots/{addr}` `{display_name?, avatar?, about?, public?, reads?, reaches?}` → Bot. `avatar` is an image you or the bot uploaded, or `""` to remove it. A change to `display_name` or `reaches` recomputes its conversations' `security` and emits `conv.updated` where it changes.
- `POST /bots/{addr}/token` → `{bot, token}` issues a new token; the old one stops working at once, and its connections close.
- `DELETE /bots/{addr}` → `204` deletes the bot. It leaves every conversation (`member.removed`), its token, commands and webhooks go, and its messages stay under its name. Its username stays taken.

#### Admin oversight
`GET /admin/bots` lists every bot, deleted ones included. `PATCH /admin/bots/{addr}` `{disabled?, allow_refused?}` → Bot controls one:
- `disabled: true` stops its token (its connections close). Disabling the bot's owner does the same to all of their bots, for as long as the owner is disabled. It stays in its conversations, silent, and can't be added anywhere until it is `false` again.
- `allow_refused` approves a bot that reaches a refused host (see `reaches`, above). Setting it back to `false` makes such a bot leave every conversation.

### 11.2 What a bot reads
A bot sees only what it needs unless it declares more.

**`reads: "mentions"` (the default).** In a group, the bot receives only:
- messages that mention it (a `mention` span with its address);
- replies to its messages;
- its own messages;
- its interactions ([§11.5](#115-commands)–11.6);
- later edits and deletes of messages it received.

Whether a message reaches the bot is decided when it is sent: an edit that adds a mention later doesn't send it. Ephemeral messages ([§6.5](../core/06-objects.md#65-message)) reach it only when they mention it.

In a direct conversation with the bot, it receives every message.

**`reads: "all"`.** The bot receives every message and event a member would.

**Either way:**
- A bot receives conversation and membership events (`conv.created`, `conv.updated`, `member.added`, `member.removed`, `commands.updated`) and reactions to its own messages.
- A `mentions` bot in a group gets no other reactions, no read markers and no delivery reports.
- Typing indicators never reach a bot.
- Bots always see history as `joined` ([§6.4](../core/06-objects.md#64-membership-and-visibility)), whatever the conversation's setting. History, search, `last_message`, `GET /messages/{id}`, reacting and file access apply the same filter as the feed.
- A bot's `reads` can change only while it is in no group (`forbidden` otherwise), so people never find that a bot they added now reads more.

### 11.3 Joining conversations
- **Adding a bot to a group** takes a conversation owner, using `POST /conversations/{id}/members`, and the bot must be public or theirs (`bot.not_allowed` otherwise). Whoever creates a group is its owner, so the same applies to the members of `POST /conversations`. Any member can add a person, but only owners can add bots, because a bot can take what it reads elsewhere.
- A disabled bot, a deleted one, or one waiting for approval ([§11.1](#111-creating-and-managing-bots)) can't be added (`bot.not_allowed`).
- **External links ([§6.11](reach.md#611-external-links-serve-the-household)).** A bot that reaches no host is a household agent. One that declares `reaches` sends what it reads elsewhere, so it is an external link: it joins and acts only in conversations hosted here that a local person owns (unheld), and that follow [§6.11](reach.md#611-external-links-serve-the-household) (`bot.not_allowed` when adding it; elsewhere its requests answer `not_found` and its event feed leaves those conversations out).
- A bot's token is never a person's, even while the bot is being deleted.
- Apps MUST confirm before adding a bot that reads everything or reaches any host, and name those hosts. `member.added` carries the bot's `kind`, and `bot` with its `reads` and `reaches`.
- **Direct conversations.** A bot can open one only with its owner, or with someone it currently shares a conversation with (`bot.not_allowed` otherwise), and never with another bot.

**What a bot can do in a conversation:** read as [§11.2](#112-what-a-bot-reads), send, edit and delete its own messages, react, mark read, show typing, and leave (`DELETE /conversations/{id}/members/{its own address}`). It can't add or remove others, create groups, or change a conversation's settings (`forbidden`). In a direct conversation both members are owners, but a bot still deletes only its own messages.

**What bots can never do** (`forbidden`):
- join or start calls (not in v0.1);
- sign in with a password, sign out, or change account settings (`PATCH /me`, `/me/…`; `GET /me` works);
- use the Push or Admin endpoints, even when their owner is an admin;
- list people (`GET /users`), look addresses up (`GET /lookup`) or see requests ([§6.10](reach.md#610-reach-contact-rules-and-requests));
- make or manage bots, invoke commands or press buttons;
- act as anyone else.

### 11.4 Sending
- A bot sends with `POST /conversations/{id}/messages`, like anyone. Its messages may also carry `actions` ([§11.6](#116-buttons)).
- It can show typing (`op: "typing"` over the WebSocket).
- Servers SHOULD rate-limit bots in each conversation and answer `rate_limited` with `retry_after` and a `Retry-After` header ([§9](../core/09-errors.md#9-errors)). For example, a server allows bursts of 5 messages, then 1 a second, per bot and conversation, and counts sends, answers ([§11.7](#117-answering-an-interaction)) and webhook posts ([§11.9](#119-webhooks-for-simple-scripts)) alike.

### 11.5 Commands

#### Declaring commands
The bot or its owner sets its commands with `PUT /bots/{addr}/commands` `[{name, description, options: [{name, description, type, required?, choices?}]}]` (`schemas/bot-command.schema.json`) → the commands as stored. The list replaces the previous one.
- `name` is `[a-z0-9_-]{1,32}`, unique in the bot; option names likewise, unique in the command. Descriptions are 1–100 characters.
- A bot has at most 50 commands, each with at most 10 options.
- Option types: `text`, `integer`, `number`, `boolean` and `user` (an address in the conversation).
- `choices` limits a `text`, `integer` or `number` option to `[{label, value}]`, at most 25, each value of the option's type.
- Conversations that include the bot get `commands.updated` `{bot}`.

#### Listing commands
`GET /conversations/{id}/commands` → `[{bot, name, description, options}]` for every bot in the conversation that is enabled and approved. Apps offer them when someone types `/`.

#### Invoking a command
`POST /conversations/{id}/commands` `{txn, bot, name, options: {name: value}}` → `201` `{interaction: "i_…"}`.
- The invoker must be a member, and the bot a current member.
- `txn` works as for sends: a retry returns the same interaction (`200`), and reusing it for a different request is `conflict.txn`.
- The server checks the options against the declaration (`bad_request` if they don't fit):
  - every required option is present, and there are no unknown ones;
  - each value has its type (`text` at most 2,000 characters, `integer` a whole number);
  - choices are respected;
  - a `user` is a current member of the conversation.
- `user` values reach the bot as addresses in the conversation's form.
- Nothing appears in the conversation yet.

The bot receives `interaction.new`, delivered to it alone: `{id, kind: "command", conv, by, bot, command, options}` (`schemas/interaction.schema.json`).

**Interactions are short-lived.** The server keeps them a day at most (their options hold what people typed); after that the event carries only `{id, conv, expired: true}`.

### 11.6 Buttons
A bot's message may carry `actions`: up to 10 buttons, each `{id, label, style?}`. Anyone else sending `actions` gets `bad_request`, and so do ephemeral messages with them.
- `style` is `default`, `primary` or `danger`.
- `id` is `[A-Za-z0-9_-]{1,64}`, unique in the message; `label` is 1–80 characters.
- The message's text MUST make sense without the buttons, for apps that don't show them.
- Deleting the message removes its buttons with the rest of its content.

**Pressing a button.** `POST /messages/{id}/actions/{action}` → `201` `{interaction}`.
- The bot receives `interaction.new` with `kind: "action"`, plus `message` and `action`.
- Anyone who can see the message and is a current member can press its buttons, except bots (`forbidden`).
- An unknown button, or one the bot has since removed, is `not_found`; a message whose bot has left is `bad_request`.

### 11.7 Answering an interaction
The bot answers with `POST /interactions/{id}/respond`, using its token, within 15 minutes of the interaction (`schemas/interaction.schema.json`). Only that interaction's bot, while still in the conversation, can answer; anything else, and a late answer, is `not_found`. The body is one of:

- **`{type: "message", message: {type, body?, fallback?, files?, actions?}, txn?}`** posts a message from the bot → `201` Message.
  - It carries `interaction: {id, by, command?}`, so apps show "Alice used /weather" above it.
  - A bot may answer more than once. `txn` works as for sends; without one the server uses the interaction's id, so a retried answer returns the original (`200`) and a second, different answer needs its own `txn`.
- **The same with `private: true`** sends an ephemeral message ([§6.5](../core/06-objects.md#65-message)) to the invoker's connected devices only → `201` Message with `private: true` and `n: 0`. It is never stored, can't carry files or buttons, and apps label it "Only you can see this".
- **`{type: "update", message: {body?, actions?}}`** answers a button by editing the message the button was on, for example to show a poll's results or remove the buttons (`actions: []`) → `200` Message, with `msg.edited`. It answers only `action` interactions (`bad_request` for commands).
- **`{type: "ack"}`** says "working on it" → `204`. The invoker's devices receive the ephemeral `interaction.updated` `{id, state: "working"}`.

A private answer and an ack reach the invoker only while they are still a member of the conversation and not held there ([§6.10](reach.md#610-reach-contact-rules-and-requests)); otherwise a private answer is `not_found` and an ack reaches no one.

The invoker's app shows the interaction as pending. If neither a response nor an ack arrives within 10 seconds, it shows "<bot> didn't respond".

### 11.8 How apps show bots
- A bot badge on its name and avatar everywhere.
- A command menu on `/`, buttons under bot messages, the "used /command" line, and the pending and "didn't respond" states.
- A conversation with bots carries `bots`: `[{addr, name, owner, reads, reaches}]`, and the lock sheet lists them with their owner, what they read and what they reach.

**What a bot does to the lock ([§5.4](../core/05-third-parties.md#54-third-parties)):**
- A bot that reaches any host makes the conversation `platform`; one that reaches a warned host takes that host's level ([§5.4](../core/05-third-parties.md#54-third-parties)): `middleman` when the host only passes encrypted traffic through, `compromised` when it decrypts it.
- It makes the conversation `compromised` if any of those hosts is refused.
- A bot with no `reaches` (it runs at home and talks to nothing else) is listed as a party at level `local` and leaves the lock as it was.
- Bots appear in the conversation's `security.parties` with `kind: "bot"`.
- Bots are users of this server: they don't change a conversation's `tier` or narrow its `features`.

### 11.9 Webhooks for simple scripts
A script, a cron job or a home-automation system can post as a bot without staying connected.

**Creating one.** The owner or the bot: `POST /bots/{addr}/webhooks` `{conv}` → `201` `{id, conv, url, created_at}`.
- The bot must already be in the conversation (`bad_request` otherwise). A bot has at most 100 webhooks.
- The URL, `…/v1/hooks/{id}/{secret}`, holds a secret: anyone who has it can post. It is shown once; the server stores only a hash.

**Posting.** `POST` to the URL, with no token, with JSON `{text, spans?, files?, txn?}` or a `text/plain` body → `204`. The message comes from the bot.
- `files` are ones the bot uploaded; `txn` makes a retry safe.
- An unknown webhook, a wrong secret, or a bot that is disabled or no longer in the conversation all answer `not_found`.

**Managing.** `GET /bots/{addr}/webhooks` lists them (`{id, conv, created_at}`, without URLs) and `DELETE /bots/{addr}/webhooks/{id}` → `204` removes one. Removing the bot from the conversation deletes its webhooks there.

**No outgoing webhooks.** The server never calls a bot. Bots connect in and receive events like any client, so the server never opens a connection to a third party for them ([§5.4](../core/05-third-parties.md#54-third-parties)).

### 11.10 A whole bot
A complete weather bot in outline:
1. Make the bot: `POST /bots {"username":"weather","display_name":"Weather"}`. Keep the token.
2. Declare a command: `PUT /bots/weather/commands [{"name":"weather","description":"Forecast","options":[{"name":"city","description":"Which city","type":"text","required":true}]}]`.
3. Connect to `/ws`, send `{"op":"auth","token":"hfcp_bot_…"}`, then `{"op":"sync","after":N}`.
4. On each `interaction.new` event, look up the forecast and call `POST /interactions/{id}/respond {"type":"message","message":{"type":"msg.text","body":{"text":"Pune: 31°, clear"}}}`.

A weather service is a host the bot reaches, so its owner lists it in `reaches` and the conversation shows it. A bot that keeps a shared list at home reaches nothing.
