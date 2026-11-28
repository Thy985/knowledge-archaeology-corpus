# 00 Overview — agent-desktop v1.3.1 考古总览

## 结论先行

`agent-desktop` 不是一个“会点鼠标的脚本”，而是一套**把桌面动作的不确定性写成显式契约的运行时**。它最值得迁移的不是某个命令，而是四个结构性选择：

1. **引用是重新证明的身份，不是指针。** `@s:eN` 绑定快照；tokenless 元素必须整窗唯一捕获，并在每次动作前重新匹配；失败被拆成 `STALE_REF`/`AMBIGUOUS_TARGET`/`TIMEOUT`，而不是一个模糊的“找不到”。
2. **重试是二维的。** “重试安全”只说不会重复副作用；“可重试”才说这次失败可能通过重新解析消除。两者正交，且都不构成对 agent 的强制。
3. **可靠性来自投递前证明 + 单次投递 + 投递后取证。** 门尽量前移到无副作用阶段；已经投递后的不确定被标成 `delivered_unverified`，而不是假装成功。
4. **权限是进程级环境授权，不是每动作授权。** 拿到 Accessibility 就能读整窗；`agent-id` 只解决“谁干的”，不解决“谁能看”。MCP 还把本可走 stdin 的文本带进了子进程 argv。

## 五个核心问题的答案（代码级，未实跑）

### Q1. `@s8f3k2p9:e8` 的 snapshot id 如何生成、何时失效？裸 `@e8` 为什么 `INVALID_ARGS`？
- 生成：`refs/mod.rs:220-228`，纳秒 + pid + 进程内 counter + `RandomState::hash_one`，base36，前缀 `s`，至少 4 位。不是内容摘要，不是加密 token。
- 失效：**没有时间 TTL**。三种原因：(a) UI 变化导致谓词不再唯一 → `STALE_REF`/`AMBIGUOUS_TARGET`；(b) 每个 session 最多 128 份、超限 prune 到 96 → 旧快照被驱逐 → `SNAPSHOT_NOT_FOUND`；(c) 跨 session 目录不可见 → `SNAPSHOT_NOT_FOUND`。
- 裸 `@e8`：`ref_token.rs:19-31` 要求 `@<snapshot>:e<N>`，裸 ref 没有 `:e` 分隔，进入 `invalid_ref`（`:55-59`），返回 `INVALID_ARGS`。

### Q2. `disposition.retry` 是静态映射还是按动作/状态计算？agent 无视它重试时能否阻止？
- 是**纯静态映射**：`delivery_semantics.rs:46-54` 只看 delivery，不看 error code/action。
- 另一轴 `details.retryable` 是独立布尔（`response/retryability.rs:12-21`）。所以 `STALE_REF` 是 `retry=safe` 但 `retryable=false`——安全，但重试还会失败。
- 自动等待只消费“not_delivered + retryable resolution failure”（`ref_action_wait.rs:80-144`）。
- **不能阻止跨调用重试**：每次 CLI/MCP 调用独立进程，没有幂等键/去重表；`ref_action_exactly_once_tests` 只证明单次自动等待内 `dispatch_calls == 1`，不覆盖第二次 CLI 调用。

### Q3. headless/headed 是代码事实还是文档？`--headed` 切换哪条路径？多 agent 如何串行？
- 是代码事实：`InteractionPolicy` 只有两个布尔（`interaction_policy.rs:4-34`）；headless false/false，headed true/true。
- `--headed` **不切换一条独立路径**；它放开物理 fallback 的许可。语义投递可用时 request 被压回 headless（`ref_action/mod.rs:128-133`）；`FocusedApplication` 需求也会降回 headless（`evaluate.rs:145-154`）。所以 headed 下仍可能零物理输入。
- 串行：先按 session/agent 取 cursor 锁（`cursor_hold.rs:1-42`），再取机器级 interaction lease（`interaction_lease.rs:107-217`）；顺序固定，不同 cursor 可并行，但 dispatch 全局互斥。

### Q4. `agent-desktop mcp` 的 stdio 生命周期？globals 如何生效？MCP 是否共享 envelope？
- `src/mcp/mod.rs:46-98` 是长驻 stdio server，逐行 JSON-RPC，4 MiB/8 并发；无端口。
- 每个 `tools/call` **spawn 当前 binary 一次**（`call.rs:15-83`）；server 启动时的 `--session/--headed/--trace/...` 放在 argv 最前（`catalog.rs:246-261`）；`sandbox exec` 不继承。
- 共享 envelope：子进程 stdout 就是 CLI 的 `{version,ok,command,data|error}`；MCP 把它放进 `structuredContent` + text，`isError = ok != true`（`call.rs:94-...`）。

### Q5. 权威与暴露：a11y/剪贴板/stdin 的信任边界？是否驻留服务/端口？与 browser-harness 的 owner 模型相比谁是 authority？
- a11y：进程级 OS 授权；读整窗，不做 per-app/per-action 数据隔离。
- 剪贴板：`clipboard-get/set` 权限类别 None（`command_policy/mod.rs:23-79`），直接返回文本/文件/图片，不脱敏。
- stdin：CLI `--stdin` 128 KiB、pipe-only、结果删 value；MCP schema 排除 stdin，文本只能进 argv；batch 拒绝 stdin。
- 无驻留服务、无监听端口；MCP 是 stdio 子进程模型。
- 与 browser-harness 的 owner 模型相比：browser-harness 的 authority 在“谁拥有 tab/浏览器实例”；agent-desktop 的 authority 在“当前用户的 OS 桌面 + 机器级 lease”。前者是应用内所有权，后者是环境级所有权。

## 统计

| 项 | 数值 |
|---|---|
| 项目 | `agent-desktop` |
| 版本 / commit | `1.3.1` / `b0b7277bea09b770ef9d1fb45aad667bc432cd57` |
| 仓库规模 | 3,798 tracked files；核心 + CLI + tests 105,891 行 Rust |
| 测试注解 | 2,464 个 `#[test]`/`#[tokio::test]` 计数（非唯一测试函数数；未执行） |
| Project Layer | 1 份 |
| Engineering Knowledge | 45 条 EK；平均出边 3.02；游离 0 |
| Generalized KO | 11 个（L3 × 7，L4 × 4，L5 × 0） |
| Candidates | 10 条 |
| Evidence anchors | 54 条索引（EV-001–052、055–056；053/054 为空号）；EK 层引用 49 个 EV，全部可落到 file:line |
| Flow Atlas | 7 类流；Control/State/Data/Evidence/Authority/Memory/Policy |
| 独立验证 | 见 `06-validation/independent_audit.md`（本轮单独执行） |

## 质量指标（自评，待独立审计修正）

- 底座可回溯率：11/11 KO 的 `derivation.facts` 与簇成员一致。
- 聚合规则覆盖率：100%。
- 游离 EK：0%。
- 过度升维：自评 0 个 L5；L4 均给出“解释范围扩大”的具体预测，而不是把项目经验改写成大词。
- 事实错误：本轮自检已修正 5 处（trace 脱敏范围、session end 去重、preflight 行号、EK-09 失效边、KO 聚合边）；最终以独立审计为准。

## 最重要的发现

**“可执行的契约”比“聪明的策略”更能降低 agent 的桌面不确定性。** 这个项目没有模型、没有学习、没有规划；它把不确定性收束在四件事上：引用必须可重新证明、投递必须可分类、重试必须二维、权限必须显式。代价是：它不能替 agent 决定“该点哪里”，也不能保证跨调用 exactly-once；它只保证“如果你按契约调用，失败会以可判定的方式出现”。

## 交付

- 本 Package：`package/00_overview/` … `06-validation/`
- Corpus 目标：`projects/agent-desktop/`
- 飞书：未落盘（默认不做）
- Skill Evolution：尚未触发；若独立审计确认系统性缺陷，再走 Proposal/CI/Promotion Gate
