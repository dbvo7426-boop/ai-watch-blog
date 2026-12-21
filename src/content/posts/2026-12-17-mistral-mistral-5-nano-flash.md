---
title: "Mistral、オープンウェイトのMoEモデル「Mistral 5 Nano」「Flash」をプレビュー公開"
description: "Nanoは総95B・アクティブ7B、Flashは総422B・アクティブ24B。重みはHugging Faceで修正MITライセンスにて公開され、APIは入力100万トークンあたり0.105ドルから。コンテキスト長は明らかにされていない。"
pubDate: 2026-12-17
category: mistral
type: news
tags: [Mistral 5, オープンウェイト, MoE, NVIDIA, 料金]
source: https://mistral.ai/news/mistral-5/
draft: false
importance: high
---

Mistralは「Mistral 5 Nano」と「Mistral 5 Flash」をプレビューとして公開しました。どちらもMoE(専門家混合)モデルで、テキスト、マルチモーダル、エージェント、推論、コーディングに対応する分類です。NVIDIAとNemotron Coalitionの一環として、DSX AI Factory Platform上で開発され、事前学習はMistralとNemotronの両チームの共同、事後学習はMistralが担当しました。

**モデル**

- Mistral 5 Nano:総パラメータ95B、アクティブ7B。NVIDIA Hopper GPU 1基、またはAPIで利用できます。
- Mistral 5 Flash:総パラメータ422B、アクティブ24B。
- コンテキスト長:記載なし。

**API料金(100万トークンあたり)**

| モデル | 入力 | キャッシュ入力 | 出力 |
|---|---|---|---|
| Flash | $0.21 | $0.025 | $0.60 |
| Nano | $0.105 | $0.0125 | $0.30 |

**提供形態とライセンス**

- 重みはHugging Faceで公開。APIはMistralのプラットフォームとOpenRouter、またMistral Vibeでは全有料ユーザーが使えます。
- ライセンスは「Mistral Ecosystem Open-Weight 5」で、修正版MITライセンスと説明されています。大きな収益を得るモデルホスティング事業者や大企業でなければ無料で、テストやベンチマークも認められています。

**Mistral発表の結果**

- Artificial Analysis Intelligence Index:Flashは40.4、Nanoは約35.6(グラフからの読み取り)。オープンウェイトの上位5つのうち2つを占めるとしています。
- 未公開のPR 200件による社内コーディング評価:Flashは77%を解決し、Mistral Large 4は60%、Devstral 2は6%。NanoはLarge 4を上回り、15倍以上高速とのことです。
- Surge AIのブラインド評価:FlashはKimi K3.1に68%、DeepSeek V4.1 Flash 1214に64%の勝率。
- Cyber Index:Flashがオープンモデルで最高。Nanoは28倍大きいKimi K3.1と並びます。
- 悪意あるサイバー関連の依頼の拒否率は、他の主要オープンウェイトモデルより高いとしています。レッドチームやペネトレーションテスト向けの利用は、KYC審査付きのCyber Programで審査済みパートナーに限られます。

数値はいずれもMistral自身の報告で、第三者による検証は記事に含まれていません。
