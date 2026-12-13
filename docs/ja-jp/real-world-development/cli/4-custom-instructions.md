---
title: "レッスン 4 - カスタム インストラクションで Copilot をガイドする"
description: "リポジトリのインストラクションを確認し、ドキュメント標準を追加して、フィルターのコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使うときは、コンテキストが重要です。タスクを特定の方法で進める場合、そのガイダンスを Copilot が参照できるようにします。[インストラクション ファイル][instruction-files]では、求めるコードだけでなく、その構成方法も指定できます。フィルター機能を作成したので、Copilot が参照したインストラクションを確認し、ドキュメント標準を追加してコードに適用します。

このレッスンでは、次の内容を学習します。

- リポジトリのインストラクションとパスに応じたインストラクション ファイルがエージェントに適用される方法を確認します。
- コーディング標準を守るようにインストラクション ファイルを更新します。
- インストラクション ファイルがコードに与える影響を確認します。

## シナリオ

Tailspin Toys には、開発手法に関するガイドラインと要件があります。

- コメントはコードの内容を繰り返すのではなく、意図や自明でない判断を説明します。
- `db/` と `src/lib/` のエクスポートされた関数には、目的、パラメーター、戻り値を説明する TSDoc/JSDoc を記載します。該当する場合は、挿入可能な `db` 引数についても記載します。
- 再利用可能な Astro コンポーネントには `Props` の仕様を記載し、関連するコードが変更されたときはコメントも更新します。
- 既存のフォーマットと lint のガイダンスを維持します。

インストラクション ファイルを使い、Copilot がこれらの開発方針に沿って作業できるようにします。

## インストラクション ファイル

カスタム インストラクションを使うと、コーディング スタイルや要件に関するコンテキストや希望を Copilot に伝えられます。リポジトリ全体に適用するファイルや、特定のファイル形式・タスクに向けたファイルを作成できます。

インストラクション ファイルには次の 2 種類があります。

- `.github/copilot-instructions.md` は、リポジトリに対する**すべての**リクエストで Copilot に送られます。ほとんどのリクエストに関係するプロジェクト レベルの情報を記載します。
- `.github/instructions/*.instructions.md` は、特定の言語、ファイル形式、タスクに関するガイダンスを指定します。

> [!NOTE]
> ほかのインストラクション形式への対応状況は、環境によって異なります。特定の形式を利用する前に、[カスタム インストラクションの対応状況][custom-instructions-support]を確認してください。

## このプロジェクトのカスタム インストラクションを確認する

スターター プロジェクトには、いくつかのインストラクション ファイルがすでに用意されています。変更を加える前に、既存の設定を確認します。

1. Codespace に戻ります。
2. Codespaces エディターで (ターミナルではなく) `.github/copilot-instructions.md` を開きます。
3. プロジェクトの簡単な説明とコーディング ガイダンスを確認します。このインストラクションは、このリポジトリで Copilot を使うすべてのやりとりに適用されます。
4. `.github/instructions` フォルダーを開いて内容を確認します。Astro ファイル、Drizzle データ層、テストなどのインストラクションがあります。
5. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドが、適用対象のファイルを決める glob です。
6. `.github/instructions/drizzle.instructions.md` を開き、ほかのインストラクション ファイルや既存のプロジェクト ファイルへのリンクを確認します。これにより、大きな指示を再利用できる小さなファイルに分け、Copilot に参考例を示せます。

## チームのガイダンスに合わせてインストラクションを更新する

既存のファイルは出発点として適切ですが、まだ不足があります。中心となる `copilot-instructions.md` を変更し、新しく生成される TypeScript に TSDoc コメントを追加するよう指示します。

1. `.github/copilot-instructions.md` で、35 行目付近にある **Code formatting guidance** セクションを探します。
2. 最後の箇条書きとして次の行を追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

ファイルは自動的に保存されます。

## 更新したガイダンスを使う

Copilot CLI は会話の開始時にリポジトリのインストラクションを読み込みます。更新したインストラクションを使うには、機能のコンテキストを保ったまま会話を終了して再開します。

1. フィルター機能の会話が開いている場合は `/exit` を入力して終了します。Copilot CLI は会話を自動的に保存します。
2. リポジトリのルートで `game-filters-cli` ブランチに切り替えた状態で、保存した会話を再開します。

   ```bash
   copilot --resume
   ```

   プロンプトが表示されたら、フィルターの会話を選択し、`game-filters-cli` ブランチがチェックアウトされていることを確認します。
3. Copilot に更新したガイダンスを適用するよう依頼します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. `/diff` を入力し、変更された TypeScript ファイルを確認します。追加された TSDoc コメントがコードを正確に説明していることを確認します。

## まとめと次のステップ

Copilot CLI がインストラクション ファイルからコンテキストを取得する方法を確認し、機能に新しい標準を適用しました。

- リポジトリのインストラクションとパスに応じたインストラクション ファイルがエージェントに適用される方法を確認しました。
- コーディング標準を守るようにインストラクション ファイルを更新しました。
- インストラクション ファイルがコードに与える影響を確認しました。

次は再利用可能な `quality-checks` スキルを[カスタマイズして実行][next-lesson]し、lint とテストが一貫して実行されるようにします。

## リソース

- [Copilot CLI にカスタム インストラクションを追加する][instruction-files]
- [カスタム インストラクションの対応状況][custom-instructions-support]
- [カスタム インストラクションを作成するためのベスト プラクティス][instructions-best-practices]
- [インストラクション ファイルのコレクション Awesome Copilot][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
