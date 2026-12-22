---
title: "Perplexity、Search APIを刷新。pplx fastは1,000リクエスト$1のまま、位置情報とスナップショット指定を追加"
description: "pplx fastの中央値レイテンシは約130ms、12のベンチマーク群の平均は73.3%で、価格は据え置き。新パラメータはlatitude、longitude、snapshot_as_of。数値はいずれもPerplexity自身の報告。"
pubDate: 2026-12-21
category: perplexity
type: news
tags: [Perplexity, Search API, レイテンシ, ベンチマーク]
source: https://www.perplexity.ai/hub/blog/improving-perplexity-search-api
draft: false
importance: high
---

PerplexityはSearch APIの更新を公開し、「これまでで最速かつ最も正確なウェブ検索API」と位置づけました。対象は高速ティアの「pplx fast」で、価格は従来どおり1,000リクエストあたり$1です。以下の数値はすべてPerplexity自身の報告です。

**開発者向けの変更**

- 新しいリクエストパラメータとして、地域検索用の`latitude`と`longitude`、指定日時以前に保存されたページに結果を限定する`snapshot_as_of`が加わりました。後者は最大365日前まで遡れ、Time Machineインデックスは90.6億件の過去スナップショットを持ちます。
- `site:`、完全一致の引用符、各種フィルタといった演算子を、LLMによる書き換えなしで直接解釈します。フィルタ付きクエリのp99レイテンシは3分の1になりました。
- 鮮度が重要なクエリは新着インデックス用のランカーに振り分けられます。新しいページは数日ではなく数分でライブインデックスに入ります。
- Search APIはAgent API、Decisions API、Monitor APIの基盤にもなっています。ドキュメントはdocs.perplexity.ai/docs/search/overviewです。

**品質(提供元報告)**

- pplx fastは12のベンチマーク群の平均で73.3%。Exa Autoは68.4%、Exa Liteは67.2%、Parallel Advancedは63.3%、Parallel Fastは61.8%です。
- 公開ベンチマークはWANDR 77.5%、FrontierFinance 41.3%、FinSearchComp 73.5%。第三者評価ではAA-Omniscienceが74.8%(Parallel Advancedは74.4%)、Vals Web Search Indexが58.2%(Parallel Fastは57.5%)です。
- BrowseCompとDeepSearchQAは、ベンチマークの漏洩があるとして除外しています。

**レイテンシ**

- 12月11〜17日の評価では中央値130ms、p95で160ms。Exa Autoは1,150msと2,720msです。
- 本番環境(11月26日〜12月7日)では中央値約110ms、p95で170msでした。
- Photonへの移行により、毎秒1,000クエリ時の99パーセンタイル遅延は800ms超から250ms未満になりました。

**インデックスとインフラ**

- ライブインデックスは価格を上げずに12.7倍に拡大しました。URLデータベースは1.3兆件、アーカイブは3,000億文書、提供用インデックス(Photon)は1,000億文書です。
- ランキングの最終段は2.5億パラメータのFP8ニューラルリランカーで、根拠スニペットは70%短くなりました。
- ライブのリクエスト経路からPythonを外してRustサービスに置き換え、ベクトル検索はローカルNVMe SSDへ移して、ベクトル用RAMを4.6分の1にしました。代償としてインデックス構築は32%長くなります。
- Perplexityによると、Search APIリポジトリの週あたりマージ済みPRは3.5倍になり、半数超をエージェントが提案しています。
