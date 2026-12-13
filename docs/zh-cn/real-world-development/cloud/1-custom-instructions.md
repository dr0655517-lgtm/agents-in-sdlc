---
title: "练习 1 - 自定义说明（Cloud agent）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：前置条件][previous-lesson] · [下一课：Copilot cloud agent →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果任务需要按特定方式完成，或者 Copilot 应了解某些背景信息，就应确保该上下文能够被读取。[说明文件][instruction-files]正是用于提供此类指导，使 Copilot 不仅理解要做什么，还理解如何完成。

在本练习中，你将：

- 掉用仓库级自定义说明和按路径作用的说明文件，了解项目上下文、编码准则和文档标准如何传递给 Copilot；
- 在 `.github/copilot-instructions.md` 中添加一项新的全仓库标准。

> [!NOTE]
> 与 VS Code 和 CLI 学习路径不同，本练习不会进行前后提示词对比；Copilot cloud agent 在 GitHub 议题上异步工作，因此难以实时并排展示影响。稍后审查 cloud agent 创建的拉取请求时，你将看到说明文件的效果。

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
> Copilot Chat、Copilot CLI 和 Copilot cloud agent 在生成代码时都会使用仓库级说明及带 `applyTo` frontmatter 的 `*.instructions.md` 文件。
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
2. 浏览该文件，注意项目简要说明以及 **Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure** 等部分。在 **Code standards** 中，注意嵌套的 **GitHub Actions Workflows**指导。它适用于你与 Copilot 的所有交互。
3. 打开 `.github/instructions` 文件夹并浏览。其中包含 Astro 文件、Drizzle 数据层、测试等方面的说明。
4. 打开 `.github/instructions/unit-tests.instructions.md`。注意顶部的 `applyTo` 字段；它使用相对于仓库根目录的 glob 确定说明适用的文件。此处，任何 TypeScript 测试文件（例如匹配 `**/*.test.ts`）都会符合。
5. 注意用于为本项目创建单元测试的说明。
6. 最后打开 `.github/instructions/drizzle.instructions.md`并滚动到底部。注意其中链接到其他说明文件（例如 `unit-tests.instructions.md`）以及项目中的现有文件。这样可以将大型说明集拆分为较小、可复用的文件，并在生成代码时让 Copilot 查看要遵循的示例。（其中的路径相对于说明文件，而不是仓库根目录。）

> [!NOTE]
> `copilot-instructions.md` 中的 **Code formatting requirements** 部分记录了项目编码标准，但尚未要求在代码中编写文档。接下来的步骤会添加 TSDoc 文档注释和文件注释头规则。

## 添加新的仓库标准

接下来是此处唯一需要编辑的操作：添加全项目规则，要求文档以 TSDoc 文档注释和文件级注释头形式存在于代码中。cloud agent 在后续学习路径中处理你分配的议题时会读取此规则。

编辑前，先设置工作分支（cloud agent 会根据议题目标分支读取说明，但仍应整洁地提交修改）：

1. 在 codespace 终端中创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions-cloud
   ```

如前所述，`.github/copilot-instructions.md`旨在向 Copilot 提供项目级信息。让我们确保仓库编码标准有文档记录，以改进代码建议。

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到 **Code formatting requirements** 部分，通常位于第 27 行附近。注意该部分记录了项目编码标准，但尚未规定代码内文档，因此生成的辅助函数没有文档注释。
3. 在现有标准正下方添加以下 Markdown 行，要求 Copilot 添加文件注释头和 TSDoc 文档注释：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 正如上一课所见，可以在仓库级创建说明文件（`.github/copilot-instructions.md`）用于全局指导，也可以使用 `*.instructions.md` 文件针对特定语言、文件类型或任务提供说明。对于刚添加的文档注释规则这类全项目标准，仓库级文件是合适的归档位置。

## 提交、推送并合并说明更新

cloud agent 会读取议题所针对分支中的说明文件。在下一练习中将议题分配给 Copilot 时，Copilot 会从 `main` 创建分支，因此说明变更必须进入 `main`，cloud agent 才能读取。

1. 暂存并提交：

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. 推送分支：

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. 在 github.com 上打开从 `custom-instructions-cloud` 到 `main` 的拉取请求并合并。随后 cloud agent 在下一练习处理分配的议题时会读取这些说明。

> [!TIP]
> 如果更想直接在本研讨会的 `main` 上工作，可以跳过分支，直接提交到 `main`。保留分支步骤是为了让研讨会贴近真实项目的处理方式。

## 总结和后续步骤

你了解了 Copilot 如何从本项目的说明文件获取上下文，并向 `.github/copilot-instructions.md` 添加了新的全仓库标准。后续该学习路径中 cloud agent 创建的拉取请求会体现该标准。

接下来，你将[将第一个议题分配给 Copilot cloud agent][next-lesson]。

## 资源

- [用于自定义 GitHub Copilot 的说明文件][instruction-files]
- [创建自定义说明的最佳实践][instructions-best-practices]
- [编写更好 Copilot 自定义说明的 5 个技巧][copilot-instructions-five-tips]
- [Awesome Copilot——说明文件和其他资源集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
