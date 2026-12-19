---
title: "プルリクエスト アーティファクトがパブリックプレビューに"
description: "プルリクエストに新しいArtifactsタブが登場。人・アプリ・エージェントが分析やデモをMarkdownやHTMLで添付でき、REST API、CLI、MCPからも公開できます。"
pubDate: 2026-12-15
category: copilot
type: news
tags: [プルリクエスト, アーティファクト, パブリックプレビュー, GitHub MCP Server]
source: https://blog.github.com/changelog/2026-12-15-pull-request-artifacts-public-preview/
importance: medium
---

プルリクエストに**Artifacts**タブが追加されました。変更に関する分析やデモ、インタラクティブな証拠を、人・アプリ・エージェントが添付するための専用スペースです。

## 形式と用途

アーティファクトはMarkdownまたはHTMLの添付ファイルです。Markdownには画像や動画を含められ、HTMLは高度にインタラクティブにできます。各アーティファクトは特定のコミットに紐付けられ、エージェントが読み取って回帰の調査や修正の確認に使うこともできます。用途の例は、変更前後のスクリーンショット比較、パフォーマンス分析、アーキテクチャ図、コードツアー、そしてCopilotコードレビューの概要をアーティファクトとして公開することなどです。

## 公開方法

- **REST API:** `PUT /repos/{owner}/{repo}/pulls/{pr_number}/artifacts/{name}` で作成・更新します。
- **GitHub CLI:** `gh-pr-artifact` 拡張機能を使います。
- **GitHub MCP Server:** バージョン2.3.0以降で `pull_request_artifacts` フィーチャーフラグを有効にします。
- **自動化:** GitHub Actions、Agentic Workflows、Copilot automationsから利用できます。

## 提供状況

github.comのすべてのユーザー向けのパブリックプレビューです。Feature Previewタブで「Pull Request Artifacts」を有効にし、プルリクエストのArtifactsタブを開きます。サンプルリポジトリ(github/pr-artifacts-getting-started)、ドキュメント、フィードバック用ディスカッションが告知からリンクされています。
