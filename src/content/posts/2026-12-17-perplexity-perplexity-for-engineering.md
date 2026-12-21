---
title: "Perplexity、ローカル・リモート・クラウドで動くマルチモデルのコーディングエージェント「Perplexity for Engineering」を発表"
description: "1つのタスク履歴の中で最先端モデルを切り替え、ノートPCやリモートのLinux・GPUサーバーにも接続し、常駐する「Teammates」も動かせる。Mac版アプリとCLIで、ProとMaxプランに提供中。"
pubDate: 2026-12-17
category: perplexity
type: news
tags: [Perplexity, コーディングエージェント, Perplexity Computer, CLI, Teammates]
source: https://www.perplexity.ai/hub/blog/introducing-perplexity-for-engineering
draft: false
importance: high
---

Perplexityは、ローカルマシン、リモートサーバー、クラウドをまたいで動くコーディングエージェント「Perplexity for Engineering」を発表しました。

**主な機能**

- モデル切り替え:同じハーネスとタスク履歴の中で、任意の最先端プロバイダーのモデルを使えます。たとえば、コードを書くモデルとレビューするモデルを分けられます。
- Connected Devices:ノートPC、ワークステーション、リモートのLinuxやGPUサーバーをMac版アプリやCLIにつなげられ、既存のSSH設定も取り込めます。タスクごとに実行するマシンを選べます。
- Teammates:常駐するエージェントが継続的・長期的な担当を引き受け、ノートPCを閉じても動き続けます。影響の大きい操作の前には承認が必要です。共有Projectにより、WebとSlackでチーム利用ができます。
- 監視:タスクと差分は、Web、Slack、iOS、Androidから確認できます。
- 移行:Claude CodeやCodexの利用者は、チャット、スキル、リモートMCPサーバーをComputerへ移せます。

**提供状況**

Mac版アプリとPerplexity CLI(macOSとLinux)で、ProとMaxプランに本日から提供されます。Enterprise向けには、ID管理、ガバナンス、リソース管理の制御が付きます。

**Perplexity発表のベンチマーク**

- Perplexity CLIはArtificial Analysis Coding Agent Indexで60.2点で、掲載された中で最高としています。
- Terminal-Bench 4.1では、Perplexity Computerが1タスク3.04ドルで56%、Claude Codeは4.31ドルで55%です。
- APIコストはCodexより約21%、Claude Codeより約28%低いとしています。

数値はいずれもPerplexity自身の記事によるものです。
