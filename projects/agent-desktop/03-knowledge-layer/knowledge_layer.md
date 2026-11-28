# Generalized Knowledge（KO 层）— agent-desktop v1.3.1

> 本层是窄尖顶，不是 EK 的摘要。每个 KO 必须由 EK 图上的簇生成，声明 `aggregation_rule`，`derivation.facts` 与簇成员严格相等。
> 11 个 KO：L3 × 7，L4 × 4。没有 L5。没有把“项目经验”写成“通用原则”。

---

## KO-01 在无稳定对象 ID 的 UI 平面上，引用不是指针，而是每次动作前重新挣得的身份证明
- level: **L4（Cognitive Model）**
- claim: agent 侧看到的 `@snapshot:eN` 不携带对象地址；它携带的是“捕获时在该窗口内唯一可判定的谓词”。每次动作必须重新观察、重新匹配、重新确认落地；引用失效不是异常，而是默认风险。可靠性的来源不是“记住元素”，而是“每次都能重新证明它是它”。
- aggregation_rule:
  - rule: **R2 因果链簇**
  - cluster: `EK-03 → EK-05 → EK-06 → EK-07`
  - edges: EK-03 `constraint`→EK-05；EK-05 `mechanism`↔EK-06；EK-06 `causal`→EK-07；EK-07 `subsystem`↔EK-03（闭合）
  - why_cluster: 语法限定 → 唯一性捕获证明 → 整窗重算 → 失败分类，四段覆盖“产生→验证→执行前判定”完整链，缺一段都无法解释 ref 为什么能安全复用。
- derivation.facts: `EK-03, EK-05, EK-06, EK-07`
- 升维论证（解释范围扩大，不只是措辞更抽象）:
  - 任一 EK 只解释一段（语法/捕获/解析/错误）。KO 解释的是**为什么整个协议必须这样设计**：在没有 retained object id 的平台上，“引用”本质上是可重放的谓词，不是地址。
  - 它预测了不在任一 EK 中的行为：同一 ref 在两次动作之间可能从唯一变多匹配；此时系统不应重试点击，而应要求重拍快照。这正是 `AMBIGUOUS_TARGET` 的语义。
  - 它可迁移到其它 agent 桌面/浏览器工具：CDP 的 backendNodeId、Playwright 的 locator、a11y 的 path 都是不同强度的“重新证明”，不是同一把指针。
- 边界（不成立的场景）:
  - macOS 有 retained element token 时，身份由对象引用而非整窗谓词保证；KO 的“每次重新证明”在那里退化为 token 解析 + live 复检，强度不同。
  - 若 UI 框架提供稳定、跨会话、服务端保证的唯一 id，且该 id 不因重建而变，则“引用=证明”不再是必需模型。
  - wait 的 preview 路径可用 `land_saved_ref` 跳过整窗 count；它只允许用于“动作前还会再跑完整 resolve”的等待或 cursor 放置，不构成独立的证明。
- 反例入口: CE-01-1, CE-01-2, CE-01-3（见 `06-validation/counterexample_ledger.md`）
- 证据: EV-007, EV-008, EV-009, EV-010, EV-011

---

## KO-02 快照是一份有作用域、可被驱逐的能力凭证，不是永久档案
- level: **L3（Pattern）**
- claim: 快照的可用性由三个边界共同决定：id 只在生成它的 session 目录内可解析；每个 session 最多留 128 份、超限降到 96；没有时间 TTL。所谓“过期”是身份失效、容量驱逐、会话隔离三类原因的组合，不能简化为“放久了”。
- aggregation_rule:
  - rule: **R3 不变量簇**
  - cluster: `EK-04, EK-08, EK-09, EK-10, EK-25`
  - edges: EK-04 `causal`→EK-08；EK-08 `causal`→EK-09；EK-09 `constraint`→EK-10；EK-09 `constraint`→EK-25；EK-25 `subsystem`↔EK-08
  - why_cluster: 五条 EK 从“id 生成 / 写入顺序 / 容量驱逐 / 会话隔离 / 会话生命周期”五个层共同保证同一不变量：快照的可解析范围必须可判定且有限。
- derivation.facts: `EK-04, EK-08, EK-09, EK-10, EK-25`
- 升维论证:
  - 单条 EK 只描述一个机制；“能力凭证”模型解释了它们为什么必须同时存在：少了 session 隔离，跨会话 ref 会命中错误对象；少了容量水位，磁盘无限增长；少了写入顺序，latest 会悬空。
  - 预测：删除一个 session 目录后，旧 ref 应返回 `SNAPSHOT_NOT_FOUND`，而不是 `STALE_REF`。这与 EK-14 的错误分层一致。
- 边界:
  - 这里的“凭证”不是安全 token：没有签名、没有 ACL、没有防伪造；同 uid 进程可直接读写 state root。它只是生命周期边界，不是授权边界。
  - `session end` 不撤销快照；只写 `ended_at`，并在 Full artifacts 下删除已有完全相同 trace 副本的目录。真正回收靠 `gc`/prune；prune 不按 ref 引用计数保留。
- 反例入口: CE-02-1, CE-02-2, CE-02-3
- 证据: EV-005, EV-006, EV-012, EV-013, EV-014, EV-043, EV-047

---

## KO-03 重试是二维契约：投递安全与解析可重试彼此独立，且都不构成强制
- level: **L4（Cognitive Model）**
- claim: `disposition.retry` 回答“再发一次会不会重复已产生的副作用”；`details.retryable` 回答“这次失败是否属于可通过重新解析解决的类型”。二者正交，可组合出“安全但注定失败”（STALE_REF/AMBIGUOUS_TARGET/POLICY_DENIED）与“不安全但可重试”（部分 uncertain delivery）。自动等待只消费第二维中明确可重试的解析失败；跨调用没有任何去重或事务强制 agent 遵守。
- aggregation_rule:
  - rule: **R3 不变量簇**
  - cluster: `EK-11, EK-12, EK-13`
  - edges: EK-11 `contrast`↔EK-12；EK-12 `dependency`→EK-13；EK-13 `constraint`→EK-11
  - why_cluster: 三条 EK 分别定义 delivery 映射、retryability 轴、消费点，共同保证同一不变量：重试决定必须同时考虑“是否已投递”和“失败是否可通过重解析消除”，不能压成一维。
- derivation.facts: `EK-11, EK-12, EK-13`
- 升维论证:
  - 单看 EK-11 会误读“retry=safe = 可以重试”。KO 指出这是两个问题，并给出组合表；这解释了为什么 `STALE_REF` 是 safe 但 retryable=false——重试不会重复副作用，但会再次失败。
  - 预测：若 agent 忽略 `delivered_verified/retry=unsafe` 再发一次 click，第二次仍会执行；CLI 没有幂等键。该预测来自“每次调用独立进程 + 无跨调用状态”的结构，而不是猜测。
- 边界:
  - “没有强制”这一点只覆盖本仓库内的 CLI/MCP/batch；调用方自己的 agent 框架可能在外层做幂等。KO 说的是本工具不提供跨调用 exactly-once。
  - `ACTION_FAILED` 的 retryability 不是统一常量，取决于 details；KO 不声称所有错误都有清晰二维值。
  - delivery 值本身可能被更早层结算：dispatch 的 `settle_unknown_delivery` 只覆盖 read_only/`INVALID_ARGS`；ref_action 的 `mark_pre_dispatch_resolution_failure` 对所有预投递 Unknown 统一 not_delivered。二维结论不变，但“静态”仅限于映射函数本身。
- 反例入口: CE-03-1, CE-03-2, CE-03-3
- 证据: EV-015, EV-016, EV-017, EV-022

---

## KO-04 动作可靠性来自“投递前证明 + 单次投递 + 投递后取证”的三段结构，而不是重试次数
- level: **L4（Cognitive Model）**
- claim: 一次 ref 动作在真正改变桌面之前，先完成可见/稳定/可用/可编辑/支持/策略/命中测试的证明；投递只有一次；之后按动作是否需要读回做后置取证。可靠性不是靠“多试几次”，而是靠把失败尽量前移到无副作用的阶段，并把已投递后的不确定性显式标成 `delivered_unverified`。
- aggregation_rule:
  - rule: **R2 因果链簇**
  - cluster: `EK-14, EK-15, EK-16, EK-17, EK-18`
  - edges: EK-14 `subsystem`↔EK-15；EK-14 `dependency`→EK-16；EK-14 `causal`→EK-17；EK-17 `causal`→EK-18
  - why_cluster: 门集合 → 动作支持性 → live 复检 → 管线 → 后置验证，覆盖“证明→执行→取证”完整链。
- derivation.facts: `EK-14, EK-15, EK-16, EK-17, EK-18`
- 升维论证:
  - 单条 EK 是 gate 或步骤；KO 解释的是**失败位置的价值**：能在 preflight 失败的，绝不进入 dispatch；一旦进入 dispatch，就只有一次机会，之后只能取证不能假装成功。
  - 预测：`POLICY_DENIED` 永远在 dispatch 前，因此不会产生半完成状态；`ACTION_FAILED` 可能在后置验证阶段，因此可能已投递但结果不符。这两个错误的语义差异正是三段结构的产物。
- 边界:
  - 后置验证只对 `requires_state_readback()` 的动作；click 这类不读回的动作可能只到 `delivered_unverified`，KO 不声称所有动作都有强取证。
  - “单次投递”指一次管线调用；自动等待可在 dispatch 前多次解析，batch 可顺序执行多个动作。
- 反例入口: CE-04-1, CE-04-2, CE-04-3
- 证据: EV-018, EV-019, EV-020, EV-021, EV-022, EV-023

---

## KO-05 `--headed` 是能力许可，不是执行模式；真实路径按动作逐次裁剪
- level: **L3（Pattern）**
- claim: headed 只把 `allow_focus_steal` 与 `allow_cursor_move` 置真；当语义投递可用，或动作声明需要 FocusedApplication，request policy 会被压回 headless。因此“headed = 一定物理点击/抢焦点”是错的；它是“允许物理 fallback”，是否使用由动作和能力决定。
- aggregation_rule:
  - rule: **R4 主题簇**
  - cluster: `EK-19, EK-20, EK-21`
  - edges: EK-19 `constraint`→EK-20；EK-19 `constraint`→EK-21；EK-20 `mechanism`↔EK-21
  - why_cluster: 三条 EK 覆盖同一主题的三个互补面：许可定义、语义降级、焦点需求降级；不是重复。
- derivation.facts: `EK-19, EK-20, EK-21`
- 升维论证:
  - 单看 EK-19 会得到一个二态模型；KO 给出“许可—需求—投递方式”三层，解释了为什么 headed 下仍可能完全无物理输入。
  - 预测：在 headed 模式点一个支持 semantic 的按钮，`steps` 里不应出现 cursor move；在需要 FocusedApplication 的动作上，即使 headed 也会以 headless policy 进入 preflight。
- 边界:
  - 键盘输入与需要真实焦点的文本动作可能仍走物理路径；KO 只限定 pointer/action policy 的裁剪，不声称 headed 永远不产生物理事件。
  - `focus_fallback` 是独立构造器，不属于 headed 的默认两布尔。
- 反例入口: CE-05-1, CE-05-2, CE-05-3
- 证据: EV-023, EV-024, EV-025, EV-021

---

## KO-06 桌面互斥用两把锁，按“表现层先于执行层”固定排序
- level: **L3（Pattern）**
- claim: 多 agent 并发时，先按 session/agent 取 cursor 锁（表现层，允许不同 cursor 并行），再取机器级 interaction lease（执行层，全局独占）。顺序从不反转；这不是 per-app 锁，而是整台机器的桌面事务边界。
- aggregation_rule:
  - rule: **R1 机制簇**
  - cluster: `EK-22, EK-23, EK-24`
  - edges: EK-22 `constraint`→EK-23；EK-23 `constraint`→EK-22；EK-24 `contrast`↔EK-23
  - why_cluster: 同一“无 daemon 的跨进程串行化”机制在两个独立层面出现（cursor 表现 + 全局执行），并有 held-input 作为反面对照。
- derivation.facts: `EK-22, EK-23, EK-24`
- 升维论证:
  - 单条 EK 只是锁实现；KO 解释了排序的必要性：cursor 锁粒度小、持有时间短，先拿它可以把“谁在显示”与“谁在执行”解耦；反向会死锁。
  - 预测：两个不同 agent 可有各自 cursor 同时可见，但任一时刻只有一个能 dispatch；`key-down` 这类跨命令 held 状态无法用这种锁表达，因此被拒绝。
- 边界:
  - 锁只在同一台机器、同一 uid 下有效；跨主机不共享。
  - 读操作不取 lease，KO 不声称所有桌面访问都互斥；继承的 interaction FD 可被 `adopt`，绕过重新取锁。
  - Unix lease 目录按 euid 分；不同 uid 不共享同一锁。
- 反例入口: CE-06-1, CE-06-2, CE-06-3
- 证据: EV-026, EV-027, EV-028, EV-029

---

## KO-07 一个命令契约被三种传输复用；传输改变的是组合语义，不是命令语义
- level: **L3（Pattern）**
- claim: CLI、MCP、batch、FFI 都围绕同一 `ok/command/data/error` envelope 和同一命令实现；MCP 每次调用 spawn 同一个 binary，batch 顺序执行多条 envelope，FFI 进程内调用 core。命令语义不变，但组合语义不同：MCP 有并发上限、batch 非原子、FFI 有 handle 生命周期。
- aggregation_rule:
  - rule: **R4 主题簇**
  - cluster: `EK-30, EK-31, EK-33, EK-34, EK-38, EK-39`
  - edges: EK-30 `causal`→EK-31；EK-31 `causal`→EK-33；EK-33 `mechanism`↔EK-38；EK-38 `mechanism`↔EK-34；EK-39 `contrast`↔EK-31
  - why_cluster: 六条 EK 覆盖传输层（MCP/FFI）与组合层（batch）的互补维度，共同解释“契约单源、组合多样”。
- derivation.facts: `EK-30, EK-31, EK-33, EK-34, EK-38, EK-39`
- 升维论证:
  - 单看任一条会误以为“MCP 就是 CLI 的包装”或“batch 就是多条 CLI”；KO 指出共享的是命令契约，不共享事务边界。
  - 预测：MCP 的一个工具调用与 CLI 一次调用应有相同的 error code；batch 中第 3 条失败不会回滚前两条，但第 3 条仍保留自己的 retry disposition。
- 边界:
  - `sandbox exec` 是 passthrough，不遵循统一 envelope；batch 也不能包含 sandbox。KO 的“所有传输”应读作“所有 envelope 传输”。
- 反例入口: CE-07-1, CE-07-2, CE-07-3
- 证据: EV-030, EV-031, EV-032, EV-033, EV-034, EV-038, EV-052, EV-049

---

## KO-08 每个传输都必须给输入设边界；但 MCP 的 argv 路径绕开了 CLI 的 stdin 保密设计
- level: **L3（Pattern）**
- claim: CLI stdin 有 128 KiB、pipe-only、NUL 拒绝、结果 value 删除；batch 有 1 MiB/64 条/4 MiB 输出并拒绝 stdin；MCP 有 4 MiB/8 并发但 schema 排除了 `--stdin`，文本参数只能进子进程 argv。结果是：同一个“输入文本”在三种传输里的暴露面不同。
- aggregation_rule:
  - rule: **R3 不变量簇**
  - cluster: `EK-32, EK-35, EK-36, EK-37`
  - edges: EK-32 `contrast`↔EK-37；EK-37 `constraint`→EK-32；EK-36 `constraint`→EK-35；EK-35 `constraint`→EK-36
  - why_cluster: 四条 EK 从 MCP schema、batch 上限、batch 拒绝、stdin 脱敏四个点汇聚到同一不变量：输入必须可界定、可保护；并暴露一个不一致点。
- derivation.facts: `EK-32, EK-35, EK-36, EK-37`
- 升维论证:
  - 单看 EK-37 会以为“有 stdin 保密路径就够了”；KO 指出保密路径没有覆盖 MCP，而 MCP 是 agent 最常用的传输。
  - 预测：通过 MCP 调 `desktop_type` 输入密码，密码会出现在 `/proc/<child_pid>/cmdline`（同 uid 可见），而 CLI `--stdin` 不会。这是一个可由代码结构直接推出的暴露面，不需要实跑。
- 边界:
  - 是否可被其它进程读取取决于 OS 的进程参数可见性；KO 只声称“进入 argv”，不声称“任何用户可读”。
  - `stdin` 模式的 `redact_result` 只处理成功 data 与 Adapter details，不处理普通 error message；KO 不声称它覆盖所有错误文本。
- 反例入口: CE-08-1, CE-08-2, CE-08-3
- 证据: EV-032, EV-033, EV-035, EV-036, EV-037

---

## KO-09 桌面工具的权限是“进程级环境授权”，不是“每次动作授权”；读取面天然是环境级的
- level: **L4（Cognitive Model）**
- claim: 一旦进程获得 Accessibility/ScreenCapture（或根本不需要，如剪贴板），它就能读取当前用户可见的整棵 a11y 树、剪贴板、截图和前台窗口；命令级 permission 只决定“这条命令能不能开始”，不决定“能读多少”。多 agent 的 `agent-id` 是归属与串行化，不是数据隔离。因此这个工具的信任模型是“用户把桌面托付给一个进程”，而不是“每个 app/每个动作单独同意”。
- aggregation_rule:
  - rule: **R3 不变量簇**
  - cluster: `EK-26, EK-27, EK-28, EK-29, EK-43, EK-44, EK-45`
  - edges: EK-26 `subsystem`↔EK-27；EK-27 `subsystem`↔EK-43；EK-28 `subsystem`↔EK-29；EK-28 `dependency`→EK-44；EK-44 `subsystem`↔EK-45；EK-43 `subsystem`↔EK-26
  - why_cluster: 七条 EK 分别覆盖存储、文件权限、命令权限、多 agent 归属、trace、剪贴板、截图，全部汇聚到同一不变量：授权粒度是进程/用户环境，不是动作。
- derivation.facts: `EK-26, EK-27, EK-28, EK-29, EK-43, EK-44, EK-45`
- 升维论证:
  - 单条 EK 只说明一个权限类别或一个读取面；KO 解释它们的共同结构：没有 per-app consent，也没有 per-action data scope；`agent-id` 只解决“谁干的”，不解决“谁能看”。
  - 预测：一个 agent 启动后，即使只被要求点一个按钮，它也能先 `snapshot` 整窗、`clipboard-get`、`screenshot`；命令级 permission 不会因为“任务只需要点击”而收窄读取面。
- 边界:
  - macOS 的 Accessibility/ScreenCapture 是系统级 TCC 授权，绑定 binary/签名，不纯按 PID；Windows 没有同款统一门；KO 的“进程/应用级”在三平台强度不同。
  - 已存在的 `AGENT_DESKTOP_HOME` 不校验 mode；若用户指向 group-readable 目录，新建文件仍是 0600，但目录遍历/列表可能被同组读取。KO 的“私有”只对新建目录成立。
  - 剪贴板在 Wayland 可能受 compositor/portal 限制；KO 不声称所有平台都无门。
- 反例入口: CE-09-1, CE-09-2, CE-09-3
- 证据: EV-038, EV-039, EV-043, EV-044, EV-047, EV-048

---

## KO-10 平台能力在编译期声明、在运行期默认拒绝；支持一个平台不等于支持它的每种显示服务器
- level: **L3（Pattern）**
- claim: 平台实现由 `#[cfg(target_os)]` 选择，trait 默认 `not_supported`，能力必须在 adapter 显式覆盖；Linux 进一步把 X11 与 Wayland 拆成不同能力：观察可用，物理指针在 Wayland 被拒，窗口控制多数需 X11。README 的“支持 Linux/Wayland”是平台支持，不是能力对等。
- aggregation_rule:
  - rule: **R4 主题簇**
  - cluster: `EK-01, EK-02, EK-40, EK-41`
  - edges: EK-01 `subsystem`↔EK-02；EK-02 `causal`→EK-40；EK-41 `constraint`→EK-40；EK-01 `constraint`→EK-40
  - why_cluster: 四条 EK 覆盖“编译期装配 / 默认拒绝 / 显示服务器差异 / 命令面”四个互补维度，共同解释能力声明结构。
- derivation.facts: `EK-01, EK-02, EK-40, EK-41`
- 升维论证:
  - 单看 EK-01 只是架构；KO 指出“默认拒绝 + 显式覆盖”是能力诚实机制：没实现的能力不会静默降级，而是 `not_supported`。
  - 预测：Wayland 上 `drag` 应返回 `ACTION_NOT_SUPPORTED`，而不是走一个不可靠的 XTest fallback；X11 上同一命令可用。这与命令面 61/57 的差异叠加。
- 边界:
  - “默认拒绝”是 trait 默认值；平台 crate 可以覆盖任何方法，KO 不声称所有平台都完整实现。
  - 61/57 是 v1.3.1 的静态命令面；57 只表示“未被 held-input 静态拒绝、会进入 dispatch”，不表示在目标平台可用；未来版本可能变化。
- 反例入口: CE-10-1, CE-10-2, CE-10-3
- 证据: EV-001, EV-002, EV-003, EV-004, EV-041, EV-042, EV-050

---

## KO-11 命令面、错误契约与使用指南被固定在同一个二进制版本里，形成“可执行 SSOT”
- level: **L3（Pattern）**
- claim: CLI 命令树由 clap 定义并被测试硬断言为 61；MCP catalog 从同一 clap 树派生工具；错误 envelope 版本固定 2.6；平台 skill 文档用 `include_str!` 编译进 binary。调用方拿到的命令、schema、错误结构和操作指南都随 binary 版本一起变，不能单独漂移。
- aggregation_rule:
  - rule: **R4 主题簇**
  - cluster: `EK-38, EK-41, EK-42`
  - edges: EK-38 `subsystem`↔EK-41；EK-41 `subsystem`↔EK-42；EK-42 `mechanism`↔EK-38
  - why_cluster: 三条 EK 覆盖契约的三个载体：错误结构、命令面、指南文本；它们同源同版本，构成一个 SSOT 主题。
- derivation.facts: `EK-38, EK-41, EK-42`
- 升维论证:
  - 单看 EK-42 只是打包方式；KO 解释了“版本匹配的指南”为什么是可靠性机制：agent 读到的命令说明与它调用的 binary 不会错位。
  - 预测：升级 binary 后，`skills` 返回的内容与 `--help` 的命令面应同步变化；不存在一个外部目录可以注入旧指南。
- 边界:
  - `apps/docs` 与仓库 `skills/` 是源文件，开发期可改；KO 说的是运行期不可替换。
  - 外部调用方自己的 prompt/缓存仍可能过期；SSOT 只保证 binary 内部一致。
- 反例入口: CE-11-1, CE-11-2, CE-11-3
- 证据: EV-050, EV-051, EV-038

---

## 层级与配比

| 层级 | 数量 | 说明 |
|---|---|---|
| L1 事实 | 45 条 EK 中含 L1 的条目 6 条 | 单点实现 |
| L2 机制 | 39 条 | 跨文件机制 |
| L3 Pattern | 7 | KO-02/05/06/07/08/10/11 |
| L4 Model | 4 | KO-01/03/04/09 |
| L5 Methodology | 0 | 本项目的证据不足以支撑跨领域方法论 |

底座可回溯率：11/11 KO 的 `derivation.facts` 均为已存在 EK，且与实际簇成员一致。无悬空升维。
