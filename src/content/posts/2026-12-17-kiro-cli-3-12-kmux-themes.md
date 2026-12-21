---
title: "Kiro CLI 3.12.0、タブ・分割ペインで複数セッションを並べるkmuxと/themeコマンドを追加"
description: "kiro-cli kmuxはローカルのセッションをタブと分割ペインで整理し、対応が必要なセッションをサイドバーに表示する。/themeでDefaultかClassicの外観を選べ、独自のテーマファイルも使える。"
pubDate: 2026-12-17
category: kiro
type: news
tags: [Kiro, Kiro CLI, kmux, リリース]
source: https://kiro.dev/changelog/cli/3-12/
draft: false
importance: low
---

Kiro CLI 3.12.0が2026年12月17日に公開されました。

- kmux:`kiro-cli kmux`を実行すると、ローカルのKiro CLIセッションをタブと分割ペインで整理できます。サイドバーには対応が必要なセッションが表示されます。同じプロジェクトのセッション同士は、既定で互いに読み取りやメッセージ送信ができます。レイアウトはプロジェクトに保存され、`kiro-cli kmux --resume`で直近の作業を再開できます。チャットでCtrl+Qを2回押すとkmuxが開きます。
- テーマ:`/theme`で、ターミナルUI全体の外観としてDefaultまたはClassicを選び、カラーパレットと組み合わせられます。独自の色を指定するテーマファイルの作成や、Kiroにテーマ変更を頼むこともできます。
- MCPサーバー、Hooks、ターミナルの挙動、ファイル処理も改善されたとありますが、詳細は記載されていません。

同日にパッチ版の3.12.1も公開されました。
