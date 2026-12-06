# Hardening behaviour — herdr-hardened

Base: upstream `herdrdev/herdr@fc0f99a5c54e40e60270c4f91c20ebaef03bb924`
(crate `0.9.5`). See [`ANALYSIS.md`](ANALYSIS.md), [`PLAN.md`](PLAN.md), and
[`../../VENDOR.md`](../../VENDOR.md).

## 1. Final behaviour

- **Local-first by default.** The default binary does not start an update check,
  a manifest check, a telemetry upload, a crash report, or any other background
  network activity. The detection rules and everything else needed for normal
  operation are bundled at compile time.
- **No automatic update.** The background version check and its periodic
  re-check are removed, not merely defaulted off:
  - `update::auto_update` / `auto_update_homebrew` are gone;
  - the startup and 30-minute schedulers are gone;
  - the headless-server ticks are gone.
- **Manual self-update is opt-in and off by default.** `herdr update` returns
  `self-update is disabled in herdr-hardened; …` unless
  `HERDR_HARDENED_ALLOW_UPSTREAM_SELF_UPDATE=1` is set. That env var is the
  documented escape hatch for users who deliberately want to replace this fork
  with upstream herdr. It is never set by this repository or by any code path.
- **`herdr channel set` no longer updates.** It writes the channel and prints
  that herdr-hardened does not self-update.
- **No remote manifests by default.** Background agent-detection refresh is
  removed. `herdr server update-agent-manifests` remains as an explicit,
  user-invoked refresh; without it the bundled manifests apply.
- **Runtime compatibility preserved.** The socket API, protocol version,
  workspace/pane semantics, agent lifecycle events, and CLI surface are
  unchanged except for the update behaviour above. The
  `AppEvent::UpdateReady` and `AppEvent::AgentDetectionManifestsUpdated`
  variants remain for event/UI compatibility but are not emitted by production
  code.
- **Configuration compatibility.** `[update] channel`, `version_check`, and
  `manifest_check` are still parsed. Both checks default to `false` and are
  documented as inert in this fork.

## 2. Disabled or removed paths

| Path | Before (base) | After |
|---|---|---|
| Startup version check | `src/app/mod.rs:596-607` (base) | deleted; `src/app/mod.rs:578-581` documents the absence |
| 30-minute re-check | `src/app/runtime.rs:97-122` (base) | deleted |
| Headless version check tick | `src/server/headless.rs:3335-3342` (base) | deleted |
| `update::auto_update` | `src/update.rs:2427-2504` (base) | deleted |
| `update::auto_update_homebrew` + Homebrew API fetch | `src/update.rs:2505-2537`, `:626-647` (base) | deleted |
| Fake update env vars | `src/update.rs:33-35` (base) | deleted |
| Startup manifest check | `src/app/mod.rs:608-619` (base) | deleted |
| 30-minute manifest re-check | `src/app/runtime.rs:124-139` (base) | deleted |
| Headless manifest tick | `src/server/headless.rs:3344-3349` (base) | deleted |
| `manifest_update::auto_update` | `src/detect/manifest_update.rs:168-198` (base) | deleted |
| Self-update default | `src/update.rs:2183` (base) | guarded at `src/update.rs:2119-2126` |
| `channel set` auto-update | `src/cli.rs:230-243` (base) | replaced by a message at `src/cli.rs:236-239` |

Static proof:

```sh
grep -rn 'auto_update\|herdr-update-check\|herdr-manifest-check' src   # no matches
grep -rn 'STABLE_UPDATE_MANIFEST_URL\|PREVIEW_UPDATE_MANIFEST_URL' src
# only src/update.rs (opt-in self-update) and src/remote/attach.rs (user-invoked remote)
```

## 3. Remaining network calls (all explicit)

| Command / trigger | Code | What it contacts | Preconditions |
|---|---|---|---|
| `herdr update` | `src/update.rs:2119` guard; endpoints `:28-29`; fetch `:311-330`; download `:599-620`, `:693-706`; Windows installer `:723` | `herdr.dev/latest.json`, `herdr.dev/preview.json`, release asset URL, `powershell` on Windows | `HERDR_HARDENED_ALLOW_UPSTREAM_SELF_UPDATE=1` (explicit) |
| `herdr server update-agent-manifests` | `src/cli/server.rs:110` → `src/detect/manifest_update.rs:205` → fetch `:479` | `herdr.dev/agent-detection/index.toml` (or `HERDR_AGENT_DETECTION_MANIFEST_CATALOG_URL`) | explicit command |
| `herdr remote …` / saved machine attach | `src/remote/attach.rs:2681`, `:2710`, `:2776`; ssh/scp at `:797,975,1021-1027,3267` | remote host, `herdr.dev` manifest + release asset when a matching remote binary must be installed | explicit remote command |
| `herdr plugin install/update …` | `src/cli/plugin.rs:646-657` | plugin's git remote (`git fetch`/`checkout`) | explicit plugin command |

`herdr.dev` literals still exist in those explicit paths by design. There is no
code path that reaches them from startup, the TUI main loop, the headless loop,
or config reload.

## 4. Telemetry and crash reporting

`[V]` None exists upstream and none was added:

- A tree-wide search of tracked files for
  `telemetry|analytics|sentry|posthog|mixpanel|amplitude|segment.io|opentelemetry|otlp|datadog|newrelic|bugsnag|rollbar|crashpad|crash_report|usage_report`
  matches only this documentation and unrelated identifiers (`MapsEntry`,
  `scrollbar`). `Cargo.lock` contains no telemetry/crash-reporter crate.
- Logging is local rotated file logging (`src/logging.rs`); there is no
  uploader or socket sink. The socket API `ping` is local IPC.
- **Vendored Ghostty nuance:** `vendor/libghostty-vt` contains Ghostty's
  `pkg/sentry` source and `crash.sentry.thread_state` hooks in
  `src/Surface.zig`, but Herdr builds only the VT library
  (`-Demit-lib-vt`). The resulting `libghostty-vt.a` has **0 Sentry symbols**,
  and the final binary has no Sentry symbols or DSN (`ingest.sentry.io`).
  The package is not compiled, initialised, or reachable from Herdr.
- Runtime check: with a logging `curl` shim first on `PATH`, starting the
  server, creating a workspace, and listing panes produced **0 curl
  invocations** and no update/manifest log lines.

## 5. Update policy

1. This fork is updated by rebuilding from this repository (or a package built
   from it). It does not update itself.
2. `herdr update` is intentionally inert by default and says so.
3. Users who explicitly want upstream herdr may set
   `HERDR_HARDENED_ALLOW_UPSTREAM_SELF_UPDATE=1`; this replaces the hardened
   binary and is not supported as a way to stay hardened.
4. Detection manifests are frozen at the version bundled in the commit. The
   explicit `update-agent-manifests` command is the opt-in refresh.

## 6. Build and toolchain pins

| Input | Pin / location |
|---|---|
| Rust | `1.96.1`, `rust-toolchain.toml`; verified `rustc 1.96.1 (31fca3adb 2026-06-26)` |
| Cargo | `cargo 1.96.1 (356927216 2026-06-26)` |
| Lockfile | `Cargo.lock` version 4, 297 packages, no git sources |
| Zig | `0.16.0`; official tarball SHA-256 `70e49664a74374b48b51e6f3fdfbf437f6395d42509050588bd49abe52ba3d00`; local path `~/.local/opt/zig-0.16.0/zig` |
| libghostty-vt | vendored commit `44f2a44df7e8c4a0c6df3f7d872ef3d7ead88e51`, version `1.3.2-HEAD-+44f2a44df` |
| portable-pty | `=0.9.0` with local patch (`vendor/portable-pty`) |

Build:

```sh
export ZIG=$HOME/.local/opt/zig-0.16.0/zig
cargo build --locked
```

### Offline build prerequisites

- `~/.cargo/registry` populated for every `Cargo.lock` package; `cargo fetch --locked`
  while online is the simplest prepopulation step.
- Zig global cache populated (`~/.cache/zig`, ~100 MB after a cold build) **or**
  a prepopulated `vendor/libghostty-vt/zig-pkg/` directory, because
  `vendor/libghostty-vt/build.zig.zon` fetches pinned tarballs at build time.
- Then `cargo build --locked --offline` works; this was verified after the cold
  Build described in §7.

`target/` and the vendored Zig caches are ignored (`.gitignore:1`,
`vendor/libghostty-vt/.gitignore:11,14`).

## 7. Verification

> Recorded on the build host: Linux x86_64, 24 vCPU, rustc/cargo `1.96.1`,
> Zig `0.16.0`, with `ZIG=$HOME/.local/opt/zig-0.16.0/zig`.

| Check | Command | Result |
|---|---|---|
| Pinned build | `cargo build --locked` | success |
| Offline build | `cargo build --locked --offline` | success (warm cargo registry + Zig cache; see §6) |
| Full test suite | `cargo nextest run --locked -j 8 --no-fail-fast` | **4138 passed, 0 failed, 17 skipped** |
| Formatting | `cargo fmt --check` | clean |
| Lints | `cargo clippy --all-targets --locked -- -Dwarnings` | clean |
| Binary version | `./target/debug/herdr --version` | `herdr 0.9.5` |
| Self-update gate | `./target/debug/herdr update` | exit 1, `self-update is disabled in herdr-hardened; …` |
| Maintenance (Python) | `python3 -m unittest scripts.test_*` | 150 tests OK |
| Docs contract | `bun test ./scripts/docs` | 7 pass |
| Release workflow tests | `bun test scripts/release-workflows.test.ts` | 4 pass; 1 environment skip/fail because `just` is not installed on the build host (the test shells out to `just --dry-run`) |

Notes:

- The first full-suite run showed one load-dependent failure in
  `agent_start_stops_retrying_when_the_pane_shell_stays_busy`: its 2.3 s shell
  delay has only a 0.3 s margin over the CLI's 2 s retry window, and under load
  the final retry can land after the shell becomes ready. The test now uses
  3.0 s (same behaviour under test, deterministic timing). Isolated reruns were
  green before and after; the full suite is green after the change.
- The static checks in §2/§3 were run against the final commit.
- The base commit in a separate worktree (`/tmp/herdr-base-fc0f99a`, not part of
  this repo) passed 4149/4149 with the same nextest profile, confirming the
  harness itself is sound on this host.

## 8. Residual risks

1. **Opt-in self-update replaces the fork.** Setting
   `HERDR_HARDENED_ALLOW_UPSTREAM_SELF_UPDATE=1` downloads and installs upstream
   herdr. This is deliberate and documented.
2. **Explicit remote paths are network-capable.** `herdr remote`,
   `herdr plugin`, and `herdr server update-agent-manifests` can contact the
   network when the user asks them to. They are not sandboxed or blocked at the
   process level.
3. **Cold-cache builds need network for Zig dependencies** (`deps.files.ghostty.org`,
   `codeberg.org`). The Cargo side is pinned by `Cargo.lock`; the Zig side is
   pinned by URL + hash in `vendor/libghostty-vt/build.zig.zon`.
4. **Stale local release notes.** A previous upstream run may have left
   `release-notes.json` in the herdr config directory. The UI may show those
   notes, but no network check or install occurs; `herdr update` refuses without
   the opt-in.
5. **Platform coverage.** Verification was performed on Linux x86_64. The
   Windows/macOS-specific update-install code is retained behind the opt-in gate
   but was not compiled or executed on those targets here. The removed scheduler
   fields were platform-independent.
6. **No OS-level egress firewall.** Hardening is at the application level; a
   hostile environment should also block egress at the host/firewall level.
