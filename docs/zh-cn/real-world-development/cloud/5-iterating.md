---
title: "练习 5：迭代 GitHub Copilot 的工作"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

## 审查工作

在本实验中，你一直与 GitHub Copilot 协作处理多个聚焦于改进用户体验和增加功能的任务。你请 Copilot 为代码添加文档，为设计团队构建相关游戏功能，并实现包括高对比度和浅色模式切换在内的无障碍功能。现在来查看代码变更，并在必要时向 Copilot 提供反馈以改进其成果。

### 场景

正如前面多次强调的，加入生成式 AI 不会改变软件设计和 DevOps 的基本原则。我们始终应审查生成的代码，并遵循常规 DevOps 流程。因此，在让团队其余成员审查之前，先来审查 GitHub Copilot 为文档、相关游戏功能和无障碍功能提出的建议。

## 安全与 GitHub Copilot cloud agent

由于 Copilot cloud agent 异步且无监督地执行任务，因此采用了若干安全限制，以确保一切安全：

- Copilot 对仓库只有读取权限，只能向用于存放代码的分支写入。
- Cloud agent 在 GitHub Actions 中运行，并创建单独的临时环境。
- 所有 GitHub Actions 工作流在运行前都需要人工批准。
- [默认限制对外部资源的访问](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)，包括 MCP 服务器。

## 审查生成的文档

先浏览 GitHub Copilot cloud agent 生成的第一个拉取请求（PR）：为代码添加文档。可使用 GitHub.com 上的标准 PR 界面完成。

> [!NOTE]
> 浏览 PR 时可能看到警告，提示 GitHub Copilot 被防火墙阻止。这是**预期行为**，因为 Copilot 默认对外部资源（包括外部 MCP 服务器）的访问是受限的。如有需要，可以[为 Copilot cloud agent 自定义或禁用防火墙][agent-firewall]。

1. 返回 github.com 上的仓库。
2. 选择 **Pull Requests**打开 PR 列表。
3. 打开标题类似于 **Add missing documentation**或更加具体的 PR。

> [!NOTE]
> 如果 Copilot仍在处理任务，PR 会包含 **[WIP]**标记。如果如此，请等待 Copilot 完成；可能需要几分钟，你也可以休息或回顾已学到的内容。

4. PR 准备就绪后，选择 **Files changed**选项卡并审查变更。

    ![Files changed 选项卡](../../../_images/shared-pr-files-changed.png)

5. 浏览新更新的代码，其中包括新创建的 TSDoc 文档注释和其他文档。具体变更会有所不同。

    浏览变更时，请关注 TSDoc 文档注释、TypeScript 约定和注释头。这些内容来自练习 2 开始时审查的自定义说明文件。

6. 确认更新符合预期后，返回 **Conversation**选项卡并向下滚动。
7. 你应看到一些工作流正在等待批准的指示。
8. 如果工作流在等待批准，选择 **Approve and run workflows**。

   ![批准并运行工作流](../../../_images/shared-approve-workflows.png)
9. 应看到工作流在 PR 的检查部分排队。若一切正常，单一 Astro 应用的项目检查应通过。这可能需要几分钟。

## 向 GitHub Copilot 请求变更

在 PR 上与 Copilot 协作并不是单向过程。你也可以像标记团队其他成员一样，在 PR 中或代码行内评论中标记 Copilot。Copilot 会读取评论并触发新的会话处理请求。由于结果具有非确定性，本研讨会不会给出固定措辞；可请求例如：

- 在每个代码文件顶部添加注释头，简要说明文件用途。
- 在 TypeScript 和 Astro 文件中添加 TSDoc 文档注释。
- 创建 README，描述 Astro 应用结构。

1. 在评论中请求修改生成的文档，并像标记普通用户一样标记 **@copilot**；可使用上述想法之一，也可提出其他文档改进建议。
2. 选择 **View Session**查看 Copilot 执行工作。注意 Copilot 如何启动新会话进行更新。
3. 可选择 **Back to pull request**返回 PR。

    ![返回拉取请求](../../../_images/ex7-back-to-pr.png)

4. Copilot 完成变更后，PR 中应出现新的提交。
5. 选择 **Files changed**选项卡审查变更。

可以继续迭代，直到满意为止。满意后，将 PR 从草稿状态转换为就绪状态，并合入 main 分支。

![将 PR 转为就绪状态](../../../_images/ex7-ready-for-review.png)

## 审查相关游戏功能

现在回到 Copilot 为解决“在游戏详情页显示相关游戏”议题生成的 PR。

1. 在 GitHub.com 上返回仓库。
2. 选择 **Pull Requests**选项卡。
3. 选择标题类似于 **Show related games on the game details page**或更加具体的 PR。
4. 选择 **Files changed**选项卡审查它生成的代码。
5. 确认更新符合预期后，返回 **Conversation**选项卡并向下滚动。
6. 你应看到一些工作流正在等待批准的指示。
7. 如果工作流在等待批准，选择 **Approve and run workflows**。

   ![批准并运行工作流](../../../_images/shared-approve-workflows.png)
8. 应看到工作流在 PR 的检查部分排队。若一切正常，单一 Astro 应用的项目检查应通过。这可能需要几分钟。
9. **可选：**可以切换到 Codespace 中的该分支，手动测试相关游戏功能。打开 Codespace 和终端，并运行以下命令（将 `<branch-name>`替换为 Copilot 创建的分支名，例如 **copilot/fix-8**）：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot 已构建相关游戏功能！与之前一样，可以与 Copilot cloud agent 迭代请求更新。例如，你可能希望调整显示的相关游戏数量，或确保添加注释头和 TSDoc 文档注释（请记住，这项任务是在更新自定义说明**之前**分配的！）。仍可在 **Conversation**选项卡中添加评论提出这些请求，Copilot 会读取评论并启动新会话。

## 审查无障碍功能

最后，审查使用无障碍自定义智能体实现的无障碍功能。该 PR 应同时包含练习 3 中分配的高对比度模式，以及练习 4 在 Mission control 中请求的浅色模式。

1. 在 GitHub.com 上返回仓库。
2. 选择 **Pull Requests**选项卡。
3. 选择标题类似于 **Add high contrast mode to website**或更加具体的 PR。

> [!NOTE]
> 如果 Copilot仍在处理任务，PR 会包含 **[WIP]**标记。如果如此，请等待 Copilot 完成；这可能需要几分钟。

4. 选择 **Files changed**选项卡审查生成的代码。
5. 审查实现时，特别关注：
   - 用于切换模式的切换 UI 组件。
   - 使用本地存储持久化用户偏好。
   - 高对比度和浅色模式的 CSS 或样式变更。
   - 无障碍属性（ARIA 标签、键盘导航等）。
   - 管理模式切换的 JavaScript/TypeScript 代码。

6. 确认更新符合预期后，返回 **Conversation**选项卡并向下滚动。
7. 你应看到一些工作流正在等待批准的指示。
8. 如果工作流在等待批准，选择 **Approve and run workflows**。

   ![批准并运行工作流](../../../_images/shared-approve-workflows.png)
9. 应看到工作流在 PR 的检查部分排队。若一切正常，单一 Astro 应用的项目检查应通过。这可能需要几分钟。
10. **可选：**可以切换到 Codespace 中的该分支，手动测试无障碍功能。打开 Codespace 和终端，并运行以下命令（将 `<branch-name>`替换为 Copilot 创建的分支名）：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    然后启动应用，并在浏览器中测试高对比度和浅色模式切换，确保功能符合预期，并在页面重新加载后仍保留设置。

注意自定义无障碍智能体如何引导 Copilot 按照无障碍最佳实践实现这些功能。如果发现任何无障碍问题或改进机会，可以像之前的 PR 一样，在评论中标记 **@copilot**请求更新。

## 可选练习——持续委派

当你能够将真实的待办事项交给 cloud agent 并将注意力转向其他工作时，cloud agent 的效果最好。养成习惯：在仓库中再创建几个议题并分配给 Copilot。可尝试：

- 在游戏详情页创建支持者兴趣表单。
- 在游戏列表页实现分页。
- 为数据访问辅助函数添加输入验证和错误处理。

## 总结

你已完成 Cloud agent 学习路径。本课程中，你：

- **检查了本仓库附带的自定义说明文件**，以便稍后在 cloud agent 的输出中观察其效果。
- **将议题分配给 Copilot cloud agent**，并观察它设置环境、制定计划和异步执行。
- **创建并使用无障碍自定义智能体**，添加高对比度和浅色模式切换。
- **使用 Copilot 智能体页面作为 Mission control**，在无障碍会话进行中监控和引导。
- **审查并迭代 cloud agent 的拉取请求**，标记 `@copilot`请求变更并批准工作流。

## 审查和后续步骤

你已完成 Cloud agent 学习路径。如果想继续探索，其他学习路径可以补充这里练习的内容：

- 🖥️ **[VS Code 学习路径](../../vscode/)**——直接在 IDE 中探索 Copilot Chat 代理模式和 MCP 集成。
- 💻 **[CLI 学习路径](../../cli/)**——通过计划和 Autopilot 模式、智能体技能、自定义 QA 智能体、Playwright MCP、Agent Merge，以及可选的 `/delegate`桥接 cloud agent，从终端交付两个已审查的变更。

在自己的仓库中尝试以下后续想法：

- 将重构或测试覆盖率议题分配给 cloud agent。
- 为其他领域创建自定义智能体。
- 为其他技术栈设置 `copilot-setup-steps.yml`。

## 资源

- [GitHub Copilot][github-copilot]
- [关于 Copilot 智能体][copilot-agents]
- [将 GitHub 议题分配给 Copilot][assign-issue]
- [Copilot cloud agent 设置工作流最佳实践][cloud-agent-best-practices]
- [配置 Copilot cloud agent 防火墙][agent-firewall]

---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
