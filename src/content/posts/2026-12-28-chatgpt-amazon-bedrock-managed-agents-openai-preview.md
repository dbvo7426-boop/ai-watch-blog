---
title: "AWS、OpenAIモデルのエージェントをBedrockで運用する「Bedrock Managed Agents for OpenAI」を紹介"
description: "OpenAIのCodexハーネスをAWSが運用し、長時間動くエージェントを作れるプレビュー機能。推論と会話の状態はBedrock上に残り、コマンドは利用者が管理する環境で動く。機能自体の追加料金はない。"
pubDate: 2026-12-28
category: chatgpt
type: news
tags: [OpenAI, AWS, Amazon Bedrock, Codex]
source: https://aws.amazon.com/blogs/machine-learning/introducing-amazon-bedrock-managed-agents-for-openai-preview/
draft: false
importance: medium
---

AWSは、OpenAIのモデルを使うエージェントを構築・実行できる「Amazon Bedrock Managed Agents for OpenAI」(BMA)のプレビューを公式ブログで紹介しました。

**仕組み**

- OpenAIのCodex製品で使われているエージェントの実行基盤(Codexハーネス)を、AWSがBedrock上で運用します。
- エージェントの反復処理、会話の保存、長くなった履歴の圧縮、サブエージェントの並列実行などを任せられます。
- 推論とセッションの状態はBedrockに置かれます。コマンドやローカルツールは、Bedrock AgentCore runtimeか自前のマシンで実行します。実行環境なしでも使えます。
- 認証はAWSのIAMを使い、OpenAIのAPIキーは不要です。APIはOpenAIのAgents APIに準じています。

**提供範囲と料金**

- ドキュメントに記載されたリージョンは、バージニア北部、オハイオ、オレゴン、ムンバイの4つです。東京は含まれていません。
- プレビュー中、BMA自体の料金はかかりません。モデルの推論と、エージェントが使うAWSリソースの料金は通常どおり発生します。

**注意点**

- エージェントとセッションは自動では削除されません。不要になったものは利用者が削除する必要があります。
- プレビューのため、仕様は変わる可能性があります。
