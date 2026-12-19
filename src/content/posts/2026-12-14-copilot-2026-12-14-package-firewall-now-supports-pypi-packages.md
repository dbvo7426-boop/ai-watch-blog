---
title: "GitHub package firewall、PyPIのPythonパッケージに対応"
description: "GitHub Enterprise Cloud向けのパブリックプレビューとして、package firewallがPyPIのパッケージもエンタープライズのポリシーで検査します。プレビュー期間中は無料です。"
pubDate: 2026-12-14
category: copilot
type: news
tags: [package firewall, PyPI, サプライチェーンセキュリティ, パブリックプレビュー]
source: https://blog.github.com/changelog/2026-12-14-package-firewall-now-supports-pypi-packages/
importance: medium
---

GitHub package firewallが、公開PyPIレジストリからインストールされるPythonパッケージを、エンタープライズのポリシーに照らして検査できるようになりました。これまではnpmパッケージのみが対象でした。

## 仕組み

PythonのパッケージマネージャーをエンタープライズのGitHub package firewallのエンドポイントに向けるだけです。そのエンドポイント経由で取得されるすべてのパッケージがインストール前に検査され、ポリシーに違反したものは自動的にブロックされます。

## ポリシーの選択肢

- 既知のマルウェア勧告があるパッケージをブロック
- 指定した深刻度以上の脆弱性があるパッケージをブロック
- インストール前に最低限のパッケージ公開経過日数を要求
- アテステーションのダウングレードをブロック

npmと同様に、エンタープライズ管理者は特定のパッケージを許可・ブロックでき、例外申請もエンタープライズ設定で確認できます。

## 提供状況

GitHub Enterprise Cloud(データレジデンシーを含む)向けのパブリックプレビューで、プレビュー期間中は無料です。設定方法はドキュメント「Protecting endpoints with GitHub package firewall」に記載されています。フィードバックはGitHub Communityのディスカッションで受け付けています。
