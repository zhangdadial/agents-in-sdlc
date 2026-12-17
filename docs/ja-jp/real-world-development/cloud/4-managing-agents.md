---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前のいくつかの演習では、Copilot cloud agent にユーザー エクスペリエンスの改善や機能追加に関する 3 つのタスクを依頼しました。cloud agent は非同期かつ自律的に作業しますが、タスクを監視することも重要です。

cloud agent に割り当てたタスクを管理する方法はいくつかあります。GitHub.com の[エージェント ページ][agents-page]もその 1 つです。Mission control では、オープンなプルリクエスト (PR) があるすべてのエージェント タスクを確認できます。実行内容を調べ、進行中のセッションに追加の指示を送ることもできます。

このレッスンでは、次の操作を行います。

- エージェント ページを確認して、cloud agent のタスクを監視します。
- 進行中のセッションに指示を送り、機能を追加で依頼します。

## シナリオ

ハイ コントラスト モードの作成をエージェントに依頼した後、チームはライト モードも追加するとよいと気付きました。サイトのスタイル更新と切り替え機能をすでに実装しているため、一緒に追加するのが合理的です。エージェントの作業に指示を送り、ハイ コントラストに加えてライト モードも追加するよう依頼します。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたタスクの現在の状態を確認しましょう。

1. [Copilot agents ページ](https://github.com/copilot/agents)に移動します。
2. メイン パネルと左側のパネルにあるタスク一覧を確認します。次のようなタスクが表示されます。
   - コードベースのドキュメントを更新する。
   - ゲーム変更用の API を生成する。
   - Web サイトにハイ コントラスト モードを追加する。
3. 実行中のタスクを選択し、Copilot が行った作業を確認します。次のような操作が含まれる場合があります。
   - リポジトリのチェックアウト。
   - Copilot が作業する環境の作成。
   - MCP サーバーのセットアップ。
   - 割り当てられたタスクを完了するための各種手順。

> [!NOTE]
> 表示される具体的な手順は、Copilot の進行状況や実施した方法によって異なります。

4. 右側に表示されるプルリクエスト (PR) パネルも確認します。ここから PR と、変更されたファイルを監視できます。

## Cloud agent に指示を送る

現在実行中のタスクを確認したので、ハイ コントラスト モードに取り組んでいる Copilot に、ライト モードの切り替えも追加するよう依頼します。

1. ハイ コントラスト モードを追加するセッションを選択します。エージェントが付けた名前や作業状態によって、タイトルは異なります。

   ![Mission control のアクセシビリティ セッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了して作業が始まったことを示すメッセージが表示されるまで、数分間セッションを確認します。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを入力します。

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![cloud agent タスクの画面で、作業中のセッションに指示するダイアログを示すスクリーンショット](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを受け取り、作業に追加することを確認します。

## Copilot に作業を任せる

Copilot は更新されたタスクに取り組みます。メッセージを送信した時点で作業していた手順が終わると、新しい依頼をワークフローに組み込みます。

今回も数分かかります。ここまでに学んだことを振り返りましょう。

## まとめと次のステップ

Copilot agents ページを確認しました。cloud agent タスクを監視し、方向を調整するための中心的な場所です。Mission control では、実行中および完了したすべてのタスクを追跡し、作業内容を確認して、進行中のタスクの範囲を変更したり指示を追加したりできます。

このレッスンでは、次の内容を学びました。

- Mission control とエージェント ページで cloud agent タスクを監視しました。
- 進行中のセッションに新機能を依頼しました。

Copilot がアクセシビリティ機能を作成している間に、次は [Copilot が作成したプルリクエストを反復します][next-lesson]。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタム エージェントについて][custom-agents]

---

| [← 前のレッスン: カスタム エージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
