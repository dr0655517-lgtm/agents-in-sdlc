---
title: "练习 3 - 使用 Playwright MCP 服务器测试功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：Agent Mode][previous-lesson] · [下一课：自定义智能体 →][next-lesson]

你刚刚使用 Agent Mode 构建了筛选功能。在打开拉取请求前，应确认它在浏览器中确实可用。无需亲自逐步操作应用，只需连接 **Playwright MCP 服务器**，让 Copilot 驱动真实浏览器为你测试功能，然后发布分支并打开 PR。

在本练习中，你将：

- 了解模型上下文协议（MCP）的含义，以及 MCP 服务器如何为 Copilot 添加新工具；
- 将 Playwright MCP 服务器添加到工作区；
- 请 Copilot 使用该服务器在浏览器中手动测试筛选功能；
- 发布分支并为筛选工作打开拉取请求。

## 什么是模型上下文协议（MCP）？

当 Agent Mode 能突破编辑器范围时，它的能力会大幅增强。模型上下文协议（MCP）正是 Copilot 实现这一目标的方式；它为智能体与外部工具和服务通信提供了标准方法。

![Agent Mode 内部工作原理及其与上下文、LLM、MCP服务器和VS Code扩展工具交互方式的示意图](../../../_images/ex1-mcp-diagram.png)

[模型上下文协议（MCP）](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/)为 AI 智能体提供了与外部工具和服务通信的方式。借助 MCP，AI 智能体可以实时与外部工具和服务通信，从而通过资源访问最新信息，并使用工具代你执行操作。

这些工具和资源通过 MCP 服务器访问；MCP 服务器充当 AI 智能体与外部工具和服务之间的桥梁。MCP 服务器负责管理 AI 智能体与外部工具（如现有 API 或 NPM 包等本地工具）之间的通信。每个 MCP 服务器代表一组可供 AI 智能体访问的工具和资源。

以下是几种常用的现有 MCP 服务器：

- **[GitHub MCP 服务器](https://github.com/github/github-mcp-server)**：提供一组管理 GitHub 仓库的 API。AI 智能体可借此创建仓库、更新仓库，以及管理议题和拉取请求。
- **[Playwright MCP 服务器](https://github.com/microsoft/playwright-mcp)**：使用 Playwright 提供浏览器自动化能力，可让 AI 智能体导航网页、填写表单和选择按钮等。

还有许多其他 MCP 服务器可提供对不同工具和资源的访问。GitHub 提供 [MCP 注册表](https://github.com/mcp)以提高可发现性并促进生态贡献。

> [!CAUTION]
> 从安全角度看，应像对待项目中的其他依赖项一样谨慎对待 MCP 服务器。使用前请仔细审查源代码、核实发布者，并考虑安全影响。只使用可信的 MCP 服务器，并谨慎授予敏感资源或操作的访问权限。

## 审查 MCP 配置

`.vscode/mcp.json`文件配置此 VS Code 工作区可用的 MCP 服务器。

1. 在 codespace 中打开 `.vscode/mcp.json`。
2. 应看到已为你配置的 `github`服务器：

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        }
      }
    }
    ```

此 `github`条目随项目模板提供，这也是上一练习中 Copilot 能读取议题待办事项的原因。它使用[远程 GitHub MCP 服务器][remote-github-mcp-server]，无需本地安装；VS Code通过 HTTP连接，并在 Copilot 首次使用工具时要求你进行 GitHub身份验证。

## 添加 Playwright MCP 服务器

现在添加第二个服务器。[Playwright MCP 服务器][playwright-mcp-server]为 Copilot 提供可控制的浏览器，这正是测试功能所需。

1. 在 `.vscode/mcp.json`中，将 `playwright`条目与 `github`并列，以使文件如下：

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        },
        "playwright": {
          "command": "npx",
          "args": ["@playwright/mcp@latest", "--headless"]
        }
      }
    }
    ```

2. 保存文件。

与远程 `github`服务器不同，`playwright`是**本地**服务器：VS Code会在你的机器上运行 `npx @playwright/mcp@latest`来启动它。`--headless`标志让 Playwright 在无可见窗口的情况下运行浏览器，这在没有桌面的 codespace 中是必需的。

> [!NOTE]
> Tailspin Toys 项目已使用 Playwright进行端到端测试，因此 Playwright所需的浏览器通常已安装。如果 Copilot 之后报告浏览器缺失，请让它运行 `npx playwright install chromium`后重试。

## 启动并信任服务器

VS Code会按需启动 MCP服务器：Copilot 第一次需要某个服务器的工具时，VS Code会启动它并要求你确认是否信任。

1. 在 `.vscode/mcp.json`中，`playwright`条目上方会显示 **Start**操作。选择它立即启动服务器并确认配置正确。
2. 如果 VS Code要求确认是否信任服务器，请审查配置并选择信任，以便服务器启动。

手动启动是可选的；如果跳过此步骤，VS Code会在下一步骤 Copilot 第一次需要工具时启动服务器，并提示你信任它。

## 测试筛选功能

[Playwright MCP 服务器][playwright-mcp-server]为 Copilot 提供可驱动的真实浏览器。智能体无需你亲自点击应用即可打开页面、导航、应用筛选，并将结果反馈给你，然后总结所见。这是在不离开对话的情况下确认功能按预期运行的最快方式。

底层上，Playwright MCP服务器依据页面的[无障碍树][playwright-mcp-server]而不是截图工作。智能体会像辅助技术一样，根据结构化、已标注的元素（按钮、链接、列表项）进行推理，因此快速功能检查也兼具轻量无障碍检查的作用。

服务器已连接且应用正在运行后，请 Copilot 运行你刚构建的筛选功能：

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot会通过 Playwright MCP服务器启动浏览器、逐步执行，并反馈发现的结果。请将摘要与议题中的验收标准进行比较；如果发现异常，请提出后续问题或让它修复代码，再打开拉取请求。

> [!NOTE]
> 此测试要求应用运行在 `http://localhost:4321`。如果已停止开发服务器，请先重新启动，再发送提示词。Copilot 第一次使用 Playwright MCP服务器时可能需要下载浏览器；如果报告浏览器缺失，请让它运行 `npx playwright install chromium`后重试。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## 发布分支并创建拉取请求

确认功能正常后，就可以打开拉取请求（PR），让团队审查。首先发布 `filtering-vscode`分支。

1. 在 codespace 中打开 **Source Control**面板，并审查 Copilot 所做变更。
2. 选择 **+**图标暂存变更。
3. 使用 **Sparkle**按钮生成提交消息。

   ![显示所做变更的 Source Control 面板截图](../../../_images/ex3-source-control-changes.png)

4. 选择 **Publish**将分支推送到仓库。

## 创建拉取请求

创建拉取请求的方法有很多，包括使用 github.com 或 GitHub 命令行界面（CLI）。既然已经使用 GitHub Copilot，就让它代你创建 PR！它可以找到相关议题，并创建与之关联的 PR。

1. 打开 Copilot Chat 面板并选择 **New Chat**开始新会话。
2. 在智能体下拉菜单中确保已选择 **Agent**，以便 Copilot 使用 GitHub 工具。
3. 请 Copilot 创建 PR：

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. 根据提示选择 **Continue**，允许 Copilot 执行收集信息和操作所需的任务。第一次使用 GitHub工具时，可能要求进行 GitHub身份验证；按照提示允许即可。
5. 注意 Copilot 如何搜索议题、找到正确议题并创建 PR。
6. 选择 Copilot生成的链接审查拉取请求，但请**暂不合并**。

## 总结和后续步骤

恭喜！在本练习中，你：

- 了解了模型上下文协议（MCP）的含义，以及 MCP 服务器如何为 Copilot 添加新工具；
- 将 Playwright MCP服务器添加到工作区；
- 使用它在浏览器中手动测试筛选功能，再交付；
- 发布分支并为筛选工作打开了拉取请求。

你使用 MCP服务器*测试*了功能；但 MCP只是扩展 Copilot 的一种方式。接下来，让我们[创建自定义智能体][next-lesson]，简化无障碍审查等聚焦任务。

## 资源

- [MCP 是什么，为什么所有人都在讨论它？][mcp-blog-post]
- [Microsoft Playwright MCP 服务器][playwright-mcp-server]
- [GitHub MCP 服务器][github-mcp-server]
- [GitHub MCP 注册表][mcp-registry]
- [VS Code 中的 MCP 服务器][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
