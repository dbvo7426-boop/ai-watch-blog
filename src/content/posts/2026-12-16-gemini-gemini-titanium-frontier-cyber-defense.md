---
title: "Google、サイバー防御向けの最先端モデル「Gemini Titanium」を発表 承認済みパートナー限定"
description: "Gemini Titaniumは脆弱性の発見、パッチ、リバースエンジニアリング、セキュリティ運用を対象とする。新設のFairwind Beaconの枠に限定され、料金は入力100万トークンあたり6ドル、出力30ドル。"
pubDate: 2026-12-16
category: gemini
type: news
tags: [Google, Gemini Titanium, サイバーセキュリティ, Fairwind, CodeMender, 料金]
source: https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/
importance: high
---

Googleは、防御的なサイバーセキュリティ向けの最先端モデル「Gemini Titanium」を発表しました。利用できるのは承認済みのパートナーだけで、Fairwind Programの中に新設された「Fairwind Beacon」という枠を通じて提供されます。この枠は、基本のFairwindより厳しい審査とセキュリティ管理を求めます。

**想定する7つの領域**

脆弱性の発見、エクスプロイト、ペネトレーションテスト、パッチ適用、マルウェアのリバースエンジニアリング、セキュリティ運用の支援、AIのレッドチーミングです。このうちリバースエンジニアリング、企業のセキュリティ運用、AIのレッドチーミングは、これまでGeminiモデルに学習させていなかったとGoogleは説明しています。

**報告された成果(Googleとパートナーによるもので、大半は第三者の検証を受けていません)**

- ChromeとCodeMender: 同クラスの競合モデルの5倍の、検証済みの脆弱性を発見し、そのうち140件はこれまで知られていないものでした。パッチの品質は、他の主要モデルより高いと評価された割合が97%超でした。
- Wiz Red Agent: 認証なしでクラウドに到達できる未知の経路を15分で発見しました。過去のエージェントの実行は、合計370時間超でも重大な発見がゼロでした。
- Mandiant: 単独のプログラムの約99.05%をバイト単位で再構築しました。従来のサイバー向けモデルは1%未満でした。コンピューター9台、脆弱性37件のテストネットワークでは、既知の権限昇格経路をすべて2時間未満で見つけました。
- Google Security Operations: 実際の顧客のアラートのベンチマークで85.2%、模擬の根本原因分析で79.9%を記録し、従来の最高スコアのモデルより2.3倍以上速く動きました。
- 初期のテスト: 研究者5人(組)が48時間アクセスし、100件を超えるゼロデイ脆弱性を報告しました。現在、責任ある開示の手続き中です。

**ベンチマーク**

- SEC-bench Proでpass@1が92.2%、SRE-Benchで成功率99.2%
- ExploitBench PLUSでChromeの任意コード実行の成功率が63.5%、ExploitBench V8では100%
- WebExploitBench v1.2では、Gemini 4 Neonを14.6ポイント上回る
- PostExploitBenchは、公開リーダーボードの首位で、ツール呼び出しはNeonより40%少ない
- AIのレッドチーミング: プロンプトインジェクションの攻撃成功率が65.3%、サイバー分野のジェイルブレイクで58.4%

**安全性**

Gray SwanのIndirect Prompt Injection Benchmark 1.0では、攻撃成功率は0.0%でした。バージョン2.0では、15回の試行で0.3%で、Neonの2.3%を大きく下回ります。CBRNへの対策と蒸留防止の保護は有効のままで、サイバー悪用の制御は、Fairwind Beacon内で認可されたテスト向けに設定できます。

**提供範囲**

- 現在は、一部のFairwind Beaconパートナーと重要インフラの顧客に、APIとCodeMenderを通じて限定提供されています。Googleは今後、より多くのパートナー、政府機関、重要インフラ事業者が、API経由のGemini for businessで使えるようにするとしており、CodeMenderでの提供は「数週間以内」の見込みです。
- 料金は、入力100万トークンあたり6ドル、出力100万トークンあたり30ドルです。
- Fairwind Beaconの対象は、承認された重要インフラ事業者、同盟国の政府、認可されたレッドチームやセキュリティ研究の提供者です。申し込みはFairwind Programのサイトか、Google Cloudの担当窓口から行います。
- Wizは、Scan for Goodプログラムを含むRed AgentにTitaniumを組み込んでいます。提供範囲を広げる時期は明らかにされていません。
