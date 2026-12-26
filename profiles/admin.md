# Admin profile

Managing accounts and server settings over the API. The profile is optional. A server that has it lists `admin` in `profiles` in discovery ([§4](../core/04-discovery.md#4-discovery)).

### 6.8 Administration (Admin profile)
An account is an **admin** or not. Every endpoint here answers `forbidden` to non-admins.

**The first admin.** A server SHOULD NOT make the first account that signs up an admin when others can reach it (anyone could be first). For example, a server can make admins from its command line, and make the first sign-up an admin only on a loopback test setup.

#### Listing accounts
`GET /admin/users` → `[{id, addr, display_name, kind?, admin, disabled, reach, limits?, created_at, last_seen, devices}]`: this server's people and bots (`kind: "bot"`).
- Bridged people and bridges' own users are not accounts to manage here: an admin sees them with their bridges ([§10.1](bridges.md#101-setting-up-a-bridge), `GET /admin/bridges`).
- People on other servers aren't listed either.

#### Creating an account
`POST /admin/users` `{username, password, display_name?, admin?, reach?, limits?}` → `201`.
- It works when registration is closed.
- What is left out of `reach` ([§6.10](reach.md#610-reach-contact-rules-and-requests)) and `limits` ([§6.15](policy.md#615-account-limits-policy-profile)) comes from the server's `new_accounts`; an admin's account starts with `open` and no limits.

#### Changing an account
`PATCH /admin/users/{addr}` `{display_name?, admin?, disabled?, password?, reach?, limits?}`.
- **`limits`** replaces the account's limits as a whole ([§6.15](policy.md#615-account-limits-policy-profile)).
- **Disabling** revokes the account's tokens and push subscriptions.
- **The last admin.** A server MUST refuse to remove or disable its last admin (`forbidden`).
- **Lowering `reach`** makes the account leave every conversation now outside it, with `member.removed`; the answer lists them in `left: [{id, title}]`. Raising it changes nothing retroactively.
- **Only people have a reach** (`bad_request` for bots and bridged users). `admin`, `disabled` and `password` don't apply to bots either (`bad_request`): `PATCH /admin/bots/{addr}` manages those ([§11](bots.md#11-bots-bots-profile)).

#### Server settings
`GET /admin/settings` and `PATCH /admin/settings` `{registration: "open"|"closed", group_limit, call_recording: "anyone"|"starter"|"off", time_zone, new_accounts: {reach, limits}}`.

| Setting | Meaning |
|---|---|
| `registration` | Whether people can sign up themselves (`open`), or accounts are made by the admin (`closed`) ([§4](../core/04-discovery.md#4-discovery)) |
| `group_limit` | 2 to 500. Lowering it doesn't remove anyone |
| `call_recording` | Who may record a call ([§6.9](calls.md#69-calls-calls-profile)). On a call through a bridge ([§10.11](bridges.md#1011-calls-through-a-bridge)) the `starter` is the person here who is in it, also when the call came from outside |
| `time_zone` | The household's time zone (an IANA name), for quiet hours ([§6.13](policy.md#613-childrens-accounts-policy-profile)) |
| `new_accounts` | What accounts made from then on start with, by sign-up or by an admin (`{reach: "open", limits: {}}` at first). It changes no account that exists |

There is no setting that records calls by itself, and none that hides a recording from the people in it.
