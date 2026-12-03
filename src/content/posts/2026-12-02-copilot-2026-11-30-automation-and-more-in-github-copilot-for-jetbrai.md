---
title: "GitHub Copilot for JetBrainsにAutomation(プレビュー)とモデル選択肢の拡充"
description: "定期実行できる自動タスク、Microsoft FoundryとAzure OpenAIモデルへの対応が加わり、JetBrains IDE 2025.2のサポートは終了。"
pubDate: 2026-11-30
category: copilot
type: news
tags: [GitHub Copilot, JetBrains, IntelliJ IDEA, 自動化, MCP]
source: https://blog.github.com/changelog/2026-11-30-automation-and-more-in-github-copilot-for-jetbrains/
draft: false
importance: medium
---

GitHubは、GitHub Copilot for JetBrainsの更新を公開しました。自動化、モデルの選択肢、変更レビューの拡充が加わり、設定画面とチャットセッションの使いやすさと信頼性も改善されています。

**新機能**

- **Automation(プレビュー):** 自動タスクを作成し、定期的なスケジュールで実行できます。
- **Copilotエージェントのモデル選択肢の拡大:** Microsoft FoundryとAzure OpenAIのモデルを設定でき、思考の強度(thinking effort)も選べます。カスタムエージェントは、優先モデル一覧のうち最初に利用可能なものを自動で使います。
- **GitHub Copilotアプリのセッションを IntelliJ IDEA で継続:** Copilotアプリからセッションを開くと、IntelliJ IDEA内の該当セッションへ直接移動します。

**使い勝手の改善**

- インラインチャットのCopilot Fusionで、モデルとトークンの情報がわかりやすくなり、モデルピッカーも安定しました。組織の既定モデルには「org default」と表示されます。
- 音声入力の設定で、マイク選択欄が広がり、デバイスと言語の情報が明確になりました。
- 設定ページが専用ページごとにグループ化されました。
- 完了した思考とサブエージェントの動作の表示は先頭から開き、スクロール位置も保持されます。
- プラグイン更新の案内に「View release notes」リンクが付きました。
- スラッシュコマンドの候補ではコマンドとスキルのアイコンが区別され、検索はあいまい一致になり、`#` ピッカーは入力に応じて絞り込まれます。

**品質面の修正**

保存済みのチャット履歴が消える問題、大きなセッションの再開が止まる問題、HTTPSプロキシ配下でサインインできない問題が修正されました。バックグラウンドエージェントのファイル変更も追いやすくなり、別画面に移動した後に完了したクラウドサンドボックスの返信にも未読表示が戻りました。

**変更点と廃止**

- JetBrainsの組み込みMCPサーバー連携は、JetBrains IDE 2026.1以降で一般提供になりました。
- Mavenプロジェクトを開く、またはインポートすると、自動脆弱性チェックが依存関係の座標をGitHub Advisory Databaseへ再び送信します。
- **廃止:** GitHub Copilotは JetBrains IDE 2025.2 のサポートを終了しました。更新を受け取り続けるには2025.3以降へ移行してください。

プラグインはJetBrains Marketplaceから更新できます。フィードバックはIDE内の機能、またはmicrosoft/copilot-intellij-feedbackリポジトリへ送れます。
