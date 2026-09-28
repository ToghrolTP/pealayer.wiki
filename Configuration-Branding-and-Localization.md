# Configuration, branding, and localization

Configuration is stored as JSON in the platform user configuration directory,
or under `config/settings.json` in portable mode.

## Runtime appearance and identity

| Environment value | Accepted values | Purpose |
|---|---|---|
| `APP_NAME` | non-empty text | Product and window identity |
| `APP_ICON` | PNG path | Runtime window icon |
| `APP_THEME` | `system`, `light`, `dark` | Application and Windows caption theme |
| `APP_LOCALE` | `system`, `en`, `fa` | Application-owned text |
| `APP_DIRECTION` | `auto`, `ltr`, `rtl` | Widget order and alignment |
| `APP_PUBLISHER` | optional text | About and Windows company identity |
| `APP_COPYRIGHT` | optional text | About and Windows legal identity |
| `PEALAYER_CONFIG_FILE` | JSON path | Explicit isolated/portable settings file |
| `PEALAYER_WEB_BIND` | IP address | Pealayer HTTP/WebSocket bind; loopback by default |

These overrides are implemented on the active PR #25 branch. They are not a
promise about an older binary. Verify the artifact identity before deployment.

## Build-time branding

The shared branding document is selected with `APPLICATION_BRAND` or the
packager's `-Branding` parameter. Its current Pealayer fields are
`applicationName`, `companyName`, `fileDescription`, `legalCopyright`,
`executableName`, and the `APP` entry in `windowsIcons`. Focused `APP_*` values
override shared values for a product-specific build.

| Build value | Purpose |
|---|---|
| `APPLICATION_BRAND` | Shared JSON brand document |
| `APP_NAME` | PE product name and application name |
| `APP_PUBLISHER` | PE company name |
| `APP_COPYRIGHT` | PE legal copyright |
| `APP_DESCRIPTION` | PE file description |
| `APP_ICON_ICO` | Multi-resolution Windows icon source |
| `APP_EXECUTABLE_NAME` | Safe extension-free packaged executable name |

```powershell
pwsh -File scripts/package-windows.ps1 -Branding C:\path\to\brand.json
```

The build must validate the resulting PE identity and every required icon size,
not merely copy a differently named executable. Branding never changes protocol
identity or PCController-advertised hardware names. The brand document is an
additive living contract, not a numbered schema. Cross-project work is tracked by
[PCController PR #380](https://github.com/atomicdeploy/PCController/pull/380).

## Themes and Windows chrome

`system` follows the OS preference; `light` and `dark` are explicit overrides.
The Windows caption is expected to match the selected application theme through
supported DWM attributes. Theme correctness must be checked in the packaged
binary, not only in a development viewport.

## Persian and RTL

Persian selects RTL automatically. The target font order is system UI first with
bundled Vazirmatn as a release-safe fallback. Application-owned text is
translated. Board, relay, effect, macro, media, and user-supplied names remain
verbatim.

egui does not make logical Unicode visually correct by itself. Persian text must
be shaped and reordered at the final presentation boundary so joined letters,
mixed Persian/Latin labels, punctuation, and digits render correctly while
stored configuration and protocol values remain logical Unicode. Do not reshape
text twice or mutate authoritative names in the data model.

The packaged dark-theme Persian surface now has accepted joined/RTL evidence in
[Development, testing, and screenshots](Development-Testing-and-Screenshots).
Broader light-theme, dialog, keyboard/focus, narrow-layout, dynamic-name, and Web
UI coverage remains under active acceptance in
[Pealayer #28](https://github.com/ToghrolTP/pealayer/issues/28).
