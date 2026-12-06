> [!IMPORTANT]
> **このリポジトリはアーカイブ（読み取り専用）されています。**
>
> `pgextwin` における `hypopg` の Windows x64 向け最新バイナリ配布およびビルド管理は、中央リポジトリへ移行しました。今後の最新版取得・お問い合わせは以下の移行先をご利用ください。
>
> - **カタログサイト（日本語）**: https://pgextwin.github.io/catalog/ja/
> - **カタログサイト（English）**: https://pgextwin.github.io/catalog/en/
> - **中央リポジトリ**: https://github.com/pgextwin/build
> - **最新バイナリ（中央 Releases）**: https://github.com/pgextwin/build/releases （タグ形式: `hypopg/v<ver>-windows.<n>`）
> - **Windows CLI 配布元**: https://github.com/pgextwin/catalog/releases
> - **不具合報告・お問い合わせ窓口**: https://github.com/pgextwin/build/issues
>
> ※本リポジトリの過去の Release 資産・タグ・ソース履歴は、履歴参照およびライセンス・署名監査証跡の保全のため読み取り専用で残存しています。新規インストール・更新には上記の中央 Releases またはカタログサイトをご利用ください。

# HypoPG — Windows x64 バイナリ

[English](README.md) | 日本語

[HypoPG](https://github.com/HypoPG/hypopg)の**非公式Windows x64バイナリ**を配布しています。仮想インデックスを作成し、実際のインデックスを追加せずに実行計画を検討できます。

## ダウンロードと対応環境

[最新の公開Release](https://github.com/pgextwin/hypopg/releases/latest)からダウンロードできます。[過去のReleases](https://github.com/pgextwin/hypopg/releases)も確認できます。PostgreSQL **14〜18**向けの公開状況は[pgextwinカタログ](https://pgextwin.github.io/website/ja/)に掲載しています。

**利用中のPostgreSQLメジャーバージョンに一致するZIP**を選んでください。異なるメジャー向けのファイルは混在させないでください。PostgreSQL 14は2026年11月12日にコミュニティサポートが終了します。過去の配布ファイルはその後も残る場合があります。

## インストール

1. 事前にバックアップを取り、[上流ドキュメント](https://github.com/HypoPG/hypopg)で必要な環境を確認します。
2. 既存ファイルの入れ替え前にPostgreSQLを停止し、対応するZIPを展開します。
3. ZIP内のlib/とshare/extension/のファイルを、PostgreSQLの同名ディレクトリへ配置してください。
4. ファイルの配置と必要な設定を終えてからPostgreSQLを起動し、利用するデータベースで`CREATE EXTENSION hypopg;`を実行します。通常の仮想インデックス利用には共有ライブラリの事前ロードは必要ありません。

ダウンロードしたZIPは、Releaseに掲載された`SHA256SUMS.txt`と照合できます。ReleaseによってはSPDX形式のSBOM、脆弱性レポート、署名付き証明も提供されています。本番環境に導入する前に、検証環境で動作を確認してください。

## 上流プロジェクトとライセンス

使い方、設定、制限事項は[上流のHypoPG](https://github.com/HypoPG/hypopg)を参照してください。本配布は上流の公式Windows版ではありません。再配布条件は同梱のライセンス表記に従います。
