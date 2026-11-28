# Counterexample Ledger（反例预算制）

> 规则：每个 L3+ KO 至少 3 个定向反例攻击。不是“找一句反话”，而是找**能让 claim 不成立的真实路径**。
> 结果分类：`SURVIVES`（claim 在边界内成立，补边界） / `NARROWED`（scope 收紧） / `DOWNGRADED`（降层或改 claim） / `REFUTED`（应删除）。
> 本轮无 `REFUTED`；有 3 个 `NARROWED` 改变了措辞，1 个 `DOWNGRADED` 从“全局”降为“默认路径”。

---

## KO-01（L4）引用是重新挣得的身份证明

### CE-01-1 macOS retained token 路径
- 攻击: 若 `axtok1:` token 可直接 `resolve_element_strict`， identity 由对象 token 保证，不需要整窗谓词重算；那么“每次重新证明”就是错的。
- 代码核对: `resolve_saved_ref.rs:28-47` 有 token 时先走 `adapter.resolve_element_strict`；只有无 token 才走 `observe_saved_ref` + full predicate。macOS adapter 提供 retained token。
- 判定: **NARROWED**。KO-01 的 claim 已限定“无稳定对象 ID 的 UI 平面”；token 路径是“稳定 ID + live 复检”，不是同一证明类型。
- 影响: 不改 KO，保留边界；EK-05 的 scope 已写明 macOS token 例外。

### CE-01-2 token 也可能 stale，strict resolve 是否仍算“证明”？
- 攻击: retained token 可能指向已销毁对象；若 strict resolve 直接成功返回旧对象，引用就是指针，不是证明。
- 代码核对: token 解析后仍进 `stable_preflight` 的 live 复检（`actionability/live.rs:101-158`），要求 role/identity Match；token 解析失败会走错误，不会静默点击。
- 判定: **SURVIVES**。token 是“更强的身份线索”，仍需 live 复检；“证明”包括对象解析 + live 校验，不是单靠 token。
- 影响: KO-01 的“重新证明”应读作“每次动作前重新校验”，不是“每次必须整窗重算”。

### CE-01-3 整窗观察不完整时，协议是否会把可用元素全部拒绝？
- 攻击: `proves_node` 要求 exhaustive + 无 unread；大型虚拟化 app 可能永远不完整，导致 `unique_at_capture=false`，所有 ref 不可用。
- 代码核对: tokenless 且 `unique_at_capture=false` 直接 `identity_not_unique`（`resolve_saved_ref.rs:89-116`），这是 fail-closed；不是错误点击，但可用性下降。
- 判定: **SURVIVES**（安全性成立，可用性有代价）。KO-01 讲可靠性，不讲覆盖率；CAND-08 记录误拒风险。
- 影响: 不改 KO；Candidate 记录。

---

## KO-02（L3）快照是有作用域、可驱逐的能力凭证

### CE-02-1 `session end` 后 ref 仍可解析
- 攻击: 如果 `end` 只写 `ended_at`，`RefStore` 不检查结束状态，那么“能力凭证”在会话结束后仍有效，scope 说法不成立。
- 代码核对: `end_session`（`session/mod.rs:330-350`）只写 `ended_at`；Full artifacts 下会去重删除已有副本的快照目录。`load_snapshot` 只看目录/文件，不读 manifest 的 `ended_at`。
- 判定: **NARROWED**。KO-02 的“作用域”是**目录作用域**，不是“会话活跃期”。`end` 不是 revoke；revoke 需要 gc/删除目录。
- 影响: 已在 KO-02 边界补“end 不撤销可解析性”；CAND-07 记录隐私预期差。

### CE-02-2 prune 可能删掉另一个进程正在用的快照
- 攻击: 多 agent 并发时，A 刚拿到 ref，B 保存新快照触发 prune 到 96，可能删掉 A 的目录；A 随后解析失败。那“凭证”在动作期间并不稳定。
- 代码核对: prune 按目录 mtime 删旧，保留 latest；没有“正在使用”的引用计数（`refs_store_prune.rs:74-121`）。lease 只串行 dispatch，不保护 store。
- 判定: **SURVIVES**（KO 说的是“可被驱逐、有界”，不是“动作期间稳定”）。这是一个真实 race，KO 不承诺稳定持有。
- 影响: 边界补“prune 不与 ref 使用做引用计数”；CAND 未列，可作为后续候选。

### CE-02-3 `latest_snapshot_id` 是否让旧 ref 永远可解析？
- 攻击: 如果 latest 指针被用来兜底解析，旧 ref 可能被重定向到新快照，scope 失效。
- 代码核对: `load_snapshot` 按传入 snapshot id 找目录；`latest_snapshot_id` 只在保存/prune 时使用，不参与 `load_ref` 的 id 解析。
- 判定: **SURVIVES**。latest 是写入侧指针，不是读取侧别名。
- 影响: 无。

---

## KO-03（L4）重试二维契约

### CE-03-1 `Unknown` delivery 会被 dispatch 层改写
- 攻击: 如果 `Unknown` 在某些命令上被改成 `not_delivered`，那么“静态映射”不成立。
- 代码核对: `src/dispatch/disposition.rs:9-24` 的 `settle_unknown_delivery` 只对 read_only 或 `INVALID_ARGS` 的 Unknown 补 `not_delivered`；其余保持 Unknown。也就是说，映射前有一个**受限的结算**。
- 判定: **NARROWED**。EK-11 的“纯静态映射”应读作“在 delivery 值确定后静态映射”；Unknown 的结算发生在更早的 dispatch 层。
- 影响: KO-03 claim 补“delivery 值本身可能被 dispatch 结算”；不改变二维结论。

### CE-03-2 `check`/`uncheck` 是幂等的，但 map 标 unsafe
- 攻击: 如果动作本身幂等，`delivered_unverified → retry unsafe` 就是过度保守；agent 完全可以安全重试。
- 代码核对: `delivery_semantics.rs:46-54` 不接收 action；`check`/`uncheck` 的 CLI help 标 idempotent，但 map 仍 unsafe。`click`/`type` 不幂等。
- 判定: **SURVIVES**（保守但不错）。`unsafe` 的语义是“不能保证不重复副作用”，不是“必定有害”；幂等动作是调用方可利用的额外知识，不在工具契约内。
- 影响: 边界补“unsafe 是保守默认，不排除调用方基于动作语义自行判断”。

### CE-03-3 agent 无视 retry 再发一次，工具是否真的不阻止？
- 攻击: 也许存在跨调用去重/幂等键。
- 代码核对: 每次 CLI/MCP 调用独立进程；`ref_action_exactly_once_tests` 的断言是单次 `execute_with_auto_wait` 内 `dispatch_calls == 1`；没有跨进程状态键。MCP 每次 spawn 子进程。
- 判定: **SURVIVES**。没有跨调用强制。
- 影响: KO-03 明确“不构成强制”。

---

## KO-04（L4）投递前证明 + 单次投递 + 投递后取证

### CE-04-1 不读回的动作没有后置取证
- 攻击: `click` 不 `requires_state_readback`，`execute_verified_action` 直接返回 adapter 结果；没有 postcondition。那“三段结构”对 click 不成立。
- 代码核对: `post_action.rs:14-16` 对不读回动作直接 `adapter.execute_action`；disposition 由 steps 推导，最多 `delivered_unverified`。
- 判定: **NARROWED**。KO-04 应说“按动作是否需要读回做后置取证”，不是所有动作都有第三段。
- 影响: 已在 claim 与边界写明；EK-18 同样限定。

### CE-04-2 preflight 通过后 UI 变化（TOCTOU）
- 攻击: 门通过到 dispatch 之间没有 UI 冻结；元素可能在毫秒内被替换/禁用，preflight 的“证明”不是原子保证。
- 代码核对: `dispatch_resolved_landing` 在 lease 内做 preflight 后立即 dispatch，但 lease 只互斥工具，不冻结应用；`execute_action` 仍可能失败或投递到旧坐标。
- 判定: **SURVIVES**（KO 说的是“投递前证明”，不是“投递时仍成立”）。这是 proof-at-a-point，不是 lock。
- 影响: 边界补“证明是时点性的；没有 UI 冻结”；后置验证是补偿。

### CE-04-3 语义投递失败后，是否会自动改用物理 fallback？
- 攻击: 若 semantic 失败会自动 fallback，可能造成重复投递；KO 的“单次投递”不成立。
- 代码核对: `action_supported` 在 preflight 选择 delivery；`execute_action` 一次调用；没有“semantic 失败再 physical”的自动重投。`ref_action_wait` 只重试解析失败，不重试已投递失败。
- 判定: **SURVIVES**。单次投递成立；fallback 是 preflight 的选择，不是运行期重投。
- 影响: 无。

---

## KO-05（L3）headed 是能力许可，不是执行模式

### CE-05-1 `focus_fallback` 构造器可能让 headless 也抢焦点
- 攻击: 如果 `InteractionPolicy::focus_fallback()` 设 `allow_focus_steal=true`，那么 headless 也能抢焦点，headed/headless 二分不成立。
- 代码核对: `interaction_policy.rs` 有独立 `focus_fallback` 构造器；它不是 headless，也不是 headed 的默认。它用于需要焦点但不需要指针的动作。
- 判定: **SURVIVES**（KO 说的是 headed 的默认两布尔，不是所有 policy）。存在第三种策略，但它是显式构造器。
- 影响: 边界补“focus_fallback 是第三种，不在 headed/headless 二分内”。

### CE-05-2 Text 输入在 headed 下是否一定物理键盘？
- 攻击: 若 `TypeText` 在 headed 下也优先 semantic set-value，那么 headed 不会抢焦点。
- 代码核对: `post_action.rs` 对 `TypeText` 读 before/selection；`typed_by_keys` 只在 step mechanism 为 `PhysicalSynthetic` 时成立。delivery 选择表在各 action 实现里，未逐动作读完。
- 判定: **SURVIVES with gap**。KO-05 只限定 pointer/action policy，不声称键盘路径；CAND-04 记录未闭合。
- 影响: 不改 KO；CAND-04。

### CE-05-3 DoubleClick 在 headless 是否可通过 semantic 实现？
- 攻击: 如果 adapter 有 semantic double-click，headed 限制就是多余。
- 代码核对: `gates.rs:142-203` 明确 Double/TripleClick 只允许 headed；没有 semantic 分支。
- 判定: **SURVIVES**。这是硬限制。
- 影响: 无。

---

## KO-06（L3）两把锁，表现层先于执行层

### CE-06-1 继承 lease FD 可绕过获取
- 攻击: `AGENT_DESKTOP_INTERACTION_LEASE_FD` 允许继承已持有 lease，不调用 `acquire`；若调用方伪造/错误传递，互斥被绕过。
- 代码核对: `interaction_lease.rs:107-217` 有继承路径；它假设 FD 是可信的、由父进程持有。没有对 FD 来源做加密/身份校验。
- 判定: **NARROWED**。KO-06 的“全局互斥”应限定“正常获取路径”；继承 FD 是信任边界例外。
- 影响: 已在 F5 bypass 记录；KO-06 边界补“继承 FD 是显式信任例外”。

### CE-06-2 读命令不取 lease，是否破坏互斥？
- 攻击: `snapshot`/`get` 不取 lease；它们可以在另一个 agent dispatch 时读树，看到半完成状态。
- 代码核对: `ref_action_wait` 只对动作取 lease；观察命令不进 lease。`stable_preflight` 在动作内做 live 复检，但独立 snapshot 不受保护。
- 判定: **SURVIVES**（KO 说的是 dispatch 互斥，不是读一致）。读可能看到中间态，这是真实边界。
- 影响: 边界补“读不保证快照一致性”。

### CE-06-3 不同 uid 的进程是否被同一锁约束？
- 攻击: lease 路径按 uid 分目录；不同 uid 各有自己的锁，互斥不跨用户。
- 代码核对: `/tmp/agent-desktop-<uid>/interaction.lock`；目录必须当前 uid 私有。不同 uid 不共享。
- 判定: **SURVIVES**。KO-06 的“机器级”应读作“同一 uid 的机器级”。
- 影响: 边界补“同 uid”。

---

## KO-07（L3）一个命令契约，多种传输

### CE-07-1 `sandbox exec` 不在 envelope 内
- 攻击: 如果 sandbox 直接 passthrough，那么“所有传输共享 envelope”不成立。
- 代码核对: `mcp/call.rs` 有 Envelope/Passthrough 两种解析；`sandbox exec` 是 passthrough；batch 也拒绝 sandbox。
- 判定: **NARROWED**。KO-07 应限定“envelope 传输”；sandbox 是显式例外。
- 影响: 已在 KO-07 边界写。

### CE-07-2 MCP 子进程的环境/cwd 与 CLI 不同
- 攻击: 子进程继承 server 的 cwd/env，可能改变 `AGENT_DESKTOP_HOME`/相对路径行为；命令语义不完全相同。
- 代码核对: `call.rs` 用 `Command::new(current_exe())`，未显式设置 cwd/env；继承 server。server 由客户端启动，env 可能不同。
- 判定: **SURVIVES**（KO 说的是命令契约，不是环境等价）。环境差异是传输层事实。
- 影响: 边界补“环境继承 server，不是 shell”。

### CE-07-3 batch 条目是否真的是同一 envelope？
- 攻击: batch 可能把结果包成另一种结构，导致 error code 不可比对。
- 代码核对: `batch/result_entry.rs` 把每条结果序列化为 `BatchResultEntry`，含 `command/ok/data/error`；`execution.rs` 的 semantics 说明保留 per-command retry contracts。
- 判定: **SURVIVES**。结构是 envelope 的子集/复用，不是另一套协议。
- 影响: 无。

---

## KO-08（L3）输入边界；MCP argv 绕开 stdin 保密

### CE-08-1 argv 只在进程存活期可见，MCP 子进程很短
- 攻击: 子进程执行完就退出，攻击窗口可能只有毫秒，实际不可利用。
- 代码核对: `call` spawn 后 wait 子进程；输入参数在 argv 中从 spawn 到 exit 一直存在；窗口取决于命令时长（type 可能很短，drag 可能长）。
- 判定: **SURVIVES**（暴露面存在，可利用性未测）。KO-08 只说“进入 argv”，不声称“必然被读”。
- 影响: CAND-01 记录可利用性未验证。

### CE-08-2 `redact_result` 只处理成功 data 与 Adapter details
- 攻击: 如果 error message 里带输入文本，stdin 路径也会泄露；KO-08 的“保密”不完整。
- 代码核对: `stdin.rs:31-57` 只对 `Ok(data)` 与 `AppError::Adapter(details)` 递归删 `value`；普通 error message 不处理。
- 判定: **NARROWED**。KO-08 的“stdin 保密”应限定“成功结果/adapter details 的 value 字段”，不是所有错误文本。
- 影响: 已在 KO-08 边界写；CAND 未列，可作为后续。

### CE-08-3 MCP schema 可能通过 base64/JSON 参数间接传 stdin？
- 攻击: 如果 MCP 工具接受一个 `stdin` 字段，仍可走保密路径。
- 代码核对: `catalog.rs:151-164` 明确排除 `stdin` 参数；schema `additionalProperties=false`；没有其它 stdin 字段。
- 判定: **SURVIVES**。schema 确实排除。
- 影响: 无。

---

## KO-09（L4）进程级环境授权

### CE-09-1 macOS TCC 是按 binary/签名的，不是“进程”
- 攻击: TCC 授权绑定 app/binary identity，重编译/换签名会重新弹窗；说“进程级”不准确。
- 代码核对: 项目调用 AX/ScreenCapture API；TCC 的具体绑定在 OS，不在仓库。仓库只做 `permission_report`。
- 判定: **NARROWED**。KO-09 应说“进程/应用级环境授权”，不是纯 PID 级。
- 影响: 已在 KO-09 边界写“macOS 系统级 TCC，三平台强度不同”。

### CE-09-2 snapshot 可以 `--app` 限定，是否有数据最小化？
- 攻击: 如果 `snapshot --app` 只读指定 app，agent 不能读整桌，那“环境级读取”被高估。
- 代码核对: `snapshot` 支持 app/window 限定；但 agent 可选择不限定，默认取 focused app；`clipboard-get`/`screenshot` 也可读全屏。限定是调用方选择，不是强制最小化。
- 判定: **SURVIVES**。KO-09 说的是“能力面”，不是“每次都被使用”。
- 影响: 边界补“限定是可选，不是强制”。

### CE-09-3 `agent-id` 是否提供数据隔离？
- 攻击: 如果不同 agent id 有独立 state root/session，可能隔离。
- 代码核对: `agent_id` 只用于 cursor 锁命名空间与归属校验；state root/session 仍共享。没有 per-agent 数据分区。
- 判定: **SURVIVES**。KO-09 明确 agent-id 不是数据隔离。
- 影响: 无。

---

## KO-10（L3）编译期能力 + 运行期默认拒绝

### CE-10-1 默认 `not_supported` 是否会被平台 crate 全部覆盖，导致“默认拒绝”无意义？
- 攻击: 如果每个平台都实现所有方法，默认值只是形式。
- 代码核对: Linux 明确不覆盖 Wayland physical pointer（`adapter.rs:320-335` 返回 refusal）；能力矩阵显示多项仅 X11；macOS/Windows 也有平台差异。
- 判定: **SURVIVES**。默认值是真实 fallback，不是装饰。
- 影响: 无。

### CE-10-2 `press` 在 Wayland 是否也走物理指针？
- 攻击: 如果 `press` 用 XTest 模拟指针，Wayland 也被拒，KO 的“键盘可用”不成立。
- 代码核对: `press` 是键盘按键；`keyboard_needs_window_activation=false` on Wayland；能力矩阵说 `press`/text keys 在部分 Mutter Wayland 可用。指针 gestures 才被拒。
- 判定: **SURVIVES**（KO 区分指针与键盘）。
- 影响: 无。

### CE-10-3 “57 operational”是否等于“57 可用”？
- 攻击: 57 只是未被静态拒绝；在某平台可能大量命令返回 `not_supported`。说 operational 会误导。
- 代码核对: 61 是命令名计数；4 个 held 静态拒绝；其余仍可能在 adapter 层 `not_supported`。测试只断言数量，不测平台可用性。
- 判定: **NARROWED**。KO-10 应说“57 未被静态拒绝”，不是“57 可用”；已在 EK-41 scope 写“实际可执行 57 个”偏强。
- 影响: 修正 EK-41 与 01 的措辞为“57 个未被静态拒绝/进入 dispatch”；不是“全平台可用”。

---

## KO-11（L3）可执行 SSOT

### CE-11-1 MCP schema 与 CLI 参数不完全相同
- 攻击: MCP 排除了 `stdin`、global、hidden；工具 schema 不是 CLI 全参数集。说“同一命令面”不准确。
- 代码核对: `catalog.rs:151-164` 排除；`argv` 只拼显式参数。MCP 是 CLI 的子集。
- 判定: **NARROWED**。KO-11 应说“命令名与 envelope 同源；参数面是子集”。
- 影响: 已在 KO-07/KO-08 写；KO-11 的 claim 需补“子集”。

### CE-11-2 `apps/docs` 可在运行期被替换？
- 攻击: 如果 binary 从磁盘读 `apps/docs`，SSOT 不成立。
- 代码核对: `skills.rs` 用 `include_str!`；没有运行时目录查找；`apps/docs` 只是源。没有 `AGENT_DESKTOP_SKILLS_DIR` 等覆盖。
- 判定: **SURVIVES**。运行期不可替换。
- 影响: 01 原先写了不存在的 env，已修正。

### CE-11-3 envelope 版本固定，但 passthrough 命令不遵循
- 攻击: `sandbox exec` 直接输出 guest stdout，不是 envelope；SSOT 不覆盖所有命令。
- 代码核对: `mcp/call.rs` 有 Passthrough 分支；batch 拒绝 sandbox；CLI 的 sandbox 是独立执行路径。
- 判定: **SURVIVES**（KO-11 限定 envelope 传输/命令）。边界补 passthrough。
- 影响: 无。

---

## 汇总

| KO | 攻击数 | SURVIVES | NARROWED | DOWNGRADED | REFUTED |
|---|---|---|---|---|---|
| KO-01 | 3 | 2 | 1 | 0 | 0 |
| KO-02 | 3 | 2 | 1 | 0 | 0 |
| KO-03 | 3 | 2 | 1 | 0 | 0 |
| KO-04 | 3 | 2 | 1 | 0 | 0 |
| KO-05 | 3 | 3 | 0 | 0 | 0（1 个 gap 转 CAND） |
| KO-06 | 3 | 2 | 1 | 0 | 0 |
| KO-07 | 3 | 2 | 1 | 0 | 0 |
| KO-08 | 3 | 2 | 1 | 0 | 0 |
| KO-09 | 3 | 2 | 1 | 0 | 0 |
| KO-10 | 3 | 2 | 1 | 0 | 0 |
| KO-11 | 3 | 2 | 1 | 0 | 0 |
| 合计 | 33 | 23 | 10 | 0 | 0 |

> 注：表中“SURVIVES/NARROWED”按主判定计；部分条目同时有 gap，详见正文。
