---
title: "练习 2 - 使用 Copilot Agent Mode 添加新功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

应用中最简单的更新通常也需要修改多个文件并运行测试。开发人员通常要逐一找到所需文件、进行修改、运行测试、调试、找出遗漏的文件，再做另一轮更新……工作不断重复。

这正是 Copilot Agent Mode 发挥作用的地方。

Copilot Agent Mode 能在 IDE 中更自主地工作。它的行为类似开发人员：先探索现有项目结构，执行必要更新，运行测试等任务，并自动修复发现的错误。让我们探索如何使用 Agent Mode 为网站引入新功能。

> [!NOTE]
> 尽管名称相近，Agent Mode 和 cloud agent 面向两种不同体验。Agent Mode 在 IDE 中执行任务，反馈周期短且便于交互；cloud agent 则像团队成员一样异步工作，通过议题和拉取请求与你互动。

在本练习中，你将了解：

- Copilot Agent Mode 如何探索项目、识别相关文件并进行协调修改。
- GitHub Copilot Agent Mode 如何跨 UI 和数据层实现新功能。
- 如何在合并到代码库前审查 Copilot Agent Mode 生成的变更和测试。

## 场景

随着游戏数量增长，你希望允许用户按类别和发行商筛选。上一练习已经添加了发布者辅助函数，现在将通过 Copilot Agent Mode 完成剩余的数据层、UI 和测试工作。

## 运行 Tailspin Toys 网站

修改前，先浏览 Tailspin Toys 网站，了解其当前功能。

该网站是面向桌游开发者主题的众筹平台，可列出游戏并显示游戏详情。它是一个单一 Astro 应用，在构建时将页面渲染为静态 HTML。页面通过 Drizzle ORM 在 frontmatter 中直接查询本地 SQLite 数据库；不存在独立后端 API 或客户端 UI 框架。可复用的数据访问辅助函数位于 `src/lib/`，交互逻辑则使用标准 DOM API，通过小范围的 Astro `<script>`实现。

###启动网站

为简化运行过程，仓库提供了 `npm run dev`任务，可启动单一 Astro 开发服务器。按以下步骤在 GitHub Codespace 中运行：

1. 返回 codespace；上一练习后应已回到 `main`。
2. 按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）在 Codespace 内打开新终端。
3. 为筛选工作创建并切换到新分支：

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 运行以下命令启动网站：

   ```bash
   npm run dev
   ```

   Astro 开发服务器准备就绪后，应看到类似以下地址的横幅：

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> 如果出现对话框提示打开 `http://localhost:4321`，请选择 **x**关闭。

5. 按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux），并选择终端中的 Astro 服务器地址 `http://localhost:4321`，以打开网站。

> [!NOTE]
> 在 Codespace 中使用时，选择 Codespace 终端中的 localhost 链接会自动跳转到 `https://<your-codespace-name>-4321.app.github.dev/`；这是指向当前托管 Web 服务器的私有隧道。

### 浏览网站

网站运行后，可以浏览其功能。主要功能包括：

- **主页：**显示带标题、图片和描述的桌游列表。
- **游戏详情页：**选择游戏后，会进入详情页，查看标题、描述、发行商和类别等信息。

## 使用 Copilot 浏览待办事项

> [!TIP]
> **打开 Copilot Chat**
>
> 开始下面的练习前，请返回 codespace，打开 Copilot Chat 面板，并选择 **New Chat**开始全新对话。模式和模型选择因练习而异；重要步骤会另行说明。

网站初始实现已经可用，但我们希望通过新能力增强它。先浏览待办事项。通过模板设置项目时，议题待办事项会自动创建；请 Copilot 展示这些议题。

1. 在 Chat 视图的智能体下拉菜单中选择 **Agent**。**Agent**智能体会自主规划并跨文件实现变更、运行终端命令并调用工具。

   ![Chat 视图中智能体选择器的截图](../../../_images/shared-chat-mode-selector.png)

2. 从可用模型列表中选择 **Claude Sonnet 4.5**。

> [!CAUTION]
> 本研讨会作者并不表示偏好某个模型。构建研讨会时使用的是 Claude Sonnet 4.5，因此在说明中引用该模型。希望收到的代码建议相对一致，以确保良好体验。不过，由于 LLM具有概率性，建议可能与研讨会说明有所不同，这是正常现象。

> [!NOTE]
> 由于 LLM 的概率性，Copilot可能使用不同的 MCP 命令，但仍应能够完成任务。

3. 发送以下提示词，请 Copilot 查看议题待办事项：

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. 选择 **Continue**运行列出全部议题的命令。
5. 审查生成的议题列表。

注意 Copilot 根据最有助于用户的议题对任务进行了排序。

## 审查说明文件

让智能体生成代码前，应先审查用于向 Copilot 提供工作上下文的说明文件。你将使用[用户界面（UI）](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md)说明文件，其中包含如何为网站添加功能的上下文。

1. 在 codespace 中打开 `.github/instructions/ui.instructions.md`。
2. 注意其中关于如何添加功能的总体指导，包括：
   - 架构概述。
   - 组件设计、可测试性和无障碍性原则。
   - 针对各种文件类型的具体说明链接，包括：
     - Astro
     - Tailwind CSS
     - Drizzle

> [!TIP]
> 说明文件可以引用其他说明文件以及项目中的文件。路径相对于说明文件所在位置。这有助于复用内容、拆分复杂说明，并提供示例和模板。

## 实现筛选功能

要完成筛选功能，应用中至少需要三个独立更新：

- 在数据层（`src/lib/`）中添加或完善剩余筛选逻辑。
- 为筛选行为添加或更新测试。
- 更新游戏列表页以引入筛选 UI。

此外，在合并代码前，测试必须通过。Copilot Agent Mode 可以代你完成这些任务！

1. 可继续在当前 Copilot 对话中操作，也可选择 **New Chat**开始新对话。
2. 选择 **Add Context**、**Instructions**和 **ui**作为说明文件。

   ![选择 UI 说明文件的示例截图](../../../_images/ex3-select-instructions-file.png)

3. 确认 Chat 视图智能体下拉菜单中仍选择 **Agent**。

   ![Chat 视图中智能体选择器的截图](../../../_images/shared-chat-mode-selector.png)

4. 确认模型仍选择 **Claude Sonnet 4.5**。
5. 根据待办事项中的相关议题，请 Copilot 使用以下提示词实现功能：

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. 观察 Copilot 如何从探索项目开始，定位与功能相关的文件。应看到它找到数据层辅助函数、UI 和测试，然后开始修改文件并运行测试。

   ![Copilot 浏览项目文件的截图](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot 会执行探索项目、修改文件和运行测试等多个任务。所需时间取决于任务复杂度和代码库规模。此过程中，代码编辑器可能出现 **Keep**和 **Undo**按钮。工作完成后，每项变更都会提供 **Keep**或 **Undo**选项，无需在工作进行中逐项选择。

7. 根据 Copilot 提示，选择 **Continue**运行测试。

   ![Copilot Chat 窗格询问是否运行测试的对话框截图](../../../_images/ex3-agent-mode-run-tests.png)

8. 过程中可能出现暂停甚至测试失败。这是正常的！Copilot 会在代码生成和测试之间反复迭代，直至任务完成且未发现错误。

   ![使用 Copilot Agent Mode 的完整聊天会话截图](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 浏览生成的代码，查找潜在问题。

> [!CAUTION]
> 请记住，审查 Copilot 或其他 AI 工具生成的代码始终很重要。

10. 返回正在运行网站的浏览器，探索新功能！
11. 确认一切正常并审查代码后，在 Copilot Chat 窗口选择 **Keep**。

## 总结和后续步骤

恭喜！在本练习中，你了解了如何使用 GitHub Copilot Agent Mode 为 Tailspin Toys 网站添加新功能。你学到：

- GitHub Copilot Agent Mode 可以跨 UI 和数据层实现新功能。
- Copilot Agent Mode 可以探索项目、识别相关文件并进行协调修改。
- 应在合并前审查 Copilot Agent Mode 生成的变更和测试。

现在让我们[使用 Playwright MCP 服务器测试该功能][next-lesson]并为它打开拉取请求。

### 奖励探索练习——实现分页

随着游戏数量增长，需要启用分页。使用本练习所学技能，提示 Copilot 更新网站以实现分页。代码注意事项包括：

- 遵循现有最佳实践，包括使用已有说明文件。
- 考虑分页方式，以及是否允许用户选择页面大小或固定页面大小。
- 编写提示词时，应为 Copilot 提供实现所需的必要指导。
- 可能需要与 GitHub Copilot 反复迭代，提出修改并提供上下文；这就是使用 Copilot 时的常规流程！

## 资源

- [Copilot 的 Ask、Edit 和 Agent 模式：用途及使用时机][choose-mode]
- [VS Code 中的 Agent Mode][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
