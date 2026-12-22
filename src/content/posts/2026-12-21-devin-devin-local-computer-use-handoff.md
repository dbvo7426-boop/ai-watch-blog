---
title: "Devinデスクトップアプリv3.18.2、Devin Localのコンピュータ操作とWindowsへのRemote SSHに対応"
description: "Devin LocalのセッションがmacOS・Windows・Linuxのアプリを操作できるようになり、Remote SSHはOpenSSHを動かすWindowsホストをEditorモードで開ける。ログイン時の自動起動設定や、ローカルの計画をクラウドで実装する機能も加わった。"
pubDate: 2026-12-21
category: devin
type: news
tags: [Devin, Devin Local, コンピュータ操作, Remote SSH]
source: https://docs.devin.ai/desktop/changelog
draft: false
importance: medium
---

Devinのデスクトップ版チェンジログに、2026年12月21日付のv3.18.2が掲載されました。

**新機能**

- Devin Localのセッションが、コンピュータ操作でmacOS・Windows・Linuxのアプリを操作できます。
- Remote SSHで、OpenSSHサーバーを動かすWindowsホストをEditorモードで開けます。
- macOSとLinuxで、オンボーディングと「設定 > 一般」に「ログイン時にDevinを起動」の設定が加わりました。
- `/handoff`で、ローカルの作業内容の一部がdiffからクラウドセッションに渡らない場合に、ブランチのpushを提案します。
- Devin Localが作成した計画を、「Implement in Cloud」でDevin Cloudに送れます。
- 細かな追加として、タブの右クリックメニューの「右に新しいタブ」、チャット内のMermaid図や画像の右クリックでのコピー・保存、コンポーザーでの`Cmd/Ctrl+B`による太字、インストールに失敗したDevin Localプラグインのセッションメニューからの再試行があります。

**修正(抜粋)**

- Devin Cloudのターミナルが、接続が切れてもシェルを保持します。
- 「Request payload is too large」エラー、Stopが無視される問題、`rg`コマンドの欠落など、Devin Localの複数の不具合を修正しました。
- ウィンドウタブの切り替えが速くなり、非表示のタブにキー入力やクリックが届かなくなりました。
- macOSで、Devin Localの動作が集中した際にウィンドウがクラッシュする問題を修正しました。
