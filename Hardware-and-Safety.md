# Hardware and safety

## Connection states

**Connect** enters **Connecting…** until a transport succeeds or reports a real
failure. It must not flash healthy optimistically. A reachable coordinator with
no usable board is degraded, not connected/healthy. Reconnecting is distinct
from a new connection attempt, and the selected transport and controller
identity should be visible in diagnostics.

The hardware monitor renders only live capabilities and names supplied by
PCController. Relay/PWM overrides send real commands and distinguish requested,
accepted, applied, and board-reported state. No response must not be rendered as
zero, off, empty, or successful.

This truthful dynamic surface is the acceptance target in
[Pealayer #29](https://github.com/ToghrolTP/pealayer/issues/29); it remains active
until Windows and Linux controller tests and real Cafe-PC execution evidence are
attached.

## E-STOP

E-STOP remains reachable in the desktop chrome. Activating it pauses playback
and requests safe-off through the current PCController owner. The control uses a
code-native/vector stop mark, is keyboard reachable, and communicates active
state with text and accessibility information as well as color.

The UI must never claim hardware is safe solely because it sent a request. Show
pending/failure when acknowledgement or reported state is missing.

## Ownership

PCController normally owns the UART. If diagnostic direct serial was explicitly
enabled, Pealayer checks for the coordinator continuously, sends safe-off, and
tears down its serial transport when PCController appears. Embedded and external
controller instances must use duplicate-start/ownership protection; they may not
become two serial owners.

## Capabilities and names

Boards, relays, PWM outputs, sensors, effects, and macros are external data.
Pealayer displays their advertised names verbatim and does not translate or
replace them with built-in labels. Keyboard shortcuts target the first advertised
compatible entries, if any; they do not imply fixed relay numbers.
