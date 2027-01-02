---
title: "AIエージェントがツールやデータを探すための規格「ARD」が1.0に——公的統計を探せる「Banyan」も公開"
description: "Agentic Resource Discovery 1.0は、MCPサーバーやスキル、データを共通の形式で検索できるようにする規格。BanyanはSECや世界銀行などの12万5,000超の項目を対象とし、Hugging Face上でAPIキーなしで使える。"
pubDate: 2026-12-31
category: other
type: news
tags: [Hugging Face, エージェント, MCP, オープンデータ]
source: https://huggingface.co/blog/agentic-resource-discovery
draft: false
importance: low
---

AIエージェントが必要なツールやデータを実行中に探すための規格「Agentic Resource Discovery（ARD）」が、バージョン1.0になりました。Hugging Faceのブログで発表され、この規格を使うデータ検索サービス「Banyan」も同サイトで公開されています。

## ARD 1.0とは

エージェントに使わせたい機能を、あらかじめすべて設定ファイルに書いておく代わりに、必要なときに検索して見つける仕組みです。6月の公開時はMCPサーバーやスキルなどが対象でしたが、データも同じ方法で探せるようになりました。複数の検索サービスを、情報の出どころを保ったまま連携させることもできます。

## Banyanでできること

- **対象**: 米国証券取引委員会（SEC）、世界銀行、Eurostat、米国国勢調査局などが公開する12万5,000超の項目
- **仕組み**: データそのものは複製せず、項目の意味、単位、注意点、取得方法の説明を返す。エージェントはその説明をもとに、公開元から最新の数値を直接取得する
- **使い方**: MCP対応のクライアントに`https://huggingface-banyan-search.hf.space/mcp`を登録する。APIキーは不要

## 効果

公的データを使う18問で試したところ、平均の所要時間は130.8秒から45.9秒に、推論の費用は約半分に減ったとしています。正確さは、試したすべてのモデルで同等以上でした。いずれも開発側による測定です。
