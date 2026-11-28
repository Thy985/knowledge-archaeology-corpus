# Candidates（未验证假说 / 暂定模式 / 未闭合问题）

> 这些不是知识。它们是下一轮 investigation 的输入，或需要实跑/跨项目才能升级的假说。
> 每个候选必须写清楚：已知事实、未知部分、可能被什么推翻。

---

## CAND-01 MCP 的 argv 暴露面在“同 uid 进程可读 cmdline”的 OS 上真实成立
- type: cross-transport security hypothesis
- 已知事实: `catalog::argv` 把文本参数拼成 `--flag=value`；`--stdin` 被 schema 排除；MCP 每次 spawn 子进程（EV-032/033/031）。
- 未知: Linux `/proc/<pid>/cmdline`、macOS `ps`、Windows 进程参数可见性是否对同 uid/同会话进程开放；子进程存活窗口是否足够被读取。
- 为什么不定稿: 没有实跑 MCP + 进程参数读取；不能把“参数进入 argv”升级成“任何同用户进程都能拿到密码”。
- 可能推翻: 子进程参数在目标 OS 上被内核/沙箱隔离，或 agent 运行在独立用户命名空间。
- 验证方式: 在 Linux 上启动 MCP，调 `desktop_type` 输入标记字符串，立刻 `tr '\0' ' ' < /proc/<pid>/cmdline`；同时用 CLI `--stdin` 做对照。需要实跑，留待后续。

## CAND-02 “无跨调用 exactly-once”可能是整个 agent 工具层的结构性缺口，而不是本项目缺陷
- type: cross-project hypothesis
- 已知事实: 每次 CLI/MCP 调用独立进程；`ref_action_exactly_once_tests` 只证明单次自动等待循环内 `dispatch_calls == 1`；没有幂等键/去重表（EV-021/022）。
- 未知: browser-harness、browser-use、Webwright 是否在更高层提供 action id / transaction id；agent 框架是否普遍用“读后重试”补偿。
- 为什么不定稿: 只验证了本仓库；跨项目样本尚未对照。
- 可能推翻: 上游 agent 框架普遍在工具调用外做幂等；或本工具未来加入 action token。
- 验证方式: 对照 `projects/browser-harness/` 与 `projects/browser-use/` 的重试/动作模型，找“是否有跨调用事务标识”。

## CAND-03 snapshot id 的碰撞风险在单机单 session 内可忽略，但跨机器合并/归档时未定义
- type: design boundary hypothesis
- 已知事实: id = 纳秒 + pid + 进程内 counter + `RandomState::hash_one`，base36，最少 4 位；校验只查字符集/长度（EV-005/006）。
- 未知: 若多个机器/容器把 snapshot 文件汇总到同一目录，id 冲突概率与后果；`latest_snapshot_id` 是否会指向错误文件。
- 为什么不定稿: 没有跨机器汇总场景的代码路径；正常使用是单机单 state root。
- 可能推翻: 代码在加载时还校验 owner/session；实际冲突只会覆盖文件，不会跨对象误用。
- 验证方式: 构造两个同 pid/同纳秒不同机器的 id，检查加载行为；或读 prune/latest 的覆盖语义。

## CAND-04 `--headed` 在键盘路径上可能仍产生物理焦点抢占，KO-05 的边界需要实测补强
- type: boundary hypothesis
- 已知事实: headed 置 `allow_focus_steal/allow_cursor_move`；pointer semantic 会被压回 headless；`focus_fallback` 是独立构造器（EV-023/024/025）。
- 未知: TypeText 在 headed 下是否一定走物理键盘；若目标未聚焦，是否先抢焦点；`press` 的 modifier 组合是否仍走 semantic。
- 为什么不定稿: 未实跑，代码只显示 policy 裁剪，不显示每个 action 的 delivery 选择表。
- 可能推翻: `Action::TypeText` 也优先走 semantic set-value；或 headed 下的键盘只在已聚焦时执行。
- 验证方式: 读 `actions/*` 的 delivery 选择表，逐 action 列出 semantic/physical；再在 X11 上实跑录 pointer/key 事件。

## CAND-05 Wayland 的“部分 Mutter 可用”是发行版/版本相关的经验，不是稳定契约
- type: cross-environment hypothesis
- 已知事实: `physical_pointer_refusal` 对 Wayland 拒绝；`keyboard_needs_window_activation` 为 false；skill 说 `press`/text keys 在部分 Mutter Wayland 可用（EV-041/042）。
- 未知: 具体 Mutter 版本、GNOME 版本、portal 配置对键盘注入的影响；其他 compositor（KDE/wlroots）是否一致。
- 为什么不定稿: 没有多发行版矩阵实测；skill 文本本身用了“some”。
- 可能推翻: 在目标发行版上键盘也不可用；或 portal 需要额外 consent。
- 验证方式: 在 Ubuntu 24.04 + GNOME/Mutter、KDE Plasma、Sway 三套环境跑 `press`/`type`/`drag`，记录错误码。

## CAND-06 FFI 绕过 `command_policy::preflight` 是设计意图还是治理缺口
- type: governance hypothesis
- 已知事实: FFI `create_default_adapter` 直接构造 adapter；CLI 的 preflight 在 `src` 层，不在 core；FFI 不调用 `src`（EV-052/003）。
- 未知: FFI 文档是否要求调用方自行做权限/多 agent 检查；是否有 FFI 侧的 permission API。
- 为什么不定稿: 只读代码；未确认文档契约与调用方责任。
- 可能推翻: FFI 设计明确把权限交给宿主应用；或 core 内部还有一层权限检查。
- 验证方式: 读 `skills/agent-desktop-ffi/SKILL.md` 与 `crates/ffi` 的错误/权限说明；搜 `permission` 在 ffi crate 的引用。

## CAND-07 `session end` 不删除数据，可能导致“已结束会话仍可被解析”的隐私预期差
- type: lifecycle/privacy hypothesis
- 已知事实: `session end` 只写 `ended_at`，并在 Full artifacts 下去重删除已有完全相同副本的快照目录；`session gc` 才整体回收；`RefStore` 只按目录找文件，不检查 `ended_at`（EV-047/014）。
- 未知: CLI 是否在 `--session` 指向已结束会话时拒绝；是否有隐式 gc。
- 为什么不定稿: 没有逐命令检查 `session end` 后的解析门；可能只是文档语义，不是安全边界。
- 可能推翻: `resolve session` 在 `ended_at` 非空时返回错误；或 gc 在启动时自动跑。
- 验证方式: 读 `session` 解析与 `session_end`/`gc` 命令；用临时 state root 构造 end 后 ref 解析。

## CAND-08 快照的 `unique_at_capture` 在“整窗观察不完整”时可能被保守标 false，导致可用 ref 被拒
- type: precision/coverage hypothesis
- 已知事实: `proves_node` 要求 exhaustive + 无 unread；`observe_saved_ref` 对 tokenless 且 false 直接 `identity_not_unique`（EV-008/009）。
- 未知: 哪些 app 的整窗观察会因虚拟化/懒加载而不完整；是否会把本可唯一识别的元素降为不可用。
- 为什么不定稿: 没有 app 矩阵；代码只显示保守拒绝，不显示误拒率。
- 可能推翻: 多数 app 的 a11y 树可完整枚举；或 `--root` drill 能绕过。
- 验证方式: 在 Chromium/Electron/大型 IDE 上跑 `snapshot`，统计 `identity_unproven`/`unique_at_capture=false` 比例。

## CAND-09 “Policy Flow 退化”可能是 agent 工具的普遍形态，而非本项目的治理缺陷
- type: cross-project pattern candidate
- 已知事实: 本项目没有持久策略文件/审批队列；每次调用从 flags/env/OS 权限重新推导（F7，EV-019/025/038）。
- 未知: 其它 Computer Use 工具是否也把策略放在调用方/宿主，而不是工具内；是否存在“策略层”典型实现。
- 为什么不定稿: 单项目观察，不能升为跨项目 Pattern。
- 可能推翻: 某些工具在 daemon 内维护 allowlist/审批状态；或 MCP host 层承担策略。
- 验证方式: 对照 browser-harness 的 owner 模型、browser-use 的 shared Chrome 策略、Webwright 的 CLI 策略，找“持久策略”是否存在。

## CAND-10 `clipboard-get` 无权限门是否意味着“零点击读取”在 macOS 上也可行
- type: platform/permission hypothesis
- 已知事实: 权限表把 clipboard-get/set 归 None（EV-038）；命令实现读取系统剪贴板（EV-044）。
- 未知: macOS 是否对剪贴板读取有 TCC/沙箱限制；Wayland 是否需要 portal；Windows 是否有 UIPI 限制。
- 为什么不定稿: 权限表是工具自己的分类，不代表 OS 一定放行；没有三平台实跑。
- 可能推翻: macOS 14+ 对剪贴板读取弹窗/限制；Wayland 无 portal 时读不到。
- 验证方式: 三平台最小实跑 `clipboard-get`，记录是否弹窗/返回空/报错。

---

## 候选与 Benchmark 的关系

- CAND-01/02/05/10 是**执行级验证**缺口，对应雷达挂账的“实跑”项；不应写成已证实缺陷。
- CAND-03/06/07/08 是**代码边界**问题，可通过继续读仓库闭合，不需要实跑。
- CAND-04/09 是**抽象边界**问题，需要跨项目对照，不能在本轮升为 L4/L5。
- 没有任何候选被写成 KO；没有把 Hypothesis 混入 Fact。
