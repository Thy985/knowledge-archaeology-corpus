# Project Layer — agent-desktop (v1.3.1)

## 1. 一句话定位

`agent-desktop` 是一个**无模型、无 GUI、通过操作系统无障碍树操作桌面应用**的 CLI / C ABI / MCP 工具。它把“找到一个控件并操作它”拆成两步：`snapshot` 输出一棵带 `@snapshot:eN` 引用的 JSON 树，后续命令凭这个引用重新识别元素并执行动作。

它不是 agent，也不是浏览器自动化工具。`AGENTS.md` 明确：调用方是 agent；本工具不驻留模型、不弹交互提示、不自动化网页；没有暴露到无障碍树的 UI，它看不见。

## 2. 架构形状

```
CLI (src/main.rs)
  ├── clap command tree (src/cli)
  ├── command policy (permission + arg validation) (src/command_policy)
  ├── dispatch (src/dispatch)
  ├── batch (src/batch)
  └── MCP stdio server (src/mcp) ──spawn──> same binary, one CLI call
        │
        ▼
agent-desktop-core (crates/core)
  ├── snapshot/      whole-window capture, ref allocation, persistence
  ├── refs/          token grammar, capture proof, strict resolution, ref store
  ├── ref_action/    resolve → preflight → lease → dispatch → verify → trace
  ├── actionability/ visible/stable/enabled/supported/policy/editable/hit-test
  ├── actions/       delivery semantics, action result, interaction policy
  ├── session/       manifest, liveness, interaction lease, GC
  ├── cursor_overlay/presentation-only cursor; per-cursor lock
  ├── storage/       state root, 0600 private files, atomic replace
  └── commands/      one command module per operation
        │
        ▼
PlatformAdapter trait (ObservationOps + ActionOps + InputOps + SystemOps)
  ├── crates/macos    AX API
  ├── crates/windows  UI Automation
  └── crates/linux    AT-SPI + X11/Wayland input split
```

`crates/core` 不依赖任何平台 crate；平台 crate 互不依赖；只有 binary 和 FFI 做 wiring。平台实现由 `#[cfg(target_os)]` 在编译期选择（`src/main.rs:358-377`，`crates/ffi/src/adapter.rs:103-128`）。

## 3. 入口与生命周期

### 3.1 一次 CLI 调用

1. `main()` 先尝试接管 cursor-overlay 子进程或 macOS 权限助手；否则进入 `run()`。
2. 若子命令是 `mcp`，转入长驻 stdio server；否则 clap 解析一次命令。
3. `CommandContext::new(session, trace, trace_strict)` 固定会话与 trace；`with_headed` 设置交互策略。
4. `command_policy::preflight` 依据命令类型检查无障碍/录屏权限和参数。
5. `dispatch` 调用 core command；core 通过 `PlatformAdapter` 读树/执行动作。
6. 输出单一 JSON envelope，进程退出。**没有常驻 daemon**。

### 3.2 一次快照

`snapshot::build` 解析 owner（显式 app/window，或当前前台 app）→ `window_capture` 做整窗/应用级观察 → `ref_alloc` 给可操作节点分配局部 `@eN` → `save_refmap` 生成 `s<base36>` snapshot id 并写盘 → `bind_snapshot_id` 把树里的 ref 改写成 `@s...:eN` → 返回 `{version, ok, command, data:{snapshot_id, tree, ...}}`。

快照保存顺序固定：先写 snapshot 文件，再写 `latest_snapshot_id`，再 prune。保存失败不会留下“latest 指向不存在文件”的正常路径；prune 也会在 latest 缺失时删除指针。

### 3.3 一次 ref 动作

`execute_with_auto_wait` 计算 deadline → 可选 poll loop 等目标出现 → 取 cursor 锁 → 取全局 interaction lease → `dispatch_resolved_landing`：

1. 从 ref store 读 `RefEntry`；
2. 有元素 token 走 `adapter.resolve_element_strict`；否则先要求 `unique_at_capture`，再整窗重算 full predicate；
3. `stable_preflight` 在 lease 内读 live 元素、验证 role/identity、visible/stable/enabled/editable/supported_action/policy，必要时 hit-test；
4. 若语义投递可用，强制把 request policy 压回 headless；
5. `execute_verified_action` 执行一次；
6. 后置观察/截图/trace；返回 `ActionResult`，其中 delivery 与 disposition 由实际步骤推导。

### 3.4 会话与状态

- 会话是可选的命名空间，id 形如 `run-<millis>-<pid>-<counter>`。
- `session start` 写 `session.json`（0600，原子替换），记录 trace/artifacts/cursor overlay。
- 快照按 session 分目录：`~/.agent-desktop/sessions/<id>/snapshots/...`；无 session 时在 state root 下。
- `session end` 写 `ended_at`；若 artifacts 为 Full，会把已有完全相同 trace 副本的快照目录去重删除（保留副本）；`session gc` 才整体回收。
- 每个快照目录最多保留 128 个，超过后按目录 mtime 删除至 96 个；**没有时间 TTL**。

## 4. 关键数据结构

| 结构 | 位置 | 作用 |
|---|---|---|
| `SnapshotResult` | `crates/core/src/snapshot/mod.rs:14-25` | tree + refmap + owner + snapshot_id + complete + nodes_observed + identity_unproven |
| `RefEntry` | `crates/core/src/refs/ref_entry.rs` | 进程身份、retained token、role/name/value/description/native_id、unique_at_capture、bounds hash、capabilities、source surface/window、scope path |
| `RefMap` | `crates/core/src/refs/refmap.rs` | 局部 `@eN` → `RefEntry`；JSON 上限 1 MiB |
| `DeliverySemantics` | `crates/core/src/actions/delivery_semantics.rs:5-54` | Unknown / NotDelivered / DeliveryUncertain / DeliveredUnverified / DeliveredVerified；retry 由 delivery 派生 |
| `ActionRequest` | `crates/core/src/actions/action_request.rs` | action + InteractionPolicy + timeout + verified point + expected process |
| `InteractionPolicy` | `crates/core/src/actions/interaction_policy.rs:4-34` | 只有 `allow_focus_steal`、`allow_cursor_move` 两个布尔 |
| `SessionManifest` | `crates/core/src/session/manifest.rs` | id/name/timestamps/trace/artifacts/cursor overlay |
| `ErrorPayload` | `crates/core/src/response/output.rs:21-34` | code/message/suggestion/recovery/platform_detail/details/disposition |
| MCP `Tool` | `src/mcp/catalog.rs:26-31` | 由 clap leaf command 派生：name/path/output/command |

## 5. 配置面

| 配置 | 作用 | 位置 |
|---|---|---|
| `AGENT_DESKTOP_HOME` | 覆盖 state root；必须绝对路径、非 symlink、当前用户所有；新建目录 0700，已存在目录不校验 mode | `storage/state_root.rs:43-116` |
| `AGENT_DESKTOP_SESSION` | 默认会话 id | `session/mod.rs:64-83` |
| `AGENT_DESKTOP_AGENT_ID` | 多 agent 会话的动作归属 | `main.rs:196-200` |
| `AGENT_DESKTOP_INTERACTION_LEASE_FD` | 继承已持有的 lease FD（macOS/Linux） | `session/interaction_lease.rs:107-217` |
| `--session` / `--headed` / `--trace` / `--trace-strict` / `--wait-for` | 全局 CLI 标志；MCP server 启动时固定 | `src/cli/root.rs`; `src/mcp/mod.rs:246-261` |
| 内置 skill 文档 | 只读文本，编译期 `include_str!` 进 binary，无运行时目录覆盖 | `crates/core/src/commands/skills.rs:7-46` |

没有配置文件、没有环境变量里的模型 API key、没有网络端口。

## 6. 平台能力差异

| 能力 | macOS | Windows | Linux |
|---|---|---|---|
| 观察 | AX API | UI Automation | AT-SPI，X11 与 Wayland 均可 |
| 语义动作 | AX action | UIA pattern | AT-SPI action |
| 物理指针 | 可用（headed） | 可用（headed） | X11 + headed；Wayland 明确 refusal |
| 元素 token | 有 retained object，可稳定重识别 | 无 token，依赖整窗谓词唯一性 | 同 Windows |
| 权限 | Accessibility / Screen Recording | 无系统级同款门 | AT-SPI bus 可达性 |

Linux 的差异不是“README 说支持 Wayland 就等于全部能力对等”：`crates/linux/src/adapter.rs:320-335` 对 Wayland 的 physical pointer 返回 refusal；`skills/agent-desktop-linux/SKILL.md:37-47` 给出逐命令矩阵。候选卡“Linux 鼠标/窗口控制依赖 X11”因此是**条件成立**：指针与窗口控制确实依赖 X11；观察和部分键盘在 Wayland 可用。

## 7. 测试与治理

- 3,798 tracked files；2,825 `.rs`；核心 + CLI + tests 105,891 行 Rust。
- `tests/e2e-linux` 124 文件、`tests/e2e-windows` 45、`tests/e2e` 36、`tests/npm` 8、`tests/ffi-python` 5、`tests/conformance` 4。
- 61 个 CLI 命令由 `src/cli/contract_command_surface_tests.rs:159-167` 硬断言。
- 4 个 held-input 命令（`key-down`/`key-up`/`mouse-down`/`mouse-up`）在解析后直接拒绝，因此 57 个命令会进入 dispatch；这不等于 57 个在目标平台都可用（adapter 仍可返回 `not_supported`）。
- 发布 CLI 有 15 MB 上限；pre-commit 有文件大小、phase 引用、stale-ref 构造误用等 source-rule 检查（`AGENTS.md`）。
- `AGENTS.md` 声明真相层级：shipped behavior = code + tests；文档与代码冲突是 defect。

## 8. 不覆盖

- 未 build、未跑测试、未启动 GUI，因此不声明任何命令“实测可用”。
- macOS/Windows 适配器只读源码，未在对应系统运行。
- `assets/`、`apps/docs/`、release workflow、二进制产物未逐文件审计。
- 历史/ADR 只有当前 commit 可见的文件；shallow clone 无 git history。
