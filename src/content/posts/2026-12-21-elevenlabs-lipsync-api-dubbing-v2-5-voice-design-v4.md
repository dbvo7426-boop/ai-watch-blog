---
title: "ElevenLabs、口の動きを音声に合わせるLipsyncをAPIで提供 Dubbing v2.5が既定に、Voice Design v4も追加"
description: "Lipsync APIは、動画の元の音声や差し替え音声に口の動きを合わせ、1080pなら最長60分に対応。モデル未指定の吹き替えは、歌にも対応するv2.5に切り替わる。Voice Design v4もAPIで利用できる。"
pubDate: 2026-12-21
category: elevenlabs
type: news
tags: [ElevenLabs, Lipsync, 吹き替え, Voice Design, API]
source: https://elevenlabs.io/docs/changelog
draft: false
importance: medium
---

ElevenLabsは12月21日付の変更履歴で、動画と音声のツールに関する3つの主な更新を公開しました。

## Eleven Lipsync API

`eleven_lipsync_v1`は、動画に映る人物の口と顔の下半分だけを変え、動画の元の音声や、吹き替えなどの差し替え音声に合わせます。

- **上限:** 1080p以下は最長60分、それを超える解像度(最大4K)は最長15分。入力は1件あたり最大3GiBです。
- **同時実行数:** 既定で2件、Enterpriseは5件。
- **課金:** 元の動画の長さで計算し、4K出力は標準料金の1.5倍です。失敗したジョブは課金されません。
- **保持期間:** ジョブは既定で完了後48時間まで取得できます。
- **対象外:** ゼロデータ保持のワークスペース、HIPAA対応の利用、EUとインドのデータレジデンシー。

Lipsyncは、有料の動画吹き替えのオプションとしても、有料プランのImage and Videoでも利用できます。

## Dubbing v2.5が既定に

- すべてのワークスペースで利用でき、音源を分離しなくても、歌をセリフと同時に吹き替えられます。
- **連携の確認が必要:** `model_id`を省略して吹き替えプロジェクトを作成すると、v2.5が使われるようになりました。v2も引き続き選べます。
- 言語情報の応答は、`voice_settings`に`null`ではなく実際に適用される設定を返します。
- Enterprise以外のプランでは、元の音声に権利で保護された楽曲が含まれないかを確認し、該当すると吹き替えを停止します。

v2.5は12月15日に発表されていました。

## Voice Design v4

`eleven_ttv_v4`を使い、APIで声の設計とリミックスができます。作った声はすべての音声合成モデルで使えます。`loudness`は指定できないため、音量はプロンプトで説明します。リミックスの既定は引き続きv3です。
