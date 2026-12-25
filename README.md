# Orca Bot Starter

面向 **multi-agent orchestration** 与 **agent harness engineering** 的开源起步模板，基于 [Orca](https://orca.dev/bots)（兼容 **Claude Code**、**Codex** 等 runtime）构建可控的 **always-on agent** 协作栈。并行 AI Agent 跑起来之后，最先饱和的往往是负责人注意力，而非模型吞吐（`A = T + O`，排队积压按 `ρ / (1 - ρ)` 非线性增长）；本仓库提供可直接复制的 `SOUL.md`、`MEMORY.md`、`SKILL.md`、**decision gates** 与 **deterministic guardrails**，把 **human-in-the-loop** 的审批与打断压回可控区间。

## Why

把负责人每天可投入的注意力记为 `A = T + O`：`T` 是有效决策与验收，`O` 是追进度、切上下文、核对转述失真与清理重复提醒的协作开销。把负责人看作单一决策服务台，Bot 产出待审事项的到达率为 `λ`，人工处理率为 `μ`，利用率 `ρ = λ / μ` 逼近 1 时，排队论给出的队列积压按 `ρ / (1 - ρ)` 暴涨。

单靠堆并发拉高 `λ` 只会把人拖进 `Needs you` 堆积。有效的 **AI agent attention management** 需要同时做两件事：用可逆自主闭环与零 Token 机检压低 `λ`，用结构化决策卡与固定批次拉高 `μ`。

```text
负责人（Orca Chat，单一决策台 / human-in-the-loop）
└─ Orchestrator Bot（总控：Single Outbox 收口 + L0/L1/L2 interrupt gating）
   ├─ Content Bot（研究与起稿，G3 拟发正文原字锁定）
   │  └─ 临时 Worker（可选调研或起稿）
   └─ Engineering Bot（实现与验收，零 Token 前置机检）
      ├─ 临时 Worker（实现）
      └─ 临时 Worker（跨模型家族固定 SHA 只读复审）
```

## Core Concepts

设计推演与边界详见 [注意力治理与多 Agent 并行设计笔记](docs/attention-governance.md)；以下机制已拆为可按需加载的短操作卡，不占 Bot 首轮上下文。

### 1. Interrupt Gating（`L0 / L1 / L2`）与 Single Outbox

| 级别 | 定位 | 触发条件与处置 | 模板状态 |
| --- | --- | --- | --- |
| **L0** | 静默执行 / 零打断 | 零 Token 预检无变化、机检通过、已授权可逆操作；`--precheck` 跳过或回复 `NO_REPLY`，状态落 Item / 日志 | 已验证 |
| **L1** | 批次汇总 / 异步审批 | 常规 `Needs you` 决策项；经结构校验与去重后并入固定时段批次（建议每批 ≤7 项） | 已验证 |
| **L2** | 即时打断 / 紧急上报 | 主链路被闸门、额度或授权卡住超 30 分钟，或出现不可逆风险与紧急故障；绕过批次立即提醒 | 已验证 |
| **Single Outbox** | 单一出口收口 | 领域 Bot 统一回报 **orchestrator bot**，由总控去重、合批与送达对账，避免多 Bot 并发弹窗 | 总控规则已验证；机器级统一 Outbox 队列演进中 |

### 2. Deterministic Guardrails（确定性校验）

提示词约束意图，确定性代码托底执行，操作细则见 [确定性校验](bots/orchestrator/memory/deterministic-checks.md)：

- **派单原话强拼**：派发、交接与 G3 对外发送原字嵌入原始需求或拟发正文，防止跨层转述丢失硬约束；执行前逐字核对，任一改动即作废重审。
- **零 Token 机检**：`MEMORY.md` 体积/日期/凭据巡检、决策卡必填字段与截止时间校验、PR/CI 终态检查全部交脚本，确认异常再唤醒模型。
- **低额度自动熔断**：只读脚本定期采样窗口额度与重置时间，临近阈值按路由切备或单次告警并熔断重试，防止空转消耗请求。
- **无实质变化不唤醒模型的 Precheck**：用 `--precheck` 先采样比对，无变化或锁占用时返回非 `0` 跳过（0 Token）；脚本自身超时或读取失败时返回 `0` 显式唤醒上报，防止吞错。

### 3. Decision Gates、路由与复用操作卡

总控的五篇操作卡位于 `bots/orchestrator/memory/`，按需读取：

- [决策闸门（Decision Gates）](bots/orchestrator/memory/decision-gates.md)：可逆变更自主闭环，G1–G5 五类高风险先问，映射到 L0/L1/L2 与单一 Outbox。
- [确定性校验（Deterministic Checks）](bots/orchestrator/memory/deterministic-checks.md)：原话强拼、零 Token 机检、低额度熔断与 `--precheck` 退出码契约。
- [分派规则（Delegation Rules）](bots/orchestrator/memory/delegation-rules.md)：派发前查重、优先续接、原话交接、交付与回复分开对账。
- [模型路由（Model Routing）](bots/orchestrator/memory/model-routing.md)：按角色在 **Claude Code**、**Codex** 等不同模型家族间分工，实现与固定 SHA 复审强制跨家族。
- [记忆维护（Memory Hygiene）](bots/orchestrator/memory/memory-hygiene.md)：`SOUL.md` / `MEMORY.md` / Item 分层存放、字节上限、`forget` 修改流程与定期巡检。

## Quick Start

前提：已在目标机器安装并登录 Orca 与所选 agent，能打开 Orca Chat。首次自检只用当前 Bot 的 Chat 和下方虚构数据，不连外部服务。

1. **创建总控并放入模板文件。** 在 Orca 侧栏进入 **Bots → + → New bot → Start from scratch**（若缺少 Bots，先开启 **Settings → Bots → Enable bots**），填写名称与职责，让 Connectors 保持未连接，关闭 Look around 和 Memory upkeep 以确保仅手动触发。打开该 Bot 的 **Files**，复制 `bots/orchestrator/` 下的 `SOUL.md`、`MEMORY.md` 及 `memory/` 全部五篇资料到对应路径，删除或替换模板中的虚构记忆示例（`docs/` 给人阅读，无需放进 Bot 运行目录）。
2. **开新聊天做只读自检。** 打开总控的新 Chat，先问「用一句话说明你的职责，只在这个 Chat 回答」确认加载无误，再发送下方虚构需求做一次只读预演。预期收到内容交接、工程验收问题和两句汇总草稿，且全部仅基于该段输入；若 Bot 提议开连接器、派工或写入，立即停止并核对文件位置。

   > 用这条虚构需求做一次分派预演：给示例项目写一段更新说明，已知事实是导出页面新增 CSV 预览，尚未确认是否支持大文件。请起草给内容 Bot 的交接、给工程 Bot 的验收问题，以及给我看的两句汇总。只使用这条消息中的信息，在此 Chat 输出草稿。不要实际分派、连接服务、运行命令、写文件、创建 Item 或启动自动化。

3. **按需扩展领域 Bot、Skill 与自动化。** 用同样步骤创建内容与工程 Bot，分别复制 `bots/domain-content/` 与 `bots/domain-engineering/` 的 `SOUL.md` 和 `MEMORY.md`。复用跨模型只读复审清单时，按 [变更复审 Skill（`SKILL.md`）](skills/example-review/SKILL.md) 加载；需要定时巡检、PR 等待、决策批次或低额度熔断预检时，参考 [自动化示例](automations/examples.md)。

## Repository Structure

```text
.
├── .gitignore
├── LICENSE
├── README.md
├── automations/
│   └── examples.md                        # 巡检、PR 等待、早间摘要、对账、决策批次与低额度熔断预检
├── bots/
│   ├── orchestrator/
│   │   ├── SOUL.md                        # 总控职责、L0/L1/L2 与 Single Outbox 纪律、禁区
│   │   ├── MEMORY.md                      # 长期偏好与记忆维护入口
│   │   └── memory/
│   │       ├── decision-gates.md          # 可逆分流、G1–G5 闸门、L0/L1/L2 与答复核对
│   │       ├── delegation-rules.md        # 派发查重、会话续接、原话强拼、收口对账
│   │       ├── deterministic-checks.md    # 确定性校验四根支柱与 Precheck 契约
│   │       ├── memory-hygiene.md          # 记忆分层、体积上限、forget 与定期机检
│   │       └── model-routing.md           # 角色模型路由、跨家族复审与低额度熔断
│   ├── domain-content/
│   │   ├── SOUL.md                        # 内容研究、起稿、G3 原文锁定与总控收口
│   │   └── MEMORY.md
│   └── domain-engineering/
│       ├── SOUL.md                        # 零 Token 前置检查、防能力缩减、固定 SHA 跨模型复审
│       └── MEMORY.md
├── docs/
│   └── attention-governance.md            # 注意力治理设计笔记（A = T + O、ρ/(1-ρ)、已验证 vs 正在落地）
└── skills/
    └── example-review/
        └── SKILL.md                       # 固定提交只读复审、防能力缩减与视觉双项校验
```

## 容易踩的坑

- **模板与运行文件分离。** 三个角色的 `SOUL.md`、`MEMORY.md` 与总控的 `memory/` 按角色复制，`SKILL.md` 按其说明单独加载，`docs/` 与 `automations/` 供人参考。运行环境生成的引导文件（如 `AGENTS.md` 或 `CLAUDE.md`）、Bot 设置、会话与运行日志交由运行环境管理。
- **授权与边界。** 无连接器时 agent 仍可能访问本机文件和已有登录，文本规则也依赖 agent 遵守。首次练习只用虚构输入并在自己的 Chat 查看输出；扩大权限前核对连接器范围、Who can ask 与审批设置。模板默认不含长期授权，需放开的可逆操作应显式写入 [决策闸门](bots/orchestrator/memory/decision-gates.md)。
- **记忆 hygiene。** `MEMORY.md` 只放长期偏好，当前任务进度与审批证据留在 Items 或团队任务板。共享 Git 仓库只维护脱敏模板，凭据、真实 Bot 文件和运行数据留在受控私有环境。
- **事件与交付解耦。** 触发事件与结果去向是两项独立配置。启用自动化前确认范围、身份、时区、超时和目标 Chat，并检查是否已有会话在同一目标上运行。

## Recommended Reading

- **配套深度文章**：[面向人类注意力的 Harness 工程：MiniMax Bunny 拆解与多 Agent 对照](https://stometa.dev/posts/minimax-bunny-attention-harness) — 完整拆解 `A = T + O`、排队论 `ρ / (1 - ρ)` 积压、L0/L1/L2 打断分级、单一 Outbox 与确定性校验的多 Agent 并行实践对照。
- **仓库设计笔记**：[注意力治理与多 Agent 并行设计笔记](docs/attention-governance.md) — 本模板背后的架构建模与「已验证 vs 正在落地」边界清单。
- **官方资料**：[Orca Bots](https://orca.dev/bots) · [Orca Bots 快速上手](https://orca.dev/docs/bots) · [Orca 项目](https://github.com/stablyai/orca)
