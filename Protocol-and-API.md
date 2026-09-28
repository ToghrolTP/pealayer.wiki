# Protocol and API

The authoritative board/host and host/host contract belongs to PCController.
Do not copy its protocol tables into this Wiki: duplicated tables drift.

- [Protocol and routing authority](https://github.com/atomicdeploy/PCController/issues/366)
- [Living COBS/TLV feature baseline](https://github.com/atomicdeploy/PCController/issues/377)
- [JSON/CBOR representations](https://github.com/atomicdeploy/PCController/issues/378)
- [Embeddable host API](https://github.com/atomicdeploy/PCController/issues/372)
- [Native local IPC](https://github.com/atomicdeploy/PCController/issues/373)

## Contract rule

All product-owned contracts are one living, unversioned shape. Evolution is
additive and capability-negotiated. Readers ignore unknown optional fields while
safety, identity, integrity, routing, deadline, and ownership semantics are
validated directly. Do not add numbered routes, schema selectors, compatibility
readers, aliases, or migrations for pre-release product formats.

## PCController surface

The active Pealayer integration uses PCController JSON-RPC snapshots and
peripheral catalogs plus exact-target action delivery over the `:8787` fallback.
The PR #25 implementation accepts `controller.state` and `controller.event`,
rejects expired deliveries with an explicit reason, deduplicates receipts, and
reports applied only after the UI executes the player command. Treat this as in
review until [PR #25](https://github.com/ToghrolTP/pealayer/pull/25) merges.

Embedded, Windows named-pipe, and Unix-socket controller clients must run the same
request/event/capability cases as `:8787`. Endpoint selection must be discovered,
observable in diagnostics, and truthful about fallback.

## Pealayer surface

Pealayer's own HTTP, WebSocket, command, and Unix-socket interfaces converge on
typed player commands. These endpoints control playback and application state;
they are not alternate PCController endpoints. New interfaces must preserve the
same validation, acknowledgement, and completion semantics.

Pealayer binds its HTTP and WebSocket services to loopback by default. Set
`PEALAYER_WEB_BIND` to a specific interface only when remote LAN access is
intended. Binding every interface is an explicit security decision, not a
default.
