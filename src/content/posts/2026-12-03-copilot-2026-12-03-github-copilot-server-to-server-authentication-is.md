---
title: "GitHub Copilotのサーバー間認証が一般提供(GA)に"
description: "Copilot SDKで構築したサービスが、有効期間の短いGitHub Appインストールトークンを使え、利用料は組織に請求される。"
pubDate: 2026-12-03
category: copilot
type: news
tags: [GitHub Copilot, Copilot SDK, GitHub Apps, 認証, GA]
source: https://blog.github.com/changelog/2026-12-03-github-copilot-server-to-server-authentication-is-now-generally-available/
draft: false
importance: medium
---

GitHub Copilotのサーバー間認証が一般提供(GA)になりました。2026年10月にパブリックプレビューとして始まった機能です。

**できること**

Copilot SDKで構築したサービスやエージェントが、サインイン中のユーザーの認証情報なしに、有効期間の短いGitHub Appインストールトークンを使って、組織の代理としてリクエストできます。

**課金と制御**

- 利用はアプリがインストールされた組織に帰属し、請求されます。
- 組織のモデルポリシー、予算、支出管理は引き続き適用されます。
- 組織のオーナーは、AI利用状況のCSVレポートでアプリ起因の利用を確認できます。
- オーナーは、アプリを停止またはアンインストールすることでアクセスを止められます。

パブリックプレビューをすでに利用している場合、変更は不要です。GitHubは、Copilot SDKのサーバー間認証と、組織のCopilotに対するGitHub Appのアクセス管理についてのガイドを案内しています。
