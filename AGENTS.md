# Quick Spotify

## Runtime & Architecture

- Dual-mode layout: Omarchy 4 loads root `Service.qml`, `BarWidget.qml`, and `Panel.qml` via `manifest.json` (`quickshell.spotify`); `standalone/shell.qml` wraps those same root files and provides bundled MIT `qs.Commons` and `qs.Ui` modules (live theme watched from `~/.config/quick-spotify/colors.toml`, falling back to `~/.local/state/omarchy/current/theme/colors.toml`).
- Zero symlinks are allowed anywhere inside the plugin tree (enforced by `standalone/validate-manifest.sh` and `omarchy plugin validate`).
- Run `./standalone/bin/quick-spotify daemon` from the checkout for foreground logs. The launcher stages root `.qml`/`.js`, `standalone/{Commons,Ui}`, and `standalone/shell.qml` under `${XDG_CACHE_HOME:-$HOME/.cache}/quick-spotify/shell`, exports `QUICK_SPOTIFY_ROOT` (so `Service.qml` resolves `scripts/`, `systemd/`, and `config/` in the checkout) and `QS_APP_ID=quick-spotify` (so Wayland bars/docks match `quick-spotify.desktop` instead of `org.quickshell`). Run `./standalone/bin/quick-spotify restart` after source edits to restage a running background host.
- New settings must be wired in three places: Omarchy defaults/schema in `manifest.json`, the allowlist/fallbacks in `Service.qml`, and standalone defaults in `standalone/shell.qml` (some defaults intentionally differ by host).
- `SpotifyApi.qml` routes login, browsing, and Web-API-shaped requests through `NativeSession.qml` → `backend/src/spotify/router.rs` (`omarchy-spotify-backend session` over stdin/stdout). `AuthManager.qml` is the legacy OAuth path and remains tested separately.
- The same Rust binary can still run as the legacy `omarchy-spotify.service` playback daemon (MPRIS + `BackendClient.qml` over the versioned Unix socket; see `docs/BACKEND_PROTOCOL.md`), **but Spotify has retired legacy `librespot`/eSDK v1 audio keys (`error audio key 0 1`)**, so built-in `librespot`/`spotifyd` local audio playback no longer works. Keep the legacy daemon/socket paths passing tests, while treating **Spotify Soloist** as the working local playback receiver (and `omarchy-spotify-backend session` as the active login/browse/search/Connect backend).

## Soloist & MPRIS2

- **Local playback requires Spotify Soloist** (the legacy `librespot`/`spotifyd` receivers fail with `error audio key 0 1`). Managed Soloist support lives in `SoloistManager.qml`, `scripts/soloist-runtime.sh`, `systemd/quick-spotify-soloist.service` (`Conflicts=omarchy-spotify.service`), and runtime files under `~/.local/lib/quick-spotify/`.
- `SoloistManager.qml` streams `soloist ctl trace` (normalized via `Api.parseSoloistTraceLine` / `Api.soloistEventToWebApiPayload` into `Service.applyPlaybackState`) and dispatches active Soloist transport/volume commands directly via `soloist ctl` (`soloistPlaybackActive` in `Service.qml`).
- Always guard `Api.isLocalPlaybackDevice(...)` in `Service.qml` with `builtInReceiverEnabled`. Without that guard, Soloist sharing `deviceName` is misclassified as the disabled built-in `spotifyd` MPRIS daemon (`remotePlaybackIsLocal = true` → `useRemotePlayback = false`), leaving the UI blank.
- `soloist setup-api-key` stores credentials under `~/.local/share/soloist/credentials/`. Always tighten permissions with `chmod -R u+rwX,go=` (never `chmod 600` on globbed entries, which strips `+x` from subdirectories). Soloist `1.4+` uses DPoP-bound Connect auth and requires one initial transfer from an official Spotify client to persist `~/.local/share/soloist/settings`.
- `run-soloist` spawns `scripts/soloist-mpris-bridge.py` (`org.mpris.MediaPlayer2.quick_spotify`, Python + PyGObject `gi.repository.Gio`) alongside `soloist` so desktop bars, lock screens, and `XF86Audio*` media keys work when the UI is closed. Keep its D-Bus name/identity free of `spotifyd` and `librespot` so `Service.qml`'s `isSpotifyd()` does not treat it as the built-in daemon.

## QML & Quickshell Gotchas

- **Qt 6.12 `Color` shadowing**: `QtQuick` exposes a built-in `Color` gadget in Qt 6.12+ that shadows `qs.Commons`'s `Color` singleton. Always qualify palette accesses as `Theme.Color.*` (`import qs.Commons as Theme`) in UI/QML files and `Self.Color.*` (`import "." as Self`) inside `standalone/Commons/`.
- **Quickshell scanner & CLI**: Quickshell blocks relative imports outside `-p` (`qs-blackhole`), so keep staging in `standalone/bin/quick-spotify` rather than importing `..` directly. `qs ipc` requires `-p` after `ipc` (`qs ipc -p "$SHELL_DIR" call quick.spotify <method>`). `StdioCollector.text` is read-only — never assign to it.

## Verification

- Full CI suite: `CARGO_TARGET_DIR="${XDG_CACHE_HOME:-$HOME/.cache}/omarchy-spotify/target" bash scripts/test.sh`. It skips Rust if `cargo` is absent; with `cargo` it runs `fmt --check` → `--locked` tests → `--locked` Clippy (`-D warnings`). Use the toolchain in `rust-toolchain.toml` with PulseAudio/OpenSSL dev libs and `pkg-config`.
- Targeted runs:
  - Rust: `cargo test --manifest-path backend/Cargo.toml --locked <filter>`
  - Qt Quick: `PATH="/usr/lib/qt6/bin:$PATH" QT_QPA_PLATFORM=offscreen qmltestrunner -input tests/tst_spotify_api.qml -import "$PWD" -o -,txt`
  - Python helpers: `PYTHONDONTWRITEBYTECODE=1 python3 tests/test_connect_helper.py` (also `test_oauth_listener.py`, `test_soloist_mpris_bridge.py`)
  - Shell & manifest: `bash standalone/validate-manifest.sh .` and `bash tests/test-scripts.sh`
  - Quickshell integration: `bash scripts/test-quickshell.sh` (uses `qs` + `dbus-run-session`; `WAYLAND_DISPLAY` is required to exercise panel and widget smoke tests)
- Add every new root `.qml`/`.js` file to the explicit `qmllint` invocation in `scripts/test.sh`. Lint and app smoke prefer `/usr/share/omarchy/shell` modules when installed, otherwise `standalone/{Commons,Ui}`.
- CI fails if `QtWebEngine`, `WebEngineView`, `WebView`, `playerctl`, or `node_modules` appear anywhere (including comments) in `*.qml`, `*.js`, `*.sh`, or `*.service` files (excluding `scripts/test.sh`).
- `tests/test-scripts.sh` asserts the exact heading `^## Remove it completely$` in `README.md`, key `manifest.json` defaults, and `standalone/validate-manifest.sh` checks.

## Backend Builds & Releases

- Keep `CARGO_TARGET_DIR` outside the plugin tree when building or testing a loaded checkout: Omarchy reloads on writes and can interrupt builds. `OMARCHY_SPOTIFY_BUILD_FROM_SOURCE=1 ./scripts/build-backend.sh` builds in the XDG cache and installs into `~/.local/lib/omarchy-spotify` (override with `OMARCHY_SPOTIFY_RUNTIME_DIR`).
- See `docs/RELEASING.md` for version bumps and tags; keep `manifest.json`, the standalone manifest version in `standalone/shell.qml`, and the fixture tag in `tests/test-scripts.sh` aligned. Release binaries stay out of Git.
