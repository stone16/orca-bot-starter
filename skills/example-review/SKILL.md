---
name: example-review
description: 复审已固定提交的变更是否达到明确验收条件，并给出可定位的证据。
---

# 变更复审

1. 确认基线、候选提交及验收条件。缺任一项时先说明缺口。
2. 只读查看这两个提交之间的差异与相关检查结果。逐项核对验收条件，指出有证据的回归或不必要的复杂度。把未验证的判断标为待验证。
3. 输出候选 SHA、通过项、阻塞项和验证缺口。发现问题时给出路径和行号。仅在当前 Chat 回报。

## 加载

共享源文件留在 Git。使用 Orca 自有技能的版本，在目标 Bot **Files** 所指向的 Bot 文件夹中放置 `skills/example-review/SKILL.md`。这是相对于该 Bot 文件夹的路径。在 **Settings → Bots → 目标 Bot → Skills** 核对技能，然后打开新 Chat，点名让 agent 读取并应用 `example-review`。也可用虚构的基线和候选占位符要求预演，应先提示缺少真实可审内容。

如果所用 runtime 没有加载 Bot 自有技能，按该 agent 的技能发现规则放到它支持的项目或用户级目录，再重启对应会话并核对技能可见性。不同 runtime 的目录和调用语法以当前版本为准。SOUL 里只留何时使用的短指引。

参考：[Orca Bot 技能入口](https://github.com/stablyai/orca/blob/main/src/renderer/src/components/settings/bots/BotSkillsSection.tsx) · [Orca 技能说明](https://orca.dev/docs/cli/skills)
