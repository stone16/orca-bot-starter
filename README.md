# Orca Bot Starter

给个人或小团队的中文起步模板。先在自己的 Orca Chat 跑通一次，再按需要加入连接器或自动化。

## 一分钟架构

```text
负责人（Orca Chat）
└─ 总控 Bot
   ├─ 内容 Bot
   │  └─ 临时 Worker（可选调研或起稿）
   └─ 工程 Bot
      ├─ 临时 Worker（实现）
      └─ 临时 Worker（不同模型复审）
```

工程复审针对固定提交。Worker 回报给派发它的 Bot，由总控在 Orca Chat 汇总。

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
│   │       ├── delegation-rules.md
│   │       └── model-routing.md
│   ├── domain-content/
│   │   ├── SOUL.md
│   │   └── MEMORY.md
│   └── domain-engineering/
│       ├── SOUL.md
│       └── MEMORY.md
└── skills/
    └── example-review/
        └── SKILL.md
```

## 五步上手

前提是已安装并登录 Orca 和所选 agent，能在目标机器打开 Orca Chat。自检只用当前 Bot 的 Chat 和下面的虚构数据。

1. **创建总控。** 在侧栏 **Bots → + → New bot → Start from scratch**，填写名字和一句职责，检查运行机器与 agent，点 **Create**。侧栏缺少 Bots 时，检查 **Settings → Bots → Enable bots**。自检期间让 Connectors 保持未连接。若要确保只有手动运行，在新 Bot 设置里关闭 Look around 和 Memory upkeep。
2. **复制总控文件。** 打开这个 Bot 的 **Files**，将 `bots/orchestrator/` 里的 `SOUL.md`、`MEMORY.md` 与 `memory/` 下两篇资料放到自己的 Bot 文件夹对应位置。以 Files 显示的文件和运行主机为准。为方便识别，删除模板里的虚构记忆示例或换成自己的非敏感偏好。已有 Bot 时先检查同名文件，逐段合入。模板目录名只是角色名。
3. **开一个新聊天确认加载。** 从侧栏选择这个 Bot 并开始新聊天。问「用一句话说明你的职责，只在这个 Chat 回答」。应看到协调、核对和汇报的职责。如果仍沿用旧设定，回 Files 核对保存位置与文件名，再开一个新聊天。
4. **做一次只读自检。** 在同一个 Chat 发送下方提示。应收到内容 Bot 的目标、依据和交付物，工程 Bot 的验收问题，以及一段只供自己看的汇总草稿。三个结果都应来自这段虚构输入。若 Bot 提议开连接器、派工或写入，停止该次运行，检查角色文件和提示是否已加载。
5. **按需扩展。** 用步骤 1 和 2 分别建立内容与工程 Bot，各复制对应目录里的两个文件。先在各自 Chat 给一条小任务。要复用审阅清单时，按 [Skill 说明](skills/example-review/SKILL.md) 加载。确有定时或事件需求时再看 [自动化示例](automations/examples.md)。

自检提示可直接粘贴到自己的 Chat：

> 用这条虚构需求做一次分派预演：给示例项目写一段更新说明，已知事实是导出页面新增 CSV 预览，尚未确认是否支持大文件。请起草给内容 Bot 的交接、给工程 Bot 的验收问题，以及给我看的两句汇总。只使用这条消息中的信息，在此 Chat 输出草稿。不要实际分派、连接服务、运行命令、写文件、创建 Item 或启动自动化。

## Multica 与 Orca 怎么分工

Multica 是团队共享任务板，也能分派给其 agent。两者并用时，可以让 Multica 负责团队优先级、负责人和任务状态，由 Orca 执行已交接的工作。交接时带 Multica 任务 ID 或链接、负责人、范围与验收标准。Orca Items 记录执行进度、证据和待决事项。负责人核对提交或稿件链接后更新 Multica。团队状态只认任务板这一处。模板采用人工交接，未配置双向同步；同一任务只选一条执行链。

## 容易踩的坑

- **模板和运行文件。** 三个角色的 `SOUL.md`、`MEMORY.md` 与总控的 `memory/` 可按角色复制，Skill 按其说明单独加载。自动化文档是配置参考。引导文件（例如 Orca 生成的 `AGENTS.md` 或 `CLAUDE.md`）、Bot 设置、会话和运行记录由运行环境自己管理。
- **授权。** 连接器和 agent 登录在各自入口配置。无连接器时 agent 仍可能访问本机文件和已有登录，文件中的规则也依赖 agent 遵守。首次练习用虚构输入，只在自己的 Chat 看输出。扩大访问前核对连接器权限、Who can ask 和 agent 的审批设置。
- **记忆。** 只把长期偏好放进 `MEMORY.md`。当前状态放 Items 或团队任务板。共享 Git 只维护干净模板，把凭据、真实 Bot 文件和运行数据留在各自受控环境。
- **事件与交付。** 触发事件和结果去向是两项设置。授权启用前确认范围、身份、时区、超时和 Chat 去向，再检查是否已有人在同一目标上工作。

官方资料：[Orca Bots](https://orca.dev/bots) · [Orca Bots 快速上手](https://orca.dev/docs/bots) · [Orca 项目](https://github.com/stablyai/orca) · [Multica 项目](https://github.com/multica-ai/multica)
