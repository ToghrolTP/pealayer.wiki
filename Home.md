# Pealayer

Pealayer is a desktop media player and timeline-authoring surface for synchronized
cinema hardware. Media playback is local. PCController is the authoritative owner
of connected boards, capabilities, relay names, effects, macros, telemetry, and
hardware state.

## Alpha status

Pealayer and PCController are alpha projects with living, unversioned product
contracts. This Wiki documents both the available baseline and the acceptance
target without presenting active work as shipped.

| Surface | Status | Source of truth |
|---|---|---|
| Windows packaging, coordinator-first control, desktop/Web UI production pass | In review | [Pealayer PR #25](https://github.com/ToghrolTP/pealayer/pull/25) |
| Dynamic hardware/effect catalogs and truthful monitor/control state | Active | [Pealayer #29](https://github.com/ToghrolTP/pealayer/issues/29) |
| Persian RTL, shaping, dialogs, icons, and theme polish | Active | [Pealayer #28](https://github.com/ToghrolTP/pealayer/issues/28) |
| Embedded PCController and OS-native controller IPC | Planned/in progress | [Pealayer #32](https://github.com/ToghrolTP/pealayer/issues/32), [PCController #372](https://github.com/atomicdeploy/PCController/issues/372), [#373](https://github.com/atomicdeploy/PCController/issues/373) |
| Reproducible EN/FA screenshots | Tooling in review; publication blocked on visual acceptance | [Pealayer #33](https://github.com/ToghrolTP/pealayer/issues/33) |

Do not infer completion from this Wiki. The linked pull request and issue are the
live implementation record. Pealayer must never fill a missing device,
capability, effect, relay, endpoint, or telemetry value with a sample. Unavailable
features remain absent or show the actual loading, disconnected, degraded, or
failed state.

## Start here

- [Architecture and controller integration](Architecture-and-Integration)
- [Install and package Pealayer](Installation-and-Packaging)
- [Play media, drag files, and author experiences](Playback-and-Authoring)
- [Operate hardware and E-STOP safely](Hardware-and-Safety)
- [Configure branding, themes, and Persian RTL](Configuration-Branding-and-Localization)
- [Use the protocol and application APIs](Protocol-and-API)
- [Develop, test, and update screenshots](Development-Testing-and-Screenshots)
- [Troubleshoot a deployment](Troubleshooting)

## Project tracking

- [Production reconciliation #26](https://github.com/ToghrolTP/pealayer/issues/26)
- [PCController integration #29](https://github.com/ToghrolTP/pealayer/issues/29)
- [Embedded and local IPC integration #32](https://github.com/ToghrolTP/pealayer/issues/32)
- [Screenshot and Wiki acceptance #33](https://github.com/ToghrolTP/pealayer/issues/33)
