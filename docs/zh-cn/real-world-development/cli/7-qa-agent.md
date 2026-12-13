---
title: "练习 7 - 创建并使用 QA 智能体"
description: "创建一个 QA 自定义智能体，将议题需求、quality-checks 技能和 Playwright MCP 结合起来。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

你已经使用 `quality-checks` 技能运行自动化检查，也使用 Playwright MCP 在浏览器中观察筛选体验。现在，你将把这些能力整合到一个具有明确定义的 QA 流程的自定义智能体中。

在本课中，你将：

- 探索自定义智能体如何使用说明、技能和 MCP 工具。
- 创建并检查可复用的质量保证配置。
- 选择 QA 智能体，并根据筛选议题审查其发现。

## 场景

在打开拉取请求（PR）之前，Tailspin Toys 希望对需求、代码质量、自动化检查、测试覆盖率和浏览器行为进行一致审查。自定义智能体可以协调这一 QA 流程，并提供可复用的报告。

## 什么是自定义智能体？

自定义智能体是 Copilot 的专门化版本，以 Markdown 配置文件定义。配置文件描述智能体的用途、说明和可用工具。在本研讨会中，你将在 `.github/agents/qa.agent.md` 中定义 QA 角色，并在 Copilot CLI 中选择它。

你使用过的各项自定义配置承担着不同职责。仓库说明描述团队标准；`quality-checks` 技能封装可重复执行的检查；Playwright MCP 提供浏览器工具；QA 配置告诉 Copilot 如何使用这些能力评估需求并报告发现。它不会取代这些能力，也不需要另一个对话。

## 创建 QA 配置

在打开功能 PR 前，你需要请 Copilot 创建可复用的 QA 配置。该配置将定义 QA 执行的检查及其必须遵守的边界。

1. 返回 Codespace，并确认筛选对话处于交互模式。
2. 请默认智能体创建新的自定义智能体：

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## 检查配置

在使用新智能体之前，请审查其配置，确认 Copilot 已捕获预期的 QA 工作流和边界。这样可以防止不完整或过于宽泛的智能体在你只想验证功能时修改该功能。

1. 输入 `/diff`并打开 `.github/agents/qa.agent.md`。
2. 阅读 frontmatter。`description` 是必需的；`name` 是可选的，但添加它可以赋予智能体清晰的显示名称。
3. 阅读配置说明，并确认 QA 从需求出发、遵循仓库说明、运行 `quality-checks` 技能并使用 Playwright MCP。
4. 确认 QA 会报告支持性证据、在修改实现代码前询问，并且不会提交变更或打开拉取请求。
5. 如果生成的配置遗漏了上述任何职责或边界，请在继续前请默认智能体修订。

## 针对议题运行 QA

对话开始时，Copilot CLI 会加载项目智能体。创建配置后恢复同一个筛选对话，再选择 QA，以便它能够使用议题和已在上下文中的规划决策。

1. 使用以下提示词启用该智能体：

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> 由于你刚刚创建了该智能体，它可能不会立即出现在可用智能体列表中。实际上它已经存在，以上命令会激活它。

2. 使用以下提示词，请 QA 智能体审查该功能：

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. QA 智能体开始工作！
4. 完成后，阅读它提供的报告！

## 总结和后续步骤

你已向工作流添加了可复用的专家角色，并审查了它的工作。在本课中，你：

- 探索了自定义智能体如何使用说明、技能和 MCP 工具。
- 创建并检查了可复用的质量保证配置。
- 选择了 QA 智能体，并根据筛选议题审查了其发现。

现在，实现、技能更新、QA 配置、测试和验证报告都已准备好供审查。接下来，你将[将它们整合到功能 PR 中，并使用 Agent Merge][next-lesson]。

## 资源

- [为 Copilot CLI 创建自定义智能体][create-agents]
- [自定义智能体配置][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
