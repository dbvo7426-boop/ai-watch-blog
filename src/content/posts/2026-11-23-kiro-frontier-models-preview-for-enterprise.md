---
title: "Kiro EnterpriseでClaude Fable 5.2、GPT 6.2 Astra、GPT 6 Lunaがプレビュー提供に"
description: "Kiroは11月23日から27日にかけて、Kiro Enterprise組織向けに3つのモデルをプレビューで順次提供しました。いずれも100万トークンのコンテキストで、推論は米国内のみ、クレジット倍率はモデルごとに異なります。"
pubDate: 2026-11-23
category: kiro
type: news
tags: [Kiro, Enterprise, Claude Fable 5.2, GPT 6.2 Astra, GPT 6 Luna]
source: https://kiro.dev/changelog/models/claude-fable-5-2-for-enterprise/
draft: false
importance: medium
---

Kiroは2026年11月23日の週に、Kiro Enterprise組織向けに3つのモデルをプレビューで追加しました。いずれも100万トークンのコンテキストウィンドウを持ち、推論は米国内でのみ行われます。

## モデル

| 日付 | モデル | クレジット倍率 |
|---|---|---|
| 11月23日 | Claude Fable 5.2 | 6倍 |
| 11月25日 | GPT 6.2 Astra | 7.2倍(27万2千トークン超は14.4倍) |
| 11月27日 | GPT 6 Luna | 0.2倍(27万2千トークン超は0.4倍) |

- **Claude Fable 5.2:** 複数リポジトリにまたがる大きく曖昧な課題、自分の作業のテスト、長時間実行でのサブエージェント連携など、難度の高い技術作業向けです。利用できる組織は、モデルガバナンスで有効にします。IDEやCLIの再起動、Crewでの`kirocrew restart`、Kiro Webの再読み込みが必要になる場合があります。Fable 5.2のトラフィックはすべて、法令で別途求められない限り最大30日間保持され、自動のオフライン不正検知に使われます。検知されたものはAWSによる人手のレビューを受ける場合があります。
- **GPT 6.2 Astra:** OpenAIの、複雑で多段階の作業(既存コードベースへの変更の実装とテストなど)向けフロンティアモデルです。プレビュー中はアクセスが限定されます。
- **GPT 6 Luna:** こちらもプレビュー中はアクセスが限定されます。

## そのほかのEnterprise関連の変更

- KiroがAWSのSOC 2 Type IIレポートの対象範囲に含まれました(11月25日)。
- CLI 3.6.0(11月23日)で、`SubagentStop`フック、フック出力全文の保存、`/compact`の要約へのカスタム指示が加わりました。
