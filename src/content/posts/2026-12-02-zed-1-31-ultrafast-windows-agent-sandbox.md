---
title: "Zed 1.31.0、OpenAIモデル向けUltrafast速度とエージェントコマンド用のWindowsネイティブサンドボックスを追加"
description: "Zed 1.31.0では、エージェントのモデル・プロファイル・thinking effortをスレッド単位で変更でき、対応するOpenAIおよびChatGPT Subscriptionのモデルにはウルトラファーストの応答速度が加わった。SSH・WSL・開発コンテナでのグローバルなエージェントスキルにも対応する。"
pubDate: 2026-12-02
category: zed
type: news
tags: [Zed, エージェント, Windows, サンドボックス, OpenAI]
source: https://zed.dev/releases
draft: false
importance: medium
---

Zedは2026年12月2日、安定版1.31.0を公開しました。リリースノートの主な内容は次のとおりです。

- Zed Agentのモデル、プロファイル、thinking effortの変更を、現在のスレッドだけに適用できます。
- 対応するOpenAIおよびChatGPT Subscriptionのモデル向けに、Ultrafastの応答速度を追加。
- SSH、WSL、開発コンテナのプロジェクトで、リモートマシンの`~/.agents/skills`にあるグローバルなエージェントスキルを読み込みます。
- エージェントのコマンド用に、WSLではなくAppContainerでネイティブに動作するWindowsサンドボックスを追加。
- プロジェクトのスキャンとレイアウトの性能が向上しました。
