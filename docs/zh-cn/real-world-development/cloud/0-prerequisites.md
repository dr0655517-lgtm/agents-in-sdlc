---
title: "练习 0：前置条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

开始 Copilot cloud agent 练习前，需要先完成准备。你将创建自己的 Tailspin Toys 仓库副本，并启动可用于编辑说明文件和审查 cloud agent 工作成果的 [codespace][codespaces]。

## 设置实验仓库

要为将创建的代码建立仓库副本，请从[模板][template-repository]创建一个实例。新实例包含实验所需的全部文件，你将在练习过程中使用它。

1. 在新的浏览器窗口中打开 [Tailspin Toys 模板][tailspin-template]。
2. 在实验仓库页面选择 **Use this template** 按钮，然后选择 **Create a new repository**，创建自己的仓库副本。

    ![使用此模板按钮](../../../_images/ex0-use-template.png)

3. 如果你正在参加由 GitHub 或 Microsoft 主持的研讨会，请按照导师提供的说明操作。否则，请在你有权访问 GitHub Copilot 的组织中创建新仓库。

    ![输入仓库模板设置](../../../_images/ex0-repository-settings.png)

4. 记下创建的仓库路径（**组织或用户名/仓库名**），后续实验会用到它。

## 创建 codespace

接下来，使用 codespace 完成实验练习。

[GitHub Codespaces][codespaces]是一种基于云的开发环境，可让你直接在浏览器中编写、运行和调试代码。它提供功能齐全的 IDE，并支持多种编程语言、扩展和工具。

1. 打开新创建的仓库。
2. 选择绿色的 **Code** 按钮。

    ![选择 Code 按钮](../../../_images/ex0-code-button.png)

3. 选择 **Codespaces**选项卡，然后选择 **+** 按钮创建新的 Codespace。

    ![创建新的 codespace](../../../_images/ex0-create-codespace.png)

codespace 的创建可能需要几分钟，但仍比手动安装所有服务快得多！你可以利用这段时间探索 GitHub Copilot 的其他功能，我们将在下文继续介绍。

> [!CAUTION]
> 后续练习中会再次使用该 codespace。现在请将其保留在浏览器标签页中打开。

> [!NOTE]
> 本研讨会设计用于 codespace 或本地 [dev container][dev-containers]中运行。二者都能确保环境已安装顺利完成所需的全部前置条件。如果想在本地运行，请在 VS Code 中打开克隆的仓库，并在提示时选择 **Reopen in Container**；VS Code 会构建与 codespace 相同的 dev container。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## 总结

恭喜，你已创建实验仓库的副本！你也已开始创建 codespace；后续将与 Copilot cloud agent 协作时使用它。

## 下一步

让我们添加 cloud agent 要遵循的自定义说明。继续学习[练习 1 - 自定义说明][next-lesson]。

## 资源

- [GitHub Codespaces 概述][codespaces]
- [从模板创建仓库][template-repository]
- [开始使用 Codespaces][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[next-lesson]: ../1-custom-instructions/
