---
title: "シークレットスキャンにConfluent・CrowdStrike・GoDaddy・Anthropic・Basetenなどの検出を追加"
description: "2026年12月22〜26日にかけて、GitHubのシークレットスキャンがConfluent、CrowdStrike、GoDaddy、Anthropic、Basetenなどの検出に対応し、複数のシークレット種別でプッシュ保護が既定で有効になりました。"
pubDate: 2026-12-22
category: copilot
type: news
tags: [GitHub, Secret Scanning, Push Protection, Anthropic, Security]
source: https://blog.github.com/changelog/2026-12-22-secret-scanning-adds-a-detector-for-confluent/
draft: false
importance: low
---

GitHubは2026年12月22日から26日にかけて、シークレットスキャンに関する3件の更新を公開しました。いずれも追加される検出器は少数のため、この記事にまとめています。

## 12月22日: Confluent

- Confluent Cloud APIシークレット(`confluent_cloud_api_secret`)の検出器を追加。
- このシークレット種別を含むコミットは、シークレットスキャンが有効なリポジトリ(無料の公開リポジトリを含む)で、プッシュ保護により既定でブロックされます。

## 12月23日: CrowdStrikeとGoDaddy

新しい検出器:

- CrowdStrike CID(`crowdstrike_cid`)
- CrowdStrike Falconトークン(`crowdstrike_falcon`)
- GoDaddyパーソナルアクセストークン(`godaddy_personal_access_token`)

プッシュ保護が有効な場合、次のシークレット種別も既定でブロックされるようになりました。

- Buildkiteユーザーアクセストークン(`buildkite_user_access_token`)
- Cloudflare Accessサービストークン(`cloudflare_access_service_token`)
- Docker Swarmアンロックキー(`docker_swarm_unlock_key`)
- Firebase Cloud Messagingサーバーキー(`firebase_cloud_messaging_server_key`)
- Flickr APIキー(`flickr_api_key`)
- GitLabパイプライントリガートークン(`gitlab_pipeline_trigger_token`)
- Siemensコードトークン(`siemens_code_token`)

出典: [changelog(12月23日)](https://blog.github.com/changelog/2026-12-23-secret-scanning-adds-crowdstrike-and-godaddy-detectors/)

## 12月26日: AnthropicとBasetenほか

新しい検出器:

- Anthropic OAuthアクセストークン(`anthropic_oauth_access_token`)
- Anthropic OAuthクライアントシークレット(`anthropic_oauth_client_secret`)
- Anthropic OAuthリフレッシュトークン(`anthropic_oauth_refresh_token`)
- Baseten APIキー(`baseten_api_key`)
- LogicMonitor SCIMトークン(`logicmonitor_scim_token`)
- STONE PAGAMENTOS S.A. Transactional PRD APIキー(`transactional_prd_api_key`)

Anthropic OAuthの3種類は、プッシュ保護で既定でブロックされます。公開リポジトリでBaseten APIキーが見つかった場合は、シークレットスキャンのパートナープログラムを通じてGitHubがBasetenに通知し、失効やローテーションにつなげます。

出典: [changelog(12月26日)](https://blog.github.com/changelog/2026-12-26-secret-scanning-adds-anthropic-and-baseten-detectors/)

## アラートの種類と提供条件

「パートナー」アラートは、公開リポジトリでシークレットが見つかったときに、発行元へ通知するものです。「ユーザー」アラートは、自分のリポジトリで見つかった場合に通知されます。今回の更新は公開リポジトリでは無料で、組織所有のプライベート/インターナルリポジトリではGitHub Secret Protectionが必要です。
