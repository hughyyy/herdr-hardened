# Hardening plan

Companion to `ANALYSIS.md`. Base commit
`fc0f99a5c54e40e60270c4f91c20ebaef03bb924`.

## Goal

Produce a local-first herdr build that:

1. never initiates network traffic on startup or in the background;
2. never checks for, downloads, or installs updates automatically;
3. uses only bundled agent-detection data during normal operation;
4. keeps the local socket API, workspace/pane semantics, agent lifecycle
   reporting, and Astro Harness/omp compatibility unchanged;
5. builds reproducibly from a pinned toolchain and lockfile.

Non-goals (from the task): new harness features, protocol changes, release
binaries/tags, changes to upstream or to the installed `~/.local/bin/herdr`.

## Decisions

| # | Decision | Rationale |
|---|---|---|
| D1 | Delete the background version check (`update::auto_update`, `auto_update_homebrew`) and all its scheduling | The check is the only non-user-invoked network traffic. Deleting the scheduler and the implementation is stronger and simpler than a config default. |
| D2 | Delete the background detection-manifest check (`manifest_update::auto_update`) and its scheduler | Same reason; bundled manifests already cover normal operation. |
| D3 | Keep `herdr server update-agent-manifests` as the only manifest refresh path | It is explicit, already implemented, and useful for users who opt into fresher detection rules. Documented as network-capable. |
| D4 | Keep `herdr update` but gate it behind `HERDR_HARDENED_ALLOW_UPSTREAM_SELF_UPDATE=1` | The command is inherently manual, but in this fork it would replace the hardened binary with upstream. A visible, documented opt-in preserves choice without a footgun. |
| D5 | Stop `herdr channel set` from triggering a self-update | It must not silently perform the D4 action. It now records the channel and tells the user to rebuild. |
| D6 | Keep `[update]` config keys, default both checks to `false`, and document them as inert | Removing keys would make existing configs emit unknown-key diagnostics; keeping them preserves drop-in behaviour. |
| D7 | Keep the user-invoked remote/SSH and plugin-git paths | They are the product's explicit remote and plugin functionality, not background traffic. Listed in `HARDENING.md`. |
| D8 | Keep `Cargo.lock`, `rust-toolchain.toml`, vendored `portable-pty`/`libghostty-vt` untouched; pin Zig 0.16.0 locally and document its cache | Reproducibility without adding unpinned dependencies. |
| D9 | Do not modify the upstream protocol or UI beyond removing update-check wiring | Runtime compatibility is a hard requirement. The `UpdateReady` and `AgentDetectionManifestsUpdated` event variants stay for event/UI compatibility but are no longer emitted by production code. |
| D10 | Preserve Apache-2.0 `LICENSE`, upstream README/navigation, and upstream attribution; add `VENDOR.md` and a README section | Licence and provenance obligations; minimal doc churn. |

## Work breakdown

### Phase 1 — remove automatic checks

- `src/app/mod.rs`: delete `AUTO_UPDATE_CHECK_INTERVAL`, `background_updates`
  policy field, the four update scheduler fields, the two gate helpers, the
  startup spawn block, and the reload-time scheduling block.
- `src/app/runtime.rs`: delete `run_auto_update_check` and
  `run_agent_manifest_update_check`; drop their deadlines.
- `src/server/headless.rs`: remove both headless ticks.
- `src/update.rs`: delete `auto_update`, `auto_update_homebrew`, the Homebrew
  formula/API fetchers, and the fake-update env helpers plus their tests.
- `src/detect/manifest_update.rs`: delete `auto_update` and its three tests;
  keep `check_and_update` for the explicit CLI command.

### Phase 2 — gate manual self-update

- Add `ALLOW_UPSTREAM_SELF_UPDATE_ENV` and an early guard in `self_update`.
- `src/cli.rs`: `herdr channel set` records the channel and returns without
  invoking self-update.
- Add a unit test that the guard rejects by default.

### Phase 3 — configuration and documentation

- `src/config/model.rs`: defaults `version_check = false`,
  `manifest_check = false`; comments mark them compatibility-only.
- `src/main.rs` embedded config template: same wording.
- `src/events.rs`: retain the two event variants with `dead_code` annotations
  and comments explaining they are no longer produced.
- `README.md`: hardening section + build/test instructions.
- `VENDOR.md`, `docs/hardening/{ANALYSIS,PLAN,HARDENING}.md`.
- `.gitignore`: whitelist `docs/hardening/` (upstream ignores `/docs/*`).

### Phase 4 — pin and verify

- Rust 1.96.1 (already pinned; installed via rustup).
- Zig 0.16.0 from ziglang.org, SHA-256 verified, installed at
  `~/.local/opt/zig-0.16.0`, exposed as `~/.local/bin/zig`.
- `cargo build --locked`, then `cargo build --locked --offline`.
- `cargo test --locked` (full suite) and targeted tests for removed/gated paths.
- `target/debug/herdr --version`.
- Static proof: no `herdr.dev`/`formulae.brew.sh` literals in production update
  scheduling; only the explicit update/manifest/remote paths remain.

## Acceptance mapping

| Task acceptance item | How it is met |
|---|---|
| Clean status | Single commit after all edits; `git status --short` empty. |
| VENDOR + docs | `VENDOR.md`, `docs/hardening/ANALYSIS.md`, `PLAN.md`, `HARDENING.md`. |
| Update/telemetry paths removed or hard-disabled | Automatic schedulers and implementations deleted; self-update guarded; HARDENING enumerates remaining network calls. |
| Pinned build/test | `cargo test --locked` with 1.96.1 + Zig 0.16.0; `--version` check. |
| Public remote | `hughyyy/herdr-hardened`, public, `master` HEAD == local commit. |

## Risks

| Risk | Mitigation |
|---|---|
| Deleting scheduler fields breaks tests or headless timing | Update affected tests; run full suite. |
| `dead_code` warnings become errors under upstream CI lints | Annotate intentionally retained event variants; keep build warning-free apart from the upstream `build.rs` notice. |
| Users expect `herdr update` to work | Explicit error text + README/HARDENING instructions; opt-in env documented. |
| Zig deps fetched on first build | Document `~/.cache/zig` / `zig-pkg` prerequisites; prove offline after warm cache. |
| Stale local release-notes JSON from a previous upstream run shows an update toast | No network and no auto install; documented residual. `herdr update` will refuse without the opt-in. |
