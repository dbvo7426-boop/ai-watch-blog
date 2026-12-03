---
title: "npmのステージング公開にバッチ承認が追加"
description: "Staged Publishing Plansで、パッケージごとに1バージョンずつをまとめ、1回の2FA承認で一括リリースできる。"
pubDate: 2026-11-30
category: copilot
type: news
tags: [npm, サプライチェーンセキュリティ, ステージング公開, 2FA, モノレポ]
source: https://blog.github.com/changelog/2026-11-30-npm-batch-approval-releases-for-staged-packages/
draft: false
importance: medium
---

GitHubは、npmのStaged Publishing Plansで、複数のステージ済みバージョン(パッケージごとに最大1バージョン)を1つのバッチにまとめられるようになったと発表しました。バッチは、承認時に表示された正確なパッケージとバージョンに紐づく1回の二要素認証(2FA)承認でリリースされます。

**意義**

- これまではリリースごとに個別の2FA確認が必要で、多数のパッケージを持つモノレポでは、パッケージとバージョンの数だけ確認が発生していました。
- 依存先より先にパッケージが公開され、リリース途中でインストールが壊れる可能性もありました。

**今後の方向性**

GitHubは、この機能によって、2FAバイパスを許可したアクセストークンを使うモノレポの公開者に対し、ステージング公開を必須のフォールバックにする方向へ近づくとしています。そのような要件の時期は明らかにされていません。

詳細はnpmドキュメントのステージング公開のページにあり、議論はGitHub Communityのnpmカテゴリーで行われています。
