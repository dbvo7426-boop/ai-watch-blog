---
title: "Kiro Crew 0.17.0、バックグラウンドタスク、期限付きTrust承認、Linux用Computer Useドライバーを追加 既定値の変更も"
description: "承認カードにコマンド全文とReject、Trust、Allow onceを表示。長いツール呼び出しは停止できるバックグラウンドタスクになる。組み込みの拒否コマンド規則は既定でオフ、Crewは個別のサインインが必要に。"
pubDate: 2026-12-24
category: kiro
type: news
tags: [Kiro, Kiro Crew, Computer Use, リリース]
source: https://kiro.dev/changelog/
draft: false
importance: low
---

Kiroが、Crew 0.17.0をリリースしました。

**新機能**

- 1枚の承認カードにコマンド全文とReject、Trust、Allow onceを表示します。Trustの期間は1時間、今日、そのチャットから選べます。
- Kiro Agentのチャットで、長いツール呼び出しを一覧する「Background tasks」が加わり、タスクを停止できます。
- チャットごとに専用のブラウザウィンドウが使われます。
- 大きな差分を全文表示し、比較できるファイル形式が増え、Officeファイルをブラウザで開けます。
- ダウンロード不要のLinux用Computer Useドライバーを内蔵しました。

**更新前に確認すべき変更**

- Crewが`kiro-cli login`を読まなくなったため、Kiro Crewに一度サインインが必要です。
- 組み込みの拒否コマンド規則は既定でオフです。
- YOLOはSettings > Securityに移動しました。
- 夜間の更新は既定でオフです。
- 長いコマンドは既定でバックグラウンドに移ります。
- Crew APIの応答は複数の`output`項目にまたがる場合があります。
- アプリごとの権限付与は毎分600リクエストが上限です。
