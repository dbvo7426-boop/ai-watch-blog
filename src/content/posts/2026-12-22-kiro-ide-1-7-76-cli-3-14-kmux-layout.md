---
title: "Kiro IDE 1.7.76とCLI 3.14.0、自動コンパクションの閾値設定とkmuxのレイアウト操作を追加"
description: "IDEのApprove for meは確認の頻度が減り、ブロック時に理由を説明する。自動コンパクションの設定が加わった。CLIはkmuxのタブとペインを依頼またはkiro-cli kmuxコマンドで配置できる。"
pubDate: 2026-12-22
category: kiro
type: news
tags: [Kiro, Kiro IDE, Kiro CLI, kmux, リリース]
source: https://kiro.dev/changelog/
draft: false
importance: low
---

Kiroは12月22日に2つのリリースを公開しました。

**Kiro IDE 1.7.76**

- Approve for meの確認頻度が減り、エージェントが再試行しそうな操作をブロックしたときは理由を説明します。
- 新設定`kiroAgent.compaction.autoCompactionThreshold`で、会話を自動でコンパクションするタイミングを制御できます。

**Kiro CLI 3.14.0**

- kmuxのタブとペインの配置をKiroに頼めるほか、`kiro-cli kmux`の`layout`、`show`、`tab new`などのコマンドでスクリプト化できます。
- あるセッションが別のローカルセッションにメッセージを送る前に、確認を求めます。
- Windowsでは、Kiroのホームが自分専用の場合にのみkmuxが動きます。
- kmuxのマウス・キーボードショートカット、ターミナルUIの起動高速化、12月のクリスマステーマを追加しました。
