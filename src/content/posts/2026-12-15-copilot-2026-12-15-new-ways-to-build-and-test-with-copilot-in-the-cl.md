---
title: "Copilotのクラウドで開発・テストする新機能、コンピューター操作にも対応"
description: "Copilotのクラウドサンドボックスにファイル操作、ターミナル、ポート転送、Tailscale接続が加わり、クラウドセッションでのコンピューター操作にも対応しました。"
pubDate: 2026-12-15
category: copilot
type: news
tags: [GitHub Copilot, クラウドエージェント, ターミナル, ポート転送, Tailscale, コンピューター操作]
source: https://blog.github.com/changelog/2026-12-15-new-ways-to-build-and-test-with-copilot-in-the-cloud/
importance: medium
---

クラウドサンドボックス上で動くGitHub Copilotのエージェントセッションを、直接操作できるようになりました。GitHubは、ファイルシステムアクセス、ターミナル、ポート転送、Tailscale接続が一般提供になったとしています。

## 新機能

- **ファイル:** サンドボックスのファイルシステム全体を参照でき、Copilotに渡すファイルのアップロードや成果物のダウンロードも可能です。GitHub Copilot App、Visual Studio Code、github.comで利用できます。
- **ターミナル:** クラウドサンドボックス内でターミナルを開き、コマンド実行や変更のテストができます。github.comでは「Open workbench」>「New workbench tab」>「Terminal」、GitHub Mobileでは「...」ボタン>「Terminal」、Copilot Appではサイドパネルから「Terminal」を選びます。
- **ポート転送:** ステージング環境にデプロイせず、サンドボックス内のWebアプリやAPIに手元のデバイスからアクセスできます。Copilotにポートを開くよう頼むか操作画面を使うと、自分だけがGitHubアカウントでサインインして開ける非公開URLが発行されます。12月から段階的に、Enterprise Cloud(データレジデンシー含む)を含むすべてのCopilotプランへ展開されます。
- **Tailscale:** クラウドセッションをTailscaleのプライベートネットワークに接続し、非公開パッケージレジストリやステージング環境などの社内リソースへエージェントがアクセスできます。リポジトリのAgentsシークレットに `COPILOT_TAILSCALE_AUTH_KEY` を追加します(組織レベルで設定し、対象リポジトリを選ぶことも可能)。アクセス範囲はTailscaleのgrantsで制限できます。

## クラウドセッションでのコンピューター操作

同日の関連リリースとして、Copilotのクラウドセッションがコンピューター操作(computer use)に対応しました。ローカル環境を用意せずにアプリの実行・テスト・デバッグができ、デスクトップアプリの操作、サンドボックスにプリインストールされたブラウザの利用、スクリーンショットや動画の共有によって、変更の見た目と動作を確認できます。クラウドセッションに対応するCopilot app、Visual Studio Code、github.com、GitHub Mobileで利用できます。料金やプラン要件は公開されていません。
