# client-information

アクセス元のIPアドレス・ホスト名・ユーザーエージェント・HTTPヘッダー・Cookieを確認できるWebアプリです。

## 技術スタック

| カテゴリ | 技術 |
|---|---|
| フロントエンド | [Svelte 5](https://svelte.dev/) + TypeScript 7 |
| スタイル | カスタムCSS（tk3 apps の共通の土台 `tk-base.css` の上に重ねる） |
| ビルドツール | Vite 8 |
| テスト | Vitest 5 + Testing Library |
| ホスティング | Firebase Hosting |
| CI/CD | GitHub Actions（`main` ブランチへのプッシュで自動デプロイ） |
| バックエンドAPI | AWS API Gateway + Lambda |

## 開発環境のセットアップ

Node.js 26 が必要です。

```bash
npm install
```

## スクリプト

| コマンド | 内容 |
|---|---|
| `npm run dev` | 開発サーバー起動（HMR） |
| `npm run build` | プロダクション向けビルド（`dist/` に出力） |
| `npm run preview` | ビルド済みファイルをローカルサーバーで配信 |
| `npm run check` | svelte-check による型チェック |
| `npm run test` | テストを実行 |
| `npm run test:watch` | テストをウォッチモードで実行 |

## TypeScript のバージョン

TypeScript は 7 系（ネイティブ版の tsc）を使う。`svelte-check`（4.8.0 から）は TypeScript 7.1 以降を試験的に扱い、Svelte ファイルは `tsconfig.json` の `contentMappers` に書いた `@sveltejs/ts-content-mapper` を通して型チェックする。この指定を外すと、TypeScript 7 では Svelte ファイルが型チェックされない。

## 見た目

tk3.biz のアプリで共通の土台（`src/tk-base.css`）を使う。

- `src/tk-base.css` は共通の土台の写しで、手を加えない。直すときは元の写しを直して、写し直す
- 色・フォント・角丸・影は `--tk-*` の変数を使い、コンポーネントに色の値を直に書かない。アクセントは `--tk-blue`（`src/global.css` で `--tk-accent` に選ぶ）
- 端末の設定（`prefers-color-scheme`）に合わせて明るい配色と暗い配色を切り替える。切り替えボタンは置かない
- 画面の上は `.tk-header`（アイコンとアプリ名）、下は `.tk-footer`（tk3.biz へのリンク）
- アイコンは `public/icon.svg`・`public/icon-32.png`・`public/apple-touch-icon.png`

## デプロイ

`main` ブランチへプッシュすると GitHub Actions が自動的にビルドし、Firebase Hosting へデプロイします。

- Firebase プロジェクトID: `client-information-ca104`
- 設定ファイル: `firebase.json` / `.firebaserc`

デプロイは GitHub Actions だけで行い、ローカルからはデプロイしません。

## プロジェクト構成

```
.
├── src/
│   ├── main.ts        # エントリーポイント
│   ├── App.svelte     # メインコンポーネント
│   ├── App.test.ts    # テスト
│   ├── setupTests.ts  # テストのセットアップ
│   ├── tk-base.css    # tk3 apps の共通の土台（色・フォント・ヘッダーなど。手を加えない）
│   ├── global.css     # グローバルスタイル
│   └── global.d.ts    # 型定義
├── public/            # 静的ファイル（アイコン）
├── dist/              # ビルド出力（git管理外）
├── .github/
│   └── workflows/
│       └── main-deploy.yaml  # CI/CD設定
├── index.html         # HTMLテンプレート
├── vite.config.ts     # Vite・Vitest設定
├── firebase.json      # Firebase Hosting設定
└── package.json
```
