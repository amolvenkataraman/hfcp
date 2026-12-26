# Sealed transport through decrypting proxies

A draft design for a second encryption layer between an app and its own server, inside TLS, for servers behind a proxy that decrypts traffic. It is not part of v0.1, and nothing may rely on it.

## Appendix: Sealed transport through decrypting proxies (Draft, not implemented)
**Status: draft.** Nothing here is part of v0.1, and no client or server may rely on it yet.

### Why
A proxy that terminates TLS in front of the server (Cloudflare's proxy or Tunnel, ngrok HTTP) can read every message, so [§5.4](../core/05-third-parties.md#54-third-parties) shows it red. The sealed transport adds a second layer, from the app to its own server, inside TLS. The proxy then carries only ciphertext. It still sees metadata, so a sealed connection through it is amber, not green.

### What it protects, and what it can't
- **Protected:** message bodies and everything else in the API (requests, responses and events, including which endpoint is called), the password at sign-in, bearer tokens, and files.
- **Not protected:** IP addresses, when and how often a device connects, how long it stays connected, frame sizes (blunted by padding, not hidden), file sizes, the server's name, and the fact that HFCP is in use. The proxy can also block or delay traffic.
- **Calls.** Their signalling is part of the API (the WebSocket), so it would be sealed like everything else, which keeps a decrypting proxy from rewriting the DTLS fingerprints in the SDP. Media goes straight to the server's media ports, not through the proxy. Without the sealed transport, calls through a decrypting proxy stay red.
- **A web client loaded through the decrypting proxy gets no protection**, because the proxy serves its code. Only a native app, or a web client served from somewhere else, benefits.

### Keys
- **Identity.** The server's identity is its long-term Ed25519 key (the federation key, [§12.2](../profiles/federation.md#122-identity-and-pairing)), the same key that signs `GET /tls-binding` ([§5.4](../core/05-third-parties.md#54-third-parties)).
- **Sealing key.** The server holds a separate X25519 sealing key in a certificate `{key: "x25519:…", not_before, not_after, sig}`.
  - `sig` is the identity key's Ed25519 signature over `HFCP-SEAL-KEY-v1`, the key and the two times, one per line.
  - The server rotates the sealing key (for example monthly) and overlaps old and new keys by a day. Devices never re-pair for a rotation.
- **Pinning.** A device pins the identity key in one of three ways:
  1. **A QR code on the admin's screen** (and on each person's own account screen on a device already signed in): `hfcppair1:` plus base64url JSON `{url, key, name}`. This is preferred.
  2. **Comparing a fingerprint** that the app shows with the one on the admin screen. The format is the same as the federation fingerprint, groups of four hex digits.
  3. **First use.** If the first contact already went through the decrypting proxy, a first-use pin may be the proxy's own key. A first-use pin therefore never makes the lock amber. The lock says "Sealed, key not verified" and stays red.
- **Downgrade protection.** A device that holds a verified pin and has seen sealing offered keeps using it. If the offer later disappears from discovery, the lock goes red ("sealing refused") and does not fall back silently.

### Channel

#### Offer
Discovery adds `"sealed": {"url": "wss://…/v1/sealed", "suite": "Noise_NK_25519_AESGCM_SHA256", "cert": {…}}`. The proxy may rewrite this; the certificate is what the device trusts.

#### Handshake
The device opens a WebSocket to `url`, with no token and binary frames only. It runs Noise NK (Noise Protocol Framework, revision 34) against the certified sealing key.

- The prologue is `HFCP-SEALED-v1`, a newline, then the server's host name in lowercase.
- Frame 1 is `-> e, es`, with an empty payload or a routing hint only: it is replayable and not forward secret.
- Frame 2 is `<- e, ee`. Its payload carries the certificate's `not_after` and the server's limits.
- One round trip gives keys in each direction with forward secrecy. Only the holder of the sealing key can complete the handshake.

#### Transport
- Every later frame is one Noise transport message, at most 65,535 bytes.
- The plaintext is a 4-byte length, the content, and zero padding up to the next size bucket: 256 bytes, then powers of two.
- The content is JSON:
  - `{"id", "op": "http", "method", "path", "headers", "body"}` runs any existing API request and returns `{"id", "status", "headers", "body"}`. The device's bearer token travels here, never outside.
  - `{"op": "events", …}` carries the existing WebSocket protocol ([§8](../core/08-events.md#8-events-and-sync)) unchanged.
  - `{"op": "ping"}` is sent every 25 s. Proxies close idle WebSockets after about 100 s.
- A device that reconnects does a fresh handshake.

#### Files
- A request inside the channel (`{"op": "blob.put" | "blob.get", "file"?}`) returns a single-use ticket (32 random bytes) and a one-time 32-byte key.
- The device then sends `PUT` or `GET` to `/v1/sealed/blob/{ticket}` outside the channel. The body is the file sealed with STREAM: AES-256-GCM in 64 KiB segments, with nonce = 7 zero bytes, a 4-byte segment counter and a last-segment flag.
- Tickets expire after 5 minutes. Responses carry `Cache-Control: no-store`. The paths have no file extension, so CDNs don't cache them.
- The content address (the file's hash) never appears outside the channel, so the proxy can't match known files.
- The server decrypts on upload and stores the file content-addressed as today ([§6.6](../core/06-objects.md#66-file)).

#### Suite
- X25519, AES-GCM, SHA-256 and HKDF are available in WebCrypto in current browsers (X25519 from Chrome 133, Firefox 130 and Safari 17), and on the server side in, for example, Go's standard library. ChaCha20-Poly1305 is not in WebCrypto.
- Android has X25519 in the platform only from API 33. Because NK uses only ephemeral keys on the device, a small bundled X25519 serves older phones; a timing leak would expose a key used once.

### How the lock reports it (§5.4)
- **Amber "Through Cloudflare · messages sealed"** requires all of: the sealed channel is up, the sealing certificate is signed by a verified pin, and the app itself was not loaded through the decrypting proxy. The sheet says the provider can see who connects and when, not what's said.
- **Red "Not secure · Cloudflare"** applies in every other case. That includes sealed with a first-use key ("Sealed, key not verified"), and a web client served through the proxy ("Cloudflare serves this app's code").
- Sealing never makes a lock green, because the provider is still in the path.

### Server rules (proposed)
- When the server detects a decrypting proxy ([§5.4](../core/05-third-parties.md#54-third-parties)), it SHOULD refuse unsealed `POST /auth/login`, and MAY refuse all unsealed API requests except discovery, `GET /tls-binding`, `GET /blocked-hosts` and the sealed endpoints, with a new error `transport.unsealed`.
- An operator setting chooses whether sealing is off, offered or required.

### Alternatives considered
- **Oblivious HTTP (RFC 9458, HPKE):** per-request only, with no streaming and no forward secrecy. Chunked OHTTP is not an RFC yet and is still not full duplex.
- **OSCORE and EDHOC (RFC 8613, RFC 9528):** CoAP and CBOR/COSE, with no browser libraries.
- **MLS as a two-party channel:** only an individual draft, and heavy.
- **TLS or WireGuard inside the WebSocket:** large stacks in the browser.
- **Precedents for Noise inside TLS:** Signal's contact discovery (Noise NK over a WebSocket, inside TLS that its front end terminates) and WhatsApp's transport (Noise Pipes).
