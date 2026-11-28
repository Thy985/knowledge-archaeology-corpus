# Reconciliation — ARCH-2026-11-29-001

> 输入：`06-validation/independent_audit.md`、`06-validation/counterexample_ledger.md`、`06-validation/evidence_index.md`。
> 原则：修正 Corpus/Package 的事实与 scope，不修改生产 Skill；不覆盖历史 Run；不把 Hypothesis 升为 Fact。

## 一、处理矩阵

| 审计项 | 判定 | Package 动作 | 落点 |
|---|---|---|---|
| EK-26 state root 0700 | CONTRADICTED | 改为“新建目录 0700；已存在 override 只校验绝对/非 symlink/uid，不校验 mode” | `02-engineering-knowledge/ek_graph.md` EK-26；`01-project-layer/project_layer.md` 配置表；`04-flow-atlas/flow_atlas.md` M1/F6 |
| EK-25 liveness 心跳 | CONTRADICTED | 改为“`liveness/` 文件锁；held 即存活；drop 释放并删 lease 文件；无心跳/TTL” | `02-engineering-knowledge/ek_graph.md` EK-25；`06-validation/evidence_index.md` EV-047 |
| EK-11 retry 纯静态 | PARTIALLY_CONFIRMED | 补 pre-dispatch 层：`mark_pre_dispatch_resolution_failure` 对所有预投递 Unknown/NotDelivered 统一 not_delivered | EK-11；KO-03 边界；新增 EV-056 |
| EK-41 57 operational | NARROWED | 统一为“57 个未被 held-input 静态拒绝、进入 dispatch；不等于平台可用” | EK-41；KO-10 边界；Flow F1 gates |
| KO-02 “能力凭证” | PARTIALLY_CONFIRMED | 边界补“session end 不撤销；prune 无引用计数；目录作用域非活跃期” | KO-02 边界；CAND-07 |
| KO-06 “机器级全局互斥” | PARTIALLY_CONFIRMED | 边界补“继承 FD 可绕过；读不串行；只约束同 uid” | KO-06 边界 |
| KO-08 argv / stdin | PARTIALLY_CONFIRMED | 保留“argv 暴露面”为 Observation；可利用性留 CAND-01/NHR-01；补 redaction 只覆盖成功 data 与 Adapter details | KO-08 边界；CAND-01 |
| KO-09 “进程级/私有” | OVER_GENERALIZED | 边界补 macOS TCC 绑定 binary/签名；已有 state root 不校验 mode；保留 L4（读取面结论不变） | KO-09 边界 |
| MISS-01 batch 超限 disposition | MISSING | 不新增 KO；记入 `05-candidates/candidates.md` 的 CAND-07 备注与下一轮 checklist | 05-candidates |
| MISS-02 land_saved_ref fast path | MISSING | 不新增 KO；在 KO-01 边界补“wait preview 可跳过整窗 count，动作前仍需完整 resolve” | KO-01 边界 |
| MISS-03 MCP tools/list TTL / busy | MISSING | 不升 KO；在 `04-flow-atlas` F5 备注“24h TTL；busy 为 JSON-RPC 错误，不包 envelope” | Flow F5 |
| 统计口径 4.1 / 52 | 内部不一致 | 改为 4.27（47 memberships / 11 KO）；54 条证据（EV-001–052、055–056；053/054 空号） | 00 Overview；EK graph；Evidence Index |
| F1 引用 054 | 悬空引用 | 改为 EV-056；053/054 标为空号 | Flow F1；Evidence Index |

## 二、对 KO 的影响

- **KO-09 不降层**：`state root` 的存储私有性被削弱，但“进程/应用级授权 + 读取面环境级”仍由 EK-27/28/29/43/44/45 支撑；只把“私有目录”改为“新建目录私有”。
- **KO-03 不降层**：retry 二维仍然成立；修正的是“静态”范围，不是结论。
- **KO-01 不降层**：tokenless 的整窗证明仍成立；补的是 `land_saved_ref` 的 preview 例外。
- **KO-02 不降层**：session 仍是作用域，只是没有撤销/引用计数；L3 Pattern 仍成立。
- **KO-06 不降层**：机器级互斥仍成立；补继承 FD/读不互斥的边界。

## 三、未处理项（诚实记录）

| 项 | 原因 | 下一步 |
|---|---|---|
| CAND-01 argv 可利用性 | 未实跑，不能把“可读 argv”升为“可利用” | 下一轮 Linux/macOS/Windows 进程参数检查 |
| CAND-04 headed 键盘抢焦点 | 代码只显示 policy，不显示每动作 delivery 表 | 下一轮 X11 实跑录事件 |
| macOS/Windows adapter 全量 | 单日深度预算只覆盖 Linux adapter + core；mac/win 仅结构 | 下一轮按平台补 |
| `tests/e2e-*` 逐用例 | 未跑测试，仅读契约测试 | 下一轮只读逐用例或实跑 |
| FFI 责任边界 | 只确认代码结构，未读 FFI 文档责任声明 | 下一轮读 `crates/ffi` README/头文件 |

## 四、一致性检查（写 Corpus 前）

- [x] EK 45 条，links 目标全部存在；无孤立 EK。
- [x] KO 11 条，`derivation.facts` 47 memberships / 45 unique EK；无悬空。
- [x] Evidence 54 条，编号 001–052、055–056；053/054 空号已注明。
- [x] Flow 7 类；F1 不再引用未定义 EV。
- [x] Counterexample 33 次攻击，23 SURVIVES / 10 NARROWED / 0 REFUTED。
- [x] Audit 判定：6 CONFIRMED / 4 PARTIALLY / 1 OVER_GENERALIZED / 2 DOWNGRADED / 2 CONTRADICTED / 3 MISSING / 2 NEEDS_HUMAN_REVIEW。
- [x] 目标仓库未修改；无 build/test/GUI 运行声明。
- [x] 生产 Skill 未修改；未触发 Skill Evolution。
