---
title: "Cohere、Parse 5.1を公開。文書解析の対応言語を9から80へ拡大、1,000ページあたり1.00ドル"
description: "Parse 5.1はページ画像を構造化されたMarkdownに変換するモデルで、対応言語が9から80に増え、スループットはParse 5.0の約4倍になった。Cohereによる12ベンチマーク平均は78.5。Parse 5.0は2027年2月15日に非推奨となる。"
pubDate: 2026-12-16
category: cohere
type: news
tags: [Cohere, Parse, OCR, 文書解析]
source: https://cohere.com/blog/parse-5-1
draft: false
importance: medium
---

Cohereは2026年12月16日、Parse 5.1を発表しました。契約書、提出書類、スキャン、スマートフォンで撮影した写真などのページ画像を、検索・RAG・エージェント向けの構造化Markdownに変換するモデルです。

**Parse 5.0からの変更点**

- 対応言語が9から80に拡大。中国語、ヒンディー語、ロシア語、オランダ語、ポーランド語、トルコ語、インドネシア語、ベトナム語、ヘブライ語、ペルシャ語、タイ語、ギリシャ語などが加わりました。
- 表、スキャン、撮影されたページの扱いが向上。
- スループットは約4倍。NVIDIA H100 1枚で毎秒8.7ページ(Parse 5.0は2.3ページ)。
- Cohere APIでの価格は1,000ページあたり1.00ドル。

**ベンチマーク(Cohere報告)**

- 12ベンチマーク(うち9が公開)の平均は78.5で、Parse 5.0を9ポイント以上上回りました。Cohereによると、テストした中で上回ったのはClaude Opus 5.5(82.3)のみで、Google Cloud Document AI、Azure Document Intelligence、Amazon Textractを上回っています。
- ParseBench 2は総合88.1で、33システム中2位。
- MDPBench(17言語)は89.6で、Parse 5.0の71.0から向上。

**提供形態と移行**

- Cohere API、Model Vault、Microsoft Foundry、Amazon SageMaker、プライベート/オンプレミス展開で利用でき、無料トライアルのAPIキーもあります。
- APIの入出力は変わらず、モデル名を`parse-v5.1`にするだけで切り替えられます。
- `parse-v5.0`へのリクエストは、Parse 5.0が2027年2月15日に非推奨となるまで、非推奨の通知付きで動作します。Parse 5.0のコンテナは今後メンテナンスされません。
