---
title: "AnthropicがClaude Opus 5.6とSonnet 5.6を公開 料金は従来どおり100万トークンあたり$4/$20と$2/$10"
description: "Claude Opus 5.6とSonnet 5.6が、Claude Platform、AWS、Google Cloud、Microsoft Foundryで利用可能に。料金は据え置きで、思考は常時オン、ブロックされた依頼は以前のモデルへ振り分ける新しい安全対策が入った。"
pubDate: 2026-12-21
category: claude
type: news
tags: [Anthropic, Claude Opus 5.6, Claude Sonnet 5.6, API, 安全対策]
source: https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6
importance: high
---

Anthropicは2026年12月21日、Claude Opus 5.6(`claude-opus-5-6`)とClaude Sonnet 5.6(`claude-sonnet-5-6`)を公開しました。Anthropicによると、Opus 5.6は安全対策を強化するため、一般公開を遅らせていました。

**料金と提供先**
- Opus 5.6は入力$4/出力$20(100万トークンあたり)、Sonnet 5.6は$2/$10で、どちらも前世代と同額です。
- Opus 5.6のFast modeは$8/$40で、最大2.5倍の速度です。Google Cloudで利用でき、Claude Platform本体には「近日対応」とされています。Google管理の場合の価格はGoogle Cloudが決めます。
- Claude Platform、Amazon Web Services、Google Cloud、Microsoft Foundryで利用できます。Claudeアプリでは両モデルが有料プラン全体で使え、無料ユーザーの既定はSonnet 5.6です。
- Opus 5.6は、ゼロデータ保持の対象組織でない限り、30日間のデータ保持が必要です。

**ベンチマーク(提供元の公表値)**
- Opus 5.6とOpus 5.5の比較: FrontierCode 2.0 Main 57.6%(Xhigh)対47.3%、Terminal-Bench 4.1 73.0%対69.2%、AutomationBench 1.5 63.0%対27.0%、RoboDojo Sim 82.2%対39.4%、AA Intelligence Index v5.1 65対55。
- Sonnet 5.6とSonnet 5.5の比較: FrontierCode 2.0 Main 52.1%対42.2%、Terminal-Bench 4.1は67.9%対68.8%(わずかに低下)、AA Intelligence Index 59対52。
- AnthropicはOpus 5.6のHigh(61)とMax(65)のスコアについて、同指数でGPT-6.3 Astraの最高値と並び、コストは約3分の1だと述べています。

**APIの挙動**
- 両モデルとも思考は常時オンで、オフにしようとするとエラーになります。思考の要約は推論の終了後にまとめて届きます。Sonnet 5.6の既定の努力レベルは`medium`です。
- 5.5向けのコードは、会話の途中でシステムプロンプトやツール、過去のメッセージを編集していると5.6で動かなくなる場合があります。Anthropicは移行チェックリストを案内しています。
- 新しい停止理由`schema_enforcement_failed`が追加されました。Claude 5.5より後のモデルで、構造化出力や厳密なツール呼び出しがスキーマに合わなかった場合に返ります。
- 思考タイトル(ベータ)は、Claude 4以降向けの短い状況表示です。`thinking.display: "titles"`と`thinking-display-titles-2026-12-01`ベータヘッダーで有効にします。
- Admin APIに、Enterprise組織向けのClaude Academy受講状況の取得が加わりました(`read:academy`スコープ。HIPAA対応を有効にした組織は対象外)。

**安全対策**
分類器がブロックした依頼は、通知のうえ以前のモデルへ振り分けられ、開発者はAPIでこのフォールバックを有効にできます。生物学関連はOpus 5またはSonnet 5.5へ(発動率0.5%未満)、暗号と高度な数学はOpus 5.5またはSonnet 5.5へ(0.1%未満)、LLMの事前学習研究はOpusのみOpus 5.5へ(0.1%未満)振り分けられます。有害な画像は振り分けずにブロックされます。AnthropicはOpus 5.6について、安全対策なしでも責任あるスケーリング方針のCB-2しきい値を満たすとしています。Sonnet 5.6は満たしませんが、生物学の安全対策が初めて適用されます。

**アプリ側**
プロアクティブなClaude Duetと、新しいアーティファクト形式のClaude 3D Buildsが順次提供され、コンピューター操作はPro、Max、Ultraで使えます。1月3日までは、対象プランの利用枠が最大2倍になります。

**明らかにされていない点**: コンテキストウィンドウ、最大出力長、知識のカットオフ、モデルの規模は発表ページに記載がありません。ベンチマークや先行利用者の数値は提供元の公表値で、第三者による検証はされていません。
