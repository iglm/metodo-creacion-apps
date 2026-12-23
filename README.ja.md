# アプリ作成メソッド - Lucas Mateo Tabares Franco

**Idiomas / Languages:** [Español](README.md) · [English](README.en.md) · [中文（简体）](README.zh-CN.md) · [Português](README.pt.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Русский](README.ru.md) · [हिन्दी](README.hi.md)

自宅で Android および Windows アプリケーションを作成するための実用的で規律ある方法。Biblioteca Lucas（2026-12-13）で痛い目を見て学びました。考え方は、開かないアプリを納品せずに速くビルドすることです。

## 原則

1. **納品前に実行する。**ビルド、署名、ハッシュの検証ではアプリが開くことは証明されません。すべての納品物はエミュレータまたは実機で少なくとも一度開かれ、メイン画面が確認されます。
2. **修正前に再現する。**スタックトレースや再現がなければ、すべての修正は当て推量です。最初のバージョンから技術的詳細付きのエラー画面を用意します。
3. **スレッドを分ける。**ネットワーク、ディスク、大きな解析は UI スレッドの外（`ExecutorService`）。インターフェースはメインスレッドのみ（`runOnUiThread`）。
4. **サイレントな失敗への防御。**assets、ネットワーク、JSON での try/catch。安全なデフォルト値。エラーを表示してきれいに閉じる `UncaughtExceptionHandler`。
5. **秘密はリポジトリの外に。**署名キーは環境または安全な保管庫経由。`*.jks`、`*.keystore`、`.env` は `.gitignore` に。公開前にスキャンします。
6. **公開データと内部データを分ける。**公開カタログはリポジトリに。キュー、チェックポイント、個人データはローカルで生成され、バージョン管理されません。
7. **部品に応じた言語。**CLI、サービス、単一ファイルの Windows バイナリには Go。軽量 APK には Gradle なしの純粋な Java。データの準備/検証には Python。パフォーマンスが要求する場合のみ Rust。

## 構造とドキュメント

- [docs/errores-biblioteca-lucas.md](docs/errores-biblioteca-lucas.md)：実際に犯したエラーと繰り返さない方法。
- [docs/checklist-entrega-app.md](docs/checklist-entrega-app.md)：あらゆるアプリを納品する前のチェックリスト。
- [docs/android-sin-gradle.md](docs/android-sin-gradle.md)：手動ビルド経路 aapt2/javac/d8/zipalign/apksigner。
- [docs/windows-go.md](docs/windows-go.md)：Go、GitHub Release、署名による Windows 経路。

## 使い方

1. ビルドする前に、原則とエラードキュメントを読んでください。理論ではなく、すでに払った代償です。
2. 部品に応じて経路を選びます：Gradle なしの Android（`docs/android-sin-gradle.md`）または Go による Windows（`docs/windows-go.md`）。
3. ビルドし、エミュレータまたは実機でアプリを開き、何かを納品する前にメイン画面を確認します。
4. `docs/checklist-entrega-app.md` の完全なリストと検証の証拠で締めくくります。ハッシュだけではありません。

## アプリリポジトリ

- `biblioteca-lucas-mateo`：書籍カタログ + キュー、Android、v2.3 動作中。
- `gembridge-companion-go`：Go の MCP companion、Release による Windows バイナリ。

## 状態とプライバシー

2026-12-13 から有効なメソッド。個人データ、キー、トークンはありません。著者：Lucas Mateo Tabares Franco。MIT ライセンス。


---

<!-- m374-mapa-visual -->
## 🗺️ リポジトリのビジュアルマップ

[![Last commit](https://img.shields.io/github/last-commit/iglm/metodo-creacion-apps?style=flat-square)](https://github.com/iglm/metodo-creacion-apps/commits) [![Repo size](https://img.shields.io/github/repo-size/iglm/metodo-creacion-apps?style=flat-square)](https://github.com/iglm/metodo-creacion-apps) [![Top language](https://img.shields.io/github/languages/top/iglm/metodo-creacion-apps?style=flat-square)](https://github.com/iglm/metodo-creacion-apps) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg?style=flat-square)](LICENSE)

このマップは、リポジトリが今日実際に含むものだけをまとめます：ツリー内の 27 ファイル、主言語 —、ライセンス MIT。上のバッジはGitHubの動的バッジ（最終コミット、サイズ、言語）で、手書きの数字ではありません。リポジトリが変わればバッジも自動で変わります。

### アーキテクチャと流れの概要

```mermaid
flowchart LR
  M["方法と記録された失敗"]
  CH["納品チェックリスト"]
  D["納品・検証済みアプリ"]
  V["検証と証拠"]
  M --> CH
  CH --> D
  D --> V
```

| 探しているもの | どこにあるか | 使い方／入り方 |
|---|---|---|
| ドキュメント（docs/） | [`docs/`](docs/) | リンク先のフォルダやファイルを開き、そのREADMEやガイドに従ってください。 |

### 実際の形態・プラットフォーム・バージョン

| 形態／プラットフォーム | どこにあるか | 正直な注記 |
|---|---|---|
| Guías | [docs/](docs/) | このREADMEの上のセクションに手順の詳細があります。 |

著者：**Lucas Mateo Tabares Franco** · ライセンス MIT · リポジトリ：[`iglm/metodo-creacion-apps`](https://github.com/iglm/metodo-creacion-apps)

<!-- donaciones-lucas-mateo -->
## このプロジェクトを支援する

このプロジェクトはそのライセンスの下で無料かつオープンソースであり、今後もそうあり続けます。役に立つと感じ、Lucas Mateo Tabares Franco の仕事を支援したい場合は、任意で寄付できます。寄付は使用の要件ではなく、機能やサポートを購入するものでもなく、ライセンスを変更するものでもありません。

- **Binance Pay ID（Binance UID）:** `73300140`

<details>
<summary>暗号資産による寄付</summary>

- **USDT（BEP20 / BNB Smart Chain ネットワーク）:** `0x21a82b85832c9bd69f09481ade36322aff25d125`
- **BTC（Bitcoin ネットワーク）:** `16QGQmpUQBnkSLtwcQQk8oYvLP9Er6EJQT`
- **TRX（Tron / TRC20 ネットワーク；最低入金 >0.99 TRX）:** `TT3zts896npdPcZgv8wTtJRQV7TJzSxaxv`

各資産に示されたネットワークのみを使用してください。別のネットワークで送ると資金を失う可能性があります。
</details>
