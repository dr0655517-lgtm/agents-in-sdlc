---
title: "练习 8 - 创建并合并功能 PR"
description: "一起审查筛选、说明、技能更新、QA 配置和测试，然后创建 PR 并使用 Agent Merge。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

筛选实现、说明更新、技能更新、质量保证（QA）配置和测试都已保存在一个分支上。现在可以审查这些变更并打开拉取请求。星级评分拉取请求由你亲自合并；这一次，你将允许 **Agent Merge** 管理整个流程。

> [!NOTE]
> 通常，我们会将功能、说明更新、技能更新和 QA 智能体拆分到几个独立 PR 中。为了简化研讨会，你已将完整的筛选和质量工作流保存在同一个对话和分支中，所有工作都进入这个 PR。

在本课中，你将：

- 了解 Agent Merge 是什么，以及它如何自动化合并生命周期。
- 检查完整的功能变更和验证证据。
- 创建筛选 PR。
- 仅在审查后启用 Agent Merge，并确认 PR 已合并。

## 场景

在整个筛选工作流中，你使用 Copilot 规划、实现并验证了一个功能。Tailspin Toys 希望自动化剩余的 PR 工作，同时将合并授权保留在开发人员手中。

## Agent Merge 简介

**Agent Merge**会自动处理交付拉取请求所需的剩余工作。启用后，Copilot 会处理阻碍 PR 的问题，例如修复失败的持续集成（CI）检查、回应审查意见，以及在需要时 rebase，然后在仓库允许时启用 GitHub 自动合并。

截至目前，你亲自选择了 **Merge pull request**。Agent Merge 可以承担这项职责。启用 Agent Merge 前，请审查工作并确定它已经就绪。

## 使用 Agent Merge 管理 PR

所有代码创建完毕后，让我们一起审查、创建 PR，并让 Agent Merge 管理流程的剩余部分。

1. 返回 Codespace。
2. 输入 `/agent`打开智能体对话框。
3. 从选项列表中选择 **Default**，然后按 <kbd>Enter</kbd>。
4. 使用命令 `/pr create`创建新 PR。
5. 使用 `/pr agentmerge`激活 Agent Merge。
6. Copilot 会监控 PR 上的持续集成过程。所有内容成功后，它会执行合并。
7. 确信你看到类似于“PR #14 was squash-merged successfully.”的 Copilot 消息。

> [!IMPORTANT]
> Agent Merge 不会绕过必需批准、分支保护、合并队列、仓库设置或缺失的权限。如果流程受阻，请阅读报告原因，并在仓库允许时手动完成已审查的合并。

## 总结和后续步骤

你已自动化开发过程中的多个环节，包括生成代码、测试和验证代码，以及现在的拉取请求流程。你：

- 了解了 Agent Merge 是什么，以及它如何自动化合并生命周期。
- 检查了完整的功能变更和验证证据。
- 创建了筛选 PR。
- 仅在审查后启用了 Agent Merge，并确认 PR 已合并。

接下来，你将[探索更多有用的 Copilot CLI 斜杠命令][next-lesson]，用于上下文、模型、共享和可选的 cloud delegation。

## 资源

- [使用 Copilot CLI 管理拉取请求][manage-prs]
- [Copilot CLI 命令参考][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
