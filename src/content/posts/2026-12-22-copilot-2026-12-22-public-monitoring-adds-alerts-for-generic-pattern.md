---
title: "Public monitoringが汎用パターンのアラートに対応"
description: "エンタープライズのPublic monitoringビューで、秘密鍵やデータベース接続文字列など、特定のプロバイダーに紐づかないシークレットのアラートが表示されるようになりました。"
pubDate: 2026-12-22
category: copilot
type: news
tags: [GitHub, Secret Protection, Secret Scanning, Public Monitoring, Security]
source: https://blog.github.com/changelog/2026-12-22-public-monitoring-adds-alerts-for-generic-patterns/
draft: false
importance: medium
---

GitHubは2026年12月22日、エンタープライズの「Public monitoring」ビューで、特定のプロバイダーに紐づかないシークレット(秘密鍵やデータベース接続文字列など)のアラートが表示されるようになったと発表しました。

## 変更点

- Public monitoringのアラートが、プロバイダー固有のシークレットに加えて汎用パターンにも対応します。
- すでにPublic monitoringを使っている場合、新たな漏えいがなくてもアラートが増えることがあります。Public monitoringを有効にした時点までさかのぼって検出されたシークレットが含まれる可能性があります。

## 提供条件

GitHub Secret ProtectionまたはGitHub Advanced Securityを利用しているGitHub Enterprise Cloudの顧客は、追加費用なしで使えます。アラートの確認・管理方法はGitHubのドキュメントにまとめられています。

## 未公表の点

上記の例以外に、どの汎用パターンが対象かの完全な一覧は発表では示されていません。
