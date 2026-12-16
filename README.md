# Growith-Front（社内評価システム フロントエンド）

社内評価システム Growith（進級制作II）の画面のリポジトリです。中を2つのプロジェクトに分けています。

| フォルダ | プロジェクト | 使う人 | README |
|---|---|---|---|
| `user/` | 利用者フロント | 評価者・被評価者 | [user/README.md](user/README.md) |
| `admin/` | 管理者フロント（`/admin` 以下） | 管理者（人事総務部） | [admin/README.md](admin/README.md) |

- REST API（`/api` 以下）、DB、Cognito 認証、人事システム連携は別の backend リポジトリにあります（リポジトリ名は**要確認**）。
- システム全体の概要（機能・ロール・システム構成・API・DB）と設計資料の場所は、backend リポジトリの README.md にまとめます。
- 入力チェック（文字数など）は画面でも行ってよいですが、本当のチェックは backend で必ず行います。

## 取得

```bash
git clone https://github.com/krc24a10/Growith-Front.git
cd Growith-Front/user    # 管理者フロントは admin
```

起動方法・環境変数は、画面の技術が決まっていないため各フォルダの README で**要確認**としています。

## 開発環境

開発環境の作り方（Docker・MySQL・nginx・Cognito・VS Code の拡張機能など）は [docs/環境構築手順書.md](docs/環境構築手順書.md) にまとめています（下書き）。

- ブラウザからは http://localhost:8000 の1つの URL に見えるようにし、nginx が `/api`・`/oauth2`・`/login/oauth2` を backend に、`/admin` を管理者フロントに、それ以外を利用者フロントに振り分ける案です。
- VS Code でこのリポジトリを開くと、入れる拡張機能がおすすめとして出ます（`.vscode/extensions.json`）。

## 開発のルール（案）

- ブランチ：`main`（動く状態を保つ）／作業は `feature/<機能ID>-<内容>`（例：`feature/F04-quarterly-apply`）
- `main` への反映はプルリクエストで、1人以上のレビューを受けてから
- コミットメッセージは「何を・なぜ」を日本語で短く
- 権限・入力のチェックは画面に任せず、必ずサーバー側でも行う
