---
title: "Devin、Claude Opus 5.6プレビュー、Streamerモード、1GBアップロード、ブランチ指定のコードスキャンを追加"
description: "12月22〜23日のリリースノートで、Opus 5.6のエージェントモードとSlackの!opusコマンド、クラウドセッションの1GBアップロード、GitLab・Bitbucket・Azure DevOpsでのDevin Reviewのその場更新、セキュリティスキャンの改善が加わった。"
pubDate: 2026-12-23
category: devin
type: news
tags: [Devin, Claude Opus 5.6, Devin Review, セキュリティ, リリースノート]
source: https://docs.devin.ai/release-notes/overview
draft: false
importance: medium
---

Devinの12月22日・23日付リリースノートに、次の変更が載りました。

**12月23日**

- Claude Opus 5.6（プレビュー）がエージェントモードとして使え、Slackの`!opus`コマンドは新しいセッションをOpus 5.6に振り分けます。
- クラウドセッションは最大1GBのファイルをアップロードでき、サイドバーはセッションの全ファイルとプレビュー履歴を読み込みます。
- メールアドレス、アバター、シークレットを隠す「Streamerモード」を追加。On、Off、Autoを選べます。保護されたセッションでは、外部ドキュメントはクリックするまで読み込まれません。
- Devin Reviewの指摘の更新が、GitLab、Bitbucket、Azure DevOpsでその場で反映されます。
- 複数リポジトリのコードスキャンで実際のブランチを選べ、DevinのセッションがThreatsボードに脅威を追加できます。Red Teamingのフィルターは URLに保持され、Domainsの表は検証状態で絞り込めます。

**12月22日**

- サイドバーの行を刷新し、ホームにBotのアバターを表示。16形式の3Dモデルの添付をインライン表示します。検索はセッション履歴全体が対象で、ライブ音声通話では画面共有ができます。
- Devin Review：指摘にその場で返信でき、BitbucketとAzure DevOpsでは更新される単一のステータスコメントが付きます。
- セキュリティ：コードスキャンのブランチ指定、レッドチームテストで最大20の脅威モデル。
- Oncall：管理者がセッションごとの学習をオン・オフできます。
- Enterprise：v3 APIでSSOのID主体によるユーザー絞り込み、SAMLを含むメール・グループのクレームのカスタム設定、分析で最大20件のカスタム期間の保存。
