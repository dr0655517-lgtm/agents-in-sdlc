---
title: "练习 3 - 智能体模式：计划和 Autopilot"
description: "使用计划模式确定方案，使用 Autopilot 根据议题构建筛选功能，并使用交互模式审查结果。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

我们先在项目中添加了一个小功能，但较大的变更需要更完善的流程。幸运的是，GitHub Copilot CLI 能够融入组织现有的工作流，确保我们以正确方式构建正确内容。本课程是多节智能体驱动开发流程中的第一节：从议题出发生成新功能，确保代码有效、功能表现符合预期，并最终成功合并到项目中。

> [!NOTE]
> 在继续完善该功能时，你会使用同一个对话和分支。通常，你会为所处理的不同文件类型创建不同分支或 PR，但我们会采用简化方式，以便专注于核心概念。

在本课中，你将：

- 从 GitHub 议题启动一次新的 Copilot 对话。
- 在计划模式中确定需求。
- 使用 Autopilot 模式实现新功能。
- 审查代码。
- 在转发的浏览器中手动验证该功能。

继续完善该功能时，你还会更新仓库说明、自定义已有的 `quality-checks` 技能、添加 MCP 验证、创建 QA 智能体，并打开功能 PR。

## 场景

Tailspin Toys 的目录正在不断增长，访客需要按类别和发行商筛选游戏。待办议题描述了该功能，但分类组合方式等细节在编码前需要达成一致。你将使用计划模式解决这些决策，然后使用 Autopilot 授权进行有边界的实现。

## 背景

将 AI 编码智能体引入开发流程不会改变基本原则。事实上，这些原则反而更加重要！大多数开发人员遵循类似以下流程：

1. 从描述待办事项的议题出发。
2. 制定需要构建的计划。
3. 构建并审查代码。
4. 运行测试以验证代码。
5. 手动验证新功能。
6. 创建拉取请求（PR）。
7. 代码审查通过且持续集成流程成功后，合并代码。

> [!NOTE]
> 具体细节会因团队和组织而异，但大多数流程都是上述主题的不同变体。

坚持这种标准方法，可以确保 AI 生成的代码符合既定需求，并经过与手写代码相同的验证过程。

## 对话模式

**对话模式**控制智能体的自主程度。按 <kbd>Shift</kbd>+<kbd>Tab</kbd>循环切换模式：

- **交互：**你与智能体共同工作。智能体会建议变更，并在继续前等待你的输入。
- **计划：**智能体先创建计划，并禁止编辑项目文件。
- **Autopilot：**智能体自主工作——编写代码、运行测试，并迭代直至任务完成。

先进入计划模式，审查计划，然后使用 Autopilot 实现它。

## 从议题出发

在开始筛选工作前，请返回 Codespace，并确保仓库和终端已准备就绪。

1. 返回 Codespace。如果已停止，请先重启再继续。
2. 确认星级评分 PR 已合并。
3. 如果终端未打开，请按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）。
4. 更新 `main`，然后为筛选工作创建分支：

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. 启动 Copilot CLI：

   ```bash
   copilot --yolo
   ```

6. 按 <kbd>Tab</kbd>两次，打开 **议题**选项卡。
7. 按 <kbd>A</kbd>显示所有议题。
8. 使用方向键突出显示标题为 **Allow users to filter games by category and publisher** 的议题。
9. 按 <kbd>C</kbd>将议题添加到提示词，并返回 **Session**选项卡。

注意提示词现在以 `#7`（或相近数字）开头。使用 `#`可以将 GitHub 上的议题或拉取请求（PR）加入上下文。

## 规划筛选功能

规划让你有机会在交给 Copilot 之前确定实现功能或执行任务的方法。对于复杂工作而言，花一点时间规划始终是好主意。让我们切换到计划模式，请 Copilot 创建计划。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd>切换到计划模式。确认提示符下方的模式指示器显示 **Plan**。
2. 在前一步添加的议题引用后，输入以下提示词：

   ```plaintext
   Create a plan for implementing this feature.
   ```

Copilot 开始制定计划！它会先探索项目，然后确定最佳方案。

3. 在此过程中，Copilot 可能会询问筛选功能应如何工作。请根据自己的偏好回答。这里没有错误答案！
4. 计划完成后，按 <kbd>Control</kbd>+<kbd>E</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>E</kbd>（Windows/Linux）展开计划。
5. 上下滚动以审查计划。
6. 如果计划的某一部分不符合你的决策，请请 Copilot 修改。

## 批准 Autopilot

计划已经编写并审查完毕，现在该实施了！让 Copilot 使用 Autopilot 开展工作。

Autopilot 会允许 Copilot 在认为问题已解决之前持续迭代。

1. 选择 **Accept plan and build on autopilot (recommended)**，或当前安装版本中标注相近的选项。
2. 确认提示符下方的模式指示器显示 **Autopilot**。
3. 观察 Copilot 按既定计划迭代、生成代码并运行测试。

> [!NOTE]
> 批准可能会立即开始实现，因此请先审查计划。如果 Copilot 报告缺少依赖项或端口冲突，请先解决设置问题，再认为检查已完成。

## 审查并验证实现

代码生成后，应像审查其他代码一样进行审查，再合并。让我们审查代码并运行网站，以确保一切正常。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd>进入交互模式。确认模式指示器不再显示 **Plan**或 **Autopilot**。
2. 输入 `/diff`并检查筛选实现和测试。
3. 将结果与议题以及规划期间作出的决策进行比较。
4. 代码审查完成后，按 <kbd>Esc</kbd>退出差异视图。
5. 审查项目检查的输出，并请 Copilot 解决所有失败项。

## 浏览新功能

好的，代码看起来不错——但能运行吗？让我们像之前一样启动应用，并通过 Codespaces 转发的端口打开网站。

1. 请 Copilot 启动应用：

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. 当 Codespaces 报告端口 `4321`可用时，选择 **在浏览器中打开**。
3. 尝试按类别筛选、按发行商筛选，以及计划中约定的组合筛选。
4. 确认重置行为和空结果行为符合议题和你的决策。
5. 返回 Codespace，并请 Copilot 停止它启动的开发服务器。

## 总结和后续步骤

你已使用不同的对话模式构建并审查一个功能。在本课中，你：

- 从 GitHub 议题启动了新的 Copilot 对话。
- 在计划模式中确定了需求。
- 使用 Autopilot 模式实现了新功能。
- 审查了代码。
- 在转发的浏览器中手动验证了该功能。

接下来，让我们更深入地了解代码是如何生成的，并确保它遵循文档化实践；请继续[使用自定义说明][next-lesson]。

## 资源

- [GitHub Copilot CLI 中的 Autopilot][autopilot]
- [Copilot CLI 命令参考][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
