---
title: "练习 1 - 自定义说明（VS Code）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：前置条件][previous-lesson] · [下一课：代理模式 →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果任务需要按特定方式完成，或者 Copilot 应了解某些背景信息，就应确保该上下文能够被读取。共享特定上下文的方法有很多，其中关键的是[说明文件][instruction-files]，用于提供代码生成指导。

在本练习中，你将：

- 探索项目上下文、编码准则和文档标准如何通过仓库自定义说明及按路径作用的说明文件传递给 Copilot；
- 使用**当前**说明生成筛选所需的第一个数据切片（发布者辅助函数）；
- 在 `.github/copilot-instructions.md` 中添加新的全仓库标准；
- 重新运行相同提示词并观察生成的代码采用新标准；
- 将说明更新和筛选切片提交到 `main`，以便下一练习中 Copilot 使用更新后的指导。

> [!CAUTION]
> 生成的代码可能与所设定的部分标准存在差异，因为 Copilot 具有非确定性。本练习的重点是观察更新说明后行为变化的趋势，而不是逐字符匹配输出。

## 说明文件

### 场景

和优秀开发团队一样，Tailspin Toys 制定了一套开发实践准则和要求，包括：

- 数据层始终需要单元测试。
- UI 应采用深色模式并具备现代感。
- 应通过 TSDoc 文档注释在代码中添加文档。
- 应在每个文件顶部添加注释块，说明文件用途。

通过说明文件，你可以确保 Copilot 获取正确的信息，并按突出展示的实践完成任务。

### 自定义说明

自定义说明允许你向 Copilot 提供上下文和偏好，使它更好地理解编码风格和需求。你可以指定首选编码约定、库甚至希望包含的注释类型；既可以为整个仓库创建说明，也可以为特定文件类型提供任务级上下文。

说明文件分为两类：

- `.github/copilot-instructions.md`：随仓库的**每个**请求发送给 Copilot 的单一说明文件。此文件应包含项目级信息，例如技术栈概述、正在构建的内容、最佳实践和全局指导。
- `.github/instructions/*.instructions.md`：可为特定任务或文件类型创建，例如 TypeScript 或 Astro 语言、UI 组件或新单元测试集。

> [!NOTE]
> 在 IDE 中工作时，说明文件仅用于 Copilot Chat 中的代码生成，不用于代码补全或下一处编辑建议。
>
> Copilot Chat、Copilot CLI 和 Copilot cloud agent 在生成代码时都会使用仓库级说明及带 `applyTo` front matter 的 `*.instructions.md` 文件。
>
> 最后，Copilot [支持使用其他标准编写说明文件][custom-instructions-support]，包括 AGENTS.md 和 CLAUDE.md。

### 管理说明文件的最佳实践

创建说明文件的完整讨论超出本研讨会范围，但示例项目展示了一种具有代表性的做法。总体而言：

- 将 `copilot-instructions.md` 聚焦于项目级指导，例如构建内容、项目结构和全局编码标准。
- 使用 `*.instructions.md` 为文件类型（单元测试、Astro 组件、数据层）或特定任务提供具体说明。
- 使用自然语言，保持指导清晰，并给出代码应有和不应有的示例。

创建说明文件没有唯一正确方式，使用 AI 也没有唯一正确方式。通过实验，你会发现最适合项目的做法。

> [!TIP]
> 每个使用 GitHub Copilot 的项目都应具备完善的说明文件集合。当你浏览本项目中的说明时，会发现其中包含多种任务类型的文件，例如 [UI 更新][ui-instructions]和 [Astro][astro-instructions]。
>
> Copilot 也可以帮助生成说明文件；不同界面提供方式不同（例如 VS Code 中的 **Configure Chat → Generate Agent Instructions**，或 Copilot CLI 中的 `/init`）。
>
> 需要模板或起点？浏览 [awesome-copilot][awesome-copilot]，其中包含说明文件、自定义智能体和其他资源。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 浏览本项目中的自定义说明文件

花一点时间阅读仓库附带的说明文件：其中包含一个核心 `copilot-instructions.md` 和面向各种任务的 `*.instructions.md` 文件集合。可在编辑器或 GitHub 网页界面中打开。

1. 打开 `.github/copilot-instructions.md`。
2. 浏览该文件，注意项目简要说明以及 **Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure** 等部分。在 **Code standards** 中，注意嵌套的 **GitHub Actions Workflows**指导。
3. 打开 `.github/instructions` 文件夹并浏览。其中包含 Astro 文件、Drizzle 数据层、测试等方面的说明。
4. 打开 `.github/instructions/unit-tests.instructions.md`。注意顶部的 `applyTo` 字段；它使用相对于仓库根目录的 glob 确定说明适用的文件。
5. 注意用于为本项目创建单元测试的说明。
6. 最后打开 `.github/instructions/drizzle.instructions.md`并滚动到底部。注意其中链接到其他说明文件以及项目中的现有文件。（其中的路径相对于说明文件，而不是仓库根目录。）

> [!NOTE]
> `copilot-instructions.md` 中的 **Code formatting requirements** 部分记录了项目编码标准，但尚未要求在代码中编写文档。接下来的步骤会添加 TSDoc 文档注释和文件注释头规则。

## 为变更创建分支

先遵循最佳实践，为变更创建分支。

1. 从上一练习返回 codespace。
2. 按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）打开新终端。
3. 创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions
   ```

## 在更新说明**之前**使用 Copilot Chat

> [!TIP]
> **打开 Copilot Chat**
>
> 开始下面的练习前，请返回 codespace，打开 Copilot Chat 面板，并选择 **New Chat**开始全新对话。模式和模型选择因练习而异；重要步骤会另行说明。

要观察自定义说明的影响，请先在当前说明文件生效时发送提示词。随后更新说明并重新发送相同提示词，以观察差异。

1. 关闭之前练习中打开的编辑器标签页，使 Copilot 只获取所需上下文。
2. 打开 `src/lib/publishers.ts`，让 Copilot 知道辅助函数应位于何处。
3. 在 Chat 视图的智能体下拉菜单中选择 **Agent**，让 Copilot 应用文件变更。

   ![Chat 视图中智能体选择器的截图](../../../_images/shared-chat-mode-selector.png)

4. 发送以下提示词：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot 会探索项目并应用代码更新，通常会涉及辅助函数文件及其测试。
6. 注意提议的辅助函数是带类型的函数：第一个参数是 `db` 客户端，并返回带类型的发布者数组；这来自 `.github/instructions/drizzle.instructions.md` 中的数据层约定。
7. 注意提议的代码**缺少** TSDoc 文档注释和文件级注释头。

> [!CAUTION]
> 因为 Copilot 具有非确定性，即使未明确要求，它也可能添加文档注释。如果发生这种情况也没关系；更新说明后行为的一致性改进仍是本练习重点。

## 添加新的仓库标准

如前所述，`.github/copilot-instructions.md`旨在向 Copilot 提供项目级信息。让我们确保仓库编码标准有文档记录，以改进代码建议。

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到 **Code formatting requirements** 部分，通常位于第 27 行附近。注意该部分记录了项目编码标准，但尚未规定代码内文档，这正是生成的辅助函数没有文档注释的原因。
3. 在现有标准正下方添加以下 Markdown 行，要求 Copilot 添加文件注释头和 TSDoc 文档注释：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

## 重新运行提示词并观察变化

1. 返回 Copilot Chat 并选择 **New Chat**清除会话缓冲区。
2. 重新打开 `src/lib/publishers.ts`，让 Copilot 聚焦正确文件。
3. 发送与之前相同的提示词：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 注意提议文件现在以类似以下内容的注释块开头：

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 注意提议函数现在包含类似以下内容的 TSDoc 注释：

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

你刚刚引导 Copilot 遵循新的项目标准，并将其应用于下一练习会继续使用的实际代码。

## 提交说明并推送分支

说明文件与仓库中的任何资产一样，由相同的源代码管理流程管理。现在提交并推送分支。

1. 按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）打开新终端。
2. 在终端中运行以下命令，确认说明更新和辅助函数变更都已存在：

   ```bash
   git status
   ```

3. 暂存并提交说明更新以及 Copilot 为辅助函数基础修改的所有文件：

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. 推送分支：

   ```bash
   git push -u origin custom-instructions
   ```

## 创建并合并拉取请求

分支推送后，应创建拉取请求，并将其关联到待办事项中的文档标准议题。虽然可以手动操作，但也可以请 Copilot 借助已连接到项目的 GitHub 工具代为完成。

> [!NOTE]
> 本练习是第一次让 Copilot 替你操作 GitHub。项目模板已将 GitHub 工具连接到工作区，无需额外设置；Copilot 第一次使用工具时，VS Code可能提示登录 GitHub。

1. 在 codespace 中打开 Copilot Chat。
2. 按 <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd>（Windows/Linux）打开 Copilot Chat，并确保智能体选择器中已选择 **Agent**。
3. 请 Copilot 查找与更新说明文件相关的议题，并从当前分支创建 PR，说明所作的说明更新及新的发布者辅助函数基础：

   ```
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot 会开始查找议题并创建 PR。
5. 当提示 Copilot 代表你执行 GitHub 操作时，请审查命令并选择 **Allow**。
6. PR 创建后，请 Copilot 合并 PR，并使用以下提示词将分支切回 main：

   ```
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. 审查相应命令并选择 **Allow**。

借助 GitHub Copilot，你现在已创建并合并了拉取请求！

## 总结和后续步骤

你了解了 Copilot 如何从本项目的说明文件获取上下文，然后在 VS Code 中使用 Copilot Chat：

- 发送代码生成提示词并观察现有说明下 Copilot 的产出；
- 在 `.github/copilot-instructions.md` 中添加全仓库新标准；
- 重新运行相同提示词并观察提议代码采用新标准；
- 将说明更新和辅助函数基础提交到 `main`，为下一练习打下基础。

接下来，在[代理模式][next-lesson]中让这些说明发挥作用，由 Copilot 在整个代码库中添加新功能。

## 资源

- [用于自定义 GitHub Copilot 的说明文件][instruction-files]
- [创建自定义说明的最佳实践][instructions-best-practices]
- [编写更好 Copilot 自定义说明的 5 个技巧][copilot-instructions-five-tips]
- [GitHub Copilot 的个人自定义说明][personal-instructions]
- [Awesome Copilot——说明文件和其他资源集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
