---
title: "练习 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义说明][previous-lesson] |
|:--|

很少有组织不存在技术债务；可能包括未解决的安全问题、需要更新的遗留代码，或因没有时间实现而长期搁置在待办事项中的功能请求。GitHub Copilot cloud agent 可以自主更新代码和添加功能。智能体完成工作后，会生成供人类开发人员审查的草稿 PR，从而卸载繁琐任务、加速开发，并让开发人员专注于更宏观的问题。

你将通过 Copilot cloud agent 探索：

- 自定义用于生成代码的环境。
- 确保操作安全执行。
- 清晰界定议题范围的重要性。
- 将议题分配给 Copilot。

## 场景

Tailspin Toys 希望处理部分技术债务。最初承接网站首版工作的承包商留下的文档状态不理想——实际上几乎完全缺失。作为第一步，团队希望为应用中所有导出的函数添加 TSDoc 文档注释。

此外，设计团队准备改进游戏发现体验。他们希望每款游戏的详情页能够显示相关游戏，即同一类别中的其他标题，以便访客继续浏览。此时无需完美实现，只需一个可用于用户体验验收测试的版本。该需求目前阻塞了其他工作，但还有若干更高优先级的议题。

这些任务都可能很快被降级优先级，非常适合分配给 Copilot cloud agent。它会异步处理任务，让开发人员专注于其他工作，并在完成后返回审查 Copilot 的成果。

## GitHub Copilot cloud agent 简介

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent)可以在后台执行任务，方式与人类开发人员类似。与人类协作一样，工作有多种方式，其中包括[将 GitHub 议题分配给 Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)。分配后，Copilot 会创建草稿拉取请求跟踪进度、设置环境并开始处理任务。任务进行中或完成后，你都可以查看 Copilot 的会话；方案准备好供你审查时，它会在 PR 中标记你。

## 清晰界定说明范围的重要性

GitHub Copilot 中没有魔法，也不能跳过思考。看似简单的操作，在深入分析后仍可能包含复杂性，因此[为 Copilot cloud agent 界定任务范围时应谨慎][cloud-agent-best-practices]。可将它视为 AI结对程序员：分阶段工作、学习、实验并在过程中调整。即使加入生成式 AI，软件开发的基本原则仍然不变。

## 本仓库中的自定义说明

前面的练习介绍了自定义说明及其引导 Copilot 的方式。如果你已完成自定义说明动手练习，应该已经看到 `.github/copilot-instructions.md` 的实际作用；如果尚未完成，现在也可以快速浏览。将工作分配给 Copilot cloud agent 前，请只读查看仓库已有的说明文件，以便稍后观察其效果。

在仓库的 GitHub 网页界面或已运行的 codespace 中打开以下文件：

- `.github/copilot-instructions.md`——审查 **Code standards** 部分，特别是 TypeScript 约定和 TSDoc 文档注释要求。
- `.github/instructions/unit-tests.instructions.md`——注意 `applyTo` frontmatter，它将这些说明作用于 `**/*.test.ts` 文件。

下一节将 `Code lacks documentation`议题分配给 cloud agent 时，请在生成的 PR 中关注 TSDoc 文档注释、TypeScript 约定和注释头；这些内容来自说明文件。后续审查 PR 时会再次指出。

## 为 Copilot cloud agent 设置开发环境

无论参与者是谁，编写代码通常都需要特定环境并运行一些设置脚本，以确保一切处于良好状态。将任务分配给 Copilot 时也是如此；Copilot 会以类似软件工程师的方式执行任务。

cloud agent 使用 [GitHub Actions][github-actions]为工作提供环境。你可以创建一个特殊的[设置工作流][setup-workflow]，配置在 `.github/workflows/copilot-setup-steps.yml`中，使其在开始工作前运行。这能让 Copilot 获取所需开发工具和依赖项。实验已预先配置此流程，以便顺利运行并提供学习机会，确保 Copilot 能访问 Node.js、项目依赖项、端到端测试所需的浏览器，以及为单一 Astro 应用迁移并填充的 SQLite 数据库：

```yaml
name: "Copilot Setup Steps"

# 允许你从仓库的 Actions 选项卡手动运行设置步骤
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 将权限设置为你的步骤所需的最低权限。Copilot 会获得自己的操作令牌。
    permissions:
      # 如果要在设置步骤中克隆仓库（例如安装依赖项），需要 `contents: read`权限。如果设置步骤不克隆仓库，Copilot 会在步骤完成后自动完成。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # 前端 / 应用设置——Node.js（整个应用现已使用 Astro + Drizzle/libSQL）
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # 迁移并填充本地 SQLite 数据库，以便构建和测试有数据可用
      - name: Set up the database
        run: npm run db:setup
```

该文件看起来与其他 GitHub 工作流相似，但有几个关键点：

- 它包含一个名为 `copilot-setup-steps`的单一作业。Copilot 开始处理 PR 前，GitHub Actions 会执行此作业。
- `workflow_dispatch`触发器允许你从仓库的 **Actions**选项卡手动运行工作流，可借此测试工作流是否成功，而无需等待 Copilot 运行。

## 添加文档

虽然每个人都理解文档的重要性，但大多数项目要么文档过时，要么完全缺失。这类技术债务通常得不到解决，会降低生产力、增加代码维护难度，并让新成员更难加入团队。幸运的是，Copilot 擅长创建文档，这正是分配给 Copilot cloud agent 的理想议题。它会在后台生成所需文档，后续练习会再来审查成果。

1. 在新的浏览器标签页打开 github.com 上的仓库。
2. 选择 **Issues**选项卡。
3. 选择 **New issue**打开新议题对话框。
4. 选择 **Blank issue**创建空白议题。
5. 将 **Title**设为 `Code lacks documentation`。
6. 将 **Description**设为：

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. 选择 **Create**创建议题。
8. 在右侧选择 **Assign to Copilot**打开分配对话框。

  ![将议题分配给 Copilot](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

  ![Copilot 分配详情](../../../_images/ex4-assign-copilot-details.png)

10. 选择 **Pull Requests**选项卡。
11. 打开新生成的 PR；标题可能类似于 `[WIP]: Code lacks documentation`。如果列表中尚未出现，请等待片刻后刷新浏览器。
12. 几分钟后，你应看到 Copilot 已创建待办事项列表。

> [!NOTE]
> PR 中可能需要几分钟才会出现 Copilot 待办事项列表。Copilot 正在创建环境（运行上述工作流）、分析项目，并确定解决问题的最佳方案。

13. 审查该列表及计划完成的任务。
14. 向下滚动 PR 时间线，应看到 Copilot 已开始处理议题的更新。
15. 选择 **View session**按钮。

  ![Copilot 会话视图](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 可能需要刷新窗口才能看到更新后的指示器。

16. 注意可以滚动查看实时会话，了解 Copilot 如何解决问题，包括探索代码、理解状态、暂停思考并确定合适计划，以及创建代码。

此过程可能需要几分钟。Copilot cloud agent 的主要目标之一是异步执行任务，让我们专注于其他工作。接下来既可以将另一项任务分配给 Copilot cloud agent，也可以为应用添加功能。

## 在游戏详情页添加相关游戏部分

如前所述，GitHub Copilot cloud agent 的重要优势之一是分工协作；你可以专注于一组任务，而它处理另一组任务。为设计团队添加相关游戏部分可能不需要很长时间，但节省出的时间仍可用于其他任务。让我们把它分配给 Copilot cloud agent！

1. 返回 github.com 上的仓库。
2. 选择 **Issues**选项卡。
3. 选择 **New issue**打开新议题对话框。
4. 选择 **Blank issue**使用空白模板。
5. 将 **Title**设为：`Show related games on the game details page`
6. 将 **Description**设为：

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. 选择 **Create**创建议题。
8. 在右侧选择 **Assign to Copilot**打开分配对话框。

  ![将议题分配给 Copilot](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

不久后，你应看到议题第一个评论上出现一组 👀，表示 Copilot 已开始工作！

![Copilot 使用眼睛 emoji 表示正在处理议题](../../../_images/ex4-issue-eyes-emoji.png)

Copilot 现在正在认真处理第二项请求！Copilot cloud agent 的工作方式类似软件工程师，因此无需持续监控，只需在完成后审查即可。现在可以把注意力转向创建和使用自定义智能体。

## 总结和后续步骤

本课探索了 [GitHub Copilot cloud agent][copilot-agents]。借助 cloud agent，你可以把议题分配给 Copilot，让它异步执行。可以用它处理技术债务、创建新功能或协助代码框架迁移。

你了解了：

- 自定义用于生成代码的环境。
- 确保操作安全执行。
- 清晰界定议题范围的重要性。
- 将议题分配给 Copilot。

随着 cloud agent 在后台努力工作，现在可以关注创建和使用自定义智能体。[Copilot cloud agent 也可以使用 MCP 服务器][cloud-agent-mcp]并使用可用的自定义说明，前面的模块已经介绍了这些内容。

## 资源

- [关于 Copilot cloud agent][copilot-agents]
- [将 GitHub 议题分配给 Copilot][assign-issue]
- [Copilot cloud agent 设置工作流最佳实践][cloud-agent-best-practices]

| [下一课：自定义智能体 →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
