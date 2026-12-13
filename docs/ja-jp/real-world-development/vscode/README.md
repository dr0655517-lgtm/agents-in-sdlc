---
slug: ja-jp/real-world-development/vscode
title: "Visual Studio Code"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

VS Code の **[GitHub Copilot Chat](https://code.visualstudio.com/docs/copilot/chat/copilot-chat)** を使うと、普段使っているコード エディターで GitHub Copilot を利用できます。Visual Studio Code と GitHub Codespaces で agent mode の Copilot Chat を使い、MCP 経由で外部ツールに接続し、カスタム エージェントを使います。Copilot はファイル、ターミナル、問題をすべて把握できるため、IDE を離れずに作業できます。

まずカスタム インストラクションを追加し、Copilot が指示に従うことを確認します。次に agent mode で UI、データ層、テストを横断するフィルター機能を実装します。続いて Playwright MCP サーバーを接続し、プル リクエストを作成する前に Copilot にブラウザーで機能をテストさせます。最後にアクセシビリティ向けのカスタム エージェントを確認して使い、エディターを離れずに Copilot の変更を監視、調整、改善します。

## 演習

| 演習 | トピック | 説明 |
|----------|-------------|-------------|
| [0. 前提条件][ex0] | セットアップ | リポジトリと Codespace を作成します |
| [1. カスタム インストラクション][ex1] | コンテキスト | VS Code でカスタム インストラクションを追加して確認します |
| [2. Agent mode][ex2] | コード生成 | agent mode でフィルター機能を作成します |
| [3. Playwright MCP][ex3] | 外部ツール | Playwright MCP サーバーでブラウザーから機能をテストします |
| [4. カスタム エージェント][ex4] | 特化型エージェント | カスタム エージェントを確認して使います |
| [5. エージェントの管理][ex5] | 監視 | エージェント セッションを監視し、指示を追加します |
| [6. 反復改善][ex6] | レビュー | ローカルで Copilot の作業をレビューし、次のステップを選びます |
| [任意: Foundry を組み込む][foundry-toolkit] | AI エージェント | VS Code と Foundry Toolkit でモデルを準備し、エージェントをデプロイしてサイトに接続します |

## 前提条件

ワークショップに参加する前に、次のものを用意してください。

- [ ] 有効な **Copilot Student、Pro、Pro+、Business、Enterprise** プランを利用できる GitHub アカウント
- [ ] GitHub Codespaces へのアクセス

> [!TIP]
> 有料プランを利用していませんか？認証済みの学生は [GitHub Education][callout-student-plan-education] から GitHub Copilot を無料で利用できます。**Copilot Student** プランには、このワークショップで使うエージェント、MCP、コード レビュー、Copilot CLI の機能が含まれているため、すべてのハーネスを完了できます。

[callout-student-plan-education]: https://github.com/education/students

## はじめに

**[演習 0: 前提条件から開始 →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-agent-mode/
[ex3]: 3-mcp/
[ex4]: 4-custom-agents/
[ex5]: 5-managing-agents/
[ex6]: 6-iterating/
[foundry-toolkit]: 7-foundry-toolkit/
