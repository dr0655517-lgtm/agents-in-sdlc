---
title: "练习 9 - GitHub Copilot CLI 中的斜杠命令"
description: "探索用于管理上下文、选择模型、共享会话和可选 cloud delegation 的斜杠命令。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

与任何优秀的 CLI 工具一样，GitHub Copilot CLI 包含许多用于交互的斜杠命令。这些命令用于展示高级功能、后台信息和其他配置选项。你已经使用过 `/diff`、`/mcp`、`/skills`、`/agent` 和 `/pr` 等命令。现在让我们探索另外几个实用命令。

在本课中，你将：

- 使用 `/context` 和 `/compact`了解 Copilot 如何管理对话上下文。
- 使用 `/model`浏览可用模型。
- 了解 `/share`如何导出或共享会话。
- 探索并行工作、工作树以及委派给 cloud agent 的可选命令。

## 场景

你已经完成了核心 CLI 工作流。现在来看几个其他功能：管理上下文、切换模型、共享会话，以及可选地将工作委派给 [Copilot cloud agent][about-cloud-agent]。

## 浏览 Copilot CLI 上下文

处理较大或较复杂的任务时，可能会达到模型的最大上下文窗口。Copilot CLI 会根据需要压缩对话，你也可以使用斜杠命令自行检查或压缩上下文。

1. 返回 Codespace，如果尚未打开，请从仓库根目录启动 Copilot CLI。
2. 输入：

   ```plaintext
   /context
   ```

3. 注意模型、当前 token 使用量，以及上下文如何在系统说明、工具、消息和可用空间之间划分。
4. 压缩对话：

   ```plaintext
   /compact
   ```

5. 再次输入 `/context`并比较结果。如果对话本身很小，变化可能不明显。

> [!NOTE]
> 上下文窗口填满时，Copilot CLI 会自动压缩上下文。如果希望自行选择压缩时机，请使用 `/compact`。切换到无关任务并希望重新开始对话时，请使用 `/clear`或 `/new`。

## 选择模型

不同模型具有不同优势，开发人员也可能有不同偏好。Copilot CLI 允许你列出并选择要使用的模型。

1. 输入：

   ```plaintext
   /model
   ```

2. 浏览可用模型及使用信息。
3. 保持当前模型不变、选择另一个模型，或按 <kbd>Esc</kbd>关闭列表。

## 共享会话

团队协作和分享经验有助于每个人更好地使用 AI 工具。`/share` 命令可以将会话导出为 Markdown 或 HTML 文件、创建可共享链接，或发布 GitHub gist。

1. 输入 `/help`并查看当前安装版本中的 `/share`选项。
2. 如果想共享此会话，请选择符合需求的目标，例如使用 `/share file`导出本地 Markdown 文件。
3. 在发送给其他人或发布之前，请审查导出的内容。会话导出可能包含提示词、响应和项目详细信息。

发布链接或 gist 是可选操作。不要发布团队无意共享的仓库或对话内容。

## 可选：横向扩展或委派

核心研讨会现已完成。Copilot CLI 还提供适用于较大任务的命令：

- `/fleet`可以将独立子任务分配给多个子智能体，并并行运行。
- `/worktree`可以为独立任务创建隔离的 Git 工作树。
- `/delegate`可以将任务发送给 Copilot cloud agent，由其异步工作，并可能打开拉取请求。

这些命令是可选的，因为它们可能创建额外的工作树或远程工作。尝试它们之前，请先从一个新建的、范围明确的任务开始，并通过常规工作流审查结果。如果想深入了解异步智能体工作，请继续学习[cloud agent 研讨会][cloud-workshop]。

## 总结和后续步骤

使用 Copilot CLI 中的斜杠命令，可以配置工具、共享会话并了解后台运行情况。在本课中，你：

- 使用 `/context`和 `/compact`了解了 Copilot 如何管理对话上下文。
- 使用 `/model`浏览了可用模型。
- 了解了 `/share`如何导出或共享会话。
- 探索了并行工作、工作树以及委派给 cloud agent 的可选命令。

Copilot CLI 中还有更多斜杠命令可供探索！让我们通过[回顾所学内容][next-lesson]以及一些继续学习的后续步骤来结束旅程。

## 资源

- [Copilot CLI 命令参考][cli-reference]
- [Copilot CLI 上下文管理][context-management]
- [关于 Copilot cloud agent][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
