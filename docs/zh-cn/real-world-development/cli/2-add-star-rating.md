---
title: "练习 2 - 添加星级评分：快速取得进展"
description: "使用 Copilot CLI 对游戏卡片做一个小改动，在转发的浏览器中审查该改动，并将它合并为第一个拉取请求。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

现在你已经安装了 Copilot CLI 并尝试过一次对话，是时候对项目做出第一个修改了。保持改动规模很小：游戏数据中已有星级评分，但主页上的游戏卡片尚未显示它。你会请智能体把评分呈现出来，审查改动，并将它合并为第一个拉取请求。

在本课中，你将：

- 在功能分支上发起一次聚焦的 Copilot 对话。
- 请智能体对项目做一个小改动。
- 使用 `/diff` 审查改动。
- 运行应用，在转发的浏览器中确认改动。
- 打开并合并第一个拉取请求。

## 场景

Tailspin Toys 中的每款游戏都可以拥有星级评分，该评分已显示在游戏详情页上。不过，主页上的游戏卡片目前只显示标题、类别、发行商和描述。作为热身，你将请智能体在每张卡片上显示现有评分——这是一个微小且独立的改动，非常适合你的第一次会话。

## 对话的组成

**对话**是你在 Copilot CLI 中处理任务的方式。与 Copilot app 不同，普通 CLI 对话使用终端中当前检出的仓库和 Git 分支，而不会创建专用工作树。保存的对话让你能够稍后继续讨论，文件和分支仍是磁盘上的普通 Git 状态。

在对话中，你会看到三类内容：你的提示词和智能体的响应、智能体探索和编辑文件时的工具活动，以及可以使用 `/diff` 检查的变更。

## 发起对话并请求修改

让我们开始一次新对话，着手实现该功能。

1. 返回 Codespace。
2. 如果终端尚未打开，请按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）。
3. 如果尚未启动 Copilot，请运行以下命令：

   ```bash
   copilot --yolo
   ```

4. 使用斜杠命令 `/new` 启动新会话，并按 <kbd>Enter</kbd>。
5. 使用以下提示词请求修改：

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

Copilot 会探索项目、定位用于显示游戏详情的文件，并创建所需代码。你现在已经使用 Copilot CLI 添加了一个新功能！

## 审查差异

即使是很小的改动，合并前也应审查所有由 AI 生成的变更。让我们就在 Copilot CLI 中检查这些变更。

1. 输入 `/diff` 并检查每个已修改文件。
2. 确认评分存在时，游戏卡片会显示数字评分；`starRating` 为 `null` 时则显示 `No rating yet`。
3. 确认测试覆盖了这两种状态。
4. 查看 Copilot 运行的检查结果，并请它修复任何失败项。
5. 审查完毕后，按 <kbd>Esc</kbd>退出差异界面。

> [!NOTE]
> 与所有生成式 AI 工具一样，Copilot 具有概率性而非确定性，因此你的具体代码可能有所不同。应审查行为，而不是期望得到完全相同的实现。

## 检查变更

当然，我们不能只读取代码就假定它能正常工作。让我们请 Copilot 启动网站，以便在 Codespaces 转发的浏览器中检查更新后的用户界面（UI）。

1. 请 Copilot 启动应用：

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. 当 Codespaces 报告端口 `4321` 可用时，选择 **在浏览器中打开**。
3. 确认游戏卡片会显示满分为 5 的评分。
4. 返回 Copilot，并请它停止已启动的服务器：

   ```plaintext
   Stop the development server you started.
   ```

## 打开并合并第一个拉取请求

你已经创建了该功能！现在是时候创建拉取请求（PR），将新代码合并到项目中了。

1. 请默认智能体提交变更：

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. 输入 `/pr create`。Copilot CLI 创建 PR 时会推送现有提交，并显示 PR URL。
3. 按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux）并选择 Copilot CLI 显示的 URL，以打开 PR。
4. 审查已修改文件和检查。
5. 准备就绪后，选择 **合并拉取请求**，然后确认合并。
6. 返回 Codespace，并使用 `/exit`退出 Copilot CLI。
7. 更新本地 `main`：

   ```bash
   git checkout main
   git pull
   ```

## 总结和后续步骤

恭喜！你已使用 GitHub Copilot CLI 完成了第一次变更！具体来说，你：

- 在功能分支上发起了聚焦的 Copilot 对话。
- 指示智能体对游戏卡片做了一个小改动。
- 使用 `/diff`审查了变更。
- 运行应用，在转发的浏览器中确认星级评分。
- 打开并合并了第一个拉取请求。

接下来，你将[从筛选议题出发，并使用计划和 Autopilot 模式][next-lesson]构建更大的功能。

## 资源

- [关于 GitHub Copilot CLI][about-copilot-cli]
- [Copilot CLI 命令参考][cli-reference]

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
