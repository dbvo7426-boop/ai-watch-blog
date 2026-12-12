---
title: "GitHub Desktop 4.0、アカウントごとのコミットとCopilotによるコミット支援"
description: "GitHub Desktop 4.0で、アカウントごとにコミットの名前とメールを設定できるようになり、変更を分割して複数のコミットを作るCopilotコミット支援も加わりました。"
pubDate: 2026-12-10
category: copilot
type: news
tags: [GitHub Desktop, GitHub Copilot, Git]
source: https://blog.github.com/changelog/2026-12-10-github-desktop-4-0-account-aware-authorship-and-copilot-assisted-commits-ga-ga/
draft: false
importance: medium
---

GitHub Desktop 4.0では、コミットの扱いが2点変わりました。アカウントごとに専用のコミット用IDを持てること、そしてCopilotがコミットを計画して作成してくれることです。

## アカウントに応じたコミットの作成者

これまでは、リポジトリに割り当てたアカウントでサインインはできても、コミットにはGit設定の名前とメールが使われていました。そのため、仕事用リポジトリに個人のメールが付いたり、その逆が起きたりしました。4.0では、各リポジトリが割り当て済みのアカウントでコミットします。

- アカウントごとにコミットの名前とメールを設定でき、そのアカウントのリポジトリでは自動で使われます。他のGitアプリが使うIDは変わりません。
- どのリポジトリがどのアカウントを使うかを、アカウント設定で選べます。
- 新しいリポジトリを作るときにアカウントを選べます。
- 希望すれば、これらのIDをターミナルやエディターなど外部のGitアプリと共有できます。既定ではオフです。

これは、個人用と仕事用のアカウント(同じホストの複数アカウントを含む)を並べてサインインできるようにした3.7.0を土台にしています。

## Copilotによるコミット支援

従来のCopilotは、1つのコミットのメッセージを書くだけでした。今回は、含める変更を選ぶと、Copilotが計画して分割し、それぞれにメッセージを生成した焦点の絞られたコミットを作ります。Git操作の主導権はユーザーにあり、問題が起きても復旧できます。

## 提供状況

Copilotのコミット支援は、すべてのGitHub Copilotプランで利用できます。GitHub Desktop自体は無料ですが、Copilotを使う機能にはCopilotの利用資格が必要です。更新はGitHub Desktopのアプリページから行えます。
