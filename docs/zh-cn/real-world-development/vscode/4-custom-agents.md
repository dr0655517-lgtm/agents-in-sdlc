---
title: "练习 4 - 自定义智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## 什么是自定义智能体？

[GitHub Copilot 中的自定义智能体][custom-agents-concept]允许你创建专门的 AI 助手，以适应开发工作流中的特定任务或领域。通过在仓库的 `.github/agents` 文件夹中使用 Markdown 文件定义智能体，可以为 Copilot 提供聚焦的说明、最佳实践、编码模式和领域知识，引导它更有效地完成特定工作。团队可以将专业经验固化为可复用智能体，例如强制执行 [WCAG][wcag]合规性的无障碍智能体、遵循安全编码实践的安全智能体或保持一致测试模式的测试智能体。

自定义智能体通过项目 `.github/agents` 文件夹中的 Markdown 文件定义，也可以在 `~/.copilot/agents` 中全局定义。每个文件至少包含带 `name` 和 `description` 字段的 YAML frontmatter，其后是用于定义智能体行为、专业能力和说明的 Markdown 提示词。

### 自定义智能体与智能体技能的比较

自定义智能体和[智能体技能][agent-skills-concept]存在一定重叠。二者主要都使用 Markdown 文件定义，并告诉 AI 如何执行操作。最清晰的区分方式是：**自定义智能体是执行者**，而**技能是工具**。

自定义智能体拥有自己的上下文窗口，可编排技能（甚至其他智能体）完成工作。在本实验中，无障碍自定义智能体根据无障碍指南审查和更新网站；为此，它可能调用拉取请求工作流技能或运行并管理测试的技能。

> [!NOTE]
> 没有唯一“正确”的自定义智能体编写方式。与所有 AI 工作一样，应通过测试和迭代找到适合环境和场景的做法。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## 场景

Tailspin Toys 致力于确保所有用户（无论视觉能力或偏好如何）都能访问其众筹平台。最近的用户反馈表明，部分用户认为当前深色主题难以阅读，因为文本与背景之间的对比度不足。为解决这一无障碍问题，设计团队要求实现可由用户开关的高对比度模式。

由于无障碍性至关重要，你希望尽快实现该功能。接下来将使用自定义智能体生成相应功能。

在本练习中，你将：

- 审查现有的无障碍自定义智能体。
- 在 Copilot Chat 中使用无障碍智能体实现高对比度模式。

## 审查无障碍自定义智能体

仓库中已经为你创建了一个无障碍自定义智能体。让我们审查其内容，了解它将如何引导 Copilot。

返回 codespace，打开终端并为无障碍工作从 `main` 创建新分支（练习 3 的筛选 PR 应保持独立）：

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. 打开 `.github/agents/accessibility.md`。
2. 注意其中包含 `name` 和 `description` 字段的 YAML frontmatter。

> [!CAUTION]
> 自定义智能体要求 frontmatter 中包含 `name` 和 `description`。

3. 浏览以下部分：
   - 生成无障碍网站代码时的核心职责。
   - 无障碍最佳实践。
   - HTML、CSS 和 JavaScript 代码示例。
   - 常见陷阱和错误列表。

## 在 Copilot Chat 中使用自定义智能体

VS Code 会把 `.github/agents` 中定义的每个自定义智能体显示在 Copilot Chat 视图底部的智能体下拉菜单中。选择自定义智能体后，可让聊天会话使用该智能体的说明和工具。

> [!TIP]
> **打开 Copilot Chat**
>
> 开始下面的练习前，请返回 codespace，打开 Copilot Chat 面板，并选择 **New Chat**开始全新对话。模式和模型选择因练习而异；重要步骤会另行说明。

1. 如果尚未选择，请在 Chat 视图的智能体下拉菜单中选择 **Agent**。

   ![Chat 视图中智能体选择器的截图](../../../_images/shared-chat-mode-selector.png)

2. 选择聊天视图底部的智能体下拉菜单（其中显示当前智能体；默认情况下是 **default**）。
3. 从可用智能体列表中选择 **Accessibility agent**。
4. 向无障碍智能体发送以下提示词：

    ```plaintext
    Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
    ```

5. Copilot Chat 会开始工作：探索代码库、提议变更并应用到项目文件。每次编辑都会在聊天中以内联方式显示，并附带文件路径和差异。
6. 编辑落地时，**Files changed**指示器会更新，以便查看智能体在本次会话中修改的工作集。

> [!NOTE]
> 此过程可能需要几分钟。Copilot 会对仓库做出实际变更，例如编辑现有 Astro 组件、CSS 和相关测试。

下一练习会审查并引导进行中的工作。

## 总结和后续步骤

本课探索了 GitHub Copilot 中的[自定义智能体][custom-agents]：它们是针对特定任务和领域定制的专门 AI 助手。通过自定义智能体，你可以把团队专业知识和标准固化为可复用智能体，引导 Copilot 更有效地完成特定工作。

你了解了：

- 自定义智能体如何定义。
- 在 Copilot Chat 代理模式中使用自定义智能体。

接下来，你将[监控并引导智能体的工作][next-lesson]——随着变更发生进行审查，并在同一会话中添加浅色模式切换。

## 资源

- [关于自定义智能体][custom-agents]
- [在 IDE 中创建自定义智能体][creating-custom-agents-ide]
- [VS Code 中的自定义智能体][custom-agents-vscode]
- [自定义智能体配置][custom-agents-config]
- [awesome-copilot 中的自定义智能体][awesome-copilot-agents]

---

| [← 上一课：使用 Playwright MCP 服务器测试功能][previous-lesson] | [下一课：监控和管理智能体 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
