# Flow Atlas（七类流）— agent-desktop v1.3.1

> 每条 Edge 必须能回到真实 symbol/file/condition。这里记录的是**代码路径**，不是运行观测；未 build、未实跑。
> 标记 `CODE` = 源码可判定；`DOC` = 仅有文档声明；`TEST` = 测试断言；`UNVERIFIED` = 未能闭合。

---

## F1 · Control Flow — 一次命令如何被决定与执行

**question**: 谁决定下一步？命令、权限、会话、headed、trace 如何影响 dispatch？

| # | node | symbol | role | condition / failure |
|---|---|---|---|---|
| C1 | `main` | `src/main.rs:35` | 产生 | 进程入口 |
| C2 | cursor-overlay child 接管 | `src/main.rs:43-49` | 分支 | 若是 overlay 子进程，走专门循环后退出 |
| C3 | macOS 权限助手 | `src/main.rs:50-59` | 分支 | 仅 macOS 的 helper 路径 |
| C4 | `run` | `src/main.rs:78` | 守卫 | 其余路径 |
| C5 | `mcp` 短路 | `src/main.rs:88-90` | 分支 | `mcp` 是 clap root 上的子命令，不是普通 `Commands`；进入长驻 server |
| C6 | `CommandContext::new` | `src/main.rs:186-194` | 装配 | 固定 session/trace/trace_strict |
| C7 | `with_headed` | `src/main.rs:195` | 策略 | `cli.interaction.headed` 设置 InteractionPolicy |
| C8 | `command_policy::preflight` | `src/command_policy/mod.rs:83-143` | Gate | 权限不足 → `PERMISSION_DENIED` / 平台不支持 → `ACTION_NOT_SUPPORTED`；多 agent 缺 agent id 由 `validate_args` 拒绝 |
| C9 | `dispatch` | `src/dispatch/mod.rs` | 执行 | 按命令枚举分派到 core command |
| C10 | `execute` | 各 `crates/core/src/commands/*.rs` | 执行 | 观察/动作/系统命令 |
| C11 | `PlatformAdapter` | `crates/core/src/adapter/mod.rs:39` | 执行 | 未覆盖方法 → `not_supported` |
| C12 | `output::success/error` | `crates/core/src/response/output.rs:36-117` | 记录 | 统一 envelope，进程退出 |

**gates**:
- 权限门：`permission_requirements` 决定 Accessibility/ScreenCapture/None。
- 多 agent 门：变更类 Accessibility 命令要求 `--agent-id`。
- headed 门：不是“允许一切”，只改两个布尔，后续还会被动作需求裁剪。
- held-input 门：四个 down/up 命令在解析后直接拒绝；其余 57 个进入 dispatch，但仍可能被 adapter 以 not_supported 拒绝。

**states**: `Parsed → Preflighted → Resolved → Delivering → Verified/Unverified → Envelope`
**conservation_points**: 一次进程只执行一个 CLI 命令；MCP server 每次工具调用再 spawn 一个子进程，因此“一个进程一个命令”仍成立。
**bugs**: 无已知；`mcp` 短路早于普通 dispatch，若未来把 mcp 放进 `Commands` 会双重解析。
**evidence**: EV-045, EV-046, EV-049, EV-050, EV-056

---

## F2 · State Flow — 快照与会话的状态如何变化

**question**: 状态容器是什么？生命周期、可逆性、驱逐如何？

| # | node | symbol | role | condition / failure |
|---|---|---|---|---|
| S1 | `snapshot::build` | `crates/core/src/snapshot/build.rs` | 产生 | 观察 owner，构建树 |
| S2 | `window_capture` | `crates/core/src/snapshot/window_capture.rs` | 产生 | 整窗或 app surface；exhaustive 标记决定能否证明唯一性 |
| S3 | `ref_alloc` | `crates/core/src/refs/ref_alloc.rs:65-97` | 转换 | 只给 interactive role 或 primary action 节点分配 `@eN` |
| S4 | `save_new_snapshot` | `crates/core/src/refs/refs_store.rs:46-64` | 记录 | 写 snapshot → 写 latest → prune |
| S5 | `bind_snapshot_id` | `crates/core/src/snapshot/*` | 转换 | 把 tree 内局部 ref 改写成 `@s...:eN` |
| S6 | `load_snapshot` | `crates/core/src/refs/refs_store.rs:116-129` | 读取 | 文件不存在 → `SNAPSHOT_NOT_FOUND` |
| S7 | `load_ref` | `crates/core/src/refs/refs_store.rs:96-114` | 读取 | snapshot 存在但 ref 不在 map → `STALE_REF` |
| S8 | `prune_old_snapshots` | `crates/core/src/refs/refs_store_prune.rs:74-121` | 驱逐 | >128 → 删到 96；保留 latest |
| S9 | `session start` | `crates/core/src/commands/session_start.rs` | 产生 | 写 0600 manifest，原子替换 |
| S10 | `session end` | `crates/core/src/session/mod.rs:330-350` | 记录 | 写 `ended_at`；Full artifacts 下删除已有完全相同副本的快照目录 |
| S11 | `session gc` | `crates/core/src/commands/session_gc.rs` | 驱逐 | 显式回收 |

**gates**: `validate_snapshot_id` 3–64 位；`MAX_SAVED_SNAPSHOTS=128`；session 目录存在性。
**states**: `Captured → Persisted → Bound → Current/Evicted → Not Found`
**conservation_points**: 快照文件写入成功后才写 latest；prune 保留 latest；session end 不改变可解析性。
**bugs / 注意**: 没有时间 TTL；“过期”由 UI 变化、驱逐、会话隔离共同造成，不是时钟。
**evidence**: EV-005, EV-006, EV-012, EV-013, EV-014, EV-043, EV-047

---

## F3 · Data Flow — 无障碍树如何变成 agent 可用的引用与动作

**question**: 数据从哪到哪？形态如何转换？单一真相源在哪？

| # | node | symbol | role | condition / failure |
|---|---|---|---|---|
| D1 | 平台 a11y 树 | `crates/{macos,windows,linux}/src/**` | 产生 | AX/UIA/AT-SPI 原生节点 |
| D2 | `ElementNode` | `crates/core/src/tree/node.rs` | 转换 | role/name/value/description/native_id/bounds/states/actions |
| D3 | `SnapshotResult.tree` | `crates/core/src/snapshot/mod.rs:14-25` | 转换 | 嵌套 JSON，节点带局部 `@eN` |
| D4 | `RefEntry` | `crates/core/src/refs/ref_entry.rs` | 转换 | 捕获身份、谓词字段、unique_at_capture、bounds hash、capabilities、surface/window |
| D5 | `RefMap` | `crates/core/src/refs/refmap.rs` | 记录 | 局部 ref → entry；1 MiB 上限 |
| D6 | 持久化 JSON | `refs_store.rs` | 记录 | snapshot 文件；`latest_snapshot_id` |
| D7 | `resolve_saved_ref` | `crates/core/src/refs/resolve_saved_ref.rs:28-47` | 转换 | ref → live element |
| D8 | `ActionRequest` | `crates/core/src/actions/action_request.rs` | 转换 | action + policy + timeout + verified point |
| D9 | `DeliverySemantics` + `ActionResult` | `actions/action_result.rs:25-43` | 记录 | steps → delivered/verified |

**gates**: `ref_alloc` 的 interactive/primary 过滤；`MAX_REFMAP_BYTES=1MiB`；snapshot id 校验；full predicate 重算。
**states**: `NativeNode → ElementNode → Tree(ref) → RefEntry → LiveElement → ActionResult`
**conservation_points**: `@eN` 在树内是局部序号；绑定后 `@s:eN` 才是全局可解析。树内与 refmap 的序号必须一致，否则 `STALE_REF`。
**data_forms**: 原生对象 → 所有权树 → JSON 树 → 持久化 refmap → live 对象。
**bugs / 注意**: `count_nodes` 对多匹配只保留最后一个 index，避免把多匹配误算唯一；这是数据层防误判的关键。
**evidence**: EV-008, EV-009, EV-010, EV-015, EV-018, EV-045

---

## F4 · Evidence Flow — 声明如何变成可证明的投递结果

**question**: 系统如何知道“我确实点到了/输入了”？证据链在哪？

| # | node | symbol | role | condition / failure |
|---|---|---|---|---|
| E1 | 整窗观察 | `window_capture` | 产生 | exhaustive 才能支撑唯一性 |
| E2 | `proves_node` | `crates/core/src/refs/ref_capture_proof.rs:103-119` | Gate | 四条件全真才唯一 |
| E3 | `unique_at_capture` 写入 | `ref_entry.rs` | 记录 | 捕获时证明结果 |
| E4 | `observe_saved_ref` | `resolve_saved_ref.rs:89-116` | Gate | tokenless 且 false → `identity_not_unique` |
| E5 | `unique_live_match` | `resolve_saved_ref.rs:320-336` | Gate | 0/≥2/unread → 三类错误 |
| E6 | `stable_preflight` | `actionability/evaluate.rs:140-240` | Gate | 任一失败 → not_delivered |
| E7 | `execute_action` | 平台 adapter | 执行 | 产生 `ActionStep` |
| E8 | `execute_verified_action` | `actions/post_action.rs:7-139` | Gate | readback 动作轮询 postcondition |
| E9 | `delivery_summary` | `actions/action_result.rs:101-113` | 记录 | steps → delivered/verified |
| E10 | `disposition.retry` | `actions/delivery_semantics.rs:46-54` | 记录 | delivery → retry |

**gates**: 唯一性捕获；live 唯一匹配；actionability；postcondition。
**states**: `Unproven → UniqueAtCapture → Resolved → PreflightPassed → DeliveredUnverified → DeliveredVerified` 或 `NotDelivered`
**conservation_points**: 只有 `Succeeded` step 才可能 delivered；只有 postcondition 匹配才 verified；写 value 动作永远标 `application_commit: not_verified`。
**bugs / 注意**: 不读回的动作可能只有 `delivered_unverified`；`delivered_unverified` 的 retry 是 unsafe，因为可能已经产生副作用。
**evidence**: EV-008, EV-009, EV-010, EV-015, EV-018, EV-020

---

## F5 · Authority Flow — 每一步谁有执行权

**question**: 权限归属、执行边界、审计、bypass 在哪？

| # | node | symbol | role | condition / failure |
|---|---|---|---|---|
| A1 | OS 授权 | macOS TCC / Windows UIA / Linux AT-SPI | 产生 | 进程级；不是每动作 |
| A2 | `permission_requirements` | `src/command_policy/mod.rs:27-81` | Gate | None/Accessibility/ScreenCapture/Both |
| A3 | 多 agent 归属 | `src/command_policy/mod.rs:83-112` | Gate | 变更类 Accessibility 命令缺 agent id → 拒绝 |
| A4 | `AGENT_DESKTOP_AGENT_ID` | `src/main.rs:196-200` | 装配 | 决定 cursor 锁命名空间 |
| A5 | `hold_cursor` | `cursor_overlay/cursor_hold.rs:1-42` | Gate | 按 session/agent 加锁 |
| A6 | `acquire_interaction_lease` | `session/interaction_lease.rs:107-217` | Gate | 机器级独占 |
| A7 | `dispatch_resolved_landing` | `ref_action/mod.rs:67-172` | 执行 | lease 内 dispatch |
| A8 | `trace` | `crates/core/src/trace/trace_sanitize.rs:7-53` | 记录 | 所有 trace 事件递归脱敏；无 `--trace-full` |
| A9 | `session.json` | `session/manifest.rs` | 记录 | 0600 原子写 |

**bypass paths（逐条核过）**:
- `sandbox exec`：不经过 MCP globals，但仍是 CLI 子进程；它执行 guest command，权限边界由 sandbox 后端决定，不在本工具 a11y 权限内。
- FFI：进程内直接调用 core，绕过 CLI `command_policy::preflight`；调用方需自己保证权限。这是真实 bypass，不是文档假设。
- `clipboard-get/set`：权限类别 None，不需要 Accessibility；这是设计上的读取面，不是绕过。
- `screenshot`：需要 ScreenCapture；不能靠 Accessibility 替代。
- session `--screenshots`（`ArtifactsMode::Full`）：另行落盘 refmap/截图，不走 trace 脱敏；这是审计面的例外。
- `AGENT_DESKTOP_INTERACTION_LEASE_FD`：继承已持有 lease，跳过获取；这是为嵌套调用设计，若外部错误注入可绕过互斥，需要信任调用方。

**states**: `Authorized(Process) → PreflightPassed → CursorLocked → LeaseHeld → Dispatched → Traced`
**conservation_points**: 所有 dispatch 都在 lease 内；cursor 锁先于 lease；FFI 不经过 preflight。
**evidence**: EV-026, EV-027, EV-028, EV-038, EV-039, EV-048, EV-052

---

## F6 · Memory Flow — 什么被记住，什么被丢弃

**question**: 记忆如何沉淀？状态指针、证据落盘、保留策略？

| # | node | symbol | role | condition / failure |
|---|---|---|---|---|
| M1 | state root | `storage/state_root.rs:43-116` | 记录 | 绝对、非 symlink、uid 所有；新建目录 0700，已存在 override 的 mode 不校验 |
| M2 | session manifest | `session/manifest.rs` | 记录 | 0600 原子写；trace/artifacts/cursor overlay |
| M3 | snapshot 文件 | `refs_store.rs` | 记录 | 每 session 目录；128/96 |
| M4 | `latest_snapshot_id` | `refs_store.rs` | 记录 | 指向最新快照；prune 保留 |
| M5 | trace JSONL | `crate::trace` | 记录 | 始终 sanitize；无 full 开关 |
| M6 | debug artifacts | `visual_debug`/`trace` | 记录 | 显式开启；可能含截图/树 |
| M7 | session end | `crates/core/src/session/mod.rs:330-350` | 记录 | 写 `ended_at`；Full artifacts 去重删重复快照目录 |
| M8 | session gc | `session_gc.rs` | 驱逐 | 显式回收 |

**gates**: state root 绝对/非 symlink/uid 所有；新建 0700；文件 0600；snapshot 128/96；trace 脱敏。
**states**: `Live Session → Ended → GC'd`；`Snapshot → Latest → Evicted`
**conservation_points**: 记忆是本地文件，不随进程退出丢失；`end` 不整体删除，但在 Full artifacts 下会去重删除已有 trace 副本的快照目录；整体回收靠 `gc`；没有时间 TTL。
**bugs / 注意**: trace 本身脱敏很宽（a11y 文本字段都被抹掉）；完整证据只在 session `ArtifactsMode::Full` 路径；`clipboard-get` 返回值不进 trace 脱敏链。
**evidence**: EV-012, EV-013, EV-043, EV-044, EV-047, EV-048

---

## F7 · Policy Flow — 系统如何改变自己“下一步”的规则

**question**: 是否存在“决策→审批→策略固化→执行→未来决策”的治理闭环？

| # | node | symbol | role | condition / failure |
|---|---|---|---|---|
| P1 | 调用方传 `--headed` | `src/cli/root.rs` / `InteractionArgs` | 决策 | 一次性许可 |
| P2 | `InteractionPolicy` | `actions/interaction_policy.rs:4-34` | 策略 | 只存在进程内，不持久化 |
| P3 | `command_policy` | `src/command_policy/mod.rs` | 执行 | 每次调用重新计算 |
| P4 | `input_hold_policy::reject` | `commands/input_hold_policy.rs:3-12` | 执行 | 固定拒绝，无审批路径 |
| P5 | `agent-id` / 多 agent | `command_policy/mod.rs:83-112` | 执行 | 归属，不是持久授权 |
| P6 | trace / session manifest | 见 F6 | 记录 | 记录事实，不改变规则 |

**结论**: 这是一个**退化 Policy Flow**。有 Decision（调用方选 headed/agent-id）、有 Enforcement（preflight/lease/held 拒绝），但**没有 Approval、没有 Policy 固化、没有 Future Decision**。系统不会把一次“允许”写成后续调用自动继承的规则；每个进程从 flags/env/session 重新推导。没有策略文件、没有审批队列、没有自我修改。
**为什么值得记录**: Agent 工具的治理常被假设为“有策略层”；这里的事实是“策略=每次调用的参数 + OS 权限”，可靠性来自结构约束，不来自持久策略。
**gates**: 无持久 Gate；`--headed` 只在当前进程有效。
**evidence**: EV-019, EV-025, EV-038, EV-039, EV-041

---

## 流间关系（重复结构）

1. **证明→执行→取证**：F1 的 preflight、F4 的 capture proof、F5 的 lease 都在“执行前”设 Gate；F4 的 postcondition 是唯一“执行后”Gate。
2. **两层边界**：F5 的机器级 lease 与 F2 的 session 隔离是两个不同平面的边界；前者防并发写，后者防跨会话引用。
3. **无持久策略**：F7 与 F6 形成对照——记忆层保存事实，策略层不保存规则。这是本项目的治理特征，不是缺陷。

## Flow→KO 交叉校验

| KO | 依赖的流 | 关键 Edge |
|---|---|---|
| KO-01 | F4 | E2→E3→E4→E5 |
| KO-02 | F2, F6 | S4→S5→S8；M1→M3 |
| KO-03 | F4 | E8→E9→E10 |
| KO-04 | F4, F5 | E6→E7→E8；A6→A7 |
| KO-05 | F1, F4 | P2→P3；E6 |
| KO-06 | F5 | A5→A6→A7 |
| KO-07 | F1, F3 | C5→C9→C12；D8→D9 |
| KO-08 | F3, F1 | D4→D5；C8 |
| KO-09 | F5, F6 | A1→A2；M5→M6 |
| KO-10 | F1, F5 | C11；A1→A2 |
| KO-11 | F1, F6 | C12；M2 |
