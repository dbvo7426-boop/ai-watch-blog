---
title: "Dependabotアラート、1年間活動のないリポジトリでは一時停止に"
description: "GitHubは、過去1年間に活動のないほとんどのリポジトリでDependabotアラートを無効にします。既存のアラートは削除されずアーカイブされ、プッシュで復活します。"
pubDate: 2026-12-08
category: copilot
type: news
tags: [GitHub, Dependabot, セキュリティ]
source: https://blog.github.com/changelog/2026-12-08-dependabot-alerts-on-inactive-repos-on-github-com-move-to-cold-storage-ga/
draft: false
importance: medium
---

GitHubは、過去1年間に活動のないほとんどのリポジトリで、Dependabotアラートを無効にするようになりました。既存のアラートは削除されずにアーカイブされ、いつでも復元できます。GitHubは、脆弱性の発見件数とアラート量が増える中でも、活発に開発されているリポジトリ向けにDependabotを高速かつ安定して動かすための措置としています。

## 詳細

- **活動とみなされるもの:** 任意のブランチまたはタグへのプッシュ、リポジトリの作成、Dependabotアラートの有効化です。
- **再有効化:** プッシュがあれば自動的にアラートが再び有効になります。リポジトリ設定から手動で有効にすることもできます。アーカイブされたアラートは復元され、1年のカウントもリセットされます。
- **対象外:** セキュリティ構成が強制されていてアラートが有効になっているリポジトリや、Dependabotアラートのポリシーでリポジトリ管理者による有効・無効の切り替えを許可していないEnterpriseでは、アラートは有効のままです。
- **適用範囲:** github.comの全プランと、データレジデンシー付きのGitHub Enterprise Cloudが対象で、後者ではアーカイブされたアラートはEnterpriseのデータリージョン内に残ります。GitHub Enterprise Serverには適用されません。
