---
title: "GitHub Copilotにプログラムによるツール呼び出しが登場"
description: "Copilotがツール呼び出しのたびにモデルへ戻らず、run_programツールで短いJavaScriptを実行できるようになりました。オプトイン方式のパブリックプレビューです。"
pubDate: 2026-12-10
category: copilot
type: news
tags: [GitHub Copilot, Copilot CLI, Copilot SDK, パブリックプレビュー]
source: https://blog.github.com/changelog/2026-12-10-programmatic-tool-calling-in-github-copilot/
draft: false
importance: medium
---

GitHub Copilotは、ツールを呼ぶたびにモデルへ戻る代わりに、`run_program`ツールで短いJavaScriptのプログラムを実行できるようになりました。プログラムは、依存する呼び出しをつなげたり、項目をループしたり、大きな出力を絞り込んだりして、最終結果だけを返します。GitHubは、モデルとのやり取りの往復が減り、複数ステップの作業が速くなり、コンテキストウィンドウが散らからず、予測しやすいワークフローではトークン使用量も減るとしています。

## セキュリティ

プログラムは、Copilotのランタイムに組み込まれた制限付きのJavaScript環境でローカル実行されます。Copilotの既存ツール以外では、ファイルシステム、ネットワーク、シェルに直接アクセスできません。プログラム自体も、その中の各ツール呼び出しも、通常の権限確認、フック、サンドボックス設定を通ります。

## 有効にする方法

パブリックプレビュー中は既定でオフです。

- **Copilot CLI(v1.0.123以降):** `/settings programmaticToolCalling on`を実行するか、`/settings`のBehaviorで切り替えて、再起動します。
- **Copilotアプリ(v1.7.0以降):** 設定のExperimentalでProgrammatic tool callingを有効にします。新しいセッションに適用されます。
- **Visual Studio Code(v1.150.0以降):** `chat.copilot.programmaticToolCalling.enabled`を有効にします。新規・再開セッションに適用されます。
- **Copilot SDK(v2.0.11以降):** セッションオプションで`tools.programmaticToolCalling.enabled`を`true`にします。

## 提供状況

すべてのCopilotプランでパブリックプレビューです。BusinessとEnterpriseでは、組織の既存のCopilotポリシーに従います。
