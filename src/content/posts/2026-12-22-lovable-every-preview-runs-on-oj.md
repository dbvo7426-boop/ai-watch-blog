---
title: "Lovable、全プレビューをViteから自社製Rust製開発サーバー「OJ」へ移行完了"
description: "OJはTypeScriptのコンパイル、型チェック、Lintを内蔵した単一のRustバイナリ。Lovableの計測では、FCPの中央値は9.1秒（Viteは16.5秒）、メモリ中央値は409MiB（同933MiB）。MITライセンスで公開。"
pubDate: 2026-12-22
category: lovable
type: news
tags: [Lovable, OJ, Rust, Vite, 開発サーバー, オープンソース]
source: https://lovable.dev/blog/every-preview-runs-on-oj
draft: false
importance: medium
---

Lovableは、すべてのプレビューが自社製のRust製開発サーバー「OJ」で動くようになり、Viteからの移行が完了したと発表しました。Lovable自身のアプリのビルドにもOJを使っています。

**ロールアウト**

- フラグで段階的に展開。社内ユーザー、10月下旬に10%、11月上旬に50%、その後全員の順です。
- 2回停止しました。10%の時点で古いコードが表示されるプレビューがあり、50%の時点で一部のTanStack Startアプリがハイドレーションに失敗しました。

**OJの仕組み**

- OxcでTypeScriptとJSXをコンパイルし、モジュールグラフを持ってキャッシュする単一のRustバイナリ。モジュール応答は中央値0.2ms、p95で4.2msです。
- V8とDenoランタイムを内蔵し、Node、Bun、Denoの別途インストールは不要。Lovableアプリは6プロセスから2プロセスになり、バイナリは約30MBから約98MBに増えました。
- 単純なReactアプリはJavaScriptエンジンなしで起動でき、最速で最初のページまで約27〜39ms。JavaScriptが必要な設定ではエンジンが起動し、385〜649msかかります。
- 型チェック（`oj typecheck`）とLint（`oj lint`）を内蔵。実行時の`import.meta.env`の値は再起動なしで変更できます。

**Lovableが示した結果（本番環境。厳密な比較実験ではない）**

- FCPの中央値：OJ 9.1秒、Vite 16.5秒。
- p95のサーバーTTFB：1.36秒、Vite 2.87秒。
- 常駐メモリ中央値：409MiB、Vite 933MiB。
- ホットアップデートの遅延中央値：82ms、Vite 157ms。
- Lovableアプリの本番ビルド：ある計測で83秒（Vite 180秒）、後の計測でVite 8.4.0に対し109秒（134秒）。
- 型を使うLint：OJは22.4秒・ピークメモリ3.9GB、tsgolintは80.5秒・23.9GB。

**提供状況**

OJはMITライセンスのオープンソース（github.com/lovablelabs/oj）です。`brew install lovable-oj`、`cargo install oj --locked`、AURの`lovable-oj-bin`でインストールし、`oj dev`を実行します。今後、Lovableアプリは`vite build`から`oj build`へ移行し、WebAssembly版も開発中です。
