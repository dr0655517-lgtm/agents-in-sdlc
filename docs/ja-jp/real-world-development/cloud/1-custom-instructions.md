---
title: "演習 1 - カスタム インストラクション (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: GitHub Copilot cloud agent →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。タスクを特定の方法で進める必要がある場合や、Copilot に知っておいてほしい背景情報がある場合は、そのコンテキストを参照できるようにします。[インストラクション ファイル][instruction-files]を使うと、Copilot に「何を」するかだけでなく、「どのように」行うかも伝えられます。

この演習では、次の内容を学習します。

- リポジトリのカスタム インストラクションとパスに応じたインストラクション ファイルを使い、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準を Copilot に伝える方法を確認します。
- `.github/copilot-instructions.md` にリポジトリ全体に適用する標準を追加します。

> [!NOTE]
> VS Code および CLI のハーネスとは異なり、この演習では変更の前後でプロンプトを実行しません。Copilot cloud agent は GitHub Issue に対して非同期で動作するため、リアルタイムで並べて効果を示すのは困難です。このハーネスの後半で cloud agent が作成したプル リクエストをレビューするときに、インストラクション ファイルの影響を確認します。

## インストラクション ファイル

### シナリオ

Tailspin Toys には、開発手法に関するガイドラインと要件があります。たとえば、次のとおりです。

- データ層には必ずユニット テストを用意します。
- UI はダーク モードで、現代的な見た目にします。
- コードには TSDoc のドキュメント コメントを追加します。
- 各ファイルの先頭に、ファイルの役割を説明するコメント ブロックを追加します。

インストラクション ファイルを使い、Copilot がこれらの開発方針に沿ってタスクを実行できるようにします。

### カスタム インストラクション

カスタム インストラクションは、コーディング スタイルや要件に関するコンテキストや希望を Copilot に伝えます。コーディング規約、ライブラリ、含めたいコメントの種類を指定し、より適切な提案やコード スニペットを得るのに役立ちます。リポジトリ全体、または特定の種類のファイルにインストラクションを作成できます。

インストラクション ファイルには次の 2 種類があります。

- `.github/copilot-instructions.md` は、リポジトリに対する**すべての**リクエストで Copilot に送られる単一のインストラクション ファイルです。技術スタック、開発中の内容の概要、ベスト プラクティス、全般的なガイダンスなど、ほとんどのチャットや CLI リクエストに関係するプロジェクト レベルの情報を記載します。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイルの種類に合わせて作成できます。TypeScript や Astro などの言語、UI コンポーネントの作成、ユニット テストの追加などに関するガイダンスを指定できます。

> [!NOTE]
> IDE で作業する場合、インストラクション ファイルは Copilot Chat のコード生成にのみ使われ、コード補完や次の編集候補には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、リポジトリ レベルのインストラクションと、`applyTo` フロントマターで対象を指定した `*.instructions.md` ファイルの両方を使います。
>
> Copilot は AGENTS.md や CLAUDE.md など、ほかの標準のインストラクション ファイルにも対応しています。[対応するインストラクション ファイル][custom-instructions-support]を参照してください。

### インストラクション ファイルを管理するためのベスト プラクティス

インストラクション ファイルの作成方法を詳しく説明することは、この演習の範囲外です。サンプル プロジェクトには、代表的な構成例が含まれています。基本的には、次の点を意識してください。

- `copilot-instructions.md` には、プロジェクトの説明、構成、全体的なコーディング標準など、プロジェクト レベルのガイダンスを記載します。
- `*.instructions.md` には、ユニット テスト、Astro コンポーネント、データ層など、特定のファイル形式やタスクに関する指示を記載します。
- 自然な言葉を使い、明確なガイダンスとコードの良い例・悪い例を示します。

インストラクション ファイルの使い方に唯一の正解はありません。AI のほかの使い方と同様に、プロジェクトやシナリオに合わせて試し、調整してください。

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

このリポジトリに含まれるインストラクション ファイルを確認します。中心となる `copilot-instructions.md` と、各種タスク向けの `*.instructions.md` ファイルがあります。エディターまたは GitHub の Web UI で開いてください。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの簡単な説明や **Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** 内の **GitHub Actions Workflows** のガイダンスにも注目してください。これらは Copilot を使うすべてのやりとりに適用されます。
3. `.github/instructions` フォルダーを開き、内容を確認します。Astro ファイル、Drizzle データ層、テストなどのインストラクションがあります。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドは、インストラクションが適用されるファイルを指定する glob です。この例では `**/*.test.ts` に一致する TypeScript のテスト ファイルが対象です。
5. このプロジェクトでユニット テストを作成する際の指示を確認します。
6. 最後に `.github/instructions/drizzle.instructions.md` の末尾を確認します。`unit-tests.instructions.md` などの別のインストラクション ファイルや、プロジェクト内の既存ファイルへのリンクがあります。パスはリポジトリのルートではなく、インストラクション ファイルからの相対パスです。大きな指示を再利用できる小さなファイルに分け、コード生成の例を示す方法を確認してください。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはプロジェクトのコーディング標準が記載されていますが、コード内のドキュメントに関する要件はまだありません。次の手順で、TSDoc のドキュメント コメントとファイル ヘッダーのルールを追加します。

## 新しいブランチを作成する

変更を加える前に、新しいブランチを作成します。

1. 前の演習で使った Codespace に戻ります。
2. 新しいターミナルを開き、次のコマンドを実行してブランチを作成し、切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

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
> 前のレッスンで確認したように、インストラクション ファイルはリポジトリ レベル (`.github/copilot-instructions.md`) に作成して全般的に適用することも、言語、ファイル形式、タスクごとに `*.instructions.md` として作成することもできます。今回追加したドキュメント コメントのルールのような、プロジェクト全体の標準にはリポジトリ レベルのファイルが適しています。

## インストラクションの変更をコミット、プッシュ、マージする

Cloud agent は、対象の Issue があるブランチのインストラクション ファイルを読み取ります。次の演習で Issue を Copilot に割り当てると、Copilot は `main` からブランチを作成します。インストラクションを使わせるには、変更を `main` に反映してください。

1. ステージングしてコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチをプッシュします。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` に向けたプル リクエストを作成し、マージします。次の演習で Issue を割り当てるとき、cloud agent がこのインストラクションを読み取れるようになります。

> [!TIP]
> このワークショップで `main` に直接作業する場合は、ブランチを作る手順を省略して、`main` に直接コミットできます。ここでは実際のプロジェクトに近い手順を紹介しています。

## まとめと次のステップ

このプロジェクトで Copilot がインストラクション ファイルからコンテキストを取得する方法を確認し、リポジトリ全体に適用する新しい標準を `.github/copilot-instructions.md` に追加しました。このハーネスの後半で、cloud agent が作成するプル リクエストをレビューするときに標準が適用されているか確認します。

次は [Copilot cloud agent に最初の Issue を割り当てます][next-lesson]。

## リソース

- [GitHub Copilot のカスタマイズに使うインストラクション ファイル][instruction-files]
- [カスタム インストラクションを作成するためのベスト プラクティス][instructions-best-practices]
- [Copilot のカスタム インストラクションを改善する 5 つのヒント][copilot-instructions-five-tips]
- [インストラクション ファイルのコレクション Awesome Copilot][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
