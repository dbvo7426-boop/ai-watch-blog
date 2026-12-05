---
title: "CodeQL 2.27.5/2.27.6、Rustの安全でないデシリアライズ検出とMCP入力追跡を追加、JDKも更新"
description: "Rust向けの新クエリ、JS・TS・PythonでのMCPサーバー入力の追跡、対応言語の拡大、同梱JDKの更新が含まれる。"
pubDate: 2026-12-04
category: copilot
type: news
tags: [CodeQL, コードスキャン, アプリケーションセキュリティ, Rust, MCP]
source: https://blog.github.com/changelog/2026-12-04-codeql-2-27-5-6-improves-precision-and-updates-bundled-jdk/
draft: false
importance: medium
---

GitHubは、GitHubのコードスキャンを支える静的解析エンジンCodeQLのバージョン2.27.5と2.27.6をリリースしました。

**CodeQL 2.27.5**

- Rustの安全でないデシリアライズの検出を追加し、新しい rust/unsafe-deserialization クエリを導入しました。
- JavaScript、TypeScript、Pythonで、Model Context Protocol(MCP)サーバーへの入力を追跡します。
- Javaを中心とした複数のクエリで見逃しが減り、Pythonの py/tarslip クエリが更新され、C/C++では平文の検出範囲が広がりました。

**CodeQL 2.27.6**

- 同梱のTemurin JDKを jdk-25.0.5.1+2 に更新し、Java4Shell(CVE-2026-114938)を緩和します。
- 同梱JDK使用時に、HotSpotのBase64イントリンシックを無効にします。

**言語サポート**

JavaScript/TypeScriptのZodによる解析、Java/KotlinのReactor Mono<T>、C#のプロパティパターン、Goの一部のmaps関数に対応が広がりました。

**展開**

新バージョンは、github.comのコードスキャン利用者に自動で展開されます。今後のGitHub Enterprise Server 3.24に含まれる予定で、それより古いGHESではCodeQLを手動でアップグレードできます。
