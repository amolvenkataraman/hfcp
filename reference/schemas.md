# JSON Schemas

JSON Schema definitions of the objects in this specification. Licence: MIT (see [LICENSE-MIT](../LICENSE-MIT.md)).

- [`body.schema.json`](#bodyschemajson)
- [`bot-command.schema.json`](#bot-commandschemajson)
- [`bridge-open.schema.json`](#bridge-openschemajson)
- [`bridge.schema.json`](#bridgeschemajson)
- [`call-media.schema.json`](#call-mediaschemajson)
- [`call-signal.schema.json`](#call-signalschemajson)
- [`call.schema.json`](#callschemajson)
- [`conversation.schema.json`](#conversationschemajson)
- [`event.schema.json`](#eventschemajson)
- [`file.schema.json`](#fileschemajson)
- [`interaction.schema.json`](#interactionschemajson)
- [`message.schema.json`](#messageschemajson)
- [`presence.schema.json`](#presenceschemajson)
- [`user.schema.json`](#userschemajson)

## body.schema.json

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://hfcp.example/schemas/0.1/body.json",
  "title": "HFCP message body",
  "description": "SPDX-License-Identifier: MIT. Offsets count Unicode code points; e is exclusive. No HTML.",
  "type": "object",
  "required": ["text"],
  "properties": {
    "text": { "type": "string", "maxLength": 16000 },
    "spans": {
      "type": "array",
      "maxItems": 500,
      "items": {
        "type": "object",
        "required": ["t", "s", "e"],
        "properties": {
          "t": { "enum": ["bold", "italic", "code", "link", "mention"] },
          "s": { "type": "integer", "minimum": 0 },
          "e": { "type": "integer", "minimum": 0 },
          "href": { "type": "string", "format": "uri" },
          "addr": { "type": "string" }
        },
        "allOf": [
          { "if": { "properties": { "t": { "const": "link" } } }, "then": { "required": ["href"] } },
          { "if": { "properties": { "t": { "const": "mention" } } }, "then": { "required": ["addr"] } }
        ],
        "additionalProperties": false
      }
    }
  },
  "additionalProperties": false
}
```

## bot-command.schema.json

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://hfcp.example/schemas/0.1/bot-command",
  "title": "HFCP bot command",
  "description": "SPDX-License-Identifier: MIT. Spec §11.5. PUT /bots/{addr}/commands takes an array of at most 50 of these.",
  "type": "object",
  "required": [
    "name",
    "description"
  ],
  "properties": {
    "name": {
      "type": "string",
      "pattern": "^[a-z0-9_-]{1,32}$"
    },
    "description": {
      "type": "string",
      "maxLength": 100
    },
    "options": {
      "type": "array",
      "maxItems": 10,
      "items": {
        "type": "object",
        "required": [
          "name",
          "description",
          "type"
        ],
        "properties": {
          "name": {
            "type": "string",
            "pattern": "^[a-z0-9_-]{1,32}$"
          },
          "description": {
            "type": "string",
            "maxLength": 100
          },
          "type": {
            "enum": [
              "text",
              "integer",
              "number",
              "boolean",
              "user"
            ]
          },
          "required": {
            "type": "boolean"
          },
          "choices": {
            "type": "array",
            "maxItems": 25,
            "items": {
              "type": "object",
              "required": [
                "label",
                "value"
              ],
              "properties": {
                "label": {
                  "type": "string"
                },
                "value": {
                  "type": [
                    "string",
                    "number",
                    "boolean"
                  ]
                }
              },
              "additionalProperties": false
            }
          }
        },
        "additionalProperties": false
      }
    }
  },
  "additionalProperties": false
}
```

## bridge-open.schema.json

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://hfcp.example/schemas/0.1/bridge-open",
  "title": "HFCP bridge.open and its answer",
  "description": "SPDX-License-Identifier: MIT. Spec §10.5: starting a chat with <net>/<text>. request is the data of the bridge.open event (user-scoped to the bridge); answer is the body of POST /bridge/opens/{id}; the portal the bridge creates for it names the request with \"open\" in POST /bridge/conversations.",
  "$defs": {
    "request": {
      "type": "object",
      "required": [
        "id",
        "target",
        "addr",
        "by",
        "expires_at"
      ],
      "properties": {
        "id": {
          "type": "string",
          "pattern": "^o_[0-9a-f]{32}$"
        },
        "target": {
          "type": "string",
          "minLength": 1,
          "maxLength": 200,
          "description": "The text after the first /, exactly as typed: opaque to the server"
        },
        "addr": {
          "type": "string",
          "description": "<net>/<target>, as typed"
        },
        "by": {
          "type": "string",
          "description": "The owner, who asked"
        },
        "expires_at": {
          "type": "string",
          "format": "date-time",
          "description": "After this the person already had an answer (bridge.offline): skip it"
        },
        "shared": {
          "type": "boolean",
          "description": "Asked for someone allowed on one of the bridge's lines: answer with addr (§10.11)"
        }
      },
      "additionalProperties": false
    },
    "answer": {
      "oneOf": [
        {
          "type": "object",
          "required": [
            "conv"
          ],
          "properties": {
            "conv": {
              "type": "string",
              "pattern": "^c_[0-9a-f]{32}$",
              "description": "A portal of this bridge with its owner a current, unheld member"
            }
          },
          "additionalProperties": false
        },
        {
          "type": "object",
          "required": [
            "addr"
          ],
          "properties": {
            "addr": {
              "type": "string",
              "description": "Only for a shared request: the bridged person (PUT /bridge/users first)"
            }
          },
          "additionalProperties": false
        },
        {
          "type": "object",
          "required": [
            "error"
          ],
          "properties": {
            "error": {
              "type": "object",
              "required": [
                "code",
                "message"
              ],
              "properties": {
                "code": {
                  "enum": [
                    "bridge.not_found",
                    "bridge.not_allowed",
                    "bridge.unreachable",
                    "reach.denied",
                    "bad_request"
                  ]
                },
                "message": {
                  "type": "string",
                  "maxLength": 500,
                  "description": "Shown to the person: a full sentence"
                }
              },
              "additionalProperties": false
            }
          },
          "additionalProperties": false
        }
      ]
    },
    "target": {
      "type": "object",
      "required": [
        "target"
      ],
      "properties": {
        "target": {
          "type": "string",
          "pattern": "^[A-Za-z0-9-]{1,32}/.{1,200}$",
          "description": "POST /conversations from a person: open a bridged chat"
        }
      },
      "additionalProperties": false
    }
  }
}
```

## bridge.schema.json

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://hfcp.example/schemas/0.1/bridge",
  "title": "HFCP Bridge",
  "description": "SPDX-License-Identifier: MIT. Spec §10.1: a bridge belongs to one owner.",
  "type": "object",
  "required": [
    "id",
    "net",
    "name",
    "owner",
    "user",
    "federated",
    "reaches",
    "level",
    "relays_household",
    "needs_approval"
  ],
  "properties": {
    "id": {
      "type": "string",
      "pattern": "^b_[0-9a-f]{32}$"
    },
    "net": {
      "type": "string",
      "pattern": "^[a-z0-9-]{1,32}$"
    },
    "name": {
      "type": "string"
    },
    "owner": {
      "type": [
        "string",
        "null"
      ],
      "description": "The owner's username: the one person the bridge works for. null only for a bridge the migration left without one (§10.9), which is paused"
    },
    "about": {
      "type": [
        "string",
        "null"
      ]
    },
    "user": {
      "type": "string",
      "pattern": "^\\*[a-z0-9-]{1,32}/[^\\s/@*]{1,100}$",
      "description": "The bridge's own user, *<net>/<owner> (§3.1); *<net>/!<id> without an owner or once deleted"
    },
    "federated": {
      "type": "boolean"
    },
    "reaches": {
      "type": "array",
      "items": {
        "type": "object",
        "required": [
          "host"
        ],
        "properties": {
          "host": {
            "type": "string"
          },
          "category": {
            "type": [
              "string",
              "null"
            ]
          },
          "action": {
            "enum": [
              "refuse",
              "warn",
              null
            ]
          },
          "level": {
            "enum": [
              "middleman",
              "compromised",
              null
            ],
            "description": "The lock a listed host sets (§5.4); null when unlisted"
          }
        },
        "additionalProperties": false
      }
    },
    "servers": {
      "type": "array",
      "items": {
        "type": "string"
      },
      "description": "Per portal only (§10.4, §10.7)"
    },
    "encrypted": {
      "type": "boolean",
      "description": "Per portal only: whether the remote chat is end-to-end encrypted, as the bridge reported (§10.4, §10.7)"
    },
    "disabled": {
      "type": "boolean"
    },
    "created_at": {
      "type": "string",
      "format": "date-time"
    },
    "features": {
      "type": "array",
      "items": {
        "type": "string"
      },
      "uniqueItems": true,
      "description": "What the bridge carries (§2.1, §10.1); narrows its conversations' features"
    },
    "deleted": {
      "type": "boolean",
      "description": "Admin lists only: a deleted bridge"
    },
    "device": {
      "type": "string",
      "pattern": "^d_[0-9a-f]{32}$",
      "description": "Only in GET and PATCH /bridge: the device the bridge's token signs in as, in from.device of its sends (§10.2)"
    },
    "builtin": {
      "type": "object",
      "description": "Only for a built-in bridge (§10.10): its account and state",
      "required": ["module", "account", "server", "device", "state", "verified"],
      "properties": {
        "module": {"type": "string", "description": "The built-in module, such as matrix"},
        "account": {"type": ["string", "null"], "description": "The account on the network, such as @alice:example.org"},
        "server": {"type": ["string", "null"], "description": "The client API URL the account uses"},
        "device": {"type": ["string", "null"], "description": "The bridge's device on the network; null when logged out"},
        "state": {"enum": ["off", "paused", "pending", "logged_out", "starting", "running", "error"]},
        "note": {"type": "string", "description": "Why, in a sentence, when it isn't running"},
        "verified": {"type": "boolean", "description": "The device is verified with the account's other devices"}
      },
      "additionalProperties": false
    },
    "transport": {
      "enum": [
        "http",
        "xmpp-component"
      ],
      "description": "How the bridge connects (§10.1): the client API, or as an XMPP component (§14.13)"
    },
    "component": {
      "type": "object",
      "required": [
        "domain",
        "connected"
      ],
      "properties": {
        "domain": {
          "type": "string",
          "description": "The component's domain, a subdomain of the XMPP domain"
        },
        "connected": {
          "type": "boolean",
          "description": "Whether a gateway is connected now"
        }
      },
      "additionalProperties": false,
      "description": "Only for transport xmpp-component (§14.13)"
    },
    "connected": {
      "type": "boolean",
      "description": "Whether the bridge is running: its feed (a long-poll or WebSocket) or its component connection is live now (§6.12, the presence of its own user). Bridges are visible to their owner and admins only"
    },
    "level": {
      "enum": [
        "local",
        "secure",
        "platform",
        "middleman",
        "compromised"
      ],
      "description": "The lock (§5.4) a new portal on it starts with, before it reports a chat's servers and encryption; the same as lookup's bridge.level (§10.5)"
    },
    "relays_household": {
      "type": "boolean",
      "description": "The bridge carries other household members' messages in its portals, labelled with their names, so they may join them (§10.6). The bridge declares it (PATCH /bridge)"
    },
    "allow_refused": {
      "type": "boolean",
      "description": "An admin approved the refused hosts it reaches (§10.1)"
    },
    "allow_calls": {
      "type": "boolean",
      "description": "An admin approved it for calls (§10.11)"
    },
    "lines": {
      "type": "array",
      "description": "The lines it calls from, and who else may (§10.11)",
      "items": {
        "type": "object",
        "required": ["id", "label", "people"],
        "properties": {
          "id": {"type": "string", "pattern": "^[a-z0-9+_-]{1,64}$"},
          "label": {"type": "string", "maxLength": 100},
          "people": {
            "type": "array",
            "items": {
              "type": "object",
              "required": ["addr", "minutes_per_day", "since"],
              "properties": {
                "addr": {"type": "string"},
                "minutes_per_day": {"type": ["integer", "null"], "minimum": 1, "maximum": 1440},
                "since": {"type": "string", "format": "date-time"}
              },
              "additionalProperties": false
            }
          }
        },
        "additionalProperties": false
      }
    },
    "needs_approval": {
      "type": "boolean",
      "description": "It reaches a refused host and no admin approved it: its token gets bridge.pending (§10.1)"
    },
    "note": {
      "type": "string",
      "description": "Why an admin must act on it (the migration's notes, §10.9)"
    }
  },
  "additionalProperties": false
}
```

## call-media.schema.json

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://hfcp.example/schemas/0.1/call-media.json",
  "title": "HFCP call media",
  "description": "SPDX-License-Identifier: MIT. The media object of POST /conversations/{id}/call and POST /calls/{id}/join (spec §6.9, Calls profile v2): media goes through the HFCP server itself, negotiated on the HFCP WebSocket (call-signal.schema.json), with no ICE servers.",
  "type": "object",
  "required": ["v", "ice_servers"],
  "properties": {
    "v": { "const": 2, "description": "Calls profile version." },
    "ice_servers": {
      "type": "array",
      "maxItems": 0,
      "description": "Always empty: no STUN or TURN. Clients MUST pass an empty ICE server list."
    }
  },
  "additionalProperties": false
}
```

## call-signal.schema.json

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://hfcp.example/schemas/0.1/call-signal.json",
  "title": "HFCP call signalling frame",
  "description": "SPDX-License-Identifier: MIT. A call.* frame on the HFCP WebSocket (spec §6.9, Calls profile v2): client ops call.join, call.answer, call.candidate, call.mute, call.leave, call.dtmf (also server → bridge), call.recording_ok; server frames call.offer, call.roster, call.speakers, call.quality, call.small, call.recording, call.closed. Errors use the WebSocket's error frame with call and sid added.",
  "type": "object",
  "required": ["op", "call", "sid"],
  "properties": {
    "op": {
      "enum": ["call.join", "call.answer", "call.candidate", "call.mute", "call.leave", "call.dtmf", "call.recording_ok",
               "call.offer", "call.roster", "call.speakers", "call.quality", "call.small", "call.recording", "call.closed"]
    },
    "call": { "type": "string", "pattern": "^k_[0-9a-f]{32}$" },
    "sid": { "type": "string", "pattern": "^[A-Za-z0-9_-]{8,64}$", "description": "The device's media session, chosen by the device." },
    "sdp": { "type": "string", "maxLength": 65536 },
    "candidate": {
      "type": "object",
      "required": ["candidate"],
      "properties": {
        "candidate": { "type": "string", "maxLength": 512 },
        "sdpMid": { "type": ["string", "null"] },
        "sdpMLineIndex": { "type": ["integer", "null"], "minimum": 0 }
      }
    },
    "codec": { "enum": ["opus", "G722", "PCMU", "PCMA"], "description": "In a bridge's call.join only: the call's audio codec (§10.11)." },
    "digits": { "type": "string", "pattern": "^[0-9*#A-D]{1,32}$" },
    "audio": { "type": "boolean" },
    "video": { "type": "boolean" },
    "screen": { "type": "boolean" },
    "tracks": {
      "type": "object",
      "description": "This session's mids → whose track they carry now.",
      "additionalProperties": { "$ref": "#/$defs/track" }
    },
    "people": { "type": "array", "description": "In call.roster: persons. In call.quality: levels." },
    "small": { "type": ["boolean", "string", "array"], "items": { "type": "string" }, "description": "In call.join: this device can send a small copy of its camera. In call.offer: the mid for it. In call.quality: the mids that carry one." },
    "kbps": { "type": "integer", "minimum": 0, "description": "In call.small: at most this much; 0 stops it." },
    "paused": { "type": "array", "items": { "type": "string" }, "description": "In call.quality: mids whose picture this device's connection has no room for." },
    "you": {
      "type": "object",
      "required": ["level", "loss_in", "loss_out", "rtt_ms"],
      "properties": {
        "level": { "$ref": "#/$defs/level" },
        "loss_in": { "type": "number", "minimum": 0, "maximum": 1 },
        "loss_out": { "type": "number", "minimum": 0, "maximum": 1 },
        "rtt_ms": { "type": "integer", "minimum": 0 },
        "kbps": { "type": "integer", "minimum": 0 }
      }
    },
    "speakers": { "type": "array", "items": { "type": "string" }, "description": "Device ids, loudest first." },
    "notices": { "type": "array", "items": { "type": "string" }, "description": "In call.join: what this device tells its person about. Known: recording." },
    "id": { "type": "string", "pattern": "^r_[0-9a-f]{32}$", "description": "A recording of this call." },
    "state": { "enum": ["on", "off"] },
    "by": { "type": "string", "description": "Who started the recording, by address." },
    "since": { "type": "string", "format": "date-time" },
    "who": { "type": "string", "description": "Who stopped the recording, or whose device ended it, by address." },
    "tone_every": { "type": "integer", "minimum": 1, "description": "To a bridge: seconds between tones (§10.11)." },
    "reason": {
      "enum": ["left", "ended", "replaced", "removed", "failed", "limit",
               "stopped", "unsupported", "unconfirmed", "max_length", "quota", "disk", "codec", "transfer"]
    }
  },
  "allOf": [
    { "if": { "properties": { "op": { "enum": ["call.answer", "call.offer"] } } }, "then": { "required": ["sdp"] } },
    { "if": { "properties": { "op": { "const": "call.offer" } } }, "then": { "required": ["tracks"] } },
    { "if": { "properties": { "op": { "const": "call.candidate" } } }, "then": { "required": ["candidate"] } },
    { "if": { "properties": { "op": { "const": "call.mute" } } }, "then": { "required": ["audio", "video", "screen"] } },
    { "if": { "properties": { "op": { "const": "call.dtmf" } } }, "then": { "required": ["digits"] } },
    { "if": { "properties": { "op": { "const": "call.roster" } } }, "then": { "required": ["people", "tracks"], "properties": { "people": { "items": { "$ref": "#/$defs/person" } } } } },
    { "if": { "properties": { "op": { "const": "call.quality" } } }, "then": { "required": ["people", "paused", "small"], "properties": { "people": { "items": { "$ref": "#/$defs/reach" } } } } },
    { "if": { "properties": { "op": { "const": "call.small" } } }, "then": { "required": ["kbps"] } },
    { "if": { "properties": { "op": { "const": "call.speakers" } } }, "then": { "required": ["speakers"] } },
    { "if": { "properties": { "op": { "const": "call.recording" } } }, "then": { "required": ["id", "state", "by"] } },
    { "if": { "properties": { "op": { "const": "call.recording_ok" } } }, "then": { "required": ["id"] } },
    { "if": { "properties": { "op": { "const": "call.closed" } } }, "then": { "required": ["reason"] } }
  ],
  "$defs": {
    "level": { "enum": [1, 2, 3], "description": "3 good, 2 fair, 1 weak." },
    "reach": {
      "type": "object",
      "required": ["device", "level"],
      "properties": { "device": { "type": "string" }, "level": { "$ref": "#/$defs/level" } }
    },
    "track": {
      "type": "object",
      "required": ["device", "addr", "source"],
      "properties": {
        "device": { "type": "string" },
        "addr": { "type": "string" },
        "source": { "enum": ["mic", "camera", "screen"] }
      }
    },
    "person": {
      "type": "object",
      "required": ["device", "user", "addr", "audio", "video", "screen", "connected"],
      "properties": {
        "device": { "type": "string" },
        "user": { "type": "string" },
        "addr": { "type": "string" },
        "audio": { "type": "boolean" },
        "video": { "type": "boolean" },
        "screen": { "type": "boolean" },
        "connected": { "type": "boolean" }
      }
    }
  }
}
```

## call.schema.json

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://hfcp.example/schemas/0.1/call.json",
  "title": "HFCP Call",
  "description": "SPDX-License-Identifier: MIT. A call in a conversation (spec §6.9): the data of call.* events, the call of an hfcp.call message, GET /conversations/{id}/call, and the calls in GET /sync.",
  "type": "object",
  "required": [
    "id",
    "conv",
    "kind",
    "by",
    "state",
    "started_at",
    "answered_at",
    "ended_at",
    "participants",
    "declined",
    "end_reason"
  ],
  "properties": {
    "id": {
      "type": "string",
      "pattern": "^k_[0-9a-f]{32}$"
    },
    "conv": {
      "type": "string",
      "pattern": "^c_[0-9a-f]{32}$"
    },
    "kind": {
      "enum": [
        "audio",
        "video"
      ]
    },
    "by": {
      "type": "string",
      "description": "The caller's address, in the conversation's form."
    },
    "state": {
      "enum": [
        "ringing",
        "active",
        "ended"
      ]
    },
    "started_at": {
      "type": "string",
      "format": "date-time"
    },
    "answered_at": {
      "type": [
        "string",
        "null"
      ],
      "format": "date-time"
    },
    "ended_at": {
      "type": [
        "string",
        "null"
      ],
      "format": "date-time"
    },
    "participants": {
      "type": "array",
      "description": "Members connected to the media server now, by address, each once (a member may be connected from several devices). Empty once ended.",
      "items": {
        "type": "string"
      },
      "uniqueItems": true
    },
    "declined": {
      "type": "array",
      "description": "Members who declined, by address. A device stops ringing when its own address is here.",
      "items": {
        "type": "string"
      },
      "uniqueItems": true
    },
    "end_reason": {
      "enum": [
        null,
        "hangup",
        "declined",
        "missed",
        "failed"
      ]
    },
    "takes_voicemail": {
      "const": true,
      "description": "Nobody has answered, and the caller may leave a message (§6.9, Voicemail). Absent otherwise."
    },
    "recording": {
      "type": "object",
      "description": "The recording in progress (§6.9, Recording). Absent when there is none.",
      "required": [
        "by",
        "since"
      ],
      "properties": {
        "by": {
          "type": "string",
          "description": "Who started it, by address."
        },
        "since": {
          "type": "string",
          "format": "date-time"
        }
      },
      "additionalProperties": false
    },
    "recorded": {
      "const": true,
      "description": "The call was recorded, or is. Stays when the recording is deleted."
    },
    "line": {
      "type": "object",
      "description": "Only in a call through a bridge (§10.11): the line it uses.",
      "required": [
        "id",
        "label"
      ],
      "properties": {
        "id": {
          "type": "string",
          "description": "<bridge id>/<line id>"
        },
        "label": {
          "type": "string"
        }
      },
      "additionalProperties": false
    },
    "remote": {
      "type": "object",
      "description": "Only in a call through a bridge: how the far side is doing.",
      "required": [
        "addr",
        "state"
      ],
      "properties": {
        "addr": {
          "type": "string",
          "description": "The bridged person"
        },
        "state": {
          "enum": [
            "dialing",
            "ringing",
            "answered",
            "busy",
            "no_answer",
            "refused",
            "failed",
            "calling",
            "voicemail"
          ]
        },
        "reason": {
          "type": "string",
          "maxLength": 200,
          "description": "A sentence for the caller"
        }
      },
      "additionalProperties": false
    },
    "transfer": {
      "type": "object",
      "description": "This call was, or is being, handed to someone.",
      "required": [
        "to",
        "call",
        "mode",
        "state"
      ],
      "properties": {
        "to": {
          "type": "string"
        },
        "call": {
          "type": "string",
          "pattern": "^k_[0-9a-f]{32}$"
        },
        "mode": {
          "enum": [
            "now",
            "ask"
          ]
        },
        "state": {
          "enum": [
            "ringing",
            "talking",
            "sent",
            "done",
            "no_answer",
            "declined",
            "failed",
            "taken_back",
            "returned"
          ]
        }
      },
      "additionalProperties": false
    },
    "transferred_from": {
      "type": "object",
      "description": "This call was handed over by someone.",
      "required": [
        "by",
        "call",
        "mode",
        "state",
        "returned"
      ],
      "properties": {
        "by": {
          "type": "string"
        },
        "call": {
          "type": "string",
          "pattern": "^k_[0-9a-f]{32}$"
        },
        "mode": {
          "enum": [
            "now",
            "ask"
          ]
        },
        "state": {
          "enum": [
            "asking",
            "done"
          ]
        },
        "returned": {
          "type": "boolean",
          "description": "Nobody took it: it came back"
        }
      },
      "additionalProperties": false
    }
  },
  "additionalProperties": false
}
```

## conversation.schema.json

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://hfcp.example/schemas/0.1/conversation.json",
  "title": "HFCP Conversation",
  "description": "SPDX-License-Identifier: MIT",
  "type": "object",
  "required": [
    "id",
    "type",
    "host",
    "federation",
    "history",
    "members",
    "last_n",
    "created_at"
  ],
  "properties": {
    "id": {
      "type": "string",
      "pattern": "^c_[0-9a-f]{32}$"
    },
    "type": {
      "enum": [
        "direct",
        "group"
      ]
    },
    "title": {
      "type": [
        "string",
        "null"
      ],
      "maxLength": 200
    },
    "host": {
      "type": [
        "string",
        "null"
      ],
      "description": "Hosting server's domain; null when the server you are talking to hosts it."
    },
    "federation": {
      "enum": [
        "off",
        "on",
        "locked"
      ]
    },
    "last_n": {
      "type": "integer",
      "minimum": 0
    },
    "created_at": {
      "type": "string",
      "format": "date-time"
    },
    "last_message": {
      "$ref": "message.schema.json"
    },
    "unread": {
      "type": "integer",
      "minimum": 0
    },
    "history": {
      "enum": [
        "joined",
        "shared"
      ]
    },
    "members": {
      "type": "array",
      "items": {
        "type": "object",
        "required": [
          "addr",
          "display_name",
          "role",
          "read_n"
        ],
        "properties": {
          "addr": {
            "type": "string",
            "pattern": "^([a-z0-9._-]{1,64}(@[^@\\s]+)?|\\*?[a-z0-9-]{1,32}/[^@\\s]+(@[^@\\s]+)?|xmpp:\\S+)$"
          },
          "display_name": {
            "type": "string"
          },
          "role": {
            "enum": [
              "owner",
              "member"
            ]
          },
          "read_n": {
            "type": "integer",
            "minimum": 0
          },
          "kind": {
            "enum": [
              "person",
              "bot",
              "bridged"
            ]
          },
          "network": {
            "type": "string",
            "description": "On a member from another server: hfcp, xmpp, or a bridge's network code (spec §6.2)."
          },
          "trust": {
            "enum": [
              "paired",
              "open"
            ]
          },
          "bridged": {
            "type": "object",
            "required": [
              "net"
            ],
            "properties": {
              "net": {
                "type": "string"
              },
              "remote": {
                "type": "string"
              }
            },
            "additionalProperties": false,
            "description": "Bridged people (§6.2, §10.3): their network, and how people there know them. The address is <net>/<id>"
          },
          "avatar": {
            "type": [
              "string",
              "null"
            ]
          },
          "avatar_url": {
            "type": [
              "string",
              "null"
            ]
          }
        },
        "additionalProperties": false
      }
    },
    "bridges": {
      "type": "array",
      "description": "Bridges with members here, or whose portal this is (§10.7)",
      "items": {
        "type": "object",
        "required": [
          "id",
          "net",
          "name",
          "federated",
          "reaches"
        ],
        "properties": {
          "id": {
            "type": "string"
          },
          "net": {
            "type": "string"
          },
          "name": {
            "type": "string"
          },
          "federated": {
            "type": "boolean"
          },
          "reaches": {
            "type": "array"
          },
          "servers": {
            "type": "array",
            "items": {
              "type": "string"
            }
          },
          "encrypted": {
            "type": "boolean",
            "description": "Whether the portal's remote chat is end-to-end encrypted, as its bridge reported (§10.4); absent when it hasn't said"
          },
          "relays_household": {
            "type": "boolean",
            "description": "The bridge relays other household members, labelled, so they may join this portal (§10.6)"
          }
        },
        "additionalProperties": false
      }
    },
    "federation_peers": {
      "enum": [
        "paired",
        "any"
      ],
      "description": "Which servers a federated conversation admits people from (§12.4)"
    },
    "tier": {
      "enum": [
        "hfcp",
        "external"
      ],
      "description": "external when anyone is reached through another network (§6.2)"
    },
    "features": {
      "type": "array",
      "items": {
        "type": "string"
      },
      "uniqueItems": true,
      "description": "What every party supports (§2.1)"
    },
    "security": {
      "type": "object",
      "description": "The conversation's lock, computed by the server (§5.4, §6.2)",
      "required": [
        "level",
        "parties"
      ],
      "properties": {
        "level": {
          "enum": [
            "local",
            "secure",
            "platform",
            "middleman",
            "compromised"
          ]
        },
        "parties": {
          "type": "array",
          "items": {
            "type": "object",
            "required": [
              "kind",
              "name",
              "level",
              "why"
            ],
            "properties": {
              "kind": {
                "enum": [
                  "server",
                  "network",
                  "bridge",
                  "bot",
                  "proxy"
                ]
              },
              "name": {
                "type": "string"
              },
              "host": {
                "type": "string"
              },
              "level": {
                "enum": [
                  "local",
                  "secure",
                  "platform",
                  "middleman",
                  "compromised"
                ]
              },
              "why": {
                "type": "string"
              }
            },
            "additionalProperties": false
          }
        }
      },
      "additionalProperties": false
    },
    "bots": {
      "type": "array",
      "description": "The bots in the conversation, for the lock sheet (§11.8)",
      "items": {
        "type": "object",
        "required": [
          "addr",
          "name",
          "owner",
          "reads",
          "reaches"
        ],
        "properties": {
          "addr": {
            "type": "string"
          },
          "name": {
            "type": "string"
          },
          "owner": {
            "type": "string"
          },
          "reads": {
            "enum": [
              "mentions",
              "all"
            ]
          },
          "reaches": {
            "type": "array",
            "items": {
              "type": "object"
            }
          }
        },
        "additionalProperties": false
      }
    },
    "calls_only": {
      "type": "boolean",
      "description": "Calls and their log, no messages (§10.11)"
    },
    "pins": {
      "type": "array",
      "maxItems": 20,
      "items": {
        "type": "string"
      },
      "description": "Ids of the pinned messages, newest pin first (§6.14). Left out when there are none"
    }
  },
  "additionalProperties": false
}
```

## event.schema.json

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://hfcp.example/schemas/0.1/event.json",
  "title": "HFCP Event",
  "description": "SPDX-License-Identifier: MIT. data depends on type (spec \u00a78); msg.* events carry the message's current state.",
  "type": "object",
  "required": [
    "seq",
    "type",
    "conv",
    "at",
    "data"
  ],
  "properties": {
    "seq": {
      "type": "integer",
      "minimum": 1
    },
    "type": {
      "type": "string"
    },
    "conv": {
      "type": [
        "string",
        "null"
      ],
      "pattern": "^c_[0-9a-f]{32}$"
    },
    "at": {
      "type": "string",
      "format": "date-time"
    },
    "data": {
      "type": "object"
    }
  },
  "additionalProperties": false
}
```

## file.schema.json

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://hfcp.example/schemas/0.1/file.json",
  "title": "HFCP file reference",
  "description": "SPDX-License-Identifier: MIT",
  "type": "object",
  "required": ["id", "mime", "size"],
  "properties": {
    "id": { "type": "string", "pattern": "^sha256:[0-9a-f]{64}$" },
    "mime": { "type": "string" },
    "size": { "type": "integer", "minimum": 0 },
    "name": { "type": "string", "maxLength": 255 },
    "w": { "type": "integer", "minimum": 1 },
    "h": { "type": "integer", "minimum": 1 },
    "duration_ms": { "type": "integer", "minimum": 0 },
    "url": { "type": "string", "description": "Short-lived signed download URL. Added by the server when serving; never sent by clients and never stored." },
    "thumb": { "type": "string", "description": "Short-lived signed URL of the thumbnail, for images the server can decode. Added by the server when serving." },
    "blocked": { "type": "boolean", "description": "The viewer's account may not open it, so there is no url. Added by the server when serving." }
  },
  "additionalProperties": false
}
```

## interaction.schema.json

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://hfcp.example/schemas/0.1/interaction",
  "title": "HFCP interaction and response",
  "description": "SPDX-License-Identifier: MIT. Spec §11.5–11.7. The interaction.new event's data, and the body of POST /interactions/{id}/respond under $defs.response.",
  "type": "object",
  "required": [
    "id",
    "conv"
  ],
  "properties": {
    "id": {
      "type": "string",
      "pattern": "^i_[0-9a-f]{32}$"
    },
    "kind": {
      "enum": [
        "command",
        "action"
      ]
    },
    "conv": {
      "type": "string",
      "pattern": "^c_[0-9a-f]{32}$"
    },
    "by": {
      "type": "string",
      "minLength": 1
    },
    "bot": {
      "type": "string",
      "minLength": 1
    },
    "command": {
      "type": "string"
    },
    "options": {
      "type": "object"
    },
    "message": {
      "type": "string",
      "pattern": "^m_[0-9a-f]{32}$"
    },
    "action": {
      "type": "string",
      "pattern": "^[A-Za-z0-9_-]{1,64}$"
    },
    "expired": {
      "type": "boolean",
      "description": "The interaction was purged (a day after it was made); only id and conv are left (§11.5)"
    }
  },
  "allOf": [
    {
      "if": {
        "properties": {
          "kind": {
            "const": "command"
          }
        }
      },
      "then": {
        "required": [
          "command",
          "options"
        ]
      }
    },
    {
      "if": {
        "properties": {
          "kind": {
            "const": "action"
          }
        }
      },
      "then": {
        "required": [
          "message",
          "action"
        ]
      }
    },
    {
      "if": {
        "not": {
          "required": [
            "expired"
          ]
        }
      },
      "then": {
        "required": [
          "kind",
          "by",
          "bot"
        ]
      }
    }
  ],
  "additionalProperties": false,
  "$defs": {
    "response": {
      "type": "object",
      "required": [
        "type"
      ],
      "properties": {
        "type": {
          "enum": [
            "message",
            "update",
            "ack"
          ]
        },
        "private": {
          "type": "boolean"
        },
        "message": {
          "type": "object",
          "properties": {
            "type": {
              "type": "string"
            },
            "body": {
              "$ref": "body.schema.json"
            },
            "fallback": {
              "type": "string"
            },
            "files": {
              "type": "array",
              "maxItems": 20
            },
            "actions": {
              "type": "array",
              "maxItems": 10
            }
          }
        },
        "txn": {
          "type": "string",
          "minLength": 1,
          "maxLength": 128,
          "description": "Makes a message answer idempotent; default: the interaction id (§11.7)"
        }
      },
      "allOf": [
        {
          "if": {
            "properties": {
              "type": {
                "const": "message"
              }
            }
          },
          "then": {
            "required": [
              "message"
            ]
          }
        },
        {
          "if": {
            "properties": {
              "type": {
                "const": "update"
              }
            }
          },
          "then": {
            "required": [
              "message"
            ]
          }
        }
      ],
      "additionalProperties": false
    }
  }
}
```

## message.schema.json

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://hfcp.example/schemas/0.1/message.json",
  "title": "HFCP Message",
  "description": "SPDX-License-Identifier: MIT",
  "type": "object",
  "required": [
    "id",
    "conv",
    "n",
    "from",
    "ts",
    "type",
    "persist",
    "edited",
    "deleted"
  ],
  "properties": {
    "id": {
      "type": "string",
      "pattern": "^m_[0-9a-f]{32}$"
    },
    "conv": {
      "type": "string",
      "pattern": "^c_[0-9a-f]{32}$"
    },
    "n": {
      "type": "integer",
      "minimum": 0,
      "description": "Host-assigned, gap-free per conversation, starting at 1. 0 for ephemeral messages."
    },
    "from": {
      "type": "object",
      "required": [
        "addr"
      ],
      "properties": {
        "addr": {
          "type": "string",
          "pattern": "^([a-z0-9._-]{1,64}(@[^@\\s]+)?|\\*?[a-z0-9-]{1,32}/[^@\\s]+(@[^@\\s]+)?|xmpp:\\S+)$",
          "description": "Bare in local-only conversations, qualified once federation is on or locked (spec §3.2)."
        },
        "device": {
          "type": "string",
          "pattern": "^d_[0-9a-f]{32}$"
        }
      },
      "additionalProperties": false
    },
    "ts": {
      "type": "object",
      "required": [
        "recv"
      ],
      "properties": {
        "sent": {
          "type": "string",
          "format": "date-time"
        },
        "recv": {
          "type": "string",
          "format": "date-time"
        }
      },
      "additionalProperties": false
    },
    "type": {
      "type": "string",
      "pattern": "^(msg\\.[a-z0-9-]+|hfcp\\.[a-z0-9-]+(\\.[a-z0-9-]+)*|[a-z0-9-]+(\\.[a-z0-9-]+){2,})$",
      "description": "hfcp.* types (hfcp.call, hfcp.recording) are written by the server only; clients can't send them."
    },
    "body": {
      "$ref": "body.schema.json",
      "description": "Absent on tombstones, and on hfcp.call and hfcp.recording messages."
    },
    "fallback": {
      "type": "string",
      "description": "Required for extension types."
    },
    "reply_to": {
      "type": [
        "string",
        "null"
      ],
      "pattern": "^m_[0-9a-f]{32}$"
    },
    "files": {
      "type": "array",
      "items": {
        "$ref": "file.schema.json"
      },
      "maxItems": 20
    },
    "persist": {
      "type": "boolean"
    },
    "origin": {
      "type": [
        "object",
        "null"
      ],
      "required": [
        "net"
      ],
      "properties": {
        "net": {
          "type": "string"
        },
        "remote_id": {
          "type": "string"
        },
        "remote_from": {
          "type": "string"
        },
        "line": {
          "type": "string"
        },
        "imported": {
          "type": "boolean"
        }
      }
    },
    "edited": {
      "type": "boolean"
    },
    "deleted": {
      "type": "boolean"
    },
    "reactions": {
      "type": "object",
      "additionalProperties": {
        "type": "array",
        "items": {
          "type": "string"
        }
      }
    },
    "txn": {
      "type": "string",
      "maxLength": 128,
      "description": "Only on the viewer's own messages: the txn the sending device chose. Never on hfcp.* messages."
    },
    "call": {
      "$ref": "call.schema.json",
      "description": "On hfcp.call messages (spec §6.9): the call as it ended. Absent on tombstones."
    },
    "actions": {
      "type": "array",
      "maxItems": 10,
      "description": "Buttons on a bot's message (§11.6)",
      "items": {
        "type": "object",
        "required": [
          "id",
          "label"
        ],
        "properties": {
          "id": {
            "type": "string",
            "pattern": "^[A-Za-z0-9_-]{1,64}$"
          },
          "label": {
            "type": "string",
            "minLength": 1,
            "maxLength": 80
          },
          "style": {
            "enum": [
              "default",
              "primary",
              "danger"
            ]
          }
        },
        "additionalProperties": false
      }
    },
    "interaction": {
      "type": [
        "object",
        "null"
      ],
      "description": "Set on a bot's answer to an interaction (§11.7)",
      "required": [
        "id",
        "by"
      ],
      "properties": {
        "id": {
          "type": "string",
          "pattern": "^i_[0-9a-f]{32}$"
        },
        "by": {
          "type": "string"
        },
        "command": {
          "type": "string"
        }
      },
      "additionalProperties": false
    },
    "private": {
      "type": "boolean",
      "description": "A private bot answer, delivered only to the invoker and never stored (§11.7)"
    },
    "list": {
      "type": "object",
      "description": "On msg.list messages (§6.5). Absent on tombstones, and when an older server passed it on: show the fallback.",
      "required": [
        "title",
        "items"
      ],
      "properties": {
        "title": {
          "type": "string",
          "minLength": 1,
          "maxLength": 100
        },
        "items": {
          "type": "array",
          "maxItems": 200,
          "items": {
            "type": "object",
            "required": [
              "id",
              "text",
              "done"
            ],
            "properties": {
              "id": {
                "type": "string",
                "pattern": "^[A-Za-z0-9_-]{1,64}$"
              },
              "text": {
                "type": "string",
                "minLength": 1,
                "maxLength": 200
              },
              "done": {
                "type": "boolean"
              }
            },
            "additionalProperties": false
          }
        }
      },
      "additionalProperties": false
    },
    "undelivered": {
      "type": "string",
      "maxLength": 500,
      "description": "Only for its sender: a bridge couldn't deliver it, and why (may be empty; §10.4)"
    },
    "voicemail": {
      "type": "object",
      "description": "The one audio file is a message left when this call went unanswered (§6.5)",
      "required": [
        "call",
        "seconds"
      ],
      "properties": {
        "call": {
          "type": "string",
          "pattern": "^k_[0-9a-f]{32}$"
        },
        "seconds": {
          "type": "integer",
          "minimum": 0,
          "maximum": 3600
        }
      },
      "additionalProperties": false
    },
    "transcript": {
      "type": "object",
      "description": "What was said in a voicemail, as the reader's server wrote it down (§6.9)",
      "required": [
        "text"
      ],
      "properties": {
        "text": {
          "type": "string"
        },
        "lang": {
          "type": "string",
          "description": "ISO 639-1"
        }
      },
      "additionalProperties": false
    },
    "poll": {
      "type": "object",
      "description": "On msg.poll messages (§6.5). Absent on tombstones, and when an older server passed it on: show the fallback.",
      "required": [
        "question",
        "options",
        "multiple",
        "closed"
      ],
      "properties": {
        "question": {
          "type": "string",
          "minLength": 1,
          "maxLength": 300
        },
        "options": {
          "type": "array",
          "minItems": 2,
          "maxItems": 12,
          "items": {
            "type": "object",
            "required": [
              "text",
              "votes"
            ],
            "properties": {
              "text": {
                "type": "string",
                "minLength": 1,
                "maxLength": 100
              },
              "votes": {
                "type": "array",
                "items": {
                  "type": "string"
                },
                "description": "Addresses, in the order they voted"
              }
            },
            "additionalProperties": false
          }
        },
        "multiple": {
          "type": "boolean"
        },
        "closed": {
          "type": "boolean"
        }
      },
      "additionalProperties": false
    },
    "recording": {
      "type": "object",
      "description": "On hfcp.recording messages: the call it is a recording of (§6.9). files is absent for people who weren't in that call.",
      "required": [
        "call",
        "seconds"
      ],
      "properties": {
        "call": {
          "type": "string",
          "pattern": "^k_[0-9a-f]{32}$"
        },
        "seconds": {
          "type": "integer",
          "minimum": 0
        }
      },
      "additionalProperties": false
    }
  },
  "allOf": [
    {
      "if": {
        "properties": {
          "type": {
            "not": {
              "enum": [
                "msg.text",
                "msg.file"
              ]
            }
          }
        }
      },
      "then": {
        "required": [
          "fallback"
        ]
      }
    }
  ]
}
```

## presence.schema.json

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://hfcp.example/schemas/0.1/presence",
  "title": "HFCP Presence",
  "description": "SPDX-License-Identifier: MIT. Spec §6.12: GET /presence and the presence.snapshot event's data. $defs.person is a presence event's data about someone else; $defs.self is GET and PUT /me/status, and a presence event's data about yourself.",
  "type": "object",
  "required": [
    "people",
    "me"
  ],
  "properties": {
    "people": {
      "type": "array",
      "items": {
        "$ref": "#/$defs/person"
      },
      "description": "Everyone the viewer may see who isn't offline: people on this server, the viewer's own bridges' users, bridged people (net/id) in the viewer's portals whose bridge reported a state (§10.3), and people on other HFCP servers (user@domain) whose server reported a state (§12.10). A person on this server who isn't listed is offline; anyone else who isn't listed shows nothing"
    },
    "me": {
      "$ref": "#/$defs/self"
    }
  },
  "additionalProperties": false,
  "$defs": {
    "state": {
      "enum": [
        "online",
        "idle",
        "dnd",
        "offline"
      ],
      "description": "As others see the person: dnd, else online if a device is in use, else idle, else offline. invisible always shows as offline"
    },
    "person": {
      "type": "object",
      "required": [
        "addr",
        "state"
      ],
      "properties": {
        "addr": {
          "type": "string"
        },
        "state": {
          "$ref": "#/$defs/state"
        },
        "mobile": {
          "const": true,
          "description": "Only with state online: every device in use is a phone. Absent otherwise"
        }
      },
      "additionalProperties": false
    },
    "self": {
      "type": "object",
      "required": [
        "addr",
        "state",
        "status",
        "until"
      ],
      "properties": {
        "addr": {
          "type": "string"
        },
        "state": {
          "$ref": "#/$defs/state",
          "description": "What others see of you now"
        },
        "mobile": {
          "const": true
        },
        "status": {
          "enum": [
            "auto",
            "idle",
            "dnd",
            "invisible"
          ],
          "description": "What you chose; auto is online or idle from activity"
        },
        "until": {
          "type": [
            "string",
            "null"
          ],
          "format": "date-time",
          "description": "When status goes back to auto; null: until you change it"
        }
      },
      "additionalProperties": false
    }
  }
}
```

## user.schema.json

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://hfcp.example/schemas/0.1/user",
  "title": "HFCP User",
  "description": "SPDX-License-Identifier: MIT. Spec §6.1, §10.3, §11.1.",
  "type": "object",
  "required": [
    "id",
    "addr",
    "display_name"
  ],
  "properties": {
    "id": {
      "type": "string",
      "pattern": "^u_[0-9a-f]{32}$"
    },
    "addr": {
      "type": "string",
      "minLength": 1
    },
    "display_name": {
      "type": "string"
    },
    "avatar": {
      "type": [
        "string",
        "null"
      ]
    },
    "avatar_url": {
      "type": [
        "string",
        "null"
      ]
    },
    "admin": {
      "type": "boolean"
    },
    "kind": {
      "enum": [
        "person",
        "bot",
        "bridged"
      ],
      "default": "person"
    },
    "bot": {
      "type": "object",
      "required": [
        "owner",
        "public",
        "reads"
      ],
      "properties": {
        "owner": {
          "type": "string",
          "minLength": 1
        },
        "about": {
          "type": [
            "string",
            "null"
          ],
          "maxLength": 500
        },
        "public": {
          "type": "boolean"
        },
        "reads": {
          "enum": [
            "mentions",
            "all"
          ]
        },
        "reaches": {
          "type": "array",
          "items": {
            "type": "object",
            "required": [
              "host"
            ],
            "properties": {
              "host": {
                "type": "string"
              },
              "category": {
                "type": [
                  "string",
                  "null"
                ]
              },
              "action": {
                "enum": [
                  "refuse",
                  "warn",
                  null
                ]
              },
              "level": {
                "enum": [
                  "middleman",
                  "compromised",
                  null
                ],
                "description": "The lock a listed host sets (§5.4)"
              }
            },
            "additionalProperties": false
          }
        }
      },
      "additionalProperties": false
    },
    "bridged": {
      "type": "object",
      "required": [
        "net",
        "remote"
      ],
      "properties": {
        "net": {
          "type": "string",
          "pattern": "^[a-z0-9-]{1,32}$"
        },
        "remote": {
          "type": "string"
        }
      },
      "additionalProperties": false,
      "description": "Bridged people (§6.2, §10.3): their network, and how people there know them. The address is <net>/<id>"
    }
  },
  "allOf": [
    {
      "if": {
        "properties": {
          "kind": {
            "const": "bot"
          }
        },
        "required": [
          "kind"
        ]
      },
      "then": {
        "required": [
          "bot"
        ]
      }
    },
    {
      "if": {
        "properties": {
          "kind": {
            "const": "bridged"
          }
        },
        "required": [
          "kind"
        ]
      },
      "then": {
        "required": [
          "bridged"
        ]
      }
    }
  ]
}
```
