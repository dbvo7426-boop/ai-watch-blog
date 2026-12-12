---
title: "Issue artifactsが一般提供に"
description: "Issue artifactsにより、エージェントが生成した成果物や計画、調査、リンクをGitHubのイシューに添付できます。一般提供となり、全画面表示やSlack連携が加わりました。"
pubDate: 2026-12-10
category: copilot
type: news
tags: [GitHub Issues, GitHub Copilot, 一般提供]
source: https://blog.github.com/changelog/2026-12-10-issue-artifacts-ga/
draft: false
importance: medium
---

Issue artifactsが一般提供(GA)になりました。エージェントが生成した成果物や、計画、調査、リンク、可視化などの文脈をイシューに直接添付できます。コーディングエージェントに多くの文脈を渡せるほか、作業が変わっていく中でもチームが残せる記録になります。

## GAで加わったもの

- アーティファクトの全画面表示。
- GitHub CopilotアプリでのHTMLアーティファクトの作成・編集・表示。
- GitHub Slackアプリで、Slackのスレッドからイシューを作成。スレッドは自動でアーティファクトとして添付されます。Microsoft Teamsアプリへの対応は近日予定です。

## 始め方

- **GitHub.com:** イシューを開き、「Add artifact」をクリックします。
- **GitHub Copilotアプリ:** イシューの作業中に、計画やHTMLモックアップなどのアーティファクト作成をセッションに依頼します。イシューに自動で添付されます。
- **GitHub CLI:** 他のコーディングエージェントやツールは`gh issue artifact`で、作成、編集、一覧、表示、ダウンロード、削除ができます。

## 提供状況

GitHub.comのGitHub Free、Team、Enterprise Cloudで利用できます。GitHub Enterprise Serverは3.25で対応予定、データレジデンシー付きEnterprise Cloudは2027年初頭の予定です。
