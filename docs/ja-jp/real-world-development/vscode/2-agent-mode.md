---
title: "演習 2 - Copilot Agent Mode で機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリケーションの簡単な更新でも、通常は複数のファイルを変更し、テストを実行する必要があります。開発者は、関連ファイルを探し、変更を加え、テストを実行して問題を調査し、変更を忘れたファイルを見つけ、再び更新するという作業を繰り返します。

このような作業に Copilot Agent Mode を使えます。

Copilot Agent Mode は IDE 内でより自律的に作業します。開発者と同様に、最初にプロジェクトの構成を調べ、必要なファイルを更新し、テストなどのタスクを実行して、見つかった問題を自動的に修正します。Agent Mode を使って、Web サイトに機能を追加しましょう。

> [!NOTE]
> 名前は似ていますが、agent mode と cloud agent は異なる用途向けに作られています。Agent mode は IDE 内で作業し、すばやいフィードバックとやりとりを可能にします。Cloud agent はチーム メンバーのように非同期で作業し、Issue やプル リクエストを通じてやりとりします。

この演習では、次の内容を学習します。

- Copilot Agent Mode がプロジェクトを調べ、関連ファイルを特定し、複数ファイルを連携して変更する方法。
- GitHub Copilot Agent Mode を使って UI とデータ層にまたがる機能を実装する方法。
- コードベースにマージする前に、Copilot Agent Mode が生成した変更とテストをレビューする方法。

## シナリオ

ゲームの一覧が増えてきたため、カテゴリや発行者で絞り込めるようにします。前の演習で追加した publishers ヘルパーを使い、Copilot Agent Mode で残りのデータ層、UI、テストを完成させます。

## Tailspin Toys Web サイトを実行する

変更を加える前に、Tailspin Toys Web サイトの現在の機能を確認します。

この Web サイトは、開発者をテーマにしたボードゲームのクラウドファンディング プラットフォームです。ゲーム一覧と各ゲームの詳細を表示します。単一の Astro アプリで、ビルド時にページを静的 HTML として生成します。ページは frontmatter 内で Drizzle ORM を使ってローカル SQLite データベースを直接検索します。別のバックエンド API やクライアント側 UI フレームワークはありません。再利用可能なデータアクセス ヘルパーは `src/lib/` に置き、インタラクティブな動作には標準 DOM API を使う小規模で範囲を限定した Astro `<script>` を使います。

### Web サイトを起動する

単一の Astro 開発サーバーを起動する `npm run dev` タスクが用意されています。次の手順で Codespace から実行します。

1. 前の演習が終わったら `main` に戻っているはずです。Codespace に戻ります。
2. Codespace のターミナルを開き、<kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押します。
3. フィルター機能用のブランチを作成して切り替えます。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドを実行して Web サイトを起動します。

   ```bash
   npm run dev
   ```

   Astro の開発サーバーが起動すると、次のような URL が表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` を開くダイアログが表示された場合は、**x** を選択して閉じます。

5. ターミナルに表示された Astro サーバーのアドレス `http://localhost:4321` を、<kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら選択して、Web サイトを開きます。

> [!NOTE]
> Codespace のターミナルから localhost URL のリンクを選択すると、`https://<your-codespace-name>-4321.app.github.dev/` に自動的にリダイレクトされます。これは Codespace の Web サーバーに接続するプライベート トンネルです。

### Web サイトを確認する

サイトを起動したら、機能を確認します。

- **ホーム ページ**: タイトル、画像、説明を含むボードゲームの一覧を表示します。
- **ゲーム詳細ページ**: ゲームを選択すると、タイトル、説明、発行者、カテゴリなどの詳しい情報が表示されます。

## Copilot でバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 次の演習を始める前に Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を始めます。モードとモデルの選択は演習によって異なるため、必要な場合は各手順で説明します。

Web サイトは動作しますが、機能を追加したいと考えています。まずバックログを確認しましょう。テンプレートからプロジェクトを作成したときに、Issue のバックログも自動的に用意されています。GitHub Copilot に内容を表示させます。

1. Chat ビューのエージェント選択メニューで **Agent** を選択します。**Agent** エージェントは、自律的に変更を計画し、複数ファイルを編集し、ターミナル コマンドを実行してツールを呼び出します。

   ![Chat ビューのエージェント選択を示すスクリーンショット。](../../../_images/shared-chat-mode-selector.png)

2. 利用可能なモデル一覧から **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> ワークショップの作成者は、特定のモデルを推奨していません。このワークショップは Claude Sonnet 4.5 を使って作成したため、手順にも記載しています。提案の一貫性を高め、学習しやすくするためです。ただし、LLM は確率的に動作するため、提案が記載内容と異なる場合があります。これは正常な動作です。

> [!NOTE]
> LLM の確率的な性質により、Copilot が別の MCP コマンドを使う場合がありますが、タスクは同様に完了できます。

3. 次のプロンプトを Copilot に送信して、バックログの Issue を確認します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. **Continue** を選択して、すべての Issue を一覧表示するコマンドを実行します。
5. Copilot が作成した Issue の一覧を確認します。

Copilot が利用者に最も役立つ項目を優先していることを確認します。

## インストラクション ファイルを確認する

エージェントにコードを生成させる前に、Copilot にコンテキストを与えるインストラクション ファイルを確認します。Web サイトへの機能追加方法に関するコンテキストが記載された [ユーザー インターフェイス (UI) インストラクション](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md)を使います。

1. Codespace で `.github/instructions/ui.instructions.md` を開きます。
2. 機能追加の全般的なガイダンスを確認します。次の項目が含まれます。
   - アーキテクチャの概要。
   - コンポーネントの設計、テスト容易性、アクセシビリティの原則。
   - Astro、Tailwind CSS、Drizzle などのファイル形式に応じたインストラクション ファイルへのリンク。

> [!TIP]
> インストラクション ファイルから、ほかのインストラクション ファイルやプロジェクト内のファイルを参照できます。パスはインストラクション ファイルからの相対パスです。指示を再利用しやすい小さなファイルに分け、例やテンプレートを共有できます。

## フィルター機能を実装する

フィルター機能を完成させるには、少なくとも 3 か所を変更する必要があります。

- データ層 (`src/lib/`) に残りのフィルター ロジックを追加または調整します。
- フィルターの動作を確認するテストを追加または更新します。
- ゲーム一覧ページにフィルター UI を追加します。

コードベースにマージする前に、テストを実行して成功させる必要があります。Copilot Agent Mode にこれらの作業を依頼します。

1. 現在の会話を続けるか、**New Chat** を選択して新しい会話を始めます。
2. **Add Context**、**Instructions**、**ui** の順に選択し、インストラクション ファイルを追加します。

   ![UI インストラクション ファイルを選択する画面の例](../../../_images/ex3-select-instructions-file.png)

3. Chat ビューのエージェント選択メニューで **Agent** が選択されていることを確認します。

   ![Chat ビューのエージェント選択を示すスクリーンショット。](../../../_images/shared-chat-mode-selector.png)

4. モデルが **Claude Sonnet 4.5** であることを確認します。
5. 次のプロンプトを使い、バックログ内の関連 Issue に基づいて機能を実装するよう Copilot に依頼します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot がプロジェクトを調べ、データ層ヘルパー、UI、テストなど、関連ファイルを探して変更し、テストを実行する様子を確認します。

   ![Copilot がプロジェクト ファイルを調べる画面](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot はプロジェクトを探索し、ファイルを変更してテストを実行します。タスクやコードベースの複雑さによっては数分かかります。作業中、コード エディターに **Keep** と **Undo** が表示される場合があります。Copilot が完了すると、すべての変更に **Keep** または **Undo** が表示されるため、作業中に選択する必要はありません。

7. Copilot の確認に応じて **Continue** を選択し、テストを実行します。

   ![テストの実行を確認するよう Copilot Chat が求めている画面](../../../_images/ex3-agent-mode-run-tests.png)

8. Copilot がコード生成とテストを繰り返す間、処理が一時停止したり、テストが失敗したりする場合があります。タスクが完了し、エラーが検出されなくなるまで試行を繰り返すため、問題ありません。

   ![Copilot Agent Mode との会話が完了した画面](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成されたコードに問題がないか確認します。

> [!CAUTION]
> Copilot などの AI ツールが生成したコードは、必ずレビューしてください。

10. Web サイトを起動したブラウザーに戻り、新しい機能を試します。
11. 動作を確認してコードをレビューしたら、Copilot Chat ウィンドウで **Keep** を選択します。

## まとめと次のステップ

GitHub Copilot Agent Mode を使って、Tailspin Toys Web サイトに機能を追加しました。

- GitHub Copilot Agent Mode で UI とデータ層にまたがる機能を実装しました。
- Copilot Agent Mode がプロジェクトを調べ、関連ファイルを特定し、複数ファイルを連携して変更する様子を確認しました。
- コードベースにマージする前に、Copilot Agent Mode が生成した変更とテストをレビューしました。

次は [Playwright MCP サーバー][next-lesson]で機能をテストし、プル リクエストを作成します。

### ボーナス演習 - ページネーションを実装する

ゲームの一覧が増えると、ページネーションが必要になります。この演習で学んだことを使い、Copilot にページネーションの実装を依頼してください。次の点を検討します。

- 既存のインストラクション ファイルなど、プロジェクトのベスト プラクティスに従います。
- ページ サイズを利用者が選べるようにするか、固定にするかを決めます。
- 希望する実装に必要なガイダンスを、プロンプトで Copilot に伝えます。
- 変更を依頼してコンテキストを与えながら、Copilot と反復する場合があります。Copilot を使う通常のワークフローです。

## リソース

- [Copilot の ask、edit、agent mode: それぞれの役割と使い分け][choose-mode]
- [VS Code の agent mode][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
