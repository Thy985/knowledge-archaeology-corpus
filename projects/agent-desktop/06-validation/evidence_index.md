# Evidence Index（EV → 仓库实际内容）

> 所有路径相对于 `archaeology-jobs/ARCH-2026-11-29-001/repo`；commit `b0b7277bea09b770ef9d1fb45aad667bc432cd57`。
> 强度：`code` = 源码直接可判定；`test` = 测试断言，说明期望行为，不等于运行通过；`doc` = 文档声明，只能作 design_intent。
> 本仓库未 build、未跑测试；任何 `test` 证据都不升级为“已验证运行”。

| EV | 路径:行 | 观察 | 强度 |
|---|---|---|---|
| EV-001 | `Cargo.toml:2-12` | workspace members 为 `crates/core`、`crates/macos`、`crates/windows`、`crates/linux`、`crates/ffi`、`src`；resolver=2 | code |
| EV-002 | `crates/core/src/adapter/mod.rs:39-41` | `PlatformAdapter: ObservationOps + ActionOps + InputOps + SystemOps`；core 不依赖平台 crate | code |
| EV-003 | `src/main.rs:358-377` | `build_adapter()` 用 `#[cfg(target_os)]` 编译期选择 macOS/Windows/Linux | code |
| EV-004 | `crates/core/src/adapter/actions.rs:25-41`; `observation.rs:36-71`; `input.rs:32-74` | 默认 trait 方法返回 `AdapterError::not_supported` | code |
| EV-005 | `crates/core/src/refs/mod.rs:220-228` | `new_snapshot_id`: 纳秒 + pid + `SNAPSHOT_COUNTER` + `RandomState::hash_one`，base36，前缀 `s` | code |
| EV-006 | `crates/core/src/refs/mod.rs:256-262` | `validate_snapshot_id`: 3–64 位 ASCII 字母数字/`-`/`_` | code |
| EV-007 | `crates/core/src/refs/ref_token.rs:19-31`, `:55-59` | 必须以 `@` 开头，`rsplit_once(":e")` 拆 id 与 `e<N>`；N 1–10 位且 >0；失败 `INVALID_ARGS` | code |
| EV-008 | `crates/core/src/refs/ref_capture_proof.rs:103-139` | `proves_node` 四条件；`count_nodes` 多匹配只留最后一个 index | code |
| EV-009 | `crates/core/src/refs/resolve_saved_ref.rs:28-47`, `:89-116` | tokenless 解析先 `unique_at_capture`，再整窗观察、重建、落地、确认 | code |
| EV-010 | `crates/core/src/refs/resolve_saved_ref.rs:320-336` | 零匹配 absent / ≥2 ambiguous / unread unknown | code |
| EV-011 | `crates/core/src/refs/resolve_errors.rs:11-89` | 三类错误的 code/details/disposition/retryable | code |
| EV-012 | `crates/core/src/refs/refs_store.rs:46-64` | 保存顺序：write snapshot → write latest → prune | code |
| EV-013 | `crates/core/src/refs/refs_store.rs:12-18`; `refs_store_prune.rs:74-121` | `MAX_SAVED_SNAPSHOTS=128`、低水位 96、按 mtime 删旧、保留 latest；无时间 TTL | code |
| EV-014 | `crates/core/src/refs/refs_store.rs:116-129`; `response/adapter_error.rs:238-250` | 快照文件缺失 → `SNAPSHOT_NOT_FOUND`，建议同 session 重拍 | code |
| EV-015 | `crates/core/src/actions/delivery_semantics.rs:46-54` | retry 只由 delivery 映射：NotDelivered→Safe；其余→Unsafe/Unknown | code |
| EV-016 | `crates/core/src/response/retryability.rs:12-21` | `details.retryable` 布尔 → Retryability | code |
| EV-017 | `crates/core/src/response/adapter_error.rs:55-76` | `is_retryable_resolution_failure` 只接受 STALE_REF/AMBIGUOUS_TARGET/TIMEOUT/APP_UNRESPONSIVE 且 retryable=true | code |
| EV-018 | `crates/core/src/actionability/evaluate.rs:140-240` | `stable_preflight` 门顺序；hit-test 仅 Physical | code |
| EV-019 | `crates/core/src/actionability/gates.rs:142-203` | Click/RightClick 语义优先，否则需两许可；Double/Triple 仅 headed | code |
| EV-020 | `crates/core/src/actionability/live.rs:101-158` | live 元素 role 非 unknown、等于记录 role、identity Match | code |
| EV-021 | `crates/core/src/ref_action/mod.rs:67-188` | resolve → scroll 一次 → preflight → semantic 压回 headless → dispatch → mark | code |
| EV-022 | `crates/core/src/ref_action/ref_action_wait.rs:61-171` | deadline；hold_cursor；lease；只重试 not_delivered + retryable resolution failure | code |
| EV-023 | `crates/core/src/ref_action/mod.rs:128-133` | preflight 报 Semantic 时 request policy 改回 headless | code |
| EV-024 | `crates/core/src/actionability/evaluate.rs:145-154` | headed requirement FocusedApplication 时 semantic 降回 headless | code |
| EV-025 | `crates/core/src/actions/interaction_policy.rs:4-34` | 只有 `allow_focus_steal`/`allow_cursor_move`；headless false/false，headed true/true | code |
| EV-026 | `crates/core/src/session/interaction_lease.rs:107-217` | Unix `/tmp/agent-desktop-<uid>/interaction.lock` flock + process guard；0700、非 symlink；Windows 独占 handle | code |
| EV-027 | `crates/core/src/cursor_overlay/cursor_hold.rs:1-42` | 按 session 或 `agent-<id>` 加锁；注释“先 cursor 再 lease，从不反向” | code |
| EV-028 | `crates/core/src/ref_action/ref_action_wait.rs:97-102` | `hold_cursor` 后 `acquire_interaction_lease` | code |
| EV-029 | `crates/core/src/commands/input_hold_policy.rs:3-12`; `key_down.rs:13-19`; `mouse_down.rs:16-27` | held 命令直接 `reject`，码 `ACTION_NOT_SUPPORTED` | code |
| EV-030 | `src/mcp/mod.rs:15-21`, `:46-98` | stdio 逐行 JSON-RPC；modern `2026-07-28` + 4 legacy；4 MiB 消息 | code |
| EV-031 | `src/mcp/call.rs:15-83`, `:94-...` | 每次 `Command::new(current_exe())`；child stdin null；stdout 解析 Envelope/Passthrough | code |
| EV-032 | `src/mcp/catalog.rs:151-164`; `src/mcp/mod.rs:246-261` | catalog 排除 global/hidden/`stdin`/help；server 固定 globals | code |
| EV-033 | `src/mcp/catalog.rs:190-217` | 参数拼成 `--flag=value` 进 argv | code |
| EV-034 | `src/batch/execution.rs:132-152` | semantics `atomic:false/order:sequential/batch_retries:false/command_retry_contracts:preserved`；stop_on_error 默认 false | code |
| EV-035 | `src/batch/preparation.rs:3-5`; `src/batch/result_entry.rs:8-10` | 1 MiB JSON、64 条目、4 MiB 输出 | code |
| EV-036 | `src/batch/parse_command.rs:148-152` | batch 拒绝 stdin、嵌套 batch、sandbox、cursor-overlay | code |
| EV-037 | `src/cli_args/stdin.rs:5`, `:31-57` | 128 KiB、pipe-only、No NUL、UTF-8；`redact_result` 删 value | code |
| EV-038 | `src/command_policy/mod.rs:23-79`, `:83-112` | 权限类别映射；clipboard None；preflight 权限错误 | code |
| EV-039 | `src/command_policy/mod.rs:112-121` | 多 agent + 变更 + Accessibility + 无 agent id → 拒绝 | code |
| EV-040 | `src/cli/root.rs:22-45` | `--trace`/`--trace-strict`/`--headed` 等全局标志 | code |
| EV-041 | `crates/linux/src/adapter.rs:320-335` | Wayland `physical_pointer_refusal`；`keyboard_needs_window_activation=false` | code |
| EV-042 | `skills/agent-desktop-linux/SKILL.md:37-47` | Linux 能力矩阵：指针 gestures 仅 X11+headed；Wayland 返回 `ACTION_NOT_SUPPORTED` | doc |
| EV-043 | `crates/core/src/storage/state_root.rs:43-116` | `AGENT_DESKTOP_HOME` 必须绝对、非 symlink、当前 uid 所有；目录 0700 | code |
| EV-044 | `crates/core/src/storage/private_file.rs:6-37`, `:69-102` | 私有文件 0600、原子 replace；`write_user_atomic` 走用户路径、放宽 | code |
| EV-045 | `crates/core/src/snapshot/mod.rs:14-25` | `SnapshotResult` 字段：tree/refmap/owner/snapshot_id/complete/nodes_observed/identity_unproven | code |
| EV-046 | `src/main.rs:196-203` | `--agent-id` 或 `AGENT_DESKTOP_AGENT_ID` 装配进 context | code |
| EV-047 | `crates/core/src/session/mod.rs:330-350`; `session/manifest.rs:5-44` | end 写 `ended_at`；Full artifacts 去重删重复快照目录；manifest 字段 | code |
| EV-048 | `crates/core/src/trace/trace_sanitize.rs:7-53` | 递归脱敏；SENSITIVE_KEYS 含 name/description/label/title/url/dom/classes/body；actions/key 整字段；无 full 开关 | code |
| EV-049 | `src/mcp/mod.rs:20`, `:79-92` | `MAX_CONCURRENT_CALLS=8`；每调用 thread spawn；超限 busy | code |
| EV-050 | `src/cli/contract_command_surface_tests.rs:159-167`; `response/output.rs:7` | 测试硬断言 61 命令；`ENVELOPE_VERSION="2.6"` | test/code |
| EV-051 | `crates/core/src/commands/skills.rs:7-46` | 平台 SKILL.md 与 references 用 `include_str!` 编译进 binary | code |
| EV-052 | `crates/ffi/src/adapter.rs:103-128` | FFI 平行 `build_adapter`，按 target_os 选择；进程内构造 | code |
| EV-055 | `src/dispatch/disposition.rs:9-24` | `settle_unknown_delivery` 只对 read_only 或 `INVALID_ARGS` 的 Unknown 补 not_delivered | code |
| EV-056 | `crates/core/src/ref_action/mod.rs:188-197` | `mark_pre_dispatch_resolution_failure` 对所有预投递 Unknown/NotDelivered 统一 not_delivered | code |

## 编号说明

- 本索引只列被 Package 引用的证据。053/054 为空号，不是缺失证据；不补编号凑数。

## 证据缺口

- 所有“运行行为”缺失：未 build、未跑测试、未启动 GUI。
- `test` 类证据只说明测试期望；不能声称 `cargo test` 通过。
- 文档类（EV-042）只作 design_intent；与代码冲突时以代码为准。
