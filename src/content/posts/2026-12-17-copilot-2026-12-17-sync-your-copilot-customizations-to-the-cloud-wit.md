---
title: "dotfilesでGitHub Copilotのクラウド側をカスタマイズ可能に"
description: "個人用のスキル、カスタムエージェント、カスタム指示をdotfilesリポジトリにプッシュすると、各クライアントのCopilotクラウドセッションで使えます。"
pubDate: 2026-12-17
category: copilot
type: news
tags: [GitHub Copilot, Copilotクラウドエージェント, dotfiles, カスタムエージェント, スキル]
source: https://blog.github.com/changelog/2026-12-17-sync-your-copilot-customizations-to-the-cloud-with-dotfiles/
draft: false
importance: medium
---

GitHubは2026年12月17日、個人用のスキル、カスタムエージェント、カスタム指示をdotfilesリポジトリにプッシュすることで、クラウド上のCopilotでも使えるようになったと発表しました。github.comやGitHub Mobileなど、複数のクライアントで共通して使えます。

## 従来との違い

これまで、ローカルの `~/.copilot` ディレクトリにあるカスタマイズはローカルでのみ有効でした。リポジトリ内で定義したスキルやエージェントは、そのリポジトリのクラウドセッションにしか適用されず、プロジェクトをまたいで使える個人用の設定にはなりませんでした。

## 仕組み

- クラウド上のCopilotは、dotfilesリポジトリの `.copilot` ディレクトリを読み込みます。Codespacesのdotfilesと同じリポジトリでも構いません。
- フォルダー構成はローカルの `.copilot` ディレクトリと同じです。
- 個人用のスキルとカスタムエージェントは、CustomizeページのInstalledタブに表示されます。カスタムエージェントは、github.comでクラウドセッションを開始するときのエージェントピッカーにも表示されます。

## はじめ方

1. 個人用のdotfilesリポジトリを作成するか、既存のものを使います。ドキュメント「Personalizing your cloud sessions」に、ローカルのCopilotセッションで実行するセットアップ用プロンプトがあります。
2. Copilotのクラウド設定でdotfilesリポジトリを選び、「Sync your customizations to the cloud」を有効にします。
3. 同期されたカスタマイズをCustomizeページで確認します。

## 提供範囲

github.comとGitHub Enterprise Cloudで利用できます。GitHub Enterprise Serverへの対応はバージョン3.25で予定されています。
