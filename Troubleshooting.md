# Troubleshooting

## Connect flashes green then disconnects

That is not an acceptable success transition. The button should remain
**Connecting…** until transport negotiation succeeds or a real failure is
reported. A reachable PCController with no usable board is degraded. Record the
selected transport and controller identity, then inspect the copyable technical
details in the error dialog.

## Cannot reach PCController

1. Confirm the canonical PCController process is running and owns the expected UART.
2. Check the advertised native endpoint if native IPC has been enabled.
3. Check the `127.0.0.1:8787` health and WebSocket surface.
4. Confirm a stale pipe/socket did not survive an unclean exit.
5. Do not enable direct serial merely to hide an IPC/configuration failure.

Native controller IPC and embedded selection remain active work in
[Pealayer #32](https://github.com/ToghrolTP/pealayer/issues/32),
[PCController #372](https://github.com/atomicdeploy/PCController/issues/372), and
[PCController #373](https://github.com/atomicdeploy/PCController/issues/373).
An older Pealayer binary is expected to use `:8787`.

## Wrong serial devices appear

Pealayer lists only current operating-system enumeration and actual history.
History is visually subdued and must not be presented as connected. Missing
devices are not replaced with `/dev/tty*`, `COM` examples, or sample endpoints.
Confirm the device exists in the OS and another process does not own it.

## Hardware names or controls look invented

Disconnect and capture diagnostics. Production hardware/effect/macro catalogs
must come from PCController capability data. Unsupported controls should be
absent. Do not correct this by adding another hardcoded label; update the
controller catalog or the dynamic mapping.

## Persian letters are separate or reversed

Confirm the packaged build includes the Vazirmatn fallback and is running with
`APP_LOCALE=fa` and `APP_DIRECTION=auto` (or `rtl`). If logical Unicode looks
correct in logs but wrong on screen, the presentation-boundary shaping/reordering
path is missing or was applied twice. Do not rewrite persisted/protocol text into
visual order. This remains tracked in
[Pealayer #28](https://github.com/ToghrolTP/pealayer/issues/28) until accepted
screenshots are published.

## Windows build cannot find MPV

Check `rustc -vV`. MSVC needs `mpv.lib`; GNU needs `libmpv.dll.a` or
`libmpv.a`. Both require the matching runtime DLL. Set `LIBMPV_DIR` when the
files are not under `%ProgramFiles%\MPV`.

## Drag/drop does nothing on Windows

Confirm Explorer and Pealayer run at the same integrity level; Windows normally
blocks lower-integrity drag/drop into an elevated process. Test the packaged
binary with a local file, a Unicode/spaced path, a subtitle, and multiple files.
Inspect the application error state rather than assuming the OS delivered the
drop.

## A full test run fails in CLI forwarding

The forwarding integration test owns Pealayer's local command endpoint. Stop the
installed instance during a controlled replacement/test window, or use an
isolated profile. Do not terminate an unknown production process merely to free
the port.

## Screenshot script cannot find a window

Run it inside the signed-in graphical session. SSH service sessions usually do
not have access to the interactive Windows desktop or Linux `DISPLAY`/Wayland
session. Run Linux `--check` before capture and install the documented window and
screenshot utilities for that session.
