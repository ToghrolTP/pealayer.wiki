# Architecture and integration

Pealayer has one player-state path. Desktop controls, command-line forwarding,
the Web UI, media controls, and targeted PCController actions become typed player
commands before application state changes. A transport may change; command,
validation, acknowledgement, and safety semantics may not.

PCController is the normal serial owner. Pealayer consumes controller snapshots,
capability catalogs, peripheral names, effects, macros, and telemetry, and sends
semantic commands back to PCController. Direct serial is an explicit diagnostic
mode only and must yield if PCController becomes available.

## Controller connection order

The integration target, tracked by [Pealayer #32](https://github.com/ToghrolTP/pealayer/issues/32), is:

1. a linked or bundled PCController host when the supported library is present;
2. a discovered same-machine native endpoint: Windows named pipe or Unix-domain socket;
3. the existing PCController HTTP/WebSocket service at `127.0.0.1:8787`;
4. explicit direct-serial diagnostics only.

The first two choices are not yet a shipped Pealayer contract. They depend on
[PCController #372](https://github.com/atomicdeploy/PCController/issues/372) and
[PCController #373](https://github.com/atomicdeploy/PCController/issues/373).
Until that work merges and passes Windows/Linux end-to-end tests, `:8787` is the
supported coordinator path. Pealayer must not guess pipe names, socket paths,
library symbols, or capabilities.

Native IPC and `:8787` are concurrent controller surfaces, not separate protocol
families. The standalone executable and embedded library are required to share
the same controller core and one UART owner.

## Do not confuse the endpoints

| Endpoint | Owner | Purpose | Status |
|---|---|---|---|
| `127.0.0.1:8787` | PCController | Controller RPC/events and WebSocket fallback | Current integration path |
| `127.0.0.1:8080` | Pealayer | Pealayer loopback HTTP UI/API | In PR #25 |
| `127.0.0.1:8081` | Pealayer | Pealayer loopback WebSocket | In PR #25 |
| `127.0.0.1:8082` | Pealayer | Pealayer typed command/JSON-RPC automation | In PR #25 |
| `pealayer.sock` | Pealayer | Unix local player automation | In PR #25; not PCController IPC |
| Discovered pipe/socket | PCController | Planned same-machine controller RPC/events | Active in #32/#373 |

Pealayer loopback services bind locally by default. A remote bind is an explicit
operator choice and must be protected for its deployment environment.

## Dynamic capability model

PCController-advertised identity and capabilities determine what Pealayer shows.
Relay, PWM, sensor, effect, macro, and board names are external data and are
displayed verbatim. Unsupported controls are omitted. Loading, reconnecting,
degraded, and error states are real states rather than sample rows or inferred
zeroes.

For a command, Pealayer tracks requested, accepted, applied, and board-reported
state separately. A successful write alone is not proof that hardware applied
the change.

## UI contract

The UI is driven by authoritative state, capability, and permission. It uses
progressive disclosure, stable focus/layout, and explicit pending/degraded/error
states. Permanent UI copy describes actions and current state, not internal
architecture or future specifications.
