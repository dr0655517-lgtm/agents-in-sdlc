---
slug: zh-cn/real-world-development/cli
title: "GitHub Copilot CLI"
description: "在学习 Copilot CLI 模式、自定义配置、MCP 工具和拉取请求自动化的同时，构建、验证并交付两个 Tailspin Toys 变更。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

**[GitHub Copilot CLI][about-copilot-cli]**把 GitHub Copilot 作为智能体编码助手带入终端。它可以探索代码库、生成代码、运行命令并连接外部工具——全部在命令行中完成，因此你无需切换到图形编辑器即可保持工作流畅。

研讨会遵循一个连续的 Tailspin Toys 工作流：

1. 在 GitHub Codespaces 中准备项目、安装 Copilot CLI，并熟悉环境。
2. 进行聚焦的星级评分变更，在浏览器中审查，并手动合并第一个拉取请求（PR）。
3. 从筛选议题出发，在计划模式中确定方案，在 Autopilot 模式中构建，然后在交互模式中审查。
4. 更新仓库说明并将其应用到筛选工作。
5. 自定义已有的 `quality-checks` 技能，并用它运行项目检查。
6. 添加 Playwright 模型上下文协议（MCP）服务器，并用它在浏览器中探索筛选功能。
7. 创建质量保证（QA）自定义智能体，并用它审查需求、覆盖率和验证证据。
8. 审查完整筛选变更，并在筛选 PR 中使用 Agent Merge。
9. 浏览用于上下文、模型、共享及可选 cloud delegation 的实用斜杠命令。

为了保持研讨会聚焦，你将创建两个 PR：星级评分，以及包含说明更新、技能更新、QA 配置和测试的筛选功能。筛选和质量工作流共享一个对话和分支，以便你在探索各项工具时持续构建已有工作。

## 课程

| 课程 | 主题 | 说明 |
| ------ | ----- | ----------- |
| [0. 前置条件][ex0] | 设置 | 创建仓库和 Codespace |
| [1. 安装 Copilot CLI][ex1] | 安装 | 安装并验证 Copilot CLI，然后熟悉环境 |
| [2. 添加星级评分：快速取得进展][ex2] | 首次变更 | 显示已有评分和 null 回退，并合并第一个 PR |
| [3. 智能体模式：计划和 Autopilot][ex3] | 智能体模式 | 根据议题规划功能、使用 Autopilot 构建，并在交互模式中审查 |
| [4. 使用自定义说明引导 Copilot][ex4] | 上下文 | 浏览并更新说明，然后将其应用到筛选功能 |
| [5. 自定义并使用 quality-checks 技能][ex5] | 可重复检查 | 浏览现有技能、修改报告格式并运行它 |
| [6. 使用 Playwright MCP 验证功能][ex6] | 浏览器观察 | 在 CLI 中配置 MCP 并检查筛选行为 |
| [7. 创建并使用 QA 智能体][ex7] | 需求和覆盖率 | 创建并选择专家配置，然后收集最终验证证据 |
| [8. 创建并合并功能 PR][ex8] | 审查和合并 | 审查完整变更、创建 PR，并使用 Agent Merge |
| [9. GitHub Copilot CLI 中的斜杠命令][ex9] | CLI 功能 | 浏览上下文、模型、共享以及委派给 cloud agent 的可选方式 |
| [10. 总结和后续步骤][ex10] | 总结 | 回顾工作流、可复用自定义配置及更多资源 |
| [可选：集成 Foundry][foundry] | 托管智能体 | 准备模型、部署目录基础智能体，并将其连接到网站 |

## 前置条件

参加本研讨会前，请确保具备：

- [ ] 一个拥有有效 **Copilot Student、Pro、Pro+、Business 或 Enterprise** 计划的 GitHub 账户
- [ ] 创建仓库和 Codespace 的权限
- [ ] 对终端或命令行操作有基本了解

> [!TIP]
> 没有付费计划？通过验证的学生可通过 [GitHub Education][student-plan]免费使用 GitHub Copilot。**Copilot Student** 计划包含本研讨会使用的智能体、MCP、代码审查和 Copilot CLI 功能。

> [!NOTE]
> 如果使用 Copilot Business 或 Copilot Enterprise，请确认管理员已启用 Copilot CLI。

## 开始

**[从前置条件开始 →][ex0]**

[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[student-plan]: https://github.com/education/students
[ex0]: 0-prerequisites/
[ex1]: 1-install-copilot-cli/
[ex2]: 2-add-star-rating/
[ex3]: 3-agent-modes/
[ex4]: 4-custom-instructions/
[ex5]: 5-agent-skills/
[ex6]: 6-mcp-playwright/
[ex7]: 7-qa-agent/
[ex8]: 8-create-pull-request/
[ex9]: 9-cli-power-tools/
[ex10]: 10-review/
[foundry]: 8-foundry-agent/
