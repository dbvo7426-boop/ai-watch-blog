---
title: "VS CodeのGitHub Copilot 2026年11月のリリース: ブラウザ操作、Inboxモード、チャットウィンドウ"
description: "VS Code v1.145〜v1.148の主な更新。Browser Use、実験的なInboxモード、チャットウィンドウ、エージェントセッション用Dev Containersなど。"
pubDate: 2026-12-04
category: copilot
type: news
tags: [GitHub Copilot, VS Code, エージェント, Dev Containers]
source: https://blog.github.com/changelog/2026-12-04-github-copilot-in-visual-studio-code-november-2026-releases/
importance: medium
---

GitHubは、2026年11月にかけて提供されたVS Code v1.145〜v1.148のCopilot関連の更新をまとめました。機能ごとの対応バージョンは記載されていません。

**エージェントのブラウザ操作とリモートHTMLプレビュー**

- リモートHTMLプレビュー: 統合ブラウザで、SSH、WSL、Dev Containerのワークスペース上のHTMLファイルをローカルにコピーせず開けます。リモートのエージェントホストで動くアプリもプレビュー可能です。`workbench.browser.enableRemoteProxy` を有効にし、リモートのHTMLファイルを右クリックして「Open in Integrated Browser」を選びます。
- Browser Use(プレビュー): Copilotが既定のChromeまたはEdgeを操作でき、サインイン済みのセッションも使えます。ナビゲーションの確認やスクリーンショット取得などが例です。サインインや機密性の高い操作はユーザー自身が行います。設定は、GitHub Copilotブラウザ拡張のインストール、Node.js 22以降をPATHに通す、`chat.agentHost.browserUse.enabled` を有効にして再起動、ローカルのCopilotハーネスセッションで `/plugin enable browser-use` を実行、サイトアクセスを承認、の流れです。

**Inboxモード(実験的)**

エージェントセッションをメールの受信トレイのように整理し、対応が必要なセッションを上に表示します。ワークスペースや環境で絞り込めます。「Acknowledge」は対応不要になったセッションを隠し、「Put on Hold」と「Snooze」で後から対応できます。新しい動きがあると確認済みは解除され、確認してもセッションは停止・アーカイブされません。`sessions.list.inboxEnabled` を有効にし、Inboxトグルをオンにします。

**チャットウィンドウ(プレビュー)**

チャットを別ウィンドウで開き、エディターやターミナルの横で進捗を追えます。1つのウィンドウに複数のチャットを置け、レイアウトを調整でき、再起動後も復元されます。Stableでは `sessions.chatWindows.enabled` を有効にし、「Open in > New Window」を選びます。「Move to Main Window」で戻せます。

**リモート環境とDev Containers**

- Remote Environmentsエディターが刷新され、接続状態、最終アクティビティ、OSを確認できます。Environmentピッカーから「Manage Remote Environments」を開け、接続に失敗した場合は「Troubleshoot」で原因確認や再試行、診断レポートの収集ができます。
- 「Share as GitHub Environment」で、接続中のSSHホスト、WSL、Dev Tunnel上のエージェントセッションを別のデバイスや対応Copilotクライアントから利用できます。
- エージェントセッション用Dev Containers(実験的): コンテナ設定を書かずに、分離されたLinuxワークスペースを作成します。`chat.agentHost.devContainer.environments.enabled` を有効にし、Dockerのあるホストで「More Actions > Create Dev Container」を選びます。

**サンドボックスのアクセスとパスワード入力**

- サンドボックスの再試行: ファイルやフォルダーの制限でブロックされたコマンドを、権限を更新してサンドボックス内で再実行できます。
- サンドボックス回避の承認: セッション、ワークスペース、ユーザーの単位でアクセスを許可できます。コマンドがサンドボックス外で実行されることはありません。
- `sudo -A`、`ssh`、`git` などのコマンドが、パスワードやパスフレーズ、確認をチャット内で求められます。非公開の受け渡しに対応する接続では、入力はモデルではなく要求元のプログラムにだけ渡されます。中継されるセッションによってはキャンセルのみ可能です。

このほか、インラインHTMLプレビュー、モデル比較の更新、MCPスキル、Markdownエディターの改善も挙げられています。
