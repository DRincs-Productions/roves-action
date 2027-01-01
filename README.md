# Roves GitHub Action

Packages your already-built web game as a native app with
[Roves](https://github.com/DRincs-Productions/roves), for any game's own CI:

- **Desktop (Windows, macOS, Linux): the Roves CEF player, newest v0.10.x release.** The action
  downloads the prebuilt player for the runner's platform, verifies it, puts your game in its
  `game/` folder, applies your game's icon and zips the result. Nothing is compiled. The
  standard and Steam variants exist for every platform, plus an opt-in MCP-enabled
  package for each.
- **Android and iOS (experimental): the native WebView path** of the Roves engine at
  v0.7.15 (`mach bundle --android`, `support/ios/bundle.py`/`mach bundle --ios`), unchanged.

The packaging is done by [`@drincs/roves-cli`](https://github.com/DRincs-Productions/roves-cli)
(the `roves` command, pinned to **0.12.1**), which you can also run yourself outside GitHub
Actions. The action validates its inputs, installs the toolchains the mobile paths need
(JDK, Android SDK, uv, Python, XcodeGen), runs the CLI and maps its result to the outputs.

Upgrading from the Servo desktop shell (`advanced-mode`, `features`, `deb`/`msi`/`dmg`,
content packing, ...)? See [Migrating to the CEF player](#migrating-to-the-cef-player).

> **Pin status:** the desktop path downloads assets of the newest Roves **v0.10.x** release
> (a patch range: new v0.10.N player releases arrive without a new action release) through
> `@drincs/roves-cli` **0.12.1**.

## What this action does *not* do

- **Build your game's web content.** That's your bundler's job (Vite, webpack, ...): run it
  in a step before this action, then point `content-dir` at the result (`index.html` at its
  root).
- **Upload anything.** It produces a zip on disk and exposes its path as `archive-path`;
  attaching it to a release, an artifact or a store upload is your workflow's job.
- **Sign or notarize.** The macOS `.app` is unsigned apart from the linker's ad-hoc
  signature and not notarized; the Windows `play.exe` is not code-signed.
- **Cross-build.** Each desktop platform is packaged on its own runner (`windows-latest`,
  `macos-latest`, `ubuntu-latest`), one job per platform.

## Example

Package all three desktop platforms and upload each as a workflow artifact:

```yml
name: bundle

on:
  push:
    branches: [main]

jobs:
  bundle:
    strategy:
      fail-fast: false
      matrix:
        include:
          - os: windows-latest
            name: my-game_windows
          - os: macos-latest
            name: my-game_macos
          - os: ubuntu-latest
            name: my-game_linux
    runs-on: ${{ matrix.os }}
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: '22'
      - run: npm ci && npm run build

      - name: package with Roves
        id: roves
        uses: DRincs-Productions/roves-action@v1
        with:
          content-dir: dist
          artifact-name: ${{ matrix.name }}

      - uses: actions/upload-artifact@v4
        with:
          name: ${{ matrix.name }}
          path: ${{ steps.roves.outputs.archive-path }}
```

## More examples

**Publish to a GitHub Release, with Steam builds too** — triggers on a version tag and
attaches a standard and a Steam zip per platform:

```yml
name: release

on:
  push:
    tags: ['v*']

permissions:
  contents: write

jobs:
  release:
    strategy:
      fail-fast: false
      matrix:
        os: [windows-latest, macos-latest, ubuntu-latest]
        steam: ['false', 'true']
    runs-on: ${{ matrix.os }}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '22'
      - run: npm ci && npm run build

      - id: roves
        uses: DRincs-Productions/roves-action@v1
        with:
          content-dir: dist
          steam: ${{ matrix.steam }}
          artifact-name: my-game_${{ runner.os }}${{ matrix.steam == 'true' && '_steam' || '' }}

      - env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        run: gh release upload "${{ github.ref_name }}" "${{ steps.roves.outputs.archive-path }}"
```

**A custom game icon** — optional: an `icon.png` (or `icon.ico`/`favicon.ico`) at the root of
`content-dir` is picked up automatically, see [Project icon](#project-icon):

```yml
- uses: DRincs-Productions/roves-action@v1
  with:
    content-dir: dist
    icon-png: assets/icon.png
    icon-ico: assets/icon.ico # Windows play.exe; generated from icon-png when omitted
```

**An MCP-enabled build an AI agent can drive** (any desktop runner, see
[Local MCP bridge](#local-mcp-bridge-enable-mcp)):

```yml
- uses: DRincs-Productions/roves-action@v1
  with:
    content-dir: dist
    enable-mcp: 'true'
    artifact-name: my-game_${{ runner.os }}_mcp
```

**An Android APK** (any Linux runner, nothing compiled):

```yml
- uses: DRincs-Productions/roves-action@v1
  with:
    content-dir: dist
    android: 'true'
    artifact-name: my-game_android
```

## Usage

```yml
- uses: DRincs-Productions/roves-action@v1
  with:
    # ── Your game ────────────────────────────────────────────────────────────────
    # Path (relative to your repo root) to your already-built web content, index.html at
    # its root. On desktop it replaces the player's game/ folder.
    #
    # required
    content-dir: ''

    # Square PNG project icon (16-2048 px, at most 8 MiB). Desktop: window icon, macOS app
    # icon, and the source of play.exe's icon when icon-ico is unset. Android: launcher
    # icon. Not supported with ios.
    #
    # default: content-dir/icon.png, else the largest frame of the project ICO, else the
    # Roves icon -- see "Project icon"
    icon-png: ''

    # Project .ico. Windows: play.exe's icon. macOS/Linux: window icon source when there is
    # no PNG. Not supported with android or ios.
    #
    # default: an ICO generated from the resolved PNG, else content-dir/icon.ico or
    # favicon.ico, else the Roves icon
    icon-ico: ''

    # ── Desktop: the CEF player ──────────────────────────────────────────────────
    # Package the Steam variant (Steam redistributable next to the executable).
    #
    # default: false
    steam: false

    # Enable MCP for a desktop playtest or release. Cannot be combined with steam.
    #
    # default: false
    enable-mcp: false

    # Desktop only: write game/roves-effects.json so the Windows player precompiles the
    # game's CSS effects (blurs, shadows, blend modes) at every launch. Costs CPU at every
    # launch: enable it only for a game with heavy effects that stalls when it first draws them.
    #
    # default: false
    precompile-effects: false

    # Desktop only: 'archive' packs the game into a few archives the player memory-maps
    # (code in one archive, assets grouped by top-level folder); 'files' copies loose files.
    #
    # default: '' (the roves-cli default, archive)
    content-layout: ''

    # Desktop only: archive compression, 0 (none, fastest in game) to 9 (smallest download).
    #
    # default: '0'
    compression-level: '0'

    # Desktop only: largest asset archive (bigger folders are split), e.g. 300MB or 1GiB.
    #
    # default: '300MB'
    max-archive-size: '300MB'

    # Desktop only: 'false' packages the game without third-party mod support (official DLC
    # still load). Empty: the game's package.json decides (roves.mods, allowed when missing).
    #
    # default: ''
    mods: ''

    # Desktop only: official DLC to ship in dlc/ next to the game, one path per line: a DLC
    # project folder (packed and recorded in the game's roves-dlc.json) or a recorded .rovesmod.
    #
    # default: ''
    dlc: ''

    # Desktop only: the game's project folder with its package.json (what mods and DLC are
    # checked against). Default: the nearest package.json above content-dir.
    #
    # default: ''
    project-dir: ''

    # Desktop only: custom startup screen, a JS/TS module written with defineSplash from
    # @drincs/roves-api/splash (bundled with the images it imports).
    #
    # default: ''
    splash: ''

    # ── Android (engine v0.7.15) ─────────────────────────────────────────────────
    # Package a native Android WebView APK instead of a desktop package.
    #
    # default: false
    android: false

    # Run `mach bootstrap` first (Android only). 'false' if you provisioned it yourself.
    #
    # default: true
    bootstrap: true

    # Launcher label. Requires android.
    #
    # default: content-dir's manifest.webmanifest/manifest.json/site.webmanifest
    # `short_name` (falling back to `name`), or Roves' own default label
    android-app-name: ''

    # Locked screen orientation (web app manifest vocabulary: any, natural, landscape,
    # landscape-primary, landscape-secondary, portrait, portrait-primary,
    # portrait-secondary). Requires android.
    #
    # default: the manifest's `orientation`, or unlocked
    android-orientation: ''

    # Status bar color (e.g. "#ffffff"). Requires android.
    #
    # default: the manifest's `theme_color`, or the normal theme color
    android-theme-color: ''

    # A real, signed release .apk instead of the debug one. Requires android plus the four
    # inputs below; fails rather than falling back to a debug-signed build.
    #
    # default: false
    android-release: false

    # Base64-encoded release keystore (`base64 -w0 your.keystore`), typically a secret.
    android-keystore-base64: ''
    # The keystore's store password.
    android-keystore-password: ''
    # The signing key's alias inside the keystore.
    android-key-alias: ''
    # The signing key's own password.
    android-key-password: ''

    # ── iOS (engine v0.7.15, macOS runners only) ─────────────────────────────────
    # Package for iOS: by default the raw .xcodeproj (support/ios/bundle.py + XcodeGen) plus
    # an unsigned iOS Simulator build; with ios-release a signed .ipa.
    #
    # default: false
    ios: false

    # The app's display name. Requires ios.
    #
    # default: "Roves Game"
    ios-app-name: ''

    # The app's bundle identifier (e.g. com.example.mygame). Requires ios.
    #
    # default: "org.roves.game"
    ios-bundle-id: ''

    # Archive and export a signed .ipa through `mach bundle --ios --ios-release` (no raw
    # .xcodeproj in that mode). Requires ios plus the signing inputs below.
    #
    # default: false
    ios-release: false

    # Base64-encoded Apple Distribution certificate + private key (.p12) from your own Apple
    # Developer Program account -- Apple must countersign it, nothing here can produce one.
    ios-certificate-p12-base64: ''
    # The .p12's export password.
    ios-certificate-p12-password: ''
    # Base64-encoded .mobileprovision matching the certificate and bundle ID.
    ios-provisioning-profile-base64: ''
    # Your Apple Developer Program Team ID.
    ios-team-id: ''

    # ── Packaging ────────────────────────────────────────────────────────────────
    # Selects the output folder: the package and its zip are written next to this path
    # (in its parent folder), named after artifact-name.
    #
    # default: roves-bundle-output (so the repo root)
    output: ''

    # Base name for the zip and the folder inside it: "my-game" gives my-game.zip
    # containing my-game/ (macOS: the app bundle my-game.app at the zip root).
    #
    # default: roves-game
    artifact-name: ''
```

## Outputs

| Name | Description |
| --- | --- |
| `bundle-dir` | Absolute path to the unzipped package folder (named `artifact-name`; on macOS the app bundle `artifact-name.app`) |
| `archive-path` | Absolute path to `<artifact-name>.zip` |
| `mcp-enabled` | `'true'` when the package contains the local MCP bridge, else `'false'` |
| `content-layout` | Desktop: `archive` (game packed into archives) or `files` (loose files) |
| `icon-source` | Desktop: where the icons came from, e.g. `window project (game icon.png 512x512); executable project (ICO generated from game icon.png)` |

## Desktop: the CEF player

The desktop package is the Roves CEF player (Chromium Embedded Framework, SDL3, wgpu) built
and published by the engine's newest v0.10.x release. The action picks the asset from the runner and
the inputs, downloads it from
`https://github.com/DRincs-Productions/roves/releases/download/v0.10.N/<asset>` and builds
your package from it:

| Runner | `steam` | `enable-mcp` | Release asset | Your zip contains |
| --- | --- | --- | --- | --- |
| Windows (x64) | `false` | `false` | `roves_shell_windows.zip` | `play.exe`, `play.dll`, `libcef.dll` and the CEF runtime, `game\`, `licenses\`, `SHA256SUMS.txt` |
| Windows (x64) | `true` | `false` | `roves_shell_windows_steam.zip` | the same plus `steam_api64.dll` |
| Windows (x64) | `false` | `true` | `roves_shell_windows_mcp.zip` | the same plus `mcp\` |
| macOS (arm64) | `false` | `false` | `roves_shell_macos.zip` | `<artifact-name>.app` at the zip root, game in `Contents/Resources/game` |
| macOS (arm64) | `true` | `false` | `roves_shell_macos_steam.zip` | the same plus `Contents/MacOS/libsteam_api.dylib` |
| macOS (arm64) | `false` | `true` | `roves_shell_macos_mcp.zip` | the same as standard plus `Contents/Resources/mcp/` |
| Linux (x64) | `false` | `false` | `roves_shell_linux.zip` | the executable, `libcef.so`, `chrome-sandbox`, `game/` |
| Linux (x64) | `true` | `false` | `roves_shell_linux_steam.zip` | the same plus `libsteam_api.so` |
| Linux (x64) | `false` | `true` | `roves_shell_linux_mcp.zip` | the same as standard plus `mcp/` |

What `roves bundle` does with it:

1. **Verify.** Windows: every file against the package's own `SHA256SUMS.txt` (no file
   missing, changed or unlisted). macOS/Linux: the documented files are present (the `.app`'s
   executable, the CEF framework and icon; `libcef.so`, `chrome-sandbox` with its execute
   bit, `icudtl.dat`, `resources.pak`), and the Steam redistributable is present exactly when
   `steam` is `'true'`. With `enable-mcp`, every platform also needs a complete `mcp/` folder.
   A mismatch fails the run.
2. **Add the game.** The release assets are the player shell only (from v0.9.0); `content-dir` is
   copied into `game/` unchanged. The engine files are never modified, except for the icons below.
3. **Apply the project icon** ([Project icon](#project-icon)).
4. **Windows only:** regenerate `SHA256SUMS.txt` (with a player up to v0.9.2, also drop any
   sample-game provenance and add a "game replaced" note to `PROVENANCE.txt`). The player's
   `licenses/` folder (macOS: `Contents/Resources/licenses/`) is kept: ship it with the game.
5. **Zip** one named folder (`<artifact-name>/`, or `<artifact-name>.app/` on macOS). The zip is
   written entry by entry from the release asset, so Unix modes, the setuid `chrome-sandbox` and
   the macOS framework symlinks are kept exactly as published, on every runner.

**Linux sandbox.** Unzipping as a normal user keeps execute bits but not root ownership or the
setuid bit of `chrome-sandbox`. On hosts that restrict unprivileged user namespaces (Ubuntu
23.10+ by default) players or your installer must run
`sudo chown root:root chrome-sandbox && sudo chmod 4755 chrome-sandbox`, otherwise Chromium
stops with "No usable sandbox!". Run the executable from an X11 session or Xwayland, never as
root.

**macOS.** The `.app` is not notarized: Gatekeeper blocks a downloaded copy until the player
allows it, and an app launched from a quarantined location runs translocated. Signing and
notarizing before distribution is your release step.

### Packed game content

By default the game is not copied as loose files: `game/` holds `roves-content.json`,
`code.pack` (every JS chunk, CSS, HTML, JSON and WASM file) and one archive per folder for the
other files, named after its first two levels (`assets-images.pack`, `root.pack` for root files,
at most `max-archive-size` each). The player
memory-maps them and serves files straight from memory, reading ahead the next files of the
same folder, which is faster than loose files. `compression-level` 1-9 makes the download
smaller at some in-game cost the first time each file is read (images, audio, video and fonts
are always stored); `content-layout: files` keeps the loose copy.

### Precompiled effects (`precompile-effects`)

The first time a game draws a new combination of heavy CSS effects (blurs, `backdrop-filter`,
shadows, gradients, masks, blend modes), the GPU compiles the pipelines it needs and a frame
can stall. With `precompile-effects: 'true'` the package gets `game/roves-effects.json`, the
effects found in the build, and the Windows player compiles them at every launch before the
game draws. It is off by default because that work costs CPU at every launch; enable it only
for a game with heavy effects that shows the stall. macOS and Linux ignore it for now.

### Custom startup screen (`splash`)

By default the game opens with the startup screen its `package.json` declares
(`"roves": { "splash": "./splash/splash.ts" }`), else with the Roves loading screen. The input
`splash: src/splash.ts` selects one explicitly: a module written with `defineSplash` from `@drincs/roves-api/splash` (install
`@drincs/roves-api` in the game project). roves-cli bundles it with the images, fonts and
videos it imports into the package. The module chooses the native screen of the first instants
(the Roves screen, a colour, or your own PNG) and then draws its own overlay above the game,
with the loading state and the Roves components at hand. The game's `package.json` must be
found (see `project-dir`). Desktop only; see the wiki page "Custom startup screen".

### MP4 files

The desktop player cannot play the codecs of most MP4 files (H.264, HEVC, AAC). When the build
has some, the action installs ffmpeg for the run, converts them to VP9 and Opus in the package
(same names, your game's code does not change) and shows a warning.

**Better not to rely on it.** It slows down every run, converting twice loses quality, and the
files do not play while you test in the player. Let your build tool convert the media
automatically, already during development, for example with
[AssetPack](https://pixijs.io/assetpack/): see the
[ready-made setup](https://roves.pixi-vn.com/docs/roves-cef#mp4-files).

### Project icon

Your game's icon comes first; the official Roves icon is the fallback. The rules are the
engine's and Roves Packmaster's, implemented by roves-cli in pure JavaScript on every desktop
platform.

- **Window icon** (title bar, taskbar, Dock while running): `icon-png`, else
  `content-dir/icon.png`, else the largest frame of the project ICO (`icon-ico`, else
  `content-dir/icon.ico` or `favicon.ico`). With none, the package has no `icon.png` and the
  player shows the embedded Roves logo.
- **Windows `play.exe`** (Explorer, shortcuts): `icon-ico`, else an ICO generated from the
  PNG above, else `content-dir/icon.ico` or `favicon.ico`, else the Roves icon shipped in the
  package (`roves.ico`). The icon resource of `play.exe` is replaced in place.
- **macOS app icon** (Finder, Launchpad, the Dock before launch): the resolved window PNG
  converted to `.icns` (16-1024 px, never upscaled), replacing the Roves `.icns` the
  `.app`'s `CFBundleIconFile` names. Without a project icon the Roves `.icns` stays.
- **Linux**: only the window icon (`icon.png` next to the executable); the package has no
  `.desktop` entry.

Limits: at most 8 MiB; PNG square, 16-2048 px; ICO valid with a square largest frame of at
least 16 px. An explicit `icon-png`/`icon-ico` that breaks them fails the run; an invalid file
found in `content-dir` is a warning and the next source is tried. The loading screen always
shows the Roves logo. The `icon-source` output reports what was used.

### Mods and DLC

The package carries the game's name and version (from its `package.json`), whether mods are
allowed (`mods`), the libraries the game shares with mods and the official DLC recorded in its
`roves-dlc.json`. `dlc` ships DLC in the `dlc/` folder next to the game:

```yml
- uses: DRincs-Productions/roves-action@v1
  with:
    content-dir: dist
    dlc: |
      dlc-src/chapter-6
      dlc-src/bonus-art
```

Making mods and DLC (`roves mod create`, `roves mod pack`) and sharing libraries such as
`pixi.js` with them: wiki page "Mods and DLC".

### Steam

`steam: 'true'` selects the Steam variant of the same player: the Steamworks redistributable
(`steam_api64.dll`, `libsteam_api.dylib` or `libsteam_api.so`) sits next to the executable and
the game reaches Steam through the Roves host API. The App ID comes from Steam's launch
environment (`SteamAppId`), else a development `steam_appid.txt` next to the executable (put
it in your package yourself for local testing; Steam itself does not need it). Steam missing
or not running is never fatal: the host API answers "unavailable" and the game plays as in
the standard package.

### Local MCP bridge (`enable-mcp`)

Desktop only (Windows, macOS, Linux), default `'false'`. With `'true'` the action packages
`roves_shell_<platform>_mcp.zip`: an AI agent or IDE connected through MCP (Model Context
Protocol) can read the running game's state and console, run JavaScript in the page, click,
press keys and type — useful for automated playtests. The `mcp/` folder sits next to `game/`:
next to `play.exe` on Windows, in `<name>.app/Contents/Resources/` on macOS, next to the
executable on Linux. The bridge opens no network port: it listens only on a local endpoint
(a named pipe on Windows, a unix socket in a private per-user directory on macOS/Linux)
protected by a per-session token, but any program running as the same user can control the
game. MCP is recommended for testing and can also be enabled in desktop releases. The action requires a
complete MCP package (`mcp/enabled`, `mcp/server.mjs`, `mcp/README.md`, the MCP server
dependency and, with a Windows player up to v0.9.2, the MCP section of `PROVENANCE.txt`) and never adds MCP files
itself. With `'false'` the output never contains `mcp/` (no activation marker, no server).
See `mcp/README.md` inside the package for connecting a client. `enable-mcp` with `steam`
(or with `android`/`ios`) fails the run: no such package is published.

## Android and iOS

Both still use the engine's native WebView tooling at **v0.7.15** (a separate pin from the
desktop player): the action checks out that tag and runs `mach bundle --android`, or
`support/ios/bundle.py` + XcodeGen (`ios-release: 'false'`) / `mach bundle --ios --ios-release`.
Nothing is compiled. The action installs the toolchains first (Temurin JDK 17, the Android
SDK command-line tools with `platform-tools`, `platforms;android-37*` and `build-tools;36.0.0`,
Python, uv, and XcodeGen through Homebrew on macOS), then runs `roves android` / `roves ios`
on that checkout; `mach bootstrap` (when `bootstrap` is `'true'`) and the `rustup show`
prefetch are run by the CLI. iOS needs a macOS runner. `steam`, `enable-mcp` and `icon-ico` do not apply; iOS does not support
`icon-png` yet (add the icon in Xcode). Android release signing and iOS signing work as before
(see the `android-*` and `ios-*` inputs).

## Migrating to roves-cli

The packaging moved from this action's own scripts (`cef/assemble.ps1`, `cef/assemble.sh`,
`cef/project_icon.py`, `cef/icns.sh` and the inline mobile steps) to `@drincs/roves-cli`. Inputs
and outputs are unchanged, with these differences:

- **macOS zip layout:** the zip now holds `<artifact-name>.app` at its root (the app bundle
  renamed to your artifact name) instead of `<artifact-name>/roves-cef-macos-gate.app`, and
  `bundle-dir` points at `<artifact-name>.app`. Update scripts that looked inside the folder.
- **`output`** only selects where the package goes (its parent folder); nothing is assembled at
  that path any more, and it is not deleted.
- **`icon-source`** also reports the macOS app icon (`; app icon ...`) on macOS runners.
- **`android-orientation`** is checked against the web manifest vocabulary before the build
  instead of by `mach`.
- **`PROVENANCE.txt`** (Windows players up to v0.9.2) says the game was replaced by
  `@drincs/roves-cli`; later players ship `licenses/` instead. The `play.exe` icon is patched
  by the CLI instead of electron/rcedit; Python/Pillow and rcedit are no longer downloaded on
  desktop runners.
- The action needs Node.js 20.19+ for the CLI: it uses the runner's Node when recent enough
  and otherwise sets up Node 22 itself.

## Migrating to the CEF player

The desktop path no longer downloads the Servo shell (`roves_shell_<platform>.zip` of
v0.7.15) or compiles anything, so every input that configured `mach build` or the Servo
`mach bundle` for desktop is gone. Passing a removed input makes GitHub warn about an
unexpected input; it has no effect.

| Removed input | Replacement |
| --- | --- |
| `advanced-mode`, `release`, `dev`, `production`, `profile`, `target`, `media-stack`, `jobs`, `with-asan`, `with-tsan`, `with-debug-assertions`, `debug-mozjs`, `with-frame-pointer`, `use-crown`, `coverage`, `win-arm64`, `verbose`, `very-verbose`, `build-params`, `bin`, `nightly` | None: the desktop player is prebuilt, with one configuration per platform. |
| `features: steam` | `steam: 'true'` |
| `html-file`, `window-size`, `bundle-params` | None: the player always opens `game/index.html` in its own window. |
| `content-compress`, `content-compression-level`, `content-max-pack-size`, `content-exclude`, `content-boot-include` | None: `game/` holds your files as they are, served by the player. |
| `deb`, `msi`, `dmg`, `package-name`, `package-version` | None yet: the output is a portable zip on every platform. |
| `diagnostic-script` | None. |
| `flavor`, `no-package` | None: they only applied to `mach build`, which Android never ran. |

Other changes:

- `android: 'true'` and `ios: 'true'` no longer need `advanced-mode: 'true'`.
- `icon-png` is now the macOS app icon too, and `icon-ico` also feeds the window icon on
  macOS/Linux when there is no PNG; an explicit invalid icon now fails the run.
- New: `steam`, `enable-mcp`, and the `mcp-enabled`/`icon-source` outputs.
- The `cef-windows/` sub-action (packaging from an engine workflow artifact) was folded into
  this action; use the root action with the release asset instead.
- `@v0` keeps the Servo desktop shell at v0.7.15; the CEF player is `@v1`.

## Tips and Caveats

- Inputs tagged `[roves]` forward to the engine's `mach bundle` (mobile only); the desktop
  inputs are this action's own.
- `content-dir` must contain `index.html` at its root; the run fails early otherwise.
- `output` selects the parent folder of the package; existing `<artifact-name>` outputs there
  are replaced.
- This action does not build your game: run your bundler in an earlier step. It sets up
  Node.js only when the runner's is older than 20.19 (for roves-cli).
- To package outside GitHub Actions, run the same CLI: `npx @drincs/roves-cli bundle -c dist`.

## Releasing this action

Push a `v<major>.<minor>.<patch>` tag (e.g. `v1.0.0`) — see
[`.github/workflows/release.yml`](.github/workflows/release.yml), which creates a GitHub
Release for that tag and force-moves the major-version tag (`v1`) to point at it, so consumers
pinning `uses: DRincs-Productions/roves-action@v1` automatically get every `1.x.y` update.

To also list a release on the [GitHub Marketplace](https://github.com/marketplace?type=actions):
open that release's **Edit release** page and check **"Publish this Action to the GitHub
Marketplace"** — a manual, web-UI-only step (requires org-owner permissions and 2FA on the
publishing account) that this workflow deliberately doesn't attempt to automate. GitHub
validates `action.yml`'s `name`/`description`/`icon`/`color` at that point (`description` in
particular has a hard 125-character limit) — fix and re-release if it flags anything.
