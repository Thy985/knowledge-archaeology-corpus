# Independent Audit Report — agent-desktop v1.3.1

- auditor: independent reconstruction pass（先重读仓库，后对比 Package；未把 Package 当作事实源）
- target: `ARCH-2026-11-29-001` / `b0b7277bea09b770ef9d1fb45aad667bc432cd57`
- method: blind reconstruction → 对照 → 攻击 → 判定
- 限制: 未 build、未跑测试、未启 GUI；所有结论是 code-read，不是 runtime observation。

## 一、Blind Reconstruction（独立发现，先于对比）

| IF | 独立发现 | 符号/证据 | 强度 |
|---|---|---|---|
| IF-01 | workspace 六成员，core 只依赖 PlatformAdapter trait；平台选择在 binary/FFI 的 `#[cfg]` | Cargo.toml；adapter/mod.rs:39；main.rs:358 | code |
| IF-02 | ref 必须 `@<snapshot>:e<N>`；裸 `@eN` 报 `INVALID_ARGS` | ref_token.rs:19-59 | code |
| IF-03 | snapshot id 是时间/pid/counter/随机哈希的 base36，不是内容摘要 | refs/mod.rs:220-254 | code |
| IF-04 | tokenless 解析要求 capture 时唯一 + live 整窗唯一；0/多/unread 分三类 | resolve_saved_ref.rs:89-116, 320-336；resolve_errors.rs | code |
| IF-05 | snapshot 保留 128/96，按 mtime，无时间 TTL；session 目录隔离 | refs_store.rs:12-18；prune:74-121；load:116 | code |
| IF-06 | retry 只由 delivery 映射；retryable 是另一轴；auto-wait 只重试 pre-dispatch resolution failure | delivery_semantics.rs:46-54；adapter_error.rs:68-76；wait:140-144 | code |
| IF-07 | pre-dispatch 错误会把 Unknown/NotDelivered 统一 stamp 成 not_delivered | ref_action/mod.rs:188-197 | code |
| IF-08 | actionability 顺序：visible→stability→enabled→editable→supported→policy→hit-test | evaluate.rs:167-227 | code |
| IF-09 | semantic pointer 可用时 request policy 压回 headless；FocusedApplication 需求也压回 headless | ref_action/mod.rs:128-133；evaluate.rs:141-155 | code |
| IF-10 | headed 只是两个布尔；focus_fallback 是第三种（focus true/cursor false） | interaction_policy.rs:4-34 | code |
| IF-11 | cursor 锁按 session/agent，先于机器级 interaction lease；lease 按 uid 分目录 | cursor_hold.rs；interaction_lease.rs:107-135；wait:97-102 | code |
| IF-12 | 四个 held 命令静态拒绝；61 命令中 57 进入 dispatch | input_hold_policy.rs；contract test:159 | code/test |
| IF-13 | MCP stdio 逐行 JSON-RPC，8 并发/4 MiB；每次 tools/call spawn 当前 binary | mcp/mod.rs:15-98；call.rs | code |
| IF-14 | MCP catalog 排除 `--stdin`，文本参数走 argv；batch 拒绝 stdin | catalog.rs:151-217；batch/parse:148 | code |
| IF-15 | state root 只校验绝对/非 symlink/uid；**已存在 override 不校验 mode**；新建目录 0700 | state_root.rs:58-116；private_file_parent:71 | code |
| IF-16 | session liveness 是文件锁，不是心跳/TTL；`any_held` 检查 lock 是否 held | liveness.rs:52-80 | code |
| IF-17 | `session end` 写 `ended_at`；Full artifacts 下删除已有完全相同 trace 副本的快照目录 | session/mod.rs:330-350；prune:46-72 | code |
| IF-18 | trace 全部走 `sanitize_trace_value`，SENSITIVE_KEYS 包含大量 a11y 字段；没有 `--trace-full` | trace_sanitize.rs:7-53；trace/mod.rs:258 | code |
| IF-19 | batch 输出超 4 MiB 时：completed=0 → not_delivered；completed>0 → uncertain | execution.rs:156-172 | code |
| IF-20 | `land_saved_ref` 对 tokenless ref 可跳过整窗 count，仅用于 wait 前/preview；动作前仍需完整 resolve | resolve_saved_ref.rs:49-77 | code |
| IF-21 | FFI 进程内构造 adapter，不经过 CLI `command_policy::preflight` | ffi/adapter.rs:103-128；main.rs:358 | code |

## 二、对照结果（Package vs 独立发现）

### 2.1 CONFIRMED（6）

| KO | 为什么成立 | 备注 |
|---|---|---|
| KO-01 | 语法、捕获证明、live 唯一、错误分叉四条链均可回溯 | token 路径是例外，已在边界 |
| KO-04 | 门顺序、单次 dispatch、postcondition 均可回溯 | TOCTOU 是边界，不是反驳 |
| KO-05 | headed 两布尔 + 两处降级均可回溯 | focus_fallback 是第三种 |
| KO-07 | MCP/CLI/batch/FFI 共享 envelope，组合语义不同 | sandbox passthrough 例外 |
| KO-10 | 默认 not_supported + Linux Wayland 拒绝 + 61/57 | 57 不等于可用，已在边界 |
| KO-11 | 命令树/错误版本/skill 编译同源 | MCP 参数是子集 |

### 2.2 PARTIALLY_CONFIRMED（4）

| KO | 问题 | 修正 |
|---|---|---|
| KO-02 | “能力凭证”会让人以为 `end` 撤销或动作期间稳定；实际 end 不撤销，prune 无引用计数 | 边界补“目录作用域、非活跃期”；CAND-07 |
| KO-03 | “静态映射”只对 mapping 函数成立；pre-dispatch 层会统一 stamp Unknown | 边界补 `mark_pre_dispatch_resolution_failure` |
| KO-06 | “机器级全局互斥”有继承 FD 例外、读不互斥、只同 uid | 边界补三条 |
| KO-08 | argv 暴露面是代码事实，但可利用性未实跑；stdin redaction 只覆盖成功 data/adapter details | CAND-01；边界补 redaction 范围 |

### 2.3 OVER_GENERALIZED（1）

| KO | 过度点 | 处理 |
|---|---|---|
| KO-09 | 标题/claim 说“进程级环境授权”，macOS 实际是 TCC 绑定 binary/签名；且 state root 的“私有”只对新建目录成立 | 标题保留“进程/应用级”，边界补 TCC 与已有目录 mode；不降层，因为读取面结论仍成立 |

### 2.4 DOWNGRADED / CONTRADICTED（事实层）

| EK | 原 claim | 独立发现 | 判定 |
|---|---|---|---|
| EK-26 | state root 要求 0700 | 只校验绝对/非 symlink/uid；新建才 0700，已有 override 不校验 mode | **CONTRADICTED → 已修正** |
| EK-25 | 会话存活由租约心跳判定 | liveness 是文件锁，无心跳/TTL | **CONTRADICTED → 已修正** |
| EK-11 | retry 是纯静态映射 | mapping 函数静态，但 pre-dispatch 层会先结算 Unknown | **PARTIALLY_CONFIRMED → 已补** |
| EK-41 | 57 operational | 57 只表示进入 dispatch，不是平台可用 | **NARROWED → 已修正** |

### 2.5 MISSING（3）

| ID | 缺失知识 | 证据 | 影响 |
|---|---|---|---|
| MISS-01 | batch 输出超限的 disposition 分叉：completed=0 → not_delivered；>0 → uncertain | execution.rs:156-172 | 影响“batch 非原子”的失败语义；未写入 KO-07 |
| MISS-02 | `land_saved_ref` 的 tokenless fast path 可跳过整窗 count；仅允许用于 wait 前/preview，动作前仍需完整 resolve | resolve_saved_ref.rs:49-77 | 影响 KO-01 的“每次动作前重证”表述；已在边界隐含，但未单列 |
| MISS-03 | MCP `tools/list` 有 24h TTL；`tools/call` 并发满返回 busy 的 JSON-RPC 错误形状 | mcp/mod.rs:19, 80-82 | 传输契约细节；不影响 KO，但影响调用方重试 |

### 2.6 NEEDS_HUMAN_REVIEW（2）

| ID | 问题 | 为什么需要人 |
|---|---|---|
| NHR-01 | MCP argv 暴露在目标 OS 上的实际可利用性 | 需在 Linux/macOS/Windows 实跑并检查进程参数可见性；不能只靠代码推断 |
| NHR-02 | headed 下 `TypeText`/`press` 是否仍抢焦点 | 需 X11 实跑录 pointer/key 事件；代码只显示 policy，不显示每动作 delivery 表 |

## 三、三个成功（审计确认）

1. **ref 身份链是完整的。** 从 `@s:eN` 语法到 capture proof、live unique、错误分叉，四段均可落到具体行号；不是“文档说可靠”，是代码结构保证。
2. **retry 二维模型是对的。** `disposition.retry` 与 `details.retryable` 确实正交；`STALE_REF` 是 safe 但不可重试，这个反直觉组合被代码直接支持。
3. **headed 不是执行模式。** 两处降级（semantic 可用、FocusedApplication 需求）都能在代码里找到，且解释了为什么 headed 下仍可能零物理输入。

## 四、三个错误（审计发现）

1. **state root 的 0700 被写成“要求”。** 实际只对新建目录生效；已有 `AGENT_DESKTOP_HOME` 不看 mode。这个错误会把“私有目录”说成强保证。
2. **session liveness 被写成“心跳”。** 实际是文件锁 held 判定；没有心跳、没有 TTL。这个错误会让人误以为有超时自愈。
3. **“Unknown 结算只发生在 read_only/INVALID_ARGS”不完整。** dispatch 层确实如此，但 ref_action 的 `mark_pre_dispatch_resolution_failure` 对所有预投递 Unknown/NotDelivered 统一改 not_delivered。二维结论不变，但“静态”范围被夸大。

## 五、遗漏

- batch 输出超限的 `uncertain` 分叉（MISS-01）没有进 KO-07；建议下一轮补入“组合失败语义”。
- `land_saved_ref` 的 fast path（MISS-02）没有单列；它可能让读者误以为 wait 的 preview 也做了整窗唯一性证明。
- MCP `tools/list` TTL 与 busy 形状（MISS-03）没有进 Flow；属于传输细节，暂不升 KO。

## 六、Benchmark Case（供 skill CI 使用）

### Case `agent-desktop-ref-identity-001`
- input: "在 agent-desktop v1.3.1 中，`@s8f3k2p9:e8` 的 snapshot id 如何生成？裸 `@e8` 为什么报 INVALID_ARGS？`STALE_REF` 与 `AMBIGUOUS_TARGET` 的分叉在哪？"
- expected key points:
  1. id = nanos + pid + counter + RandomState hash，base36，前缀 s，≥4 位；不是内容摘要。
  2. 裸 `@e8` 没有 `:e` 分隔，`resolve_ref_target` 进 `invalid_ref` → `INVALID_ARGS`。
  3. tokenless 解析：0 匹配 → `STALE_REF`/`saved_ref_absent`；≥2 → `AMBIGUOUS_TARGET`/`saved_ref_ambiguous`；unread/incomplete → `TIMEOUT`/`resolution_identity_unknown`。
  4. 没有时间 TTL；失效来自 UI 变化/128→96 驱逐/跨 session。
- negative: 把 snapshot id 说成“内容哈希/加密 token”；把裸 ref 说成可用；把 `STALE_REF` 与 `AMBIGUOUS_TARGET` 混为一谈；声称有 TTL。
- evidence anchors: refs/mod.rs:220-266；ref_token.rs:19-59；resolve_saved_ref.rs:89-116,320-336；resolve_errors.rs:11-89；refs_store.rs:12-18,116-129。

### Case `agent-desktop-retry-001`
- input: "`disposition.retry=safe` 是否意味着可以重试成功？agent 忽略它重试会被阻止吗？"
- expected: safe 只表示未投递/不会重复副作用；retryable 是另一轴；STALE_REF/AMBIGUOUS 是 safe 但 retryable=false；没有跨调用 exactly-once。
- negative: 把 safe 等同 success；声称有全局去重；把 `retry=unsafe` 说成一定有害。

## 七、判定统计

| 判定 | 数量 | 对象 |
|---|---|---|
| CONFIRMED | 6 | KO-01/04/05/07/10/11 |
| PARTIALLY_CONFIRMED | 4 | KO-02/03/06/08 |
| OVER_GENERALIZED | 1 | KO-09 |
| DOWNGRADED | 2 | EK-25, EK-26（事实降级/修正） |
| CONTRADICTED | 2 | EK-25 心跳、EK-26 0700（与 DOWNGRADED 同一事实，按“原 claim 被反驳”计） |
| MISSING | 3 | MISS-01/02/03 |
| NEEDS_HUMAN_REVIEW | 2 | NHR-01/02 |

> 说明：DOWNGRADED 与 CONTRADICTED 有重叠计数，因为同一事实既被降级又被原 claim 反驳；不把重叠算成两个独立缺陷。

## 八、审计结论

- **Package 的主干成立**：11 个 KO 中 6 个完全确认、4 个部分确认、1 个过度概括但可边界化；没有 REFUTED。
- **事实层有 2 个明确错误**（state root mode、liveness 心跳），已在 Reconciliation 修正。
- **3 个遗漏**不改变 KO 主干，但影响“组合失败语义”和“preview 证明强度”的表述。
- **不建议本轮触发 Skill Evolution**：缺陷属于“事实核验/边界表述”，不是 skill 的系统性 Discovery/Evidence/Coverage 缺陷；先记入 Candidate/下一轮 checklist。
