---
title: "练习 10 - 总结和后续步骤"
description: "回顾 Copilot CLI 工作流、两个拉取请求、可复用的自定义配置以及更多资源。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

你在一个连续的 Tailspin Toys 工作流中使用了 GitHub Copilot CLI。你：

- 准备了 Codespace，安装了 Copilot CLI，浏览了项目，并找到了预置的筛选议题。
- 添加了星级评分，在转发的浏览器中审查结果，并手动合并了你的第一个拉取请求（PR）。
- 从筛选议题出发，在计划模式中确定方案，在 Autopilot 模式中构建功能，并在交互模式中审查结果。
- 使用自定义说明引导智能体，然后自定义已有的 `quality-checks` 技能，并用它运行单元测试、lint 和类型检查。
- 添加了 Playwright 模型上下文协议（MCP）服务器，并用它在真实浏览器中探索筛选功能。
- 创建并选择了质量保证（QA）自定义智能体，用于评估需求、覆盖率、技能结果和浏览器证据。
- 审查了完整的筛选变更，并为筛选 PR 授权 Agent Merge。
- 浏览了用于管理上下文、模型、共享及可选 cloud delegation 的斜杠命令。

## 已完成的成果

本研讨会包含两个 PR 里程碑，每个里程碑都位于从已更新的 `main` 分支创建的独立分支上：

1. **星级评分：** 在游戏卡片上显示已有的 `starRating` 和明确的“未评分”状态。
2. **筛选和质量工作流：** 实现筛选功能，更新说明并将其应用于该功能，自定义 `quality-checks` 报告，创建 QA 配置，并包含相关测试。

从规划筛选功能到创建 PR，你始终使用同一会话和分支。为了简化研讨会，我们将这些工作合并到一个 PR 中。

## 不同类型的验证

你通过多种方式检查代码：自动化测试、亲自浏览和检查，以及 Copilot 通过 MCP 在浏览器中的探索。`quality-checks` 技能运行了单元测试、lint 和类型检查，并按照你的新格式报告结果。QA 将这些结果与需求审查和测试覆盖率一起汇总后再提交 PR。

新增的测试应填补真实的覆盖缺口；不需要新增测试的 QA 运行也可能是正确的。授权合并前，请审查代码和证据，并在变更后刷新受影响的证据。

## 最佳实践

你提供给 Copilot 的上下文和工具会影响其工作。在本研讨会中，你更新了说明、自定义了技能、创建了 QA 配置，并配置了 MCP 服务器。请在会话之间复用这些自定义配置，并根据团队需求调整。说明用于设定标准，技能用于描述可重复执行的任务，自定义智能体用于定义专家角色，MCP 服务器用于连接外部工具。请审查实际变更和工具结果，而不只看智能体的摘要。

让**模式和模型**与任务相匹配。使用 **Plan** 在构建前思考方案，使用 **Interactive** 持续参与聚焦的变更，使用 **Autopilot** 处理范围明确的任务。日常编辑选择速度更快的模型，复杂工作选择能力更强的模型。

上下文的重要性不亚于基础设施。清楚地说明要构建的内容、原因以及实现方式，会显著改变输出质量。

## 更多探索方向

你已经掌握了核心工作流。下面是另外几个值得了解的 CLI 功能：

- `/review`：请代码审查智能体分析变更。
- `/rubber-duck`：讨论问题并获得另一种视角。
- `/fleet`：并行编排独立子任务。
- `/worktree`：为独立任务创建隔离环境。
- `/delegate`：将任务委派给 Copilot cloud agent。

## 后续步骤

提升任何工具使用能力的最佳方式就是持续使用！可以将它用于生产代码、业余项目，以及你多年想构建却一直没有动手的小应用。与团队分享你的经验，也向他们学习。和以往一样，继续探索文档。

如果想从终端扩展 Tailspin Toys，请继续学习可选的 [Foundry Backer Concierge 系列课程][foundry]。如需比较其他环境，请探索 [VS Code 研讨会][vscode]、[GitHub Copilot app 研讨会][app]或 [Copilot cloud agent 研讨会][cloud]。

## 资源

- [关于 GitHub Copilot CLI][about-cli]
- [Copilot CLI 命令参考][cli-reference]
- [自定义 Copilot CLI][customize-cli]
- [使用 Copilot CLI 管理拉取请求][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
