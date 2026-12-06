# VENDOR — herdr-hardened

This repository is a **modified fork** of the upstream herdr project.

| Field | Value |
|---|---|
| Upstream | <https://github.com/herdrdev/herdr> |
| Upstream branch | `master` |
| Base commit | `fc0f99a5c54e40e60270c4f91c20ebaef03bb924` |
| Base commit subject | `docs: publish preview documentation` (2026-12-05) |
| Upstream crate version at base | `0.9.5` |
| Fork remote | <https://github.com/hughyyy/herdr-hardened> |
| Licence | Apache License 2.0 — see [`LICENSE`](LICENSE); upstream notices are preserved |
| Fork purpose | Local-first, no-telemetry, no-auto-update, pinned-dependency build |

## What is different from upstream

The complete inventory is in [`docs/hardening/ANALYSIS.md`](docs/hardening/ANALYSIS.md)
and the final behaviour in [`docs/hardening/HARDENING.md`](docs/hardening/HARDENING.md).
Summary:

- Background version checks and background agent-detection manifest checks are
  removed (`update::auto_update*`, `detect::manifest_update::auto_update`, and
  all scheduling/wiring).
- `herdr update` (upstream self-update) is disabled unless
  `HERDR_HARDENED_ALLOW_UPSTREAM_SELF_UPDATE=1` is set explicitly.
- `herdr channel set` no longer runs a self-update.
- `[update] version_check` and `[update] manifest_check` default to `false` and
  are accepted only for config compatibility.
- Agent detection uses the bundled `src/detect/manifests/*.toml` data. The
  explicit `herdr server update-agent-manifests` command is the only refresh
  path.
- No telemetry, analytics, crash reporting, OTLP, or remote logging exists in
  upstream and none was added.
- One integration test's shell-initialization delay was widened from 2.3 s to
  3.0 s (`tests/cli/agents.rs`) so it stays deterministic against the CLI's 2 s
  retry window under load. No product behaviour changed.

No upstream commits were squashed or rewritten. Changes are additive commits on
top of the base commit.

## Pinned build inputs

| Input | Pin |
|---|---|
| Rust | `1.96.1` (`rust-toolchain.toml`; rustc `31fca3adb 2026-06-26`) |
| Cargo lockfile | `Cargo.lock` (version 4, 297 packages, no git sources) |
| Zig | `0.16.0`, official tarball SHA-256 `70e49664a74374b48b51e6f3fdfbf437f6395d42509050588bd49abe52ba3d00` |
| libghostty-vt | vendored source, upstream commit `44f2a44df7e8c4a0c6df3f7d872ef3d7ead88e51`, version `1.3.2-HEAD-+44f2a44df` |
| portable-pty | crates.io `=0.9.0` with local patch in `vendor/portable-pty` |

The local Zig used for verified builds is `~/.local/opt/zig-0.16.0/zig`; set
`ZIG` to that path (or any Zig 0.16.0 binary) when building.

## Remotes

```sh
git remote -v
# origin    https://github.com/hughyyy/herdr-hardened.git (fetch/push)
# upstream  https://github.com/herdrdev/herdr.git       (fetch/push)
```

Do not push to `upstream`. To pull upstream changes:

```sh
git fetch upstream master
git merge upstream/master   # resolve hardening conflicts deliberately
```

Upstream vendored patches (`vendor/portable-pty.patches.md`,
`vendor/libghostty-vt.patches.md`) are unchanged by this fork.
