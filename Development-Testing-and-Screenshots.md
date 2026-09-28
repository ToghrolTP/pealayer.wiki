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

No screenshot is currently published from the new workflow: the first Windows
captures failed isolation and Persian shaping review. Publication remains blocked
by [issue #33](https://github.com/ToghrolTP/pealayer/issues/33).

## Review bookkeeping

Every human or automated review finding needs a durable finding → fixing commit
→ focused test → reply/resolution entry on its owning pull request before merge.
The issue tracker and pull request, not a local checklist, are the handoff record.
