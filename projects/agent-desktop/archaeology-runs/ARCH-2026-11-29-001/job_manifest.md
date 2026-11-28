# Job Manifest — 2026-11-29

- job_id: `KA-2026-11-29-001`
- run_id: `ARCH-2026-11-29-001`
- project: `agent-desktop`
- repository: `https://github.com/vercel-labs/agent-desktop.git`
- mode: `initial`
- priority: `A`
- target_ref: tag `v1.3.1` @ `b0b7277bea09b770ef9d1fb45aad667bc432cd57`
- package_version: `1.3.1`（npm latest 1.3.1，registry metadata 于 2026-11-29 读取；repo tag v1.3.1 同版）
- source_entry:
  - `03_expansion_queue/candidates/[cand]agent-desktop-a11y-desktop-2026-11.md`（A 级，2026-11-25 新建）
  - `05_scan_logs/2026-11/2026-11-29_radar-watch_scan.md`（Day7 周小结：不新扫描，新卡 3 张中 agent-desktop 为唯一可克隆的 A 级实现）
  - `07_radar_watch/current_focus.md`（Computer Use / Browser 第一周于 11-29 收束）
  - Corpus `projects/` 无 `agent-desktop`，无历史覆盖

## 候选排序（按知识价值 / Agent-AI 相关性 / 新颖度 / 增长 / 连接 / 是否已考古 / Benchmark 价值）

| 排名 | 对象 | 状态 | 关键事实（2026-11-29） | 判断 |
|---:|---|---|---|---|
| 1 | **agent-desktop** | **NEW** | npm `1.3.1`；GitHub tag `v1.3.1`；size 75,818 KB；Rust；27,216★；pushed 2026-11-28；3,798 files / 61.0 MB tree；crates 12.5 MB Rust | **选中**。A 级表示与动作契约的代表实现；卡片只有 npm/二手段，仓库未被源码级核对；与 browser-harness/browser-use 的 authority/ref 模型可直接对照 |
| 2 | chrome-devtools-mcp | NEW | 14,614 KB；TypeScript；59,601★；pushed 2026-11-27；约 18.6 万行 / 420 文件 | 不选。单日无法同等深度闭合；且本日雷达无新增卡，非当日叙事 |
| 3 | Webwright | QUEUED / B | 140,750 KB；pushed 2026-10-27；`0.0.7`；Corpus 已有 `ARCH-2026-10-05-001` | 不选。无新版本；"脚本即产物"已由 browser-use cell 对照定性，边际收益低 |
| 4 | openclaw | REFRESH_REQUIRED | 基线 `2026.9.4 @ ca38979d`；npm 已到 2026.11.10；CVE-2026-28458 | 不选。gateway monorepo 体量过大；今日主叙事不是它 |
| 5 | browser-harness | COMPLETED（昨日 refresh） | `0.1.15 @ 373aecc4`；PR #85 open | 不选。刚完成 refresh，不重复 |
| 6 | browser-use | COMPLETED（昨日 refresh） | `1.0.8`；PR #84 open | 不选。刚完成 refresh；仅作 agent-desktop 的下游/上游对照 |
| — | GUI 回放与效果核验（品类卡） | QUEUED / A（品类） | OpenAdapt/EchoPath/Activity Frames/AgentRR/agrepl 五个对象 | 不选。品类卡不是单一可克隆仓库；选中对象需另立 repo，且 OpenAdapt 仓库 239 MB，超单日 |
| — | 本地控制面暴露 | EVIDENCE_ONLY / validated | 9 模式 + 6 问清单 | 不选。归纳卡，无单一仓库；作 Benchmark 评分表 |
| — | `agent-desktop` 的 1.3.1 增量 | — | 相对 1.2.0 命令面/MCP 面扩张（卡片待核） | 作为本轮 refresh 内部问题，不单列候选 |

## 为什么是 agent-desktop（不是按 star 排名）

1. **知识价值**：它把桌面动作的不确定性写成显式契约——`ref` 绑定 snapshot id、`STALE_REF`/`AMBIGUOUS_TARGET`、`disposition.retry`——这正是本周 Computer Use 收束时留下的"表示与动作空间缺选择函数"问题的可执行样本。
2. **Agent-AI 工程相关性**：CLI + C 库 + MCP stdio 三种入口共用同一 JSON envelope；无模型驻留；多 agent 并发/headed/headless 是明确设计变量。
3. **Novelty**：与 browser-harness 的 owner/tab 模型、browser-use 的 shared Chrome 模型分处不同平面（OS a11y vs CDP），可形成"权威面/ref 失效/回执可核验"的跨项目对照。
4. **增长信号**：1.3.1 于 2026-11-25 发布，repo 2026-11-28 仍在 push；27,216★、2,044 forks；npm 32 MB unpacked，非空壳。
5. **近期发布 + 未考古**：Corpus 无条目；候选卡仍是 1.2.0/11.6k★的二手事实，必须用仓库一手来源校正。
6. **Benchmark 价值**：能设"只读 README vs 真读 daemon/ref 代码"的区分题——snapshot id 绑定、retry disposition、headless 默认、MCP 会话、错误码分叉都在代码里。

## 考古范围（不弱化证据标准，但明确边界）

- **in scope（逐机制）**：`crates/core` 的 refs/snapshot/actionability/ref_action/response/session/commands 基础管线；`src` 的 CLI dispatch、batch、MCP、command_policy；`tests` 中能揭示契约的用例；README/CONCEPTS/AGENTS/SKILL/CHANGELOG 的设计意图（只作 design_intent，不当实现事实）。
- **boundary_only（只建节点/边，不做逐命令审计）**：`crates/linux`、`crates/windows`、`crates/macos`、`crates/ffi` 的平台适配；`apps/docs`；`assets`；`probes`。
- **excluded**：二进制资产、生成产物、release 流水线的逐 job 审计。
- 目标仓库只读；不安装依赖、不跑测试、不启 GUI；任何"测试通过/可运行"声明必须有实际命令输出，否则只报静态事实。

## 必须回答的五个问题

1. **ref 身份**：`@s8f3k2p9:e8` 的 snapshot id 如何生成、何时失效、`STALE_REF` 与 `AMBIGUOUS_TARGET` 的判定分叉在哪？裸 `@e8` 为什么 `INVALID_ARGS`？
2. **retry 契约**：`disposition.retry` 是错误码的静态映射还是按动作/状态计算？哪些错误 safe、哪些 unsafe？agent 若无视 disposition 重试，代码能否阻止？
3. **headless/headed**：默认不动真实指针/焦点是代码事实还是文档？`--headed` 切换了哪条执行路径？多 agent 的 cursor overlay 与物理指针争用如何串行？
4. **会话与 MCP**：`agent-desktop mcp` 的 stdio 生命周期、`--session`/`--headed`/`--trace` 如何对全部调用生效？MCP 工具是否与 CLI 共享同一 envelope/错误码？
5. **权威与暴露**：a11y 树/剪贴板/stdin secret/`--stdin` 的信任边界在哪？`agent-desktop` 是否驻留服务、是否绑定端口、是否有本地控制面暴露？与 browser-harness 的 owner 模型相比，谁是 authority？

## 旧知识处理

- Corpus 无 agent-desktop 旧 KO；不涉及历史覆盖。
- 跨项目候选：`browser-harness` 的 owner 模型、`browser-use` 的 shared Chrome、`local-control-plane` 的 9 模式、GUI replay 卡的"效果核验"均只能作为 Candidate/Hypothesis，不能写成已验证 Principle。

## 交付

- Package 00–06 + `run_metadata.yaml`
- Independent Validation（盲重建）
- Reconciliation + Corpus `projects/agent-desktop/` + PR（不覆盖历史）
- 飞书不落盘；Skill Evolution 仅在出现系统性缺陷时启动
