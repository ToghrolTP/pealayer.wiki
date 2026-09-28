# Development, testing, and screenshots

## Core gates

```bash
cargo check --all-targets
cargo test --all-targets --locked
```

Windows packaging additionally runs the libmpv smoke test and validates native
resources, executable identity, and the package manifest. Run PCController
integration tests against an actual reachable controller. Test fixtures belong
only to explicit tests and must never populate production device, effect, relay,
macro, endpoint, media, or telemetry lists.

Cross-platform acceptance includes:

- packaged Windows build and live controller interaction on Cafe-PC;
- build/tests on `ssh asus@server` plus GUI checks in a graphical Linux session;
- embedded/native-IPC/`:8787` selection, reconnect, acknowledgement, and clean shutdown;
- drag/drop for media, subtitles, projects, multiple files, and Unicode paths;
- English and Persian, light and dark, keyboard/focus, and narrow layouts.

## Screenshot workflow

The canonical implementation instructions live in
[`docs/SCREENSHOTS.md`](https://github.com/ToghrolTP/pealayer/blob/drsdavidsoft/windows-production-readiness/docs/SCREENSHOTS.md)
while PR #25 is open. After merge, use the same file on `main`.

Windows:

```powershell
pwsh -File scripts/update-screenshots-windows.ps1 `
  -Executable C:\absolute\path\to\pealayer.exe `
  -OutputDirectory C:\absolute\path\to\docs\screenshots
```

Linux preflight and capture:

```bash
scripts/update-screenshots-linux.sh --check "$PWD/target/release/pealayer"
scripts/update-screenshots-linux.sh "$PWD/target/release/pealayer"
```

Capture only from an exact tested artifact in a signed-in graphical session.
Record source commit, executable hash, image hash, dimensions, OS, theme, locale,
and direction. The capture must include only the Pealayer window—no firewall
prompt, unrelated desktop, secrets, or other application.

Before committing images, visually inspect each full-resolution PNG. Persian
acceptance requires joined letters, correct RTL order, mixed-script punctuation,
readable fallback font, and translated application chrome. English/Persian,
light/dark, loading, empty, pending, failed, recovered, E-STOP, drag/drop, and
real connected-hardware states are separate acceptance surfaces.

## Accepted Windows evidence

These dark-theme images were captured from the packaged candidate at Pealayer
commit `0bd2db074667b0688a941bb015dc42b0391327ce`. The updater selected the
largest visible top-level window owned by the exact launched process and used
`PrintWindow(PW_RENDERFULLCONTENT)`. The executable SHA-256 was
`9c666b8b240383d77b2de011d91682cc1e67844191a6f13b67877265cfbe416e`.

### English, dark

![Pealayer English dark disconnected state](images/pealayer-en-dark.png)

### Persian, dark and RTL

![Pealayer Persian dark disconnected state](images/pealayer-fa-dark.png)

The Persian capture shows joined application text, RTL layout, and mixed live
Latin/numeric content (`PCController` and `127.0.0.1:8787`) without mutating
the endpoint. Both images show the truthful disconnected/empty state and the
E-STOP affordance. Light-theme, connected hardware, pending/error/recovered,
drag/drop, and active E-STOP evidence remain open under
[issue #33](https://github.com/ToghrolTP/pealayer/issues/33); those states must
come from real runtime conditions, not fixtures.

## Review bookkeeping

Every human or automated review finding needs a durable finding → fixing commit
→ focused test → reply/resolution entry on its owning pull request before merge.
The issue tracker and pull request, not a local checklist, are the handoff record.
