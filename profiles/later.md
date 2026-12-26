# Later profiles

An outline of possible later profiles. It is not a definition to implement from.

## 13. Later profiles (outline only)
- **Call recording:** `call.recording` points to a stored file, and every participant sees a recording indicator.
- **Lines:** a `line` object (`{id, e164, backend: "relay" | "provider", status}`). SMS and MMS map to messages with `origin.net = "tel"`. Relayed calls use the Calls profile.
