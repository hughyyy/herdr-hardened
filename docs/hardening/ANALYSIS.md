# Network and update surface analysis

Status: snapshot of upstream `herdrdev/herdr` at the fork base.

- Upstream: <https://github.com/herdrdev/herdr>
- Base commit: `fc0f99a5c54e40e60270c4f91c20ebaef03bb924` (`docs: publish preview documentation`, 2026-12-05)
- Crate version at base: `0.9.5` (`Cargo.toml:3`)
- Method: `git show <base>:<path>` + `grep`, plus `cargo metadata` and a cold build.
  Line numbers below are **base-commit** line numbers, not post-hardening numbers.
- Tags: `[V]` observed in code or build output; `[I]` inference from those observations.

## 1. Automatic update and self-update paths

### 1.1 Startup background version check

| Path | Evidence | Behaviour |
|---|---|---|
| Check gate | `src/app/mod.rs:184-189` (`auto_updates_enabled`, `background_update_check_enabled`) | Enabled only for release builds with `policy.background_updates` and `config.update.version_check`. |
| Startup spawn | `src/app/mod.rs:596-607` | Spawns thread `herdr-update-check` → `crate::update::auto_update`. |
| Periodic spawn | `src/app/runtime.rs:97-122` | Re-runs every `AUTO_UPDATE_CHECK_INTERVAL` = 30 min (`src/app/mod.rs:42`). |
| Headless tick | `src/server/headless.rs:3335-3342` | Headless server runs the same check. |
| Implementation | `src/update.rs:2427-2504` (`auto_update`) | Calls `check_latest()`, saves pending release notes, emits `AppEvent::UpdateReady`. |
| Homebrew variant | `src/update.rs:2505-2537` (`auto_update_homebrew`) | Fetches the Homebrew formula API instead of the herdr manifest. |

`[V]` This is the only code path that contacts the network without a user command.

### 1.2 Update endpoints

| Endpoint | Constant | Fetch site |
|---|---|---|
| `https://herdr.dev/latest.json` | `src/update.rs:25` | `src/update.rs:329` → `fetch_json_manifest` |
| `https://herdr.dev/preview.json` | `src/update.rs:26` | `src/update.rs:333` → `fetch_json_manifest` |
| `https://formulae.brew.sh/api/formula/herdr.json` | `src/update.rs:27` | `src/update.rs:626-647` (`check_homebrew_latest`) |

Transport is the `curl` binary, not a Rust HTTP client:
`src/noninteractive_process.rs:10-12` builds `Command::new("curl")`; fetch sites are
`src/update.rs:340` and `src/update.rs:629`. `Cargo.toml` contains no
`reqwest`/`ureq`/`hyper` dependency `[V]`.

### 1.3 Manual `herdr update` (self-update)

| Path | Evidence |
|---|---|
| CLI dispatch | `src/main.rs:580-605`; help text `src/main.rs:616,641` |
| Entry point | `src/update.rs:2183` (`self_update`) |
| Manifest check | `src/update.rs:575-600` (`check_latest`) |
| Binary download (Unix) | `src/update.rs:671-730` (`download_update`, `curl` at 692) |
| Binary replace (Unix) | `src/update.rs:731-764` (`install_downloaded_update`) |
| Windows installer download | `src/update.rs:765-794` (`download_windows_update`, `curl` at 778) |
| Windows installer run | `src/update.rs:795-834` (`install_windows_update_with_installer`, `powershell` at 803) |
| `herdr channel set` auto-runs it | `src/cli.rs:230-243` |

`[V]` This path is user-invoked, but it would replace the hardened fork with an
upstream binary. It is gated in this fork (see `HARDENING.md`).

### 1.4 Fake local update env vars

`src/update.rs:33-35` (`HERDR_FAKE_UPDATE_VERSION`,
`HERDR_FAKE_UPDATE_NOTES_VERSION`) lets `auto_update` inject a fake version and
notes without network. `[V]` The mechanism is test/validation-only; removing the
automatic check removes it too.

## 2. Telemetry, analytics, crash reporting, remote logging

`[V]` No telemetry, analytics, crash-reporting, OTLP/OpenTelemetry, or remote
logging path exists in the base tree:

- `Cargo.toml` has no analytics/telemetry/OTLP/crash-reporter dependency.
- A case-insensitive search of `src/**/*.rs` for
  `telemetry|analytics|sentry|posthog|otlp|opentelemetry|mixpanel|segment.io|crash_report`
  returns only Windows process-table identifiers (`WindowsProcessEntry`).
- Logging is local file logging with rotation: `src/logging.rs:12-33,488-546`.
  There is no uploader or socket sink.
- The socket API (`src/api/server.rs`) is local IPC; its `ping` is a local
  protocol heartbeat (`src/api/schema.rs:46`), not a network ping.

`[I]` Therefore the hardening work does not need to delete a telemetry client;
it must keep the binary from acquiring one, and must remove the update/remote
fetch paths that are the only automatic network traffic.

## 3. Other outbound network paths

| Path | Evidence | Trigger | Classification |
|---|---|---|---|
| Agent detection manifest auto-refresh | `src/detect/manifest_update.rs:168-198` (`auto_update`), catalog `src/detect/manifest_update.rs:16-17`, fetch `:509-556` | Startup + every 30 min via `src/app/mod.rs:608-619`, `src/app/runtime.rs:124-139`, `src/server/headless.rs:3344-3349` | **Automatic**, removed |
| Explicit manifest refresh | `src/cli/server.rs:110` → `check_and_update` | `herdr server update-agent-manifests` | User-invoked, retained |
| Remote host attach/download | `src/remote/attach.rs:46-47,2681-2707,2710-2725,2752-2790` | `herdr remote ...` / saved machine connect | User-invoked |
| Remote SSH/SCP | `src/remote/attach.rs:797,975,1021-1027,3267` | `herdr remote ...` | User-invoked |
| Plugin install/update | `src/cli/plugin.rs:637-657` (`git init/fetch/checkout`) | `herdr plugin install/update` | User-invoked |
| Git status/refresh | `src/app/git_refresh.rs:299`, `src/workspace/git/status.rs:633` | Local `git status`; no fetch | Local only `[V]` |
| Worktree discovery | `src/workspace/git/discovery.rs:622,807` | Local `git` queries | Local only `[V]` |
| Installer scripts | `distribution/install.sh:45,98`, `distribution/install.ps1:255-320,839` | User runs the installer, not the binary | Out of binary scope |

`[I]` The remote attach path is deliberately network-capable — its purpose is to
connect to another machine — so it stays, but it must never be reached by the
default local startup path.

## 4. Remote detection data and manifests

`[V]` Detection rules are bundled at compile time:
`src/detect/manifest.rs:241-262` includes 22 `manifests/*.toml` files via
`include_str!`; `src/detect/manifests/` contains them. A remote manifest cache can
be written to the state directory when the explicit refresh command runs
(`src/detect/manifest_update.rs:389-497`).

`[V]` Normal detection therefore works with no network and no remote manifest.
The only remotely refreshed data is the agent-detection catalog:
`https://herdr.dev/agent-detection/index.toml`
(`src/detect/manifest_update.rs:16`), overridable with
`HERDR_AGENT_DETECTION_MANIFEST_CATALOG_URL` (`:17`).

## 5. Dependency and toolchain pinning at base

| Item | State | Evidence |
|---|---|---|
| `Cargo.lock` | present and tracked; lockfile version 4; 297 packages; no git sources | `Cargo.lock:3`, `grep 'source = "git' Cargo.lock` (empty) `[V]` |
| Rust toolchain | pinned `1.96.1`, components clippy+rustfmt | `rust-toolchain.toml:1-3` |
| `portable-pty` | exact `=0.9.0` + path patch | `Cargo.toml:39,57-58`; `vendor/portable-pty` |
| `libghostty-vt` | vendored source, pinned commit | `vendor/libghostty-vt.vendor.json` → `44f2a44df7e8c4a0c6df3f7d872ef3d7ead88e51`; `vendor/libghostty-vt/VERSION` → `1.3.2-HEAD-+44f2a44df` |
| Zig | build requires exactly `0.16.0`; not vendored in-tree | `crates/ghostty-vt/build.rs:72-116`; `vendor/libghostty-vt/build.zig.zon:6` |
| Zig dependencies | `zig build` fetches pinned tarballs at build time | `vendor/libghostty-vt/build.zig.zon:14-129` (`translate_c`, `libxev`, `vaxis`, `z2d`, `uucode`, Wayland, fonts, …) |
| Zig build outputs | `vendor/libghostty-vt/.zig-cache/`, `vendor/libghostty-vt/zig-pkg/` ignored by the vendored `.gitignore` | `vendor/libghostty-vt/.gitignore:11,14` |
| Nix | `flake.lock` pins inputs | `flake.lock` |

`[V]` A cold `cargo build --locked` with Zig 0.16.0 on this machine populated the
Zig global cache at `~/.cache/zig` (~100 MB). `[I]` A first build without network
therefore needs either a prepopulated Zig cache or pre-fetched `zig-pkg`
directory; the Cargo side is satisfied by a prepopulated `~/.cargo/registry`.

## 6. Tests and smoke commands covering update/network behaviour

| Test / command | Evidence |
|---|---|
| Update manifest parsing / channel selection | `src/update.rs:3900-4250` (base test module) |
| Homebrew formula parsing | `src/update.rs:3184-3246` |
| Fake update notes | `src/update.rs:3263-3285` |
| Self-update arg parsing | `src/update.rs:3293` |
| Manifest auto-update cache reload (3 tests) | `src/detect/manifest_update.rs:677,743,809` |
| Startup/reload gating | `src/app/mod.rs:1785-1820,3196-3210`; `src/server/headless/tests/mod.rs:186,6266` |
| Fake release notes UI | `src/app/mod.rs:1591-1700` |
| Installer smoke | `scripts/windows_install_conpty_package_test.ps1:180-196,310,592` |
| Release perf smoke (downloads a release) | `scripts/release_perf_smoke.sh:42` |

`[V]` No test asserts that the binary makes no network calls; the hardening
verification therefore relies on static path inspection plus a runtime
`strace`-style check documented in `HARDENING.md`.

## 7. Residual observations

- `src/cli/status.rs:364-370` reports update state from the local server status
  only; it does not itself fetch. `[V]`
- `src/product_announcements.rs` and `src/release_notes.rs` read local JSON
  written by a previous update check; they do not fetch. `[V]`
- `src/remote.rs` is local attach orchestration; SSH/SCP and remote downloads
  live in `src/remote/attach.rs` and are user-invoked. `[V]`
- Upstream `README.md` and `distribution/*` document `curl | sh` installs; they
  are not executed by the binary. `[V]`
