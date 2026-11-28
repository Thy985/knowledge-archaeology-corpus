# Engineering Knowledge（EK Graph）— agent-desktop v1.3.1

> 底座不是模块说明。每条 EK 是一个可在仓库中核对的工程事实，带 `links` 边；证据 ID 对应 `06-validation/evidence_index.md`。
> 本层不升维。L1 = 单点实现事实，L2 = 跨文件/跨入口的机制事实。D 级局部事实不进 EK。

## 质量摘要

- EK 总数：45
- 有出边的 EK：45 / 45
- 平均出边数：3.02（按下列 links 计）
- 游离 EK（不属于任何 KO 簇）：0 / 45
- 聚合规则覆盖率：11 / 11
- KO 平均簇规模：4.27（47 memberships / 11 KO；45 个唯一 EK，EK-38/EK-41 各被两个 KO 引用）

## 统一字段说明

- `layer`：engineering（本层固定）
- `abstraction`：L1 / L2
- `evidence`：EV 编号，逐条可在 `evidence_index.md` 落到 `file:line`
- `scope`：这条事实成立的边界；越界即不成立
- `links`：6 类边之一，格式 `to/type/direction/note`

---

### EK-01 平台组合在编译期完成，core 与平台 crate 单向隔离
- layer: engineering / abstraction: L2
- claim: workspace 由 `crates/core`、四个平台/FFI crate、`src` 组成；core 只依赖 `PlatformAdapter` trait，不依赖任何平台 crate；平台实现由 binary/FFI 中的 `#[cfg(target_os)]` 在编译期选择。
- evidence: EV-001, EV-002, EV-003, EV-004, EV-052
- scope: 适用于本 workspace 的默认构建；FFI 有平行的 adapter 选择器，机制相同。
- links:
  - `{to: EK-02, type: subsystem, direction: undirected, note: 同一 adapter 抽象的两面：编译期装配 + 运行期默认拒绝}`
  - `{to: EK-40, type: constraint, direction: out, note: 平台差异必须在 adapter 层表达，不能泄漏进 core}`
  - `{to: EK-39, type: mechanism, direction: undirected, note: FFI 用同一编译期选择模式}`

### EK-02 PlatformAdapter 的所有能力默认 not_supported
- layer: engineering / abstraction: L2
- claim: `PlatformAdapter` 由 Observation/Action/Input/System 四组 ops 组成；trait 的默认实现统一返回 `AdapterError::not_supported`，每个平台必须显式覆盖才获得能力。
- evidence: EV-002, EV-004, EV-041
- scope: 适用于所有 adapter 方法；平台 crate 可以覆盖任一方法，但不能“默认可用”。
- links:
  - `{to: EK-01, type: subsystem, direction: undirected, note: 同一 trait 装配机制}`
  - `{to: EK-40, type: causal, direction: out, note: 默认拒绝迫使 Linux 显式声明 Wayland 指针不可用}`
  - `{to: EK-15, type: constraint, direction: out, note: 动作支持性检查以 adapter 的能力声明为输入}`

### EK-03 ref 语法强制“快照限定”：裸 `@eN` 不接受
- layer: engineering / abstraction: L1
- claim: ref 必须以 `@` 开头，内部用 `rsplit_once(":e")` 拆成 snapshot id 与 `e<N>`；N 为 1–10 位纯数字且 `u32 > 0`；没有 `:e` 分隔的裸 `@e8` 落入 `invalid_ref`，返回 `INVALID_ARGS`。
- evidence: EV-007
- scope: 所有接受 ref 的 CLI/MCP 命令；FFI 走同一 core 解析。
- links:
  - `{to: EK-05, type: constraint, direction: out, note: 语法先保证 ref 绑定到某个 snapshot，唯一性证明才有对象}`
  - `{to: EK-07, type: subsystem, direction: undirected, note: 语法错误与身份错误的分类边界}`
  - `{to: EK-38, type: dependency, direction: out, note: 错误以统一 envelope 的 INVALID_ARGS 输出}`

### EK-04 snapshot id 是“时间 + pid + 计数器 + 随机哈希”的 base36 标识，不是内容摘要
- layer: engineering / abstraction: L2
- claim: `new_snapshot_id` 取纳秒时间、进程 pid、进程内 `SNAPSHOT_COUNTER`，再用 `RandomState::hash_one` 混合，base36 编码，前缀 `s`，至少 4 位；随后 `validate_snapshot_id` 只校验 3–64 位 ASCII 字母数字/`-`/`_`。
- evidence: EV-005, EV-006
- scope: 未做碰撞概率测试；这是代码路径事实，不是密码学强度声明。
- links:
  - `{to: EK-08, type: causal, direction: out, note: id 在保存快照时生成并立即绑定到树}`
  - `{to: EK-09, type: constraint, direction: in, note: 保留策略按目录而非 id 语义驱逐}`
  - `{to: EK-10, type: constraint, direction: out, note: id 只在生成它的 session 目录内可解析}`

### EK-05 “唯一性捕获证明”要求整窗穷尽、唯一 full predicate 匹配、无未读字段
- layer: engineering / abstraction: L2
- claim: `proves_node` 只有在四个条件同时成立时才返回 true：整窗观察是 exhaustive、恰好一个节点匹配 full predicate、没有 unread 字段、且匹配节点就是目标节点；`count_nodes` 对匹配数 >1 的谓词只保留最后一个 index，因此多匹配不会被误算成唯一。
- evidence: EV-008
- scope: 适用于 tokenless 元素（Windows/Linux 的主要路径）；macOS 有 retained token 时走 strict element resolve，不依赖此证明。
- links:
  - `{to: EK-06, type: mechanism, direction: undirected, note: 捕获证明是后续 strict resolution 的前置事实}`
  - `{to: EK-07, type: causal, direction: out, note: 证明失败被映射为 absent/ambiguous/unknown}`
  - `{to: EK-03, type: constraint, direction: in, note: 必须先有快照限定 ref 才谈捕获证明}`

### EK-06 tokenless 解析必须先过 `unique_at_capture`，再整窗重算谓词
- layer: engineering / abstraction: L2
- claim: 没有 `axtok1:` 元素 token 时，解析先 `observe_saved_ref`：若 `unique_at_capture=false` 直接 `identity_not_unique`；否则读 recorded window，做 `WHOLE_WINDOW_DEPTH=50` 的整窗观察，重建 `saved_ref_node`，再用 full predicate 找唯一 live 匹配，最后 `resolve_locator_anchor` 落地并 `confirm_landed`。
- evidence: EV-009, EV-010, EV-011
- scope: Windows/Linux tokenless 路径；macOS 有 token 时不走这条；整窗深度上限 50 是硬边界。
- links:
  - `{to: EK-05, type: dependency, direction: in, note: 依赖捕获时已证明唯一}`
  - `{to: EK-07, type: causal, direction: out, note: 零/多/不可读三种结果进入不同错误}`
  - `{to: EK-13, type: dependency, direction: in, note: 自动等待只对这条解析链的失败重试}`

### EK-07 身份失败被拆成 absent / ambiguous / unknown 三类，而不是一个 STALE_REF
- layer: engineering / abstraction: L2
- claim: `unique_live_match` 零匹配 → `saved_ref_absent` → `STALE_REF`；≥2 匹配 → `saved_ref_ambiguous` → `AMBIGUOUS_TARGET`；任一 unread 字段或观察不完整 → `resolution_identity_unknown` → `TIMEOUT`。三者都是 `not_delivered`，但 retryable 分别 false / false / true。
- evidence: EV-010, EV-011
- scope: strict resolution 路径；`SNAPSHOT_NOT_FOUND` 是更前面的“快照不存在”，不属于这三类。
- links:
  - `{to: EK-06, type: causal, direction: in, note: 三类由解析结果分叉}`
  - `{to: EK-10, type: contrast, direction: undirected, note: 快照不存在与会话隔离是另一层失败}`
  - `{to: EK-13, type: dependency, direction: out, note: retryable 布尔决定自动等待是否继续}`

### EK-08 快照保存顺序固定：先写快照，再写 latest 指针，再 prune
- layer: engineering / abstraction: L2
- claim: `save_new_snapshot` 的锁定路径先生成新 id、写 snapshot 文件、写 `latest_snapshot_id`，最后 prune；`save_new_snapshot_unlocked_with_id` 是同一顺序的内部入口。保存失败不会让 latest 指向一个从未写完的文件。
- evidence: EV-012, EV-013
- scope: 正常与错误路径都走此顺序；prune 在 latest 缺失时会删除指针文件。
- links:
  - `{to: EK-04, type: causal, direction: in, note: id 在这一步生成}`
  - `{to: EK-09, type: causal, direction: out, note: 保存完成后立即触发保留策略}`
  - `{to: EK-25, type: subsystem, direction: undirected, note: 会话 manifest 与快照持久化共享 state root}`

### EK-09 快照保留是 128/96 的容量水位，不是时间 TTL
- layer: engineering / abstraction: L2
- claim: `MAX_SAVED_SNAPSHOTS=128`；超过后 prune 到低水位 96；按快照目录 mtime 删除最旧，但保留 latest 指向的那个。代码中没有基于时间戳的过期判断。
- evidence: EV-013, EV-012
- scope: 每个 session 的快照目录独立计数；“过期”的用户可见语义主要由 ref 身份失效解释，不由时间解释。
- links:
  - `{to: EK-08, type: causal, direction: in, note: 每次保存后执行}`
  - `{to: EK-10, type: constraint, direction: out, note: 驱逐只在当前 session 目录内发生}`
  - `{to: EK-25, type: contrast, direction: undirected, note: 保留策略按容量驱逐，会话结束只是标记，二者共同构成生命周期边界}`

### EK-10 快照按 session 隔离，跨 session 的 ref 不可解析
- layer: engineering / abstraction: L2
- claim: `RefStore` 的根是 `state_root/sessions/<session>`；没有 session 时落在 state_root。`load_snapshot` 只在该根下找文件，找不到返回 `SNAPSHOT_NOT_FOUND`，建议里明确要求在同一 session 内重拍快照。
- evidence: EV-014, EV-043
- scope: 会话由 `--session` 或 `AGENT_DESKTOP_SESSION` 固定；MCP server 启动时固定，子进程继承。
- links:
  - `{to: EK-04, type: constraint, direction: in, note: id 的可解析范围由 session 目录界定}`
  - `{to: EK-09, type: constraint, direction: in, note: 保留策略在 session 内执行}`
  - `{to: EK-22, type: contrast, direction: undirected, note: session 隔离不是跨进程互斥，后者由 lease 承担}`

### EK-11 `disposition.retry` 是 delivery 的静态映射，不按错误码或动作计算
- layer: engineering / abstraction: L1
- claim: `retry()` 只做五个分支：`NotDelivered → Safe`；`DeliveryUncertain`/`DeliveredUnverified`/`DeliveredVerified → Unsafe`；`Unknown → Unknown`。没有 error code、action type、target state 的输入。但在更早的层，Unknown 可被结算：dispatch 层 `settle_unknown_delivery` 只对 read_only/`INVALID_ARGS` 补 not_delivered；ref_action 的 `mark_pre_dispatch_resolution_failure` 对**所有**预投递 Unknown/NotDelivered 错误统一改 not_delivered。之后才进入这条映射。
- evidence: EV-015, EV-055, EV-056
- scope: delivery 值确定后的 ActionResult；Unknown 的结算不在本函数内。
- links:
  - `{to: EK-12, type: contrast, direction: undirected, note: 另一条轴是 resolution retryability，不由 delivery 决定}`
  - `{to: EK-13, type: constraint, direction: out, note: 自动等待要求 safe + not_delivered + retryable 三者同时成立}`
  - `{to: EK-18, type: causal, direction: in, note: delivery 由执行步骤和后置验证推导}`

### EK-12 `details.retryable` 是独立的第二轴，可与 `retry=safe` 组合出“安全但不可成功”
- layer: engineering / abstraction: L2
- claim: `AdapterError.retryability` 由 `details.retryable` 布尔推导；`STALE_REF`（absent）与 `AMBIGUOUS_TARGET` 都是 not_delivered → retry safe，但 retryable=false；`TIMEOUT`（identity_unknown）是 safe 且 retryable=true；`POLICY_DENIED` 也是 safe 但语义上重试无益。
- evidence: EV-011, EV-016, EV-017
- scope: 适用于 strict resolution 错误；`ACTION_FAILED` 的 retryability 取决于具体 details，未统一。
- links:
  - `{to: EK-11, type: contrast, direction: undirected, note: delivery safety 与 resolution admissibility 正交}`
  - `{to: EK-13, type: dependency, direction: out, note: 自动等待消费 retryable}`
  - `{to: EK-07, type: causal, direction: in, note: 错误分类提供 retryable 值}`

### EK-13 自动等待只在“未投递 + 明确可重试的解析失败”时重试，且有单一 deadline
- layer: engineering / abstraction: L2
- claim: `execute_with_deadline` 只有 `timeout_ms > 0` 才轮询；dispatch 失败后仅当 `disposition == not_delivered && error.is_retryable_resolution_failure() && deadline 未到` 才回到 wait。`is_retryable_resolution_failure` 只接受 `STALE_REF`、`AMBIGUOUS_TARGET`、`TIMEOUT`、`APP_UNRESPONSIVE` 且 `details.retryable=true`。`ACTION_FAILED`、`POLICY_DENIED` 即使 not_delivered 也直接返回；预算耗尽时把最后一次 refusal 放进 `details.refusal`。
- evidence: EV-017, EV-022, EV-021
- scope: 单次 CLI/MCP 调用内的自动等待；不跨进程、不跨命令。
- links:
  - `{to: EK-11, type: constraint, direction: in, note: 必须 not_delivered}`
  - `{to: EK-12, type: dependency, direction: in, note: 必须 retryable=true}`
  - `{to: EK-17, type: dependency, direction: in, note: 重试的是 preflight 之前的解析阶段}`

### EK-14 actionability 是固定顺序的七个门，任一失败都在投递前返回
- layer: engineering / abstraction: L2
- claim: `stable_preflight` 依次构造 `visibility → stability（pointer delivery 需要时）→ enabled → editable → action_supported → policy`，全 pass 且 pointer delivery 为 Physical 时才做 `receives_events` hit-test。失败统一 `not_delivered`。
- evidence: EV-018, EV-019, EV-021
- scope: `dispatch_resolved_landing` 的 preflight；scroll 恢复在 gate 前有一次机会。
- links:
  - `{to: EK-15, type: subsystem, direction: undirected, note: action_supported 与 policy 是同一门集合的两段}`
  - `{to: EK-16, type: dependency, direction: out, note: 门之前必须先有 live element}`
  - `{to: EK-17, type: causal, direction: out, note: 门通过后才进入 dispatch}`

### EK-15 Click/RightClick 优先语义投递；Double/TripleClick 只允许 headed
- layer: engineering / abstraction: L2
- claim: `action_supported` 对 Click/RightClick 若 semantic direct delivery 可用则 pass；否则要求 `allow_cursor_move && allow_focus_steal` 同时为真，否则 `POLICY_DENIED` 并标 terminal。Double/TripleClick 只允许 headed。
- evidence: EV-019, EV-025
- scope: 适用于 pointer 类动作；键盘/文本动作有各自的 delivery 选择。
- links:
  - `{to: EK-02, type: dependency, direction: in, note: adapter 的能力声明决定 semantic 是否可用}`
  - `{to: EK-19, type: contrast, direction: undirected, note: headed 是放开物理 fallback 的许可，不是动作本身}`
  - `{to: EK-20, type: constraint, direction: out, note: semantic 可用时会把 request 压回 headless}`

### EK-16 live element 复检要求 role 非 unknown 且等于记录值，identity 必须 Match
- layer: engineering / abstraction: L2
- claim: `validate_live_identity` 要求 role 非 unknown、与 recorded role 相等、identity 判定为 Match；Unknown 映射 `APP_UNRESPONSIVE` 且 retryable=true；role 变化视为身份不一致。
- evidence: EV-020, EV-018
- scope: preflight 的 live 复检；tokenless 与 token 路径都做。
- links:
  - `{to: EK-14, type: dependency, direction: in, note: 是 gate 的前置观察}`
  - `{to: EK-07, type: mechanism, direction: undirected, note: 同一身份判定语义在解析与 preflight 复用}`
  - `{to: EK-18, type: causal, direction: out, note: 复检结果参与后置验证的基线}`

### EK-17 动作管线是“解析 → 一次 scroll 恢复 → 门 → lease → 单次 dispatch → 后置验证”
- layer: engineering / abstraction: L2
- claim: `dispatch_resolved_landing` 解析 ref 后，若元素不在可命中区域会做一次 scroll 恢复；随后 stable_preflight；通过后由调用方持有 lease 进入 `execute_verified_action`；整个管线只有一次实际动作 dispatch，自动等待循环可能在 dispatch 前重复解析，但不会重复投递。
- evidence: EV-021, EV-022, EV-008
- scope: 单个 ref 动作；batch 是多个动作的顺序组合，不是这条管线的原子扩展。
- links:
  - `{to: EK-14, type: causal, direction: in, note: 门是管线的一段}`
  - `{to: EK-18, type: causal, direction: out, note: 验证是管线终点}`
  - `{to: EK-22, type: dependency, direction: out, note: dispatch 必须在全局 lease 内}`

### EK-18 后置验证只对需要读回的动作执行，且“元素值正确”不等于“应用已提交”
- layer: engineering / abstraction: L2
- claim: `execute_verified_action` 对 `requires_state_readback()` 的动作先读 before，执行后轮询 postcondition（50ms 间隔，最长 400ms 或 lease deadline）；匹配则 `delivered_verified`，无足够证据则 `delivered_unverified`，不匹配则 `ACTION_FAILED`。写 value 的动作即使 verified，details 仍写 `application_commit: not_verified`。
- evidence: EV-021, EV-018
- scope: `TypeText`/`Toggle` 等需要读回的动作；不读回的动作直接返回 adapter 结果，disposition 由执行步骤推导。
- links:
  - `{to: EK-17, type: causal, direction: in, note: 管线终点}`
  - `{to: EK-11, type: causal, direction: out, note: 验证结果决定 delivery，再决定 retry}`
  - `{to: EK-16, type: dependency, direction: in, note: before 观察复用 live identity 结果}`

### EK-19 `InteractionPolicy` 只有两个布尔；headed 同时放开焦点与指针
- layer: engineering / abstraction: L1
- claim: `InteractionPolicy` 的字段只有 `allow_focus_steal` 与 `allow_cursor_move`；headless 为 false/false，headed 为 true/true；`focus_fallback` 是独立构造器。`with_headed` 直接把 context policy 设为 headed。
- evidence: EV-025, EV-024
- scope: 所有动作请求；没有第三个“仅点击不抢焦点”的通用模式，只有专门构造器。
- links:
  - `{to: EK-15, type: contrast, direction: undirected, note: 动作支持性读取这两个布尔}`
  - `{to: EK-20, type: constraint, direction: out, note: 语义投递可覆盖 headed 的两个许可}`
  - `{to: EK-21, type: constraint, direction: out, note: focused-app 要求也会覆盖}`

### EK-20 语义投递可用时，request policy 被强制压回 headless
- layer: engineering / abstraction: L2
- claim: `ref_action` 在 preflight 报 `PointerDelivery::Semantic` 时，把 request policy 改回 headless；即使调用方传了 `--headed`，该动作也不会移动物理指针或抢焦点。
- evidence: EV-023
- scope: 仅 pointer delivery 为 Semantic 的动作；键盘输入仍可能走 headed 的物理路径。
- links:
  - `{to: EK-19, type: constraint, direction: in, note: 覆盖 headed 的两个布尔}`
  - `{to: EK-21, type: mechanism, direction: undirected, note: 同一“按动作降级”的机制}`
  - `{to: EK-15, type: dependency, direction: in, note: Semantic 可用性来自 action_supported}`

### EK-21 `headed_requirement == FocusedApplication` 时，semantic request 也降回 headless
- layer: engineering / abstraction: L2
- claim: `evaluate` 在 headed requirement 为 FocusedApplication 时，把 semantic request 的 policy 降回 headless；因此 headed 的“允许”不是“必然执行物理输入”，而是按动作需求重新裁剪。
- evidence: EV-024, EV-021
- scope: 动作元数据声明 FocusedApplication 的场景；不是所有 headed 动作。
- links:
  - `{to: EK-19, type: constraint, direction: in, note: 覆盖 headed 许可}`
  - `{to: EK-20, type: mechanism, direction: undirected, note: 同一降级模式的两个触发点}`
  - `{to: EK-15, type: dependency, direction: in, note: 需求来自动作能力表}`

### EK-22 全局 interaction lease 是机器级、跨进程的独占锁，不是 per-app 锁
- layer: engineering / abstraction: L2
- claim: Unix 用 `/tmp/agent-desktop-<uid>/interaction.lock` 的 flock + process guard；目录必须当前 uid 私有、非 symlink、0700。Windows 用 token-derived 目录下的独占 `CreateFileW`，继承 handle 要 file identity 匹配且 exclusivity probe 通过。lease 不按 app 分片。
- evidence: EV-026, EV-028
- scope: 所有会改变桌面状态的 dispatch；读操作不需要 lease。
- links:
  - `{to: EK-23, type: constraint, direction: out, note: cursor 锁必须先于 lease 获取}`
  - `{to: EK-17, type: dependency, direction: in, note: dispatch 在 lease 内}`
  - `{to: EK-10, type: contrast, direction: undirected, note: session 隔离与机器级互斥是两层不同的边界}`

### EK-23 cursor 锁按 session/agent 粒度，且顺序固定为“先 cursor，后 lease”
- layer: engineering / abstraction: L2
- claim: `hold_cursor` 按 session 或 `agent-<agent_id>` 加文件锁；注释明确“先 cursor lock 再 interaction lease，从不反向”，不同 cursor 可以并行。`execute_with_deadline` 先 `hold_cursor` 再 `acquire_interaction_lease`。
- evidence: EV-027, EV-028, EV-026
- scope: 多 agent 共用一台机器时；单 agent 单 session 仍走同一顺序。
- links:
  - `{to: EK-22, type: constraint, direction: in, note: 反向获取会死锁}`
  - `{to: EK-29, type: dependency, direction: in, note: agent_id 决定 cursor 锁的命名空间}`
  - `{to: EK-24, type: contrast, direction: undirected, note: 锁串行化不是 daemon 事务}`

### EK-24 held key/button 命令被静态拒绝，因为没有 daemon 能保证释放
- layer: engineering / abstraction: L2
- claim: `key-down`、`key-up`、`mouse-down`、`mouse-up` 在解析参数/能力检查后直接 `input_hold_policy::reject`，返回 `ACTION_NOT_SUPPORTED`，建议改用 `press`/`mouse-click`/`drag`；`reject` 文本说明 held input 需要 daemon-owned transaction 才能保证 release。
- evidence: EV-029, EV-041
- scope: 四个命令；`press` 与 `drag` 是完整事务，不受影响。
- links:
  - `{to: EK-23, type: contrast, direction: undirected, note: 进程内锁不能替代跨命令的 held-state 所有权}`
  - `{to: EK-41, type: causal, direction: in, note: 61 个命令中这 4 个不计入 operational}`
  - `{to: EK-22, type: dependency, direction: in, note: 若未来支持，需要 lease/daemon 语义}`

### EK-25 会话有 manifest 与 liveness 租约；end 只写结束时间，gc 才回收
- layer: engineering / abstraction: L2
- claim: `session start` 写 0600 的 `session.json`（原子替换），记录 trace/artifacts/cursor overlay；会话存活由 `liveness/` 下的文件锁是否 held 判定，没有心跳/TTL；`session end` 写 `ended_at`；若 artifacts 为 Full，会删掉那些在 trace artifacts 中已有完全相同副本的快照目录（保留副本）；`session gc` 才做整体回收。
- evidence: EV-047, EV-012, EV-014
- scope: 命名会话；无 session 的一次性调用不产生 manifest。
- links:
  - `{to: EK-08, type: subsystem, direction: undirected, note: 共享 state root 与持久化约定}`
  - `{to: EK-09, type: constraint, direction: in, note: 快照保留在会话目录内}`
  - `{to: EK-29, type: dependency, direction: out, note: 多 agent 归属写入会话状态}`

### EK-26 state root 必须绝对、非 symlink、当前用户所有、权限 0700
- layer: engineering / abstraction: L2
- claim: `resolve_state_root` 接受 `AGENT_DESKTOP_HOME` 或默认 home；要求绝对路径、非 symlink、由当前 uid 拥有。**新建**目录时以 0700 创建；但对已存在的 override 目录，`validate_env_root` 不检查 mode，只检查类型/所有权。Unix 的文件写入再各自 0600。
- evidence: EV-043, EV-044
- scope: Unix 最严格；Windows 的 `is_owned_by_current_user` 恒为 true，权限依赖 ACL/宿主。
- links:
  - `{to: EK-27, type: subsystem, direction: undirected, note: 私有文件写入的根}`
  - `{to: EK-10, type: constraint, direction: in, note: 会话目录在此根下}`
  - `{to: EK-28, type: dependency, direction: out, note: 权限拒绝先于命令执行}`

### EK-27 私有状态文件用 0600 + 原子替换；导出产物走用户指定路径
- layer: engineering / abstraction: L2
- claim: `write_private_atomic` 在父目录创建临时文件，Unix 设 0600，写入后 rename；`write_user_output` 是导出到用户路径的例外，不强制 0600。`session.json`、snapshot、trace 走前者。
- evidence: EV-044, EV-047
- scope: 状态目录内的文件；截图/导出文件按用户参数。
- links:
  - `{to: EK-26, type: dependency, direction: in, note: 依赖已验证的私有根}`
  - `{to: EK-43, type: subsystem, direction: undirected, note: trace 是私有状态文件的一种}`
  - `{to: EK-45, type: contrast, direction: undirected, note: 截图可能内联返回，不一定落盘}`

### EK-28 命令权限分四类；剪贴板读写不需要无障碍权限
- layer: engineering / abstraction: L2
- claim: `permission_requirements` 把命令分为 None/Accessibility/ScreenCapture/AccessibilityAndScreenCapture；`clipboard-get`、`clipboard-set` 为 None；`screenshot` 需要 ScreenCapture；大多数观察/动作需要 Accessibility。
- evidence: EV-038
- scope: 适用于 CLI/MCP 的 preflight；FFI 调用方自行保证系统权限。
- links:
  - `{to: EK-29, type: subsystem, direction: undirected, note: 同一 preflight 的另一条门}`
  - `{to: EK-14, type: constraint, direction: out, note: 权限门是 actionability 之前的外部门}`
  - `{to: EK-44, type: dependency, direction: out, note: 剪贴板无权限门导致其信任边界不同}`

### EK-29 多 agent 模式下，变更类无障碍命令必须带 `agent-id`
- layer: engineering / abstraction: L2
- claim: 启用多 agent 时（cursor overlay 或显式 agent-id），`Accessibility` 类中会改变桌面状态的命令要求 `--agent-id`；纯读取命令不要求。agent id 合法字符受校验，并用于 cursor 锁命名空间。
- evidence: EV-039, EV-038, EV-027
- scope: 多 agent 会话；单 agent 可省略。
- links:
  - `{to: EK-28, type: dependency, direction: in, note: 只对 Accessibility 类生效}`
  - `{to: EK-23, type: dependency, direction: out, note: agent-id 决定 cursor 锁键}`
  - `{to: EK-25, type: subsystem, direction: undirected, note: 归属写入会话状态}`

### EK-30 MCP server 是逐行 JSON-RPC 的 stdio 长驻进程，限 4 MiB/8 并发
- layer: engineering / abstraction: L2
- claim: `serve` 读 stdin 每行一个 JSON-RPC；`MAX_MESSAGE_BYTES=4MiB`，`MAX_CONCURRENT_CALLS=8`；`tools/call` 每次 `std::thread::spawn`，超过 8 个返回 busy；支持 modern `2026-07-28` 与 4 个 legacy 协议版本。
- evidence: EV-030, EV-049
- scope: 仅 `agent-desktop mcp` 子命令；不监听网络端口。
- links:
  - `{to: EK-31, type: causal, direction: out, note: 每个工具调用转成一次子进程}`
  - `{to: EK-33, type: causal, direction: out, note: 子进程 stdout 被映射成 MCP 结果}`
  - `{to: EK-38, type: mechanism, direction: undirected, note: 共享同一 envelope 契约}`

### EK-31 MCP 每个工具调用都 spawn 当前可执行文件，stdin 置 null，globals 固定在最前
- layer: engineering / abstraction: L2
- claim: `call` 每次 `Command::new(current_exe())`；把 server 启动时固定的 `--session/--headed/--trace/...` 放在参数最前；child 的 stdin 为 null；`sandbox exec` 不继承 globals，因为 guest command 自带 flags。
- evidence: EV-031, EV-032
- scope: 所有 MCP 工具；没有进程内复用或连接池。
- links:
  - `{to: EK-30, type: causal, direction: in, note: server 生命周期决定 globals}`
  - `{to: EK-32, type: causal, direction: out, note: 参数被拼进 argv}`
  - `{to: EK-39, type: contrast, direction: undirected, note: FFI 是进程内调用，不走子进程}`

### EK-32 MCP catalog 排除 `--stdin`，文本只能作为参数进 argv
- layer: engineering / abstraction: L2
- claim: `catalog::tools` 递归收集 clap leaf，工具名 `desktop_<path joined _>`；`argv` 排除 global、hidden、`stdin`、help/version；参数拼成 `--flag=value`。因此 MCP 的 `desktop_type`/`desktop_set_value`/`desktop_clipboard_set` 不能使用 CLI 的 stdin 保密路径，文本会出现在子进程 argv。
- evidence: EV-032, EV-033, EV-037
- scope: MCP transport；CLI 直接调用仍可用 `--stdin`。
- links:
  - `{to: EK-31, type: causal, direction: in, note: argv 由子进程构造}`
  - `{to: EK-37, type: contrast, direction: undirected, note: CLI stdin 专门避免 argv 暴露}`
  - `{to: EK-33, type: dependency, direction: out, note: schema 与结果映射同源于 catalog}`

### EK-33 MCP 结果把 envelope 放进 structuredContent + text，图片转 image block，isError 由 ok 反推
- layer: engineering / abstraction: L2
- claim: `envelope_result` 解析 stdout 的 Envelope 或 Passthrough；JSON 放 `structuredContent` 并同时给 text，图片转 image content block；`isError = envelope.ok != true`。
- evidence: EV-031, EV-030
- scope: 所有 MCP 工具返回；passthrough 命令不强行包 envelope。
- links:
  - `{to: EK-30, type: causal, direction: in, note: server 转发结果}`
  - `{to: EK-38, type: mechanism, direction: undirected, note: 同一 envelope 语义}`
  - `{to: EK-32, type: dependency, direction: in, note: schema 来自同一 catalog}`

### EK-34 batch 是顺序、非原子、默认不 stop-on-error 的组合，但保留每条命令的 retry 契约
- layer: engineering / abstraction: L2
- claim: `execution` 顺序执行，`semantics` 自报 `atomic:false`、`order:sequential`、`batch_retries:false`、`command_retry_contracts:preserved`；`stop_on_error` 默认 false；默认 `timeout_ms=60000`；失败条目继续跑，deadline 到后剩余标 not_started。
- evidence: EV-034, EV-035
- scope: batch 内；不能嵌套、不能包含 `sandbox`/`cursor-overlay`。
- links:
  - `{to: EK-35, type: constraint, direction: in, note: 受条目与字节上限约束}`
  - `{to: EK-38, type: mechanism, direction: undirected, note: 每条结果仍是 envelope}`
  - `{to: EK-17, type: contrast, direction: undirected, note: 单动作管线不是 batch 的原子单位}`

### EK-35 batch 有 1 MiB 输入、64 条目、4 MiB 输出三个硬上限
- layer: engineering / abstraction: L1
- claim: `MAX_BATCH_JSON_BYTES=1MiB`、`MAX_BATCH_ENTRIES=64`、`MAX_BATCH_OUTPUT_BYTES=4MiB`；超限在准备阶段拒绝。
- evidence: EV-035
- scope: batch JSON 与结果；不适用于单命令。
- links:
  - `{to: EK-34, type: dependency, direction: out, note: 执行受准备阶段约束}`
  - `{to: EK-36, type: constraint, direction: in, note: 解析阶段先拒绝不支持的命令}`
  - `{to: EK-30, type: contrast, direction: undirected, note: MCP 有独立的 4MiB/8 并发边界}`

### EK-36 batch 拒绝 `--stdin`、嵌套 batch、`sandbox`、`cursor-overlay`
- layer: engineering / abstraction: L2
- claim: `parse_command` 在 batch 条目里拒绝 stdin 参数、嵌套 batch、以及 `sandbox`/`cursor-overlay` 子命令；这些命令需要交互/长驻状态，不能放进顺序组合。
- evidence: EV-036
- scope: batch 解析；CLI 直接调用不受限。
- links:
  - `{to: EK-34, type: constraint, direction: in, note: 组合边界}`
  - `{to: EK-37, type: contrast, direction: undirected, note: stdin 被两个 transport 以不同方式处理}`
  - `{to: EK-30, type: contrast, direction: undirected, note: MCP 对 sandbox 的特殊 globals 处理}`

### EK-37 CLI `--stdin` 限 128 KiB、要求管道、拒绝 NUL，并在结果中删掉 value
- layer: engineering / abstraction: L2
- claim: `read_stdin` 要求非 TTY 的 pipe/redirect，拒绝 NUL 字节，UTF-8，最大 128 KiB；仅 `type`/`set-value`/`clipboard-set` 支持。`redact_result` 在 stdin 模式下递归删除结果对象里的 `value` 字段，但只处理 `Ok(data)` 与 `AppError::Adapter(details)`。
- evidence: EV-037
- scope: CLI 直接调用；MCP schema 不暴露 stdin，batch 明确拒绝。
- links:
  - `{to: EK-32, type: contrast, direction: undirected, note: MCP 无法使用这条保密路径}`
  - `{to: EK-38, type: dependency, direction: out, note: 返回仍走统一 envelope}`
  - `{to: EK-36, type: constraint, direction: in, note: batch 拒绝 stdin}`

### EK-38 所有传输共享 `ENVELOPE_VERSION="2.6"` 的 ok/command/data/error 结构
- layer: engineering / abstraction: L1
- claim: `output::ENVELOPE_VERSION = "2.6"`；成功为 `{version, ok:true, command, data}`，失败为 `{version, ok:false, command, error:{code,message,suggestion,recovery,platform_detail,details,disposition}}`；CLI、MCP 子进程、batch 条目都用它。
- evidence: EV-050, EV-031, EV-034
- scope: 有 envelope 的命令；`sandbox exec` 等 passthrough 例外。
- links:
  - `{to: EK-33, type: mechanism, direction: undirected, note: MCP 映射此结构}`
  - `{to: EK-34, type: mechanism, direction: undirected, note: batch 每条结果复用}`
  - `{to: EK-03, type: dependency, direction: in, note: 参数错误用同一 error 结构}`

### EK-39 FFI 用 handle 注册表与平行 adapter 选择，进程内调用 core
- layer: engineering / abstraction: L2
- claim: FFI 侧有 `AGENT_DESKTOP_ADAPTER` 的 trait-object 注册表与 `create_default_adapter` 的 `#[cfg(target_os)]` 选择；调用不 spawn CLI，直接进 core。
- evidence: EV-052, EV-003
- scope: C ABI 调用方；与 CLI 共享错误结构但生命周期由 handle 管理。
- links:
  - `{to: EK-01, type: mechanism, direction: undirected, note: 同一编译期平台选择模式}`
  - `{to: EK-38, type: dependency, direction: in, note: 错误/结果结构同源}`
  - `{to: EK-31, type: contrast, direction: undirected, note: MCP 是子进程，FFI 是进程内}`

### EK-40 Linux 的 Wayland 物理指针被显式拒绝，键盘激活策略不同
- layer: engineering / abstraction: L2
- claim: `physical_pointer_refusal()` 在 `Backend::Wayland` 时返回 refusal；`keyboard_needs_window_activation()` 对 Wayland 为 false。能力矩阵进一步限定 double/triple-click、hover、drag 仅 X11 + headed；`press` 与 text keys 在 X11 与部分 Mutter Wayland 可用；窗口控制多数需 X11 client；screenshot 走 portal consent。
- evidence: EV-041, EV-042
- scope: Linux adapter；X11 与 Wayland 不是能力对等。
- links:
  - `{to: EK-02, type: causal, direction: in, note: 默认拒绝迫使显式 capability 声明}`
  - `{to: EK-15, type: contrast, direction: undirected, note: 物理动作在 Wayland 无 fallback}`
  - `{to: EK-01, type: subsystem, direction: undirected, note: 平台差异在 adapter 层收口}`

### EK-41 CLI 有 61 个命令名，4 个 held 命令被拒，57 个 operational
- layer: engineering / abstraction: L1
- claim: `contract_command_surface_tests` 硬断言 `cli_command_names().len() == 61`；`key-down`/`key-up`/`mouse-down`/`mouse-up` 解析后拒绝，因此 57 个命令会进入 dispatch。这 57 个不是“全平台都可用”：各平台 adapter 仍可能返回 `not_supported`。
- evidence: EV-050, EV-029, EV-042
- scope: v1.3.1；README 的 61/57 与此一致，候选卡的 60/56 已过期。
- links:
  - `{to: EK-24, type: causal, direction: in, note: 4 个拒绝命令来自 held-input 策略}`
  - `{to: EK-42, type: subsystem, direction: undirected, note: skill 文档描述同一命令面}`
  - `{to: EK-40, type: constraint, direction: out, note: 平台能力决定哪些命令在目标平台真正可执行}`
  - `{to: EK-28, type: dependency, direction: in, note: 每个命令映射权限类别}`

### EK-42 平台 skill 文档在编译期 include_str! 进 binary，不存在运行时目录覆盖
- layer: engineering / abstraction: L2
- claim: `skills.rs` 用 `include_str!` 把 agent-desktop / macOS / Windows / Linux / FFI / jev-desktop 的 SKILL.md 与 references 编译进 binary；`skills` 命令按平台别名返回文本，内容与二进制版本绑定。
- evidence: EV-051
- scope: 内置 skill 文本；`apps/docs` 与仓库 `skills/` 是源，运行时不可替换。
- links:
  - `{to: EK-41, type: dependency, direction: in, note: 文档与命令面同版本}`
  - `{to: EK-38, type: subsystem, direction: undirected, note: 通过统一 envelope 返回文本}`
  - `{to: EK-01, type: mechanism, direction: undirected, note: 平台选择与平台文档同源}`

### EK-43 trace 对 a11y 字段做广泛递归脱敏，不是只脱敏密码；没有 `--trace-full`
- layer: engineering / abstraction: L2
- claim: `sanitize_trace_value` 对 key 名做 camel/snake 分词后匹配 `SENSITIVE_KEYS`，不只包含 `text/value/secret/token/password`，还包含 `name/description/label/title/url/dom/classes/body/query/selector/placeholder` 等；`actions` 与 `key` 整字段脱敏。命中后值被替换为 `{"redacted": true}`，不是摘要。trace 写入路径固定调用它，没有 `--trace-full` 开关；完整证据只通过 session 的 `--screenshots`（`ArtifactsMode::Full`）另行落盘。
- evidence: EV-048, EV-047
- scope: trace JSONL 与 FFI log callback；不适用于命令返回的 `data`（如 `clipboard-get`）。
- links:
  - `{to: EK-26, type: subsystem, direction: undirected, note: trace 落在私有 state root}`
  - `{to: EK-27, type: dependency, direction: in, note: 私有文件写入}`
  - `{to: EK-44, type: contrast, direction: undirected, note: trace 会脱敏 a11y 文本，但剪贴板命令直接返回未脱敏文本}`

### EK-44 clipboard-get 直接返回文本/文件列表/图片，且不受无障碍权限门约束
- layer: engineering / abstraction: L2
- claim: `clipboard-get` 的权限类别为 None；返回 `{kind:"text", text}` 或 files 或 image base64；`clipboard-set` 也是 None。它读取的是当前用户剪贴板，不做内容分级或脱敏。
- evidence: EV-038, EV-044
- scope: 所有平台；Wayland 可能需要 portal/compositor 支持，代码路径由 adapter 决定。
- links:
  - `{to: EK-28, type: dependency, direction: in, note: 权限表将它归为 None}`
  - `{to: EK-43, type: contrast, direction: undirected, note: trace 会脱敏，但命令返回值不会}`
  - `{to: EK-45, type: subsystem, direction: undirected, note: 同属“桌面内容读取”面}`

### EK-45 screenshot 默认内联 base64 返回，可选写文件
- layer: engineering / abstraction: L2
- claim: `screenshot` 默认返回 `data:{image:{format,width,height,scale,base64}}`；带 `--output` 时写用户路径；需要 ScreenCapture 权限；可指定 window/app/region。
- evidence: EV-038, EV-044
- scope: 所有平台；Wayland 走 portal consent。
- links:
  - `{to: EK-44, type: subsystem, direction: undirected, note: 同属桌面内容读取}`
  - `{to: EK-27, type: contrast, direction: undirected, note: 默认不落私有 state，而是直接返回}`
  - `{to: EK-28, type: dependency, direction: in, note: 需要 ScreenCapture}`

---

## 防退化自检

- 孤立 EK：0。每条至少有 2 条边。
- 同子系统假聚合：KO 生成时未使用“都属于 refs/actions”之类理由；见 `03-knowledge-layer/knowledge_layer.md` 的 `aggregation_rule`。
- 工程层未因 KO 删除：45 条全部保留，KO 只引用、不替换。
