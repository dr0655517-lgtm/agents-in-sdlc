---
title: "练习 4 - 使用自定义说明引导 Copilot"
description: "浏览仓库说明，添加文档标准，并将其应用于筛选代码。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

使用生成式 AI 时，上下文至关重要。如果某项任务需要按特定方式完成，就应让 Copilot 能够获取相应指导。[说明文件][instruction-files]不仅描述你想要什么代码，还描述代码应如何结构化。现在筛选功能已经构建完成，你将探索 Copilot 使用过的说明、添加文档标准，并将其应用到代码中。

在本课中，你将：

- 探索仓库说明和按路径作用的说明文件如何传递给智能体。
- 更新说明文件，确保遵循编码标准。
- 查看说明文件对代码的影响。

## 场景

和所有优秀的开发团队一样，Tailspin Toys 为开发实践制定了一套准则和要求，包括：

- 注释应解释意图和不明显的决策，而不是重述代码。
- `db/` 和 `src/lib/` 中导出的函数应使用 TSDoc/JSDoc 说明用途、参数和返回值，并在适用时包含可注入的 `db` 参数。
- 可复用的 Astro 组件应说明其 `Props` 合约；相关代码变更时，注释应保持同步。
- 保留现有格式化和 lint 指导。

通过使用说明文件，你可以确保 Copilot 获取正确的信息，按照突出展示的实践完成任务。

## 说明文件

自定义说明允许你向 Copilot 提供上下文和偏好，使它更好地理解你的编码风格和需求。这是一项强大的功能，可以帮助你引导 Copilot 提供更相关的建议和代码片段。你可以指定首选编码约定、库，甚至希望包含的注释类型。可以为整个仓库创建说明，也可以针对特定类型的文件提供任务级上下文。

说明文件分为两类：

- `.github/copilot-instructions.md`：一个会随仓库的**每个**请求发送给 Copilot 的说明文件。此文件应包含大多数请求都相关的项目级信息。
- `.github/instructions/*.instructions.md`：为特定语言、文件类型或任务提供指导的文件。

> [!NOTE]
> 其他说明格式及支持情况因环境而异。在依赖特定格式前，请查阅[自定义说明支持参考][custom-instructions-support]。

## 浏览本项目中的自定义说明文件

为便于入门，初始项目中已经包含了一组说明文件。先浏览现有内容，再进行修改，以观察它产生的效果。

1. 返回 Codespace。
2. 在 Codespaces 编辑器中（不是终端）打开 `.github/copilot-instructions.md`。
3. 浏览该文件，注意项目的简要说明和编码指导。这些说明适用于此仓库中与 Copilot 的每次交互。
4. 打开 `.github/instructions` 文件夹并浏览其中的文件。注意其中包含 Astro 文件、Drizzle 数据层、测试等方面的说明。
5. 打开 `.github/instructions/unit-tests.instructions.md`。注意顶部的 `applyTo` 字段——它设置了确定说明适用于哪些文件的 glob 模式。
6. 打开 `.github/instructions/drizzle.instructions.md`，注意它如何链接到其他说明文件和现有项目文件。这种方式可以将大型说明集拆分为较小、可复用的文件，并让 Copilot 指向要遵循的示例。

## 更新说明文件以符合团队指导

现有文件是一个好的起点，但仍有缺口。让我们修改核心的 `copilot-instructions.md` 文件，确保新生成的 TypeScript 会包含 TSDoc 注释。

1. 在 `.github/copilot-instructions.md` 中找到标题为 **Code formatting guidance** 的部分，通常位于第 35 行附近。
2. 在最后一个项目符号下添加以下内容：

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

该文件会自动保存！

## 使用更新后的指导

对话开始时，Copilot CLI 会加载仓库说明。保存更新后的说明后，退出并恢复筛选对话，让 Copilot 在不丢失功能上下文的情况下获取新指导。

1. 如果筛选对话仍然打开，请输入 `/exit`关闭它。Copilot CLI 会自动保存对话。
2. 在 `game-filters-cli` 分支的仓库根目录恢复已保存的对话：

   ```bash
   copilot --resume
   ```

   如果出现提示，请选择筛选对话，并确认已检出 `game-filters-cli` 分支。
3. 请 Copilot 应用更新后的指导：

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. 输入 `/diff`并阅读已修改的 TypeScript 文件。注意新生成的 TSDoc 注释，并确认它们准确解释了代码。

## 总结和后续步骤

你了解了 Copilot CLI 如何从说明文件获取上下文，并将一项新标准应用到功能中。具体来说，你：

- 探索了仓库说明和按路径作用的说明文件如何传递给智能体。
- 更新了说明文件，以确保遵循编码标准。
- 查看了说明文件对代码的影响。

接下来，你将[自定义并运行可复用的 quality-checks 技能][next-lesson]，确保始终一致地运行 lint 和测试。

## 资源

- [为 Copilot CLI 添加自定义说明][instruction-files]
- [自定义说明支持][custom-instructions-support]
- [创建自定义说明的最佳实践][instructions-best-practices]
- [Awesome Copilot——说明文件集合][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
