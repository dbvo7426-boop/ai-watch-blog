---
title: "Copilotの組織向けモデルルール(プレビュー)、2027年1月12日に終了"
description: "GitHubはCopilot Business/Enterprise向けの組織指定モデルルールのプレビューを終了し、2027年1月12日に残るルールを移行します。"
pubDate: 2026-12-01
category: copilot
type: news
tags: [GitHub Copilot, Copilot Business, Copilot Enterprise, モデルポリシー, 廃止]
source: https://blog.github.com/changelog/2026-12-01-deprecation-of-org-model-targeting-rules-preview/
draft: false
importance: medium
---

GitHubは、github.comとGHE.com上のCopilot BusinessおよびCopilot Enterprise向け「組織を指定したモデルルール(targeted organization model rules)」のプレビューを終了します。サポートは2027年1月12日までです。

**主な日程**

- **2026年12月1日:** まだこのルールを使っていないエンタープライズは、新たに使い始めることができなくなりました。
- **2027年1月12日:** GitHubが残っているルールを移行し、機能を削除します。

**2027年1月12日にGitHubが行うこと**

- モデルを有効にする各ルールについて、ルールが指定する各組織でそのモデルを「Enabled」に設定し、ユーザーのアクセスを維持します。
- エンタープライズがそのモデルを無効にしている場合は、エンタープライズ設定を「Let organizations decide」にし、それ以外のすべての組織でモデルを「Disabled」にします。
- そのうえで、モデルを任意(optional)にするルールを含め、すべてのルールを削除します。

**自分で移行する場合**

2027年1月12日までに、各組織のモデル設定、またはエンタープライズのモデル設定でモデルを設定し、そのあとルールを削除してください。

**エンタープライズチームモード(プレビュー)を使っている場合**

モデルポリシーにエンタープライズチームモードのプレビューを使っている場合、現在このルールは効果を持たず、対応は不要です。既存ルールを自分で移行できるのは、2027年1月12日より前にエンタープライズチームモードをオフにした場合のみです(この日にGitHubがルールを削除するため)。それ以降にオフにした場合、GitHubはユーザーのモデルアクセスを可能な範囲で復元します。

詳細はGitHubのドキュメント(Copilotモデルポリシー、エンタープライズチームへのアクセス付与[オプトインプレビュー])を参照してください。
