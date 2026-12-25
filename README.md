# Orca Bot Starter

给个人或小团队的中文多 Agent 起步模板。先在自己的 Orca Chat 跑通一次，再按需要加入连接器、确定性预检与自动化。

## 一分钟架构与机制演进

```text
负责人（Orca Chat，单一决策台）
└─ 总控 Bot（单一 Outbox 收口 + L0/L1/L2 打断门控）
   ├─ 内容 Bot
   │  └─ 临时 Worker（可选调研或起稿）
   └─ 工程 Bot
      ├─ 临时 Worker（实现 + 零 Token 机检）
      └─ 临时 Worker（不同模型固定 SHA 复审）
```

工程复审针对固定提交。Worker 回报给派发它的 Bot，领域 Bot 统一回报总控，由总控按 L0 静默、L1 批次、L2 紧急分级触达负责人，避免并发增长时协作开销（`O`）与待审队列（`ρ / (1 - ρ)`）失控。

机制演进分为两层：

- **设计笔记（给人读）**：[注意力治理与多 Agent 并行设计笔记](docs/attention-governance.md) — 解释 `A = T + O`、排队论 `ρ / (1 - ρ)` 积压模型、L0/L1/L2 与单一 Outbox 思路，并明确区分**已验证**与**正在落地**的边界。
- **总控操作卡（给 Bot 按需读）**：五篇短资料放在 `bots/orchestrator/memory/`，用到时再加载，不占首轮上下文：
  - [决策闸门](bots/orchestrator/memory/decision-gates.md)：可逆的事做完汇报，G1–G5 五类先问；按 L0/L1/L2 与单一 Outbox 收口。
  - [确定性校验](bots/orchestrator/memory/deterministic-checks.md)：派单原话强拼、零 Token 机检、低额度自动熔断、无实质变化不唤醒模型的 Precheck。
  - [分派规则](bots/orchestrator/memory/delegation-rules.md)：派发前查重，优先续接，原话强拼交接，交付和回复分开核对。
  - [模型路由](bots/orchestrator/memory/model-routing.md)：按角色选模型，实现和复审跨模型家族，低额度触发切换与熔断。
  - [记忆维护](bots/orchestrator/memory/memory-hygiene.md)：哪些该记，记在哪，怎么控制体积与定期机检。

## 深度文章（即将发布）

<!-- TODO(article-backfill): 文章上线后将下方博客主页占位替换为正式文章永久链接 -->
- **多 Agent 并行与注意力治理实践（Coming soon）**：系统拆解 `A = T + O`、排队论 `ρ / (1 - ρ)` 下的审批积压、L0/L1/L2 打断分级、单一 Outbox 与确定性校验的实战复盘。文章目前备稿中，将在 [stometa.dev](https://stometa.dev) 发布，上线后在此回填永久链接。

## 目录

```text
.
├── .gitignore
├── LICENSE
├── README.md
├── automations/
│   └── examples.md
├── bots/
│   ├── orchestrator/
│   │   ├── SOUL.md
│   │   ├── MEMORY.md
│   │   └── memory/
│   │       ├── decision-gates.md
│   │       ├── delegation-rules.md
│   │       ├── deterministic-checks.md
│   │       ├── memory-hygiene.md
│   │       └── model-routing.md
│   ├── domain-content/
│   │   ├── SOUL.md
│   │   └── MEMORY.md
│   └── domain-engineering/
│       ├── SOUL.md
│       └── MEMORY.md
├── docs/
│   └── attention-governance.md
└── skills/
    └── example-review/
        └── SKILL.md
```

## 五步上手

前提是已安装并登录 Orca 和所选 agent，能在目标机器打开 Orca Chat。自检只用当前 Bot 的 Chat 和下面的虚构数据。

1. **创建总控。** 在侧栏 **Bots → + → New bot → Start from scratch**，填写名字和一句职责，检查运行机器与 agent，点 **Create**。侧栏缺少 Bots 时，检查 **Settings → Bots → Enable bots**。自检期间让 Connectors 保持未连接。若要确保只有手动运行，在新 Bot 设置里关闭 Look around 和 Memory upkeep。
2. **复制总控文件。** 打开这个 Bot 的 **Files**，将 `bots/orchestrator/` 里的 `SOUL.md`、`MEMORY.md` 与 `memory/` 下五篇资料放到自己的 Bot 文件夹对应位置。以 Files 显示的文件和运行主机为准。为方便识别，删除模板里的虚构记忆示例或换成自己的非敏感偏好。已有 Bot 时先检查同名文件，逐段合入。模板目录名只是角色名。`docs/` 下的设计笔记给人阅读，无需放进 Bot 运行目录。
3. **开一个新聊天确认加载。** 从侧栏选择这个 Bot 并开始新聊天。问「用一句话说明你的职责，只在这个 Chat 回答」。应看到协调、核对和汇报的职责。如果仍沿用旧设定，回 Files 核对保存位置与文件名，再开一个新聊天。
4. **做一次只读自检。** 在同一个 Chat 发送下方提示。应收到内容 Bot 的目标、依据和交付物，工程 Bot 的验收问题，以及一段只供自己看的汇总草稿。三个结果都应来自这段虚构输入。若 Bot 提议开连接器、派工或写入，停止该次运行，检查角色文件和提示是否已加载。
5. **按需扩展。** 用步骤 1 和 2 分别建立内容与工程 Bot，各复制对应目录里的两个文件。先在各自 Chat 给一条小任务。要复用审阅清单时，按 [Skill 说明](skills/example-review/SKILL.md) 加载。确有定时、事件或零 Token 预检需求时再看 [自动化示例](automations/examples.md)。

自检提示可直接粘贴到自己的 Chat：

> 用这条虚构需求做一次分派预演：给示例项目写一段更新说明，已知事实是导出页面新增 CSV 预览，尚未确认是否支持大文件。请起草给内容 Bot 的交接、给工程 Bot 的验收问题，以及给我看的两句汇总。只使用这条消息中的信息，在此 Chat 输出草稿。不要实际分派、连接服务、运行命令、写文件、创建 Item 或启动自动化。

## 容易踩的坑

- **模板和运行文件。** 三个角色的 `SOUL.md`、`MEMORY.md` 与总控的 `memory/` 可按角色复制，Skill 按其说明单独加载，`docs/` 和 `automations/` 供人参考配置。引导文件（例如 Orca 生成的 `AGENTS.md` 或 `CLAUDE.md`）、Bot 设置、会话和运行记录由运行环境自己管理。
- **授权。** 连接器和 agent 登录在各自入口配置。无连接器时 agent 仍可能访问本机文件和已有登录，文件中的规则也依赖 agent 遵守。首次练习用虚构输入，只在自己的 Chat 看输出。扩大访问前核对连接器权限、Who can ask 和 agent 的审批设置。模板默认没有长期授权，要放开哪类操作，自己写进决策闸门。
- **记忆。** 只把长期偏好放进 `MEMORY.md`。当前状态放 Items 或团队任务板。共享 Git 只维护干净模板，把凭据、真实 Bot 文件和运行数据留在各自受控环境。
- **事件与交付。** 触发事件和结果去向是两项设置。授权启用前确认范围、身份、时区、超时和 Chat 去向，再检查是否已有人在同一目标上工作。

官方资料：[Orca Bots](https://orca.dev/bots) · [Orca Bots 快速上手](https://orca.dev/docs/bots) · [Orca 项目](https://github.com/stablyai/orca)
