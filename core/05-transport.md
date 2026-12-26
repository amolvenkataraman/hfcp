# Transport and authentication

This file covers how connections are encrypted, what web clients need, and how accounts, sign-in and tokens work. Third parties in the path ([§5.4](05-third-parties.md#54-third-parties)) have their own file.

## 5. Transport and authentication

### 5.1 Encryption
- A server MUST refuse any request whose connection from the client wasn't encrypted, with `transport.insecure`. Two setups count as encrypted:
  - **TLS at the server.** TLS 1.3, with hybrid post-quantum key exchange (X25519MLKEM768) preferred.
  - **TLS at a reverse proxy.** The proxy terminates TLS and forwards plain HTTP.
    - The server accepts plain HTTP only from configured proxy addresses, and only when the proxy reports the client's scheme as `https` (`X-Forwarded-Proto: https` or `Forwarded: proto=https`; every reported hop must be `https`).
    - Proxy headers from any other address are ignored.
    - The proxy-to-server hop SHOULD stay on the same machine or a private network.
- A server MAY do both at once: a reverse proxy for its public address, and its own TLS 1.3 listener for local ones ([§4.1](04-discovery.md#41-addresses-one-server-several-ways-to-reach-it)). On its own listener it ignores proxy headers.
- Servers send `Strict-Transport-Security` on encrypted responses, except on a `pinned` address ([§4.1](04-discovery.md#41-addresses-one-server-several-ways-to-reach-it)), where it could stop a browser's user from accepting the certificate.
- **Test mode:** a server MAY serve plain HTTP only when its operator explicitly starts it that way for testing, for example with a command-line flag rather than a lasting setting. It then announces `"insecure": true` in discovery.
- A health-check endpoint (for example `/healthz`) MAY be exempt; it reveals nothing.

### 5.2 Web clients and CORS
Web clients run on their own origins, so servers MUST support CORS on every endpoint:

- answer preflights;
- allow the `Authorization`, `Content-Type`, `X-Filename` and `HFCP-Act-As` headers;
- allow the methods `GET`, `POST`, `PUT`, `PATCH` and `DELETE`;
- accept cross-origin WebSocket upgrades.

Because authentication uses bearer tokens and never cookies, allowing any origin exposes no ambient credentials. A server MAY restrict the allowed origins to the web clients its operator chooses.

### 5.3 Accounts and tokens

#### Registering and signing in
- `POST /v1/auth/register` `{username, password, display_name?}` → `201` User. Usernames follow [§3.1](03-identifiers.md#31-usernames-and-the-server-domain) (lowercased); passwords are at least 8 characters. A taken username gives `conflict.username`. A server MAY disable registration (`forbidden`).
- `POST /v1/auth/login` `{username, password, device_name?, platform?, known_device?}` → `{token, device: {id, name}, user: User}`. Servers SHOULD rate-limit by client address (`rate_limited`).
- `POST /v1/auth/logout` revokes the current token and closes that device's connections. → `204`.
- A disabled account can't log in (`auth.disabled`), and disabling one revokes all its tokens.

#### Wrong passwords
- A server SHOULD make guessing slower after a few failures in a row, and MUST NOT let someone's guesses keep the account's owner out.
- For example, a server can count failures by where they come from (a client address, or a known device), and make only *unknown* places wait when several of them guess at one account. An address where the account was signed in recently, for example during the last 60 days, isn't unknown. Attempts count from the moment they arrive, not when they fail.
- **`known_device`** is the lowercase hex SHA-256 of a token this account got on this device before, also one that has ended. It shows that the person signed in here, so the attempt is counted for this device alone; that matters where a proxy or tunnel gives everyone the same address.
  - It isn't a credential: the password is still needed.
  - A client MAY keep it after signing out; servers ignore one they don't recognise.

#### Tokens
- Tokens are opaque bearer tokens: `Authorization: Bearer <token>`. Servers store only a hash.
- On a request that carries a token, `401` always means the token is missing, bad or revoked, so a client MAY sign out on it. Every other failure uses another status: a wrong current password on `POST /me/password` is `403` `auth.invalid` ("the current password is wrong").
- WebSocket clients send `{"op":"auth","token":…}` as the first frame (preferred), or pass `?token=`.
- **Revoked sessions.** When a device's token is revoked (logout, `DELETE /me/devices/{id}`, an admin disabling the account or setting a new password), the server closes that device's WebSocket with code `1008` and reason `session revoked`, and answers every later request with `401 auth.required`. There is no event for it. The client then wipes its local data and returns to sign-in.

#### Your account
- `PATCH /me` `{display_name?, avatar?, voicemail?}`; `GET /me` has `voicemail` too.
  - `avatar` is a file id you uploaded, or `null`.
  - `voicemail` says whether people here may leave you a message when you don't answer ([§6.9](../profiles/calls.md#69-calls-calls-profile)). It is `true` until you turn it off.
- `POST /me/password` `{old, new}` ends every other session of the account.
- `GET /me/devices` lists your devices `{id, name, created_at, last_seen, current, platform}`.
- `DELETE /me/devices/{id}` revokes one.
