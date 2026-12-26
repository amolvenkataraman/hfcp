# Design principles

This file lists the ten principles the rest of HFCP follows.

## 1. Design principles
1. **One server is the truth.** Clients are views. A client MAY drop its cache at any time and rebuild from the server.
2. **One transport:** HTTPS plus one WebSocket, JSON bodies, UTF-8.
3. **One sync primitive:** "give me everything after N". Clients, push and federation ([§12](../profiles/federation.md#12-federation-federation-profile)) all use it.
4. **The host orders.** The server hosting a conversation assigns each message's number `n` and receive time. Client clocks are hints.
5. **Servers and clients are separate.** A server is an API only. Clients, web ones included, are hosted anywhere and connect to any server, the way mail clients connect to mail servers.
6. **Encrypted or nothing.** A server refuses any connection that wasn't encrypted from the client, except in an explicit test mode.
7. **Local first.** A server needs no domain, and every conversation is local only until its owner opens it to federation. Federation is per conversation and one way.
8. **Small core, optional profiles.** A minimal implementation does Core only.
9. **Graceful degradation.** Every non-text message carries fallback text; unknown types are shown as that text.
10. **A secure channel, not a wiretap.** Security here is opinionated. One company seeing the metadata of who you talk to, when and how often is worse than plaintext messages on a server in your own home.
    - **Who is kept out.** Inside the protocol (a client and its own server, and HFCP servers federating with each other), no company that would gain that view or that control is ever in the path. That rules out vendor push services, public or hosted STUN/TURN and media servers, telemetry, hosted AI and big-tech services, and "phone home" of any kind. A client connects to its server, calls included, and to nothing else.
    - **What the operator chose is different.** Cloud hosting, a tunnel, a CDN or proxy in front of the server is a "pre-swallowed poison pill". It is controllable and replaceable, not a messaging company's terms of service, so it is allowed and shown to people as a warning ([§5.4](05-third-parties.md#54-third-parties)).
    - **Bridges** to other networks ([§10](../profiles/bridges.md#10-bridges-bridges-profile)) obviously reach outside parties; they are separate, optional and labelled as such.
    - Certificates from a public CA are fine.
