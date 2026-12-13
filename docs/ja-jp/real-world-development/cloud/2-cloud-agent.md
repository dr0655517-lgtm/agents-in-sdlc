---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム インストラクション][previous-lesson] |
|:--|

技術的負債に悩む組織は少なくありません。未解決のセキュリティ問題、更新が必要なレガシ コード、実装する時間がなくバックログに残った機能リクエストなどがあります。GitHub Copilot cloud agent は、コードの更新や機能の追加などのタスクを自律的に実行できます。作業が終わると、人間の開発者がレビューできるドラフト PR を作成します。面倒な作業を任せて開発を加速し、開発者はより大きな課題に集中できます。

Copilot cloud agent を使って、次の内容を学習します。

- コード生成環境のカスタマイズ。
- 安全な操作の確認。
- 範囲を明確にした Issue の重要性。
- Copilot への Issue の割り当て。

## シナリオ

Tailspin Toys には解決したい技術的負債があります。サイトの初期バージョンを作った請負業者はドキュメントを残しておらず、最初の作業として、アプリケーション内のすべてのエクスポートされた関数に TSDoc のドキュメント コメントを追加したいと考えています。

さらに、デザイン チームはゲームを見つけやすくしたいと考えています。各ゲームの詳細ページに、同じカテゴリに属するほかのゲームを表示し、利用者が閲覧を続けられるようにします。まだ仕上がった実装は必要なく、UX の受け入れテストに使える状態を求めています。この作業は現在ブロッカーですが、より優先度の高い Issue もあります。

このようなタスクは優先順位が下がりやすく、Copilot cloud agent に任せるのに適しています。非同期で作業させれば、開発者は別の作業に集中し、後から戻って結果をレビューできます。

## GitHub Copilot cloud agent の概要

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同様にバックグラウンドでタスクを実行できます。人間の開発者と同じように、[GitHub Issue を Copilot に割り当てる][assign-issue]など、複数の方法で作業を依頼できます。割り当てると、Copilot は進行状況を追跡するドラフト プル リクエストを作成し、環境をセットアップしてタスクに取り組みます。作業中も完了後もセッションを確認できます。レビューの準備ができると、プル リクエストで通知が届きます。

## 範囲を明確にしたインストラクションの重要性

GitHub Copilot に魔法はありません。考える作業を省略できるわけではありません。一見簡単な操作でも、詳しく調べると複雑な場合があります。[Copilot cloud agent に依頼するタスクの範囲][cloud-agent-best-practices]を慎重に決めてください。AI ペア プログラマーとして、段階的に進め、学び、試し、適応させます。生成 AI を加えても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム インストラクション

前の演習ではカスタム インストラクションと、その使い方を確認しました。カスタム インストラクションの演習をすでに完了した場合は `.github/copilot-instructions.md` が機能することを確認済みです。まだの場合は、cloud agent に作業を依頼する前に、このリポジトリのインストラクション ファイルを読み取り専用で確認してください。後で影響を確認できます。

リポジトリの GitHub Web UI または起動済みの Codespace で、次のファイルを開きます。

- `.github/copilot-instructions.md` - **Code standards** セクション、特に TypeScript の規約と TSDoc ドキュメント コメントの要件を確認します。
- `.github/instructions/unit-tests.instructions.md` - `applyTo` フロントマターで、`**/*.test.ts` ファイルに指示が適用されることを確認します。

次のセクションで `Code lacks documentation` Issue を cloud agent に割り当てると、作成されたプル リクエストで TSDoc コメント、TypeScript の規約、コメント ヘッダーを確認できます。これらの指示は後の演習で PR をレビューするときにもう一度確認します。

## Copilot cloud agent の開発環境をセットアップする

誰がコードを書く場合でも、通常は環境の準備とスクリプトの実行が必要です。SWE と同じようにタスクを実行する Copilot に依頼する場合も同様です。

Cloud agent は作業環境に [GitHub Actions][github-actions] を使います。`.github/workflows/copilot-setup-steps.yml` に設定した[専用のセットアップ ワークフロー][setup-workflow]を作成すると、作業を始める前に必要な開発ツールと依存関係を用意できます。ラボの流れを整え、この仕組みを学べるよう、テンプレートでは設定済みです。Node.js、プロジェクトの依存関係、エンドツーエンド テスト用のブラウザー バイナリ、および単一の Astro アプリ用に移行・シードされた SQLite データベースを利用できます。

```yaml
name: "Copilot Setup Steps"

# リポジトリの Actions タブからセットアップ手順をテストできます
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # Copilot は操作用の独自トークンを受け取るため、セットアップに必要な最小限の権限を指定します
    permissions:
      # セットアップでリポジトリをクローンする場合 (依存関係のインストールなど) は `contents: read` が必要です。クローンしない場合は、セットアップ完了後に Copilot が自動でクローンします
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # Node.js を使ったフロントエンド / アプリのセットアップ (アプリ全体は Astro + Drizzle/libSQL)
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

      # 単一 Astro アプリのビルドとテスト用に、ローカル SQLite データベースを移行してシードします
      - name: Set up the database
        run: npm run db:setup
```

一般的な GitHub ワークフロー ファイルと同じ形式ですが、次の点を確認してください。

- `copilot-setup-steps` という単一のジョブがあります。Copilot がプル リクエストで作業を始める前に GitHub Actions で実行されます。
- `workflow_dispatch` トリガーがあり、リポジトリの **Actions** タブから手動で実行できます。Copilot が実行するのを待たずに、ワークフローが成功するかテストできます。

## ドキュメントを追加する

ドキュメントの重要性は広く理解されていますが、情報が古かったり、まったくなかったりするプロジェクトは少なくありません。こうした技術的負債は放置されやすく、生産性を下げ、コードベースの保守や新しい開発者の受け入れを難しくします。Copilot はドキュメントの作成を得意とするため、cloud agent に依頼するのに適したタスクです。バックグラウンドで必要なドキュメントを生成させ、後の演習で結果をレビューします。

1. 新しいブラウザー タブで github.com のリポジトリを開きます。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい Issue のダイアログを開きます。
4. **Blank issue** を選択します。
5. **Title** に `Code lacks documentation` と入力します。
6. **Description** に次のテキストを入力します。

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. **Create** を選択して Issue を作成します。
8. 右側の **Assign to Copilot** を選択して割り当てダイアログを開きます。

  ![Issue に Copilot を割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。
10. **Pull Requests** タブを選択します。
11. 新しく作成されたプル リクエスト (PR) を開きます。タイトルは `[WIP]: Code lacks documentation` のような名前になります。一覧に PR が表示されない場合は、少し待ってからブラウザーを更新してください。
12. 数分後、Copilot が todo リストを作成します。

> [!NOTE]
> Copilot が PR に todo リストを作成するまで数分かかることがあります。Copilot は先ほどのワークフローを実行して環境を作成し、プロジェクトを分析して、問題に取り組む方法を決めています。

13. リストと、実行されるタスクを確認します。
14. プル リクエストのタイムラインを下にスクロールし、Copilot が Issue の作業を開始したことを示す更新を確認します。
15. **View session** ボタンを選択します。

  ![Copilot セッションの表示](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新されたインジケーターが表示されない場合は、ウィンドウを更新してください。

16. ライブ セッションをスクロールし、Copilot が問題を解決する様子を確認します。コードを調べて状態を理解し、適切な計画を考え、コードを作成します。

この作業には数分かかります。Copilot cloud agent の主な目的は、作業を非同期で行い、ほかのタスクに集中できるようにすることです。この機能を使い、別のタスクも Copilot cloud agent に割り当ててから、アプリケーションの機能追加に取り組みます。

## ゲーム詳細ページに関連ゲームのセクションを追加する

GitHub Copilot cloud agent の利点の 1 つは、作業を分けられることです。デザイン チーム向けに関連ゲームのセクションを追加する作業は長くかからないかもしれませんが、その時間をほかのタスクに使えます。Copilot cloud agent に依頼してみましょう。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい Issue のダイアログを開きます。
4. **Blank issue** を選択します。
5. **Title** に `Show related games on the game details page` と入力します。
6. **Description** に次のテキストを入力します。

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

7. **Create** を選択して Issue を作成します。
8. 右側の **Assign to Copilot** を選択して割り当てダイアログを開きます。

  ![Issue に Copilot を割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

Issue の最初のコメントに 👀 が表示され、Copilot が作業を開始したことが分かります。

![Copilot が Issue の作業中であることを示す目の絵文字](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は 2 つ目の依頼に取り組んでいます。Copilot cloud agent は SWE と同じように作業するため、積極的に監視する必要はありません。完了後に結果をレビューします。次はカスタム エージェントの作成と使用を確認します。

## まとめと次のステップ

このレッスンでは、[GitHub Copilot cloud agent][copilot-agents] を使って Issue を割り当て、非同期で作業させる方法を学びました。技術的負債の解消、新しい機能の作成、別のフレームワークへのコード移行などを依頼できます。

この演習では、次の内容を学習しました。

- コード生成環境をカスタマイズします。
- 安全に操作する方法を確認します。
- 範囲を明確にした Issue の重要性を確認します。
- Copilot に Issue を割り当てます。

Copilot がバックグラウンドで作業している間に、次はカスタム エージェントを作成して使います。[Copilot cloud agent は MCP サーバーも使用でき][cloud-agent-mcp]、前のモジュールで確認したカスタム インストラクションも利用できます。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップ ワークフローのベスト プラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタム エージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
