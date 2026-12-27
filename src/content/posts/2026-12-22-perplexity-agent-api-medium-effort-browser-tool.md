---
title: "Perplexity Agent API、mediumの推論設定をGPT-6 Lunaに変更し、high/xhighにブラウザツールを追加"
description: "mediumはHydra 1 Flashに代わりopenai/gpt-6-lunaを使う構成に解決される。high/xhighにはCode Modeのプログラムからのみ動くbrowserツールが加わる。旧バージョンは固定して使える。"
pubDate: 2026-12-22
category: perplexity
type: news
tags: [Perplexity, Agent API, 推論レベル, ブラウザツール]
source: https://docs.perplexity.ai/docs/resources/changelog
draft: false
importance: low
---

Perplexityは、APIの変更履歴でAgent APIのeffort（推論レベル）の変更を公開しました。

- `medium`は`medium@2026-11-11.0`に解決され、`openai/gpt-6-luna`を使います。12月17日に導入したHydra 1 Flash構成に代わるものです。Hydra 1 Flashを使い続けるには`effort: "medium@2026-12-17.0"`を指定します。
- `high`と`xhigh`に`browser`ツールが加わり、それぞれ`high@2026-12-10.0`、`xhigh@2026-12-10.0`に解決されます。
- どちらもブラウザはCode Modeのプログラムからのみ動きます。`tool_choice`に`{"type": "browser"}`を指定したリクエストはHTTP 400を返します。
- ブラウザなしの従来のツール構成を保つには、`2026-12-01.0`のバージョンを固定します。
