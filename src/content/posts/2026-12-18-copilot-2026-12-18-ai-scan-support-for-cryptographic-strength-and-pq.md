---
title: "AI Scanが弱い暗号と従来型暗号のアラートに対応"
description: "GitHubコードスキャンのAI Scanが、弱い暗号や、耐量子暗号への移行計画で見直しが必要な従来型アルゴリズムを検出できるようになりました。"
pubDate: 2026-12-18
category: copilot
type: news
tags: [AI Scan, コードスキャン, 暗号, 耐量子暗号, パブリックプレビュー]
source: https://blog.github.com/changelog/2026-12-18-ai-scan-support-for-cryptographic-strength-and-pqc-migration-alerts-public-previ/
draft: false
importance: medium
---

GitHubは2026年12月18日、GitHubコードスキャンのAI Scanが、弱い暗号の使用や、耐量子暗号(PQC)への移行を計画するうえで見直しが必要になりうる従来型アルゴリズムの使用を、一部検出できるようになったと発表しました。

## 背景

アルゴリズム名で検索すると使われている場所は分かりますが、接続の保護、署名の検証、テストの実行など、どう使われているかは分かりません。AI Scanのアラートは、この差を埋めることを狙っています。

## 検出するもの

- **弱い暗号:** 置き換えや、より安全な設定が必要になる可能性があるもの。
- **従来型の暗号:** 現時点で弱いとは見なされていなくても、PQCの計画のために見直しが必要になる可能性があるもの。

各アラートは、該当するコードや設定を示し、検出された理由を説明し、調査・変更すべき点を提案します。結果はリポジトリのコードスキャンアラートに表示されます。GitHubは、このアラートは出発点であり、暗号の完全な棚卸しやコンプライアンス評価ではないとしています。

## 提供範囲と課金

- GitHub.comでパブリックプレビュー。AI Scanを使うリポジトリでは既定で有効です。
- パブリックリポジトリと、GitHub Code SecurityまたはGitHub Advanced Securityを利用する組織のプライベート/内部リポジトリで利用できます。GitHub Enterprise Serverでは利用できません。
- GitHub Copilotライセンスは不要です。スキャンごとにCode SecurityのAIクレジットとGitHub Actionsの分数を消費します。
