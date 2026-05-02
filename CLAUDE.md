# CLAUDE.md

このファイルは、リポジトリ内で作業する Claude Code (claude.ai/code) に対してガイダンスを提供します。

## リポジトリの目的

nttpc-dev の CLPF チームメンバー向けの**チームドキュメントリポジトリ**です。チームが使用するコード管理ツールの運用ルールおよびセットアップマニュアルを収録しています。

## リポジトリ構成

- **リポジトリの運用ルール.md** — トップレベルのポリシー: 新規リポジトリは（AWS CodeCommit を除き）すべて `github.com/nttpc-dev` 組織に作成する
- **claude code/** — 社内環境（Secured PC）向け Claude Code CLI のインストール・利用ガイド
- **github/** — nttpc-dev 組織における GitHub リポジトリの作成・管理手順

## ドキュメント作成ガイドライン

### 記述言語

ドキュメントはすべて**日本語**で記述する。新規ドキュメントもこれに従う。

### ファイル命名規則

`claude code/` 配下のファイルは順序を示す数値プレフィックスを使用する（例: `0010.`、`0020.`）。新規ガイドを追加する際はこのパターンに従う。

### スコープ

- オンボーディング手順、運用ルール、ツール利用ガイドを対象とする
- ソースコードは含まない — 純粋なナレッジベース

## 編集時の重要コンテキスト

### 社内環境の特記事項

- 対象環境は **Windows + ZScaler**（社内プロキシ/セキュリティ）
- Node.js は Windows インストーラーで導入する（nvm 等は使用しない）
- 社内ネットワークで npm および Claude Code を使用するには ZScaler 証明書の設定が必要
- `ANTHROPIC_API_KEY` は Windows 環境変数として設定する

### GitHub 組織

- 参照・作成するリポジトリはすべて `github.com/nttpc-dev` に所属する
- デフォルトブランチは `main`
- Windows 認証には Git credential helper（`manager-core`）を使用する

### Claude Code CLI

- `npm install -g @anthropic-ai/claude-code` でインストール
- `CLAUDE.md` はプロジェクトのコンテキストを Claude Code に伝える主要な手段として位置づけられており、このファイル自体がその例となっている
