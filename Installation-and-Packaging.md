# Installation and packaging

Pealayer is alpha software. Prefer a tested CI artifact or build an exact commit,
record the commit and artifact hash, and keep the matching PCController build in
the deployment record.

## Windows

Install Rust and place the libmpv runtime plus the import library for the active
Rust host in `%ProgramFiles%\MPV`, or set `LIBMPV_DIR`.

```powershell
pwsh -File scripts/run-windows.ps1 -BuildOnly
pwsh -File scripts/package-windows.ps1
```

MSVC requires `mpv.lib`; GNU requires `libmpv.dll.a` or `libmpv.a`. The matching
runtime DLL is required beside the executable or in a resolvable runtime path.
The packaging workflow in [PR #25](https://github.com/ToghrolTP/pealayer/pull/25)
checks the Win32 identity resources, runtime, executable smoke test, and package
hashes before publishing its canonical `bin` directory. Treat it as in review
until the PR merges.

For a branded build, use the shared brand document:

```powershell
pwsh -File scripts/package-windows.ps1 -Branding C:\path\to\brand.json
```

The current packaging work accepts product name, company, description,
copyright, executable name, and a multi-resolution Windows icon. See
[Configuration, branding, and localization](Configuration-Branding-and-Localization).

## Linux

Install the Rust toolchain, libmpv development package, and the display-system
dependencies required by `eframe`, then run:

```bash
cargo build --release --locked
cargo test --all-targets --locked
```

Linux acceptance is run on `ssh asus@server`. A successful headless build does
not prove desktop rendering, native socket behavior, drag/drop, or screenshots;
those require a signed-in graphical session.

## Portable configuration

Place `portable.flag` or `pealayer.json` beside the executable to use the local
`config` directory instead of the user profile. `PEALAYER_CONFIG_FILE` selects an
explicit settings file and is useful for isolated tests and screenshot capture.

## Bundled PCController

Embedding PCController is an active acceptance target, not a released package
switch. The consumer must use the library artifact and lifecycle API produced by
[PCController #372](https://github.com/atomicdeploy/PCController/issues/372), keep
native IPC and `:8787` available concurrently, and preserve a single controller
and UART owner. Do not bundle an unrelated controller executable and call it
embedded mode.
