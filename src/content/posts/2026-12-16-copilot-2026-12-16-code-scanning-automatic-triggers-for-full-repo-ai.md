---
title: "リポジトリのAIスキャンを週次で自動実行できるように"
description: "リポジトリ向けのAI Scanを、デフォルトブランチで毎週自動実行できるようになりました。リポジトリ設定またはREST APIで有効にでき、パブリックプレビューです。"
pubDate: 2026-12-16
category: copilot
type: news
tags: [コードスキャン, AI Scan, パブリックプレビュー, セキュリティ]
source: https://blog.github.com/changelog/2026-12-16-code-scanning-automatic-triggers-for-full-repo-ai-scans-public-preview/
draft: false
importance: medium
---

リポジトリ向けのAI Scanを、デフォルトブランチで毎週実行するようスケジュールできるようになりました。手動で開始しなくてもスキャンが動き続けます。リポジトリ設定またはREST APIで有効にでき、パブリックプレビューです。

## 仕組み

- **有効にできる人:** AI Scan for repositoriesが有効になったあと、リポジトリ管理者とセキュリティマネージャーが有効にできます。
- **タイミング:** スキャンは週内に分散されるため、最初のスケジュール実行はすぐには始まらないことがあります。その後は、毎週同じ曜日・時刻にスキャンされます。
- **オンデマンドスキャン:** 1つのリポジトリはコードスキャンのアラートページから、最大20リポジトリは組織レベルのアラート一覧から選んで開始できます。オンデマンドスキャンは週次スケジュールを変えません。週次スキャンの実行時刻にオンデマンドスキャンが動いている場合、週次スキャンはスキップされます。
- **表示:** コードスキャンのページに、最後のスキャンの実行時刻、スケジュールかオンデマンドか、次の週次スキャンの予定が表示されます。
- **API:** リポジトリのAI Scan有効化を更新する際に、`scheduled_repository_scan`を`enabled`または`disabled`に設定します。

## 提供状況とコスト

GitHub TeamとGitHub Enterprise Cloudでパブリックプレビューです。GitHub Enterprise Serverでは利用できません。スケジュール実行かオンデマンドかを問わず、スキャンごとにCode SecurityのAIクレジットと、GitHubホストランナーのGitHub Actions分数を消費します。
