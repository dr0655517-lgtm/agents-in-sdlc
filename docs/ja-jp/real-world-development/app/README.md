---
slug: ja-jp/real-world-development/app
title: "GitHub Copilot app"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

**[GitHub Copilot app](https://docs.github.com/copilot/concepts/agents/github-copilot-app)** は Copilot CLI を基盤とするデスクトップ アプリケーションで、エージェント主導の開発を集中的な 1 つのワークスペースで実現します。エージェント セッションの並行実行、セッション モードの切り替え、共有キャンバス、GitHub Issue とプル リクエストのネイティブ管理機能を備えています。さらに **Agent Merge** を使うと、プル リクエストのリベース、レビュー フィードバック、継続的インテグレーション (CI) の修正、マージを進められます。

このワークショップでは、Tailspin Toys の一連の開発ワークフローに沿って進めます。

1. プロジェクトを準備し、アプリをインストールしてリポジトリを接続し、ワークスペースと用意されたバックログを確認します。
2. 星評価の小さな変更を行い、ブラウザーでレビューして、最初のプル リクエスト (PR) を手動でマージします。
3. フィルターの Issue から始めて、**Plan** モードで実装方法を決め、**Autopilot** モードで作成し、**Interactive** モードでレビューします。
4. リポジトリのインストラクションを更新し、フィルター機能の作業に適用します。
5. 既存の `quality-checks` スキルをカスタマイズして、プロジェクトのチェックを実行します。
6. Playwright Model Context Protocol (MCP) サーバーを追加し、ブラウザーでフィルター機能を試します。
7. QA カスタム エージェントを作成し、要件、テスト カバレッジ、検証結果をレビューします。
8. フィルター機能全体の変更をレビューし、2 つ目の PR に Agent Merge を使います。
9. キャンバスの利用可否を確認してから、Database Explorer を使い、リポジトリに保存するトリアージ キャンバスを作成してテストします。必要な機能を利用できない場合は、ブロッカーを記録し、読み取り専用の代替手段を使うか、まとめの演習に進みます。

ワークショップの焦点を絞るため、2 つの PR を作成します。1 つ目は星評価、2 つ目はフィルター機能、インストラクションの更新、スキルの更新、QA プロファイル、テストを含みます。それぞれ更新済みの `main` から開始します。フィルター機能と品質ワークフローでは、1 つのセッション、worktree、ブランチを共有するため、各ツールを学びながら作業を引き継げます。最後のキャンバス演習は同じセッションで行い、PR ワークフローを繰り返さずに、共有画面の作成とテストに集中します。

## レッスン

| レッスン | トピック | 説明 |
|--------|-------|-------------|
| [0. 前提条件][ex0] | セットアップ | Node.js をインストールし、Tailspin Toys プロジェクトの自分用コピーを作成します |
| [1. Copilot app のインストール][ex1] | セットアップ | アプリをインストールしてプロジェクトを接続し、ワークスペースを確認します |
| [2. 星評価の追加: 小さな改善][ex2] | 最初の変更 | 既存の評価と未評価時の表示を追加し、PR 1 をマージします |
| [3. エージェント モード: Plan と Autopilot][ex3] | エージェント モード | Issue から機能を計画し、Autopilot で構築して、Interactive モードでレビューします |
| [4. カスタム インストラクションで Copilot をガイドする][ex4] | コンテキスト | インストラクションを確認して更新し、フィルター機能に適用します |
| [5. quality-checks スキルをカスタマイズして使う][ex5] | 繰り返し可能なチェック | 既存のスキルを確認し、レポート形式を変更して実行します |
| [6. Playwright MCP で機能を検証する][ex6] | ブラウザーによる確認 | Customize から MCP を構成し、フィルターの動作を確認します |
| [7. QA エージェントを作成して使う][ex7] | 要件とテスト カバレッジ | 専門プロファイルを作成して選択し、最終的な検証結果を集めます |
| [8. 機能の PR を作成してマージする][ex8] | レビューとマージ | フィルター機能、インストラクション、スキル、QA プロファイル、テストをレビューし、2 つ目の PR に Agent Merge を使います |
| [9. キャンバスを確認して作成する][ex9] | コラボレーション | Database Explorer を使い、リポジトリに保存するトリアージ キャンバスを作成してテストします |
| [10. まとめと次のステップ][ex10] | まとめ | ワークフロー、成果物、追加リソースを確認します |

## 前提条件

ワークショップに参加する前に、次のものを用意してください。

- [ ] 有効な **Copilot Student、Pro、Pro+、Business、Enterprise** プランを利用できる GitHub アカウント
- [ ] **macOS、Linux、Windows** を実行するコンピューター
- [ ] コンピューターに[インストールされた Git][install-git]

> [!TIP]
> 有料プランを利用していませんか？認証済みの学生は [GitHub Education][callout-student-plan-education] から GitHub Copilot を無料で利用できます。**Copilot Student** プランには、このワークショップで使うエージェント、MCP、コード レビュー、Copilot CLI の機能が含まれているため、どのハーネスも完了できます。

> [!NOTE]
> Copilot app は Codespace ではなく自分のコンピューターで動作します。[前提条件の演習][ex0]では、アプリをインストールする前に Node.js をインストールして、プロジェクトの自分用コピーを作成します。

> [!NOTE]
> Copilot Business または Copilot Enterprise を使用している場合、管理者が **GitHub Copilot app** ポリシーを有効にしておく必要があります。これは Copilot CLI ポリシーとは別の設定です。

## はじめに

**[前提条件から開始 →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-install-copilot-app/
[ex2]: 2-add-star-rating/
[ex3]: 3-agent-modes/
[ex4]: 4-custom-instructions/
[ex5]: 5-agent-skills/
[ex6]: 6-mcp-playwright/
[ex7]: 7-qa-agent/
[ex8]: 8-create-pull-request/
[ex9]: 9-canvases/
[ex10]: 10-review/
[install-git]: https://github.com/git-guides/install-git
[callout-student-plan-education]: https://github.com/education/students
