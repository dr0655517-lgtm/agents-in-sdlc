---
title: "レッスン 10 - まとめと次のステップ"
description: "Copilot CLI のワークフロー、2 つのプル リクエスト、再利用可能なカスタマイズ、追加リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

GitHub Copilot CLI を使い、Tailspin Toys で一連の開発ワークフローに取り組みました。

- Codespace を準備し、Copilot CLI をインストールして、プロジェクトを確認し、用意されたフィルターの Issue を見つけました。
- 星評価を追加し、転送ブラウザーで結果をレビューして、最初のプル リクエスト (PR) を手動でマージしました。
- フィルターの Issue から始め、Plan モードで実装方法を決め、Autopilot モードで作成し、Interactive モードでレビューしました。
- カスタム インストラクションでエージェントをガイドし、既存の `quality-checks` スキルをカスタマイズして、ユニット テスト、lint、型チェックを実行しました。
- Playwright Model Context Protocol (MCP) サーバーを追加し、実際のブラウザーでフィルター機能を試しました。
- 品質保証 (QA) カスタム エージェントを作成して選択し、要件、テスト カバレッジ、スキルの結果、ブラウザーでの検証結果を確認しました。
- フィルター機能全体の変更をレビューし、Agent Merge によるマージを許可しました。
- コンテキスト、モデル、共有、cloud agent への任意の委任に使うスラッシュ コマンドを確認しました。

## リリースしたもの

このワークショップでは、更新済みの `main` からそれぞれブランチを作り、2 つの PR を作成しました。

1. **星評価:** 既存の `starRating` と未評価の場合の明示的な表示をゲーム カードに追加しました。
2. **フィルター機能と品質ワークフロー:** フィルター機能を実装し、インストラクションを更新して機能に適用し、`quality-checks` のレポートをカスタマイズし、QA プロファイルと関連テストを追加しました。

フィルター機能の計画から PR 作成まで、同じ会話とブランチを使いました。ワークショップを簡略化するため、すべての作業を 1 つの PR にまとめました。

## さまざまな検証方法

自動テスト、自分で行うブラウザー確認、MCP を通じた Copilot のブラウザー確認など、複数の方法でコードを検証しました。`quality-checks` スキルはユニット テスト、lint、型チェックを実行し、新しい形式でレポートしました。QA はこれらの結果に要件とテスト カバレッジのレビューを加え、PR 前の確認をまとめました。

追加したテストで実際の不足を補う必要があります。QA の実行で追加テストが不要と判断される場合もあります。マージを許可する前にコードと根拠をレビューし、変更後は関係する検証結果を更新してください。

## ベスト プラクティス

Copilot に与えるコンテキストとツールが、作業結果に影響します。このワークショップでは、インストラクションを更新し、スキルをカスタマイズし、QA プロファイルを作成し、MCP サーバーを構成しました。これらのカスタマイズを会話間で再利用し、チームのニーズに合わせて調整してください。インストラクションは標準を設定し、スキルは繰り返し可能なタスクを記述し、カスタム エージェントは専門的な役割を定義し、MCP サーバーは外部ツールに接続します。エージェントの要約だけでなく、実際の変更とツールの結果を確認してください。

タスクに応じて**モードとモデル**を選択します。実装前に方針を考えるには **Plan**、範囲を絞った変更に関わり続けるには **Interactive**、明確な範囲のタスクを任せるには **Autopilot** を使います。定型的な編集には高速なモデルを、複雑な作業にはより高性能なモデルを選びます。

インフラストラクチャと同じように、コンテキストも重要です。何を作るか、なぜ必要か、どのように作るかを明確に伝えると、出力が大きく変わります。

## さらに確認する

中心的なワークフローを学びました。Copilot CLI には、ほかにも便利な機能があります。

- `/review` でコード レビュー エージェントに変更を分析させます。
- `/rubber-duck` で問題を説明し、別の視点を得ます。
- `/fleet` で独立したサブタスクを並行して調整します。
- `/worktree` で別のタスクを分離します。
- `/delegate` で Copilot cloud agent にタスクを送ります。

## 次のステップ

どのツールも、使い続けることが上達への近道です。運用コードや趣味のコード、何年も作ろうと思っていた小さなアプリなどで試してください。学んだことをチームで共有し、ほかのメンバーからも学びましょう。ドキュメントも引き続き確認してください。

ターミナルから Tailspin Toys を拡張する場合は、任意の[Foundry Backer Concierge シリーズ][foundry]に進みます。別の環境も確認する場合は、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、または [Copilot cloud agent ワークショップ][cloud]を参照してください。

## リソース

- [GitHub Copilot CLI について][about-cli]
- [Copilot CLI コマンド リファレンス][cli-reference]
- [Copilot CLI をカスタマイズする][customize-cli]
- [Copilot CLI でプル リクエストを管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
