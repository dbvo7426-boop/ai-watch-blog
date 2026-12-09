---
title: "Dependabotのセルフホストランナー、Docker 23以上が必須に"
description: "2027年2月1日から、Dockerを使うセルフホストランナーでのDependabot更新にはDocker Engine 23.0.0以上が必要になります。古い版では失敗します。"
pubDate: 2026-12-08
category: copilot
type: news
tags: [GitHub, Dependabot, Docker, セルフホストランナー]
source: https://blog.github.com/changelog/2026-12-08-dependabot-will-require-docker-v23-or-higher-ga/
draft: false
importance: medium
---

2027年2月1日から、Dockerを使うセルフホストランナー上のDependabot更新には、2023年2月にリリースされたDocker Engine 23.0.0以上が必要になります。

## 詳細

- **影響:** 要件が適用された後は、古いDockerのバージョンでのDependabotジョブは失敗します。
- **エアギャップ環境:** Dependabotのイメージを手動で取得している場合、取得を行うマシンもDocker 23.0.0以上である必要があります。
- **必要な対応:** ランナーのDocker Engineのバージョンを確認し、必要ならアップグレードしてください。
- **Actions Runner Controller:** `dind`モードを使っている場合は、`docker:dind`イメージのバージョンを確認してください。チャートの既定のタグ(バージョン未固定)はすでに要件を満たしています。

詳細は、GitHubのセルフホストランナー要件と、GitHub Enterprise Serverのランナー要件のページで案内されています。
