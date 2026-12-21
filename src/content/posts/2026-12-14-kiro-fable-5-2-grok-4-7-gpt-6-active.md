---
title: "Kiro、Claude Fable 5.2・Grok 4.7・GPT 6 Luna・GPT 6.2 AstraをExperimentalからActiveへ"
description: "Fable 5.2、GPT 6 Luna、GPT 6.2 AstraはKiro Enterprise限定、Grok 4.7はPro、Pro+、Pro Max、Powerで利用できる。Experimentalの表示と補償の除外規定は適用されなくなる。"
pubDate: 2026-12-14
category: kiro
type: news
tags: [Kiro, モデル, Claude Fable 5.2, Grok 4.7, GPT 6]
source: https://kiro.dev/changelog/models/fable-5-2-grok-4-7-gpt-6-active/
draft: false
importance: low
---

Kiroは2026年12月14日、4つのモデルをExperimentalからActiveへ移し、本番業務向けの完全なサポート対象としました。

**利用できる範囲**

- Claude Fable 5.2、GPT 6 Luna、GPT 6.2 Astra:Kiro Enterprise組織のみ。提供は限定的で、組織によっては表示されないことがあります。
- Grok 4.7:Pro、Pro+、Pro Max、Powerの利用者。

**変わる点**

- Experimentalの表示が外れます。
- Kiro Excluded Modelsの補償(indemnity)の除外規定が、これらのモデルには適用されなくなります。
- リージョン、対応サーフェス、コンテキストウィンドウ、クレジット倍率、推論スコープは変わりません。

最新のモデル一覧を読み込むには、IDEまたはCLIを再起動するか、Crewなら`kirocrew restart`、Kiro Webならブラウザを更新します。

なお12月11日には、Grok 4.7、GPT 6 Luna、GPT 6.2 Astraが、`eu-central-1`(フランクフルト)のEUプロファイルを持つEnterprise組織でも使えるようになりました。いずれもオプトインで、管理者がモデルガバナンスで有効にします。EUプロファイルからのリクエストはグローバルなクロスリージョン推論を使うため、EU域外で処理される場合があります。
