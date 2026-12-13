---
title: "练习 5 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义智能体][previous-lesson] |
|:--|

将 GitHub Copilot 放入代理模式后，它会自主工作：探索代码库、提出变更、编辑文件并运行命令。由于这些工作正在你的机器上实时发生，VS Code 中的 Copilot Chat 会实时显示智能体的每次工具调用和文件编辑。你可以以内联方式审查每处差异，接受或拒绝各项变更，并通过后续提示词引导对话以完善或扩展工作，无需离开编辑器。

在本练习中，你将：

- 实时监控无障碍智能体的工作。
- 审查并接受提议的文件编辑。
- 在会话中途引导智能体，在高对比度旁添加浅色模式切换。

## 场景

你在[练习 4][previous-lesson]中使用的无障碍自定义智能体正在实现高对比度模式。工作进行中时，设计团队提出了附加要求：他们还希望为觉得默认主题过暗的用户提供浅色模式切换。无需从头开始新对话，你将引导现有会话扩展工作。

## 监控 Copilot 的进度

Copilot Chat 视图会显示智能体执行的每一步，包括探索的文件、运行的命令及提议的编辑。每次文件编辑都会以内联方式与差异以及 **Keep** / **Undo** 控件一起显示在聊天中。

1. 返回练习 4 中的 Copilot Chat 视图。
2. 智能体工作时，滚动聊天以查看每次工具调用。你会看到文件读取、文件编辑，以及它请求运行的终端命令。
3. 智能体提议文件编辑时，会以内联方式显示差异：
    -选择 **Keep**接受变更。
    -选择 **Undo**撤销变更并让智能体重新处理。
4. 也可以打开聊天顶部的 **Files changed**指示器，以查看本次会话中智能体修改的完整工作集。

> [!NOTE]
> 如果工具调用请求权限（例如运行终端命令），智能体会暂停并显示 **Allow**提示。只批准你认为合适的命令。

5. 等待智能体完成高对比度模式实现。你应看到一条总结所作变更的最终消息。

## 引导智能体添加浅色模式

高对比度模式已经就位后，你将扩展同一个对话，添加浅色模式切换。由于继续使用同一个聊天会话，智能体会保留此前工作中的所有上下文，包括触及的组件、使用的样式方法及建立的本地存储模式。

1. 在 Copilot Chat 输入框中发送以下后续提示词：

    ```plaintext
    Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
    ```

2. 智能体会从中断处继续，探索已做出的变更并提议浅色模式新增内容。
3. 像审查高对比度模式一样逐项审查每个新编辑。在每个差异上使用 **Keep**或 **Undo**。
4. 如果智能体朝你不希望的方向发展（例如尝试以不合适的方式重构切换 UI），可以使用聊天输入框旁的 **Stop**按钮停止它，然后发送澄清性后续消息。

> [!TIP]
> 引导进行中的会话比从头重来更快。可使用后续提示词请求调整（“简化 CSS——使用 CSS 变量，而不是复制选择器”）、纠正方向（“不要添加第三个切换控件，将浅色模式集成到现有设置面板中”），或扩展范围（“同时为两个切换控件添加键盘快捷键”）。

## 审查工作集

提交工作前，快速检查智能体触及的所有内容。

1. 在 VS Code 中打开 **Source Control**视图。
2. 审查完整的已修改文件列表。应看到 Astro 组件、样式及相关测试已更新。
3. 打开几个已修改文件并逐一查看差异。确认自定义智能体体现出的无障碍模式已落实，包括 ARIA 属性、键盘导航、语义化 HTML，以及通过本地存储持久化。
4. 满意后，在 Source Control 面板暂存并提交变更。将在[下一课][next-lesson]中发布它们。

## 总结和后续步骤

你使用 Copilot Chat 代理模式监控并引导进行中的会话：在每次文件编辑落地时进行审查，接受或拒绝变更，并发送后续提示词以扩展工作且不丢失上下文。

在本课中，你了解了：

- 实时监控智能体工作。
- 接受或拒绝各项文件编辑。
- 使用后续提示词在会话中途引导智能体。

在[下一课][next-lesson]中，你会将无障碍工作发布为拉取请求，并审查本地自定义智能体在整个实验中产生的变更。

## 资源

- [VS Code 中的 Copilot Chat][copilot-chat-vscode]
- [使用代理模式][agent-mode]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
