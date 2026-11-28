# Repository Snapshot Artifact — agent-desktop v1.3.1

run_id: ARCH-2026-11-29-001

## 1. Source identity

| Field | Value | Evidence |
|---|---|---|
| Repository | `https://github.com/vercel-labs/agent-desktop.git` | job_manifest |
| Ref | tag `v1.3.1`, detached HEAD | `git describe --tags --always` → `v1.3.1` |
| Commit | `b0b7277bea09b770ef9d1fb45aad667bc432cd57` | `git rev-parse HEAD` |
| Commit time | 2026-11-13 12:36:59 -0800 | `git log -1 --date=iso` |
| Author / subject | Lahfir / `chore(release): 1.3.1 (#680)` | `git log -1` |
| Shallow clone | true | `git rev-parse --is-shallow-repository` |
| Worktree size | 112 MB | `du -sh .` |
| Tracked files | 3,798 | `git ls-files | wc -l` |
| Native package version | 1.3.1 | `Cargo.toml:12`; npm metadata from Job Selection |
| License | Apache-2.0 | `Cargo.toml:11`, `README.md` badge |

Working tree was clean at inspection. No install, build, or test execution was performed. The repository was not modified.

## 2. Language and build shape

- Rust workspace, edition 2024, `rust-version = 1.89`, resolver 2 (`Cargo.toml:1-12`).
- Workspace members: `crates/core`, `crates/macos`, `crates/windows`, `crates/linux`, `crates/ffi`, `src` (`Cargo.toml:2`).
- Release profile: `opt-level = "z"`, fat LTO, one codegen unit, stripped, `panic = "abort"` (`Cargo.toml:37-42`). Core and macOS packages override to `opt-level = 3` (`Cargo.toml:44-48`).
- 2,825 tracked `.rs` files; 201 JSON, 171 PowerShell, 166 Python, 77 Markdown, 57 shell, 42 MDX.
- `crates/core/src` + `crates/core/examples` + `src` + `tests` total 105,891 lines of Rust.
- 2,464 occurrences of `#[test]` / `#[tokio::test]` (annotation count, not a unique test-function count).
- No async runtime dependency in core: core depends on serde, serde_json, thiserror, tracing, rustc-hash, base64, libc, smallvec only (`crates/core/Cargo.toml:10-18`). The binary adds clap and tracing-subscriber (`src/Cargo.toml:10-17`).

## 3. Entrypoints and process model

- Binary entry `src/main.rs:35`. `run_command()` first offers the process to a cursor-overlay child (`src/main.rs:43-49`), then macOS permission helpers (`src/main.rs:50-59`), then parses the root command (`src/main.rs:84-90`).
- `mcp` is not a `Commands` variant; it is attached to the clap root and short-circuits before normal dispatch (`src/main.rs:88-90`, `src/main.rs:124-127`).
- Normal path: parse `Cli`, build `CommandContext` with `with_headed(cli.interaction.headed)`, attach wait selector, resolve `--agent-id`/env, then dispatch (`src/main.rs:186-205`).
- Platform adapter is selected at compile time by `#[cfg(target_os)]` in `build_adapter()` (`src/main.rs:358-377`). FFI has a parallel selector (`crates/ffi/src/adapter.rs:103-128`).
- Core is platform-independent: `PlatformAdapter: ObservationOps + ActionOps + InputOps + SystemOps` (`crates/core/src/adapter/mod.rs:39`); every operation defaults to `not_supported` (e.g. `crates/core/src/adapter/system.rs:11-25`).
- Dependency inversion is enforced by workspace structure and CI (`AGENTS.md` architecture section; `Cargo.toml:2`; target-gated deps in `src/Cargo.toml:19-30`).

## 4. Core module map

| Area | Path | Role |
|---|---|---|
| Adapter contracts | `crates/core/src/adapter/{observation,actions,input,system}.rs` | Trait split; all platform behavior enters here |
| Snapshot build | `crates/core/src/snapshot/mod.rs` | Resolve owner, capture whole window, allocate refs, persist refmap |
| Ref token grammar | `crates/core/src/refs/ref_token.rs` | Parse/qualify `@snapshot:eN` |
| Ref identity | `crates/core/src/refs/ref_identity.rs`, `ref_capture_proof.rs` | Element token vs full predicate; uniqueness at capture |
| Strict resolution | `crates/core/src/refs/resolve_saved_ref.rs`, `resolve_errors.rs` | Re-identify or refuse; error taxonomy |
| Ref store | `crates/core/src/refs/refs_store.rs`, `refs_store_prune.rs` | Atomic snapshot persistence, latest pointer, retention |
| Ref action | `crates/core/src/ref_action/{mod,single,wait,poll}.rs` | Preflight, lease, dispatch, auto-wait, retry loop |
| Actionability | `crates/core/src/actionability/{live,gates,evaluate,stability}.rs` | Live state/geometry/hit-test gates before dispatch |
| Disposition | `crates/core/src/actions/delivery_semantics.rs`, `response/output.rs` | delivery→retry mapping and envelope |
| Session/lease | `crates/core/src/session/{interaction_lease,liveness,manifest}.rs` | Cross-process interaction lock, liveness, session state |
| Cursor overlay | `crates/core/src/cursor_overlay/` | Presentation-only agent cursor, per-cursor lock |
| Commands | `crates/core/src/commands/` (about 200 files) | One file per command plus helpers |
| CLI | `src/cli/`, `src/cli_args/`, `src/dispatch/`, `src/command_policy/` | Parse, permission preflight, dispatch |
| Batch | `src/batch/` | Sequential, non-atomic, bounded multi-command execution |
| MCP | `src/mcp/{mod,catalog,call,calls}.rs` | Stdio JSON-RPC server; one child process per tool call |
| FFI | `crates/ffi/` | C ABI over the same core |
| Skills | `skills/` | Version-matched agent guides compiled into the binary |

## 5. Core data structures and state

- `SnapshotResult`: tree, refmap, owner, optional snapshot id, completeness, node count, identity-unproven reason (`crates/core/src/snapshot/mod.rs:14-25`).
- `RefEntry`: process identity, `retained_object`, role, name/value/description, native id, `unique_at_capture`, geometry hash, capabilities, source surface/window, scope path (`crates/core/src/refs/ref_entry.rs`; test fixture shows fields at `crates/core/src/ref_action/ref_action_exactly_once_tests.rs:196-235`).
- `DeliverySemantics`: Unknown / NotDelivered / DeliveryUncertain / DeliveredUnverified / DeliveredVerified; retry is derived, not stored independently (`crates/core/src/actions/delivery_semantics.rs:5-54`).
- Envelope: `{version, ok, command, data|error}`; `ENVELOPE_VERSION = "2.6"` (`crates/core/src/response/output.rs:7-19`).
- State root: `AGENT_DESKTOP_HOME` or `$HOME/.agent-desktop`, with ownership/symlink/absolute-path validation (`crates/core/src/storage/state_root.rs:4-56`). Per-session refs live under `sessions/<id>` (`crates/core/src/refs/refs_store.rs:31-43`).
- Persistent snapshots: up to 128 directories, pruned to 96 when exceeded; latest pointer is a separate file (`crates/core/src/refs/refs_store.rs:12-18`, `refs_store_prune.rs:74-120`).

## 6. Observability and tests

- Trace events: `command.start` / `command.end` (`crates/core/src/context/mod.rs:29-81`), resolution and dispatch events in `ref_action` (`crates/core/src/ref_action/mod.rs:82-170`), snapshot saved event (`crates/core/src/snapshot/mod.rs:189-206`).
- Session trace schema and replay artifacts are documented in `CONCEPTS.md` and `docs/`.
- Test surfaces:
  - `tests/e2e` 36 files, `tests/e2e-linux` 124, `tests/e2e-windows` 45, `tests/npm` 8, `tests/ffi-python` 5, `tests/conformance` 4.
  - In-crate tests are mostly sibling `*_tests.rs` files, enforced by a source-rule test (`src/cli/contract_command_surface_tests.rs:169-184`).
  - The published command count is pinned at 61 by a test (`src/cli/contract_command_surface_tests.rs:159-167`).
- Tests not executed in this run. No claim of passing behavior is made.

## 7. Configuration and external dependencies

- Network/HTTP dependencies are absent from core and binary. No async runtime. No embedded model, no LLM SDK.
- OS dependencies: macOS Accessibility/AX, Windows UI Automation, Linux AT-SPI (`README.md` platform table; `AGENTS.md` architecture).
- npm package is a distribution shell with native binaries and platform helpers (`README.md` Install; npm metadata `dist.fileCount=26`, unpacked 31,974,390 bytes from Job Selection).
- Build gates: host-scoped cargo, 15 MB release CLI ceiling, pre-commit source-rule scripts, FFI cbindgen check (`AGENTS.md` development section).

## 8. Permission and governance mechanisms

- Permission classes: none, accessibility, screen recording, accessibility+screen recording (`src/command_policy/mod.rs:9-81`). `batch` itself needs no permission, but each contained command is preflighted (`src/batch/preparation.rs:57-73`).
- Multi-agent sessions require `--agent-id` for mutating accessibility commands (`src/command_policy/mod.rs:83-112`).
- Private files are 0600 and atomically replaced; user-chosen outputs deliberately use a separate, more permissive path (`crates/core/src/storage/private_file.rs:6-140`).
- Cross-process interaction lease:
  - Unix: `$TMPDIR`-rooted `agent-desktop-<uid>/interaction.lock` + process lease, 0700 directory (`crates/core/src/session/interaction_lease.rs:107-217`).
  - Windows: token-SID-derived lock file, DACL checked, inherited handle must match file identity and probe as exclusively held (`crates/windows/src/system/interaction_lease/mod.rs:1-160`).
- Cursor overlay uses a second per-session/per-agent lock taken before the interaction lease (`crates/core/src/cursor_overlay/cursor_hold.rs:1-42`).

## 9. Repository map by top-level directory

```
crates/core/     platform-neutral engine, commands, refs, actionability
crates/macos/    AX API adapter
crates/windows/  UI Automation adapter
crates/linux/    AT-SPI adapter, X11/Wayland input split
crates/ffi/      cdylib + committed C header
src/             CLI, dispatch, batch, MCP, command policy
skills/          agent-facing guides compiled into binary
tests/           golden fixtures, per-OS E2E, FFI smoke, conformance
probes/          raw platform measurements and FINDINGS.md evidence
apps/docs/       documentation site
assets/          screenshots and diagrams
```

## 10. Snapshot limitations

- Shallow clone: no history, no tags other than the checked-out tag, no ADR archaeology beyond files present at this commit.
- No build or test run: behavior claims rest on source and tests as read, not on execution.
- Only the Linux host is available; macOS and Windows behavior was read from their adapters and docs, not exercised.
- Binary assets, `assets/`, `apps/docs/` and generated artifacts were not analyzed.
