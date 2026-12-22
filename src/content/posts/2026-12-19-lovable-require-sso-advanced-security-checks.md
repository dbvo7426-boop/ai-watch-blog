---
title: "Lovable、新規アカウントのSSO必須化と、公開前の高度なセキュリティチェック必須化に対応"
description: "管理者は確認済みドメインでSSO経由のサインアップを必須にでき、オーナーは公開・更新の前にプロジェクト最新版への高度なチェックを要求できる。既存アカウントは引き続き使える。"
pubDate: 2026-12-19
category: lovable
type: news
tags: [Lovable, Enterprise, SSO, セキュリティ]
source: https://docs.lovable.dev/changelog
draft: false
importance: medium
---

Lovableの12月19日付の変更履歴に、管理者向けの機能が2つ載っています。

- **新規アカウントのSSO必須化(Enterprise):** ワークスペース設定 > Admin > Identityで、確認済みドメインにSSOを必須にできます。該当ドメインの新規ユーザーはSSOプロバイダー経由で登録する必要があります。既存アカウントはそのまま使えます。
- **公開前の高度なセキュリティチェック:** 管理者とオーナーは、誰かがプロジェクトを公開・更新する前に、最新版が高度なチェックの対象になっていることを要求できます。設定場所はワークスペース設定 > Admin > App permissions > Publishingです。
