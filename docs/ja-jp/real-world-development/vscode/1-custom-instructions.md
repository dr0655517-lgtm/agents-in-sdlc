---
title: "演習 1 - カスタム インストラクション (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Agent mode →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。タスクを特定の方法で進める必要がある場合や、Copilot に知っておいてほしい背景情報がある場合は、そのコンテキストを参照できるようにします。[インストラクション ファイル][instruction-files]を使うと、コード生成の「何を」だけでなく「どのように」も指示できます。

この演習では、次の内容を学習します。

- リポジトリのカスタム インストラクションとパスに応じたインストラクション ファイルを使い、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準を Copilot に伝える方法を確認します。
- 既存のインストラクションに従って、フィルター用の最初のデータ スライス (publishers ヘルパー) を作成します。
- `.github/copilot-instructions.md` にリポジトリ全体に適用する標準を追加します。
- 同じプロンプトを再実行し、生成されたコードが新しい標準に従うことを確認します。
- 次の演習で Copilot が更新したガイダンスを使えるよう、インストラクションとフィルター用の変更を `main` にコミットします。

> [!CAUTION]
> 生成されたコードが、指定したすべての標準に従うとは限りません。Copilot は確率的に動作します。この演習では、生成結果を文字単位で一致させるのではなく、インストラクションを更新した後の傾向の変化を確認します。

## インストラクション ファイル

### シナリオ

Tailspin Toys には、開発手法に関するガイドラインと要件があります。

- データ層には必ずユニット テストを用意します。
- UI はダーク モードで、現代的な見た目にします。
- コードには TSDoc のドキュメント コメントを追加します。
- 各ファイルの先頭に、ファイルの役割を説明するコメント ブロックを追加します。

インストラクション ファイルを使い、Copilot がこれらの開発方針に沿って作業できるようにします。

### カスタム インストラクション

カスタム インストラクションは、コーディング スタイルや要件に関するコンテキストや希望を Copilot に伝えます。コーディング規約、ライブラリ、含めたいコメントの種類を指定し、より適切な提案やコード スニペットを得るのに役立ちます。リポジトリ全体に適用するファイルや、特定の種類のファイルに限定したファイルを作成できます。

インストラクション ファイルには次の 2 種類があります。

- `.github/copilot-instructions.md` は、リポジトリに対する**すべての**リクエストで Copilot に送られます。技術スタック、開発中の内容、ベスト プラクティスなど、ほとんどのリクエストに関係するプロジェクト レベルの情報を記載します。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイルの種類に関するガイダンスを指定します。TypeScript や Astro などの言語、UI コンポーネントの作成、ユニット テストの追加などに使えます。

> [!NOTE]
> IDE で作業する場合、インストラクション ファイルは Copilot Chat のコード生成にのみ使われ、コード補完や次の編集候補には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、リポジトリ レベルのインストラクションと、`applyTo` フロントマターで対象を指定した `*.instructions.md` ファイルの両方を使います。
>
> Copilot は AGENTS.md や CLAUDE.md など、ほかの標準のインストラクション ファイルにも対応しています。[対応するインストラクション ファイル][custom-instructions-support]を参照してください。

### インストラクション ファイルを管理するためのベスト プラクティス

この演習では、インストラクション ファイルの作成方法を詳しく説明しません。サンプル プロジェクトには、代表的な構成例が含まれています。基本的には、次の点を意識してください。

- `copilot-instructions.md` には、プロジェクトの説明、構成、全体的なコーディング標準など、プロジェクト レベルのガイダンスを記載します。
- `*.instructions.md` には、ユニット テスト、Astro コンポーネント、データ層など、特定のファイル形式やタスクに関する指示を記載します。
- 自然な言葉を使い、明確なガイダンスとコードの良い例・悪い例を示します。

インストラクション ファイルの使い方に唯一の正解はありません。プロジェクトやシナリオに合わせて試し、調整してください。

> [!TIP]
> GitHub Copilot を使うプロジェクトには、充実したインストラクション ファイルを用意することをお勧めします。このプロジェクトには、[UI 更新][ui-instructions]や [Astro][astro-instructions] など、さまざまなタスク向けのファイルがあります。
>
> Copilot にインストラクション ファイルを作成させることもできます。VS Code では **Configure Chat → Generate Agent Instructions**、Copilot CLI では `/init` など、利用する環境によって方法が異なります。必要な場合は、その環境のレッスンで説明します。
>
> テンプレートや出発点を探していますか？インストラクション ファイル、カスタム エージェント、その他のリソースをまとめた [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム インストラクション ファイルを確認する

このリポジトリに含まれるインストラクション ファイルを確認します。中心となる `copilot-instructions.md` と、各種タスク向けの `*.instructions.md` ファイルがあります。エディターまたは GitHub Web UI で開いてください。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの簡単な説明や **Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** 内の **GitHub Actions Workflows** のガイダンスにも注目してください。これらは Copilot を使うすべてのやりとりに適用されます。
3. `.github/instructions` フォルダーを開きます。Astro ファイル、Drizzle データ層、テストなどのインストラクションがあります。
4. `.github/instructions/unit-tests.instructions.md` を開きます。`applyTo` フィールドは、インストラクションを適用するファイルを決める glob です。この例では `**/*.test.ts` に一致する TypeScript のテスト ファイルが対象です。
5. このプロジェクトでユニット テストを作成する際の指示を確認します。
6. `.github/instructions/drizzle.instructions.md` の末尾を確認します。`unit-tests.instructions.md` などの別のインストラクション ファイルや、プロジェクト内の既存ファイルへのリンクがあります。パスはリポジトリのルートではなく、インストラクション ファイルからの相対パスです。大きな指示を再利用できる小さなファイルに分け、Copilot に参考例を示す方法を確認してください。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはプロジェクトのコーディング標準が記載されていますが、コード内のドキュメントに関する要件はまだありません。次の手順で、TSDoc のドキュメント コメントとファイル ヘッダーのルールを追加します。

## 変更用のブランチを作成する

ここではベスト プラクティスに沿って、変更用のブランチを作成します。

1. 前の演習で使った Codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
3. 次のコマンドを実行してブランチを作成し、切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## インストラクションを更新する前に Copilot Chat を使う

> [!TIP]
> **Copilot Chat を開く**
>
> 次の演習を始める前に Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を始めます。モードとモデルの選択は演習によって異なるため、必要な場合は各手順で説明します。

インストラクションの効果を確認するため、まず現在のファイルを使ってプロンプトを送ります。その後インストラクションを更新し、同じプロンプトをもう一度送って違いを確認します。

1. 前の演習で使ったエディターのタブを閉じ、Copilot が必要なコンテキストだけを使うようにします。
2. `src/lib/publishers.ts` を開き、ヘルパーを配置する場所を Copilot に示します。
3. Chat ビューのエージェント選択メニューから **Agent** を選択し、Copilot がファイルを変更できるようにします。

   ![Chat ビューのエージェント選択を示すスクリーンショット。](../../../_images/shared-chat-mode-selector.png)

4. 次のプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot はプロジェクトを調べてコードを更新します。ヘルパー ファイルとテストの両方を変更する場合があります。
6. 提案されたヘルパーは、最初の引数として `db` クライアントを受け取る型付き関数で、型付きの発行者配列を返します。これは `src/lib/*.ts` に適用される `.github/instructions/drizzle.instructions.md` のデータ層規約によるものです。
7. 生成されたコードには、TSDoc のドキュメント コメントとファイル レベルのコメント ヘッダーが**ない**ことを確認します。

> [!CAUTION]
> Copilot は確率的に動作するため、インストラクションがなくてもドキュメント コメントを追加する場合があります。その場合も問題ありません。インストラクションを更新した後に動作が一貫することが、この演習の目的です。

## 新しいリポジトリ標準を追加する

`.github/copilot-instructions.md` は、プロジェクト全体の情報を Copilot に伝えるためのファイルです。コード提案の質を高めるため、リポジトリのコーディング標準を更新します。

1. `.github/copilot-instructions.md` を開き直します。
2. 27 行目付近にある **Code formatting requirements** セクションを探します。コーディング標準は記載されていますが、コード内のドキュメントに関するルールがありません。
3. 次の Markdown を既存の標準の直後に追加し、ファイル コメント ヘッダーと TSDoc のドキュメント コメントを Copilot に指示します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> インストラクション ファイルはリポジトリ レベル (`.github/copilot-instructions.md`) に作成して全般的に適用することも、言語やタスクに応じて `*.instructions.md` として作成することもできます。今回追加したドキュメント コメントのような、プロジェクト全体の標準にはリポジトリ レベルのファイルが適しています。

## プロンプトを再実行して変更を確認する

1. Copilot Chat に戻り、**New Chat** を選択して会話を新しくします。
2. `src/lib/publishers.ts` を選択し、Copilot の対象ファイルを指定します。
3. 前と**同じプロンプト**を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 提案されたファイルの先頭に、次のようなコメント ブロックが追加されていることを確認します。

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 関数に次のような TSDoc コメントが追加されていることを確認します。

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

新しいプロジェクト標準に従うよう Copilot をガイドし、次の演習で使うコードを更新しました。

## インストラクションをコミットしてブランチをプッシュする

インストラクション ファイルは、ほかのアセットと同じようにソース管理で管理します。変更をコミットしてブランチをリポジトリにプッシュします。

1. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
2. 次のコマンドでインストラクションとヘルパーの変更を確認します。

   ```bash
   git status
   ```

3. インストラクションと、Copilot がヘルパーの土台として変更したファイルをステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # git status に追加の変更 (テストなど) が表示される場合は、それらのファイルも追加します。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. ブランチをリポジトリにプッシュします。

   ```bash
   git push -u origin custom-instructions
   ```

## プル リクエストを作成してマージする

ブランチをプッシュしたら、バックログにあるドキュメント標準の Issue に関連付けたプル リクエストを作成します。GitHub のツールを使えるようにプロジェクトが接続されているため、Copilot に Issue を探して、Issue を完了する PR を作成するよう依頼できます。

> [!NOTE]
> この演習では、Copilot が初めて GitHub 上の操作を行います。プロジェクト テンプレートでは GitHub のツールがあらかじめ接続されています。Copilot が初めてツールを使うとき、VS Code で GitHub へのサインインを求められることがあります。画面の指示に従ってください。この接続方式 (Model Context Protocol) は後の演習で学びます。

1. Codespace で Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) を押して Copilot Chat ビューを開き、エージェント選択メニューで **Agent** が選択されていることを確認します。
3. インストラクション ファイル更新の Issue を探し、現在のブランチから PR を作成するよう Copilot に依頼します。PR にはインストラクションの更新と、新しい publishers ヘルパーの土台の両方を記載します。

   ```
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot が Issue を探して PR を作成します。
5. Copilot が GitHub 操作の **Allow** を求めたら、コマンドを確認して必要に応じて許可します。
6. PR が作成されたら、次のプロンプトでマージし、ブランチを `main` に戻すよう依頼します。

   ```
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. Copilot が GitHub 操作やシェル コマンドの **Allow** を求めたら、コマンドを確認して必要に応じて許可します。

GitHub Copilot のサポートを受けてプル リクエストを作成し、マージできました。

## まとめと次のステップ

このプロジェクトで Copilot がインストラクション ファイルからコンテキストを取得する方法を確認し、VS Code の Copilot Chat を使って次の作業を行いました。

- 既存のインストラクションを使ってコード生成プロンプトを送り、Copilot の出力を確認しました。
- `.github/copilot-instructions.md` に新しい標準を追加しました。
- 同じプロンプトを再送信し、生成されたコードが標準に従うことを確認しました。
- インストラクションとヘルパーの土台を `main` にコミットし、次の演習で使えるようにしました。

次は [agent mode][next-lesson] を使い、Copilot がコードベース全体に機能を追加するようインストラクションを適用します。

## リソース

- [GitHub Copilot のカスタマイズに使うインストラクション ファイル][instruction-files]
- [カスタム インストラクションを作成するためのベスト プラクティス][instructions-best-practices]
- [Copilot のカスタム インストラクションを改善する 5 つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot の個人用カスタム インストラクション][personal-instructions]
- [インストラクション ファイルのコレクション Awesome Copilot][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
[awesome-copilot]: https://github.com/github/awesome-copilot
