# Honoka CDN

[Honoka - 日本語も美しく表示できるBootstrapテーマ](http://honokak.osaka/) のCDNを管理するリポジトリ。

## Work it!

[cdn.honokak.osaka](https://cdn.honokak.osaka/)

## ホスティング

Cloudflare R2 でファイルをホスティングしています。

各テーマの配布ファイル (CSS / JS / フォント) は Git submodule として `content/` 配下に配置されており、`upload-to-r2.mjs` スクリプトで R2 バケットにアップロードします。

### URL 形式

```
https://cdn.honokak.osaka/{theme}/{version}/{css|js|fonts}/{filename}
```

例: `https://cdn.honokak.osaka/honoka/4.3.1/css/bootstrap.min.css`

### 対象テーマ

- **Honoka** (`honoka/`) - https://github.com/windyakin/Honoka
- **Umi** (`umi/`) - https://github.com/NKMR6194/Umi
- **Nico** (`nico/`) - https://github.com/kubosho/Nico
- **Rin** (`rin/`) - https://github.com/raryosu/Rin

## R2 へのアップロード

### 前提

- Node.js
- Cloudflare R2 の S3 互換 API トークン (R2 ダッシュボードの「Manage R2 API Tokens」から発行)

### 手順

```bash
# 依存パッケージのインストール
npm install

# アップロード対象の確認 (dry run)
DRY_RUN=true node upload-to-r2.mjs

# R2 へアップロード
R2_ACCOUNT_ID=<account-id> \
R2_ACCESS_KEY_ID=<access-key-id> \
R2_SECRET_ACCESS_KEY=<secret-access-key> \
R2_BUCKET_NAME=<bucket-name> \
node upload-to-r2.mjs
```

## Cloudflare のキャッシュ設定

`honokak.osaka` ゾーンの [Cache Rule](./cache-rule.json) は `cdn.honokak.osaka` のみに適用されます。Cloudflare エッジとブラウザは R2 の `Cache-Control` に従います。ヘッダーがない場合、エッジではキャッシュしません。

- テーマファイル（CSS・JS・フォントなど）の有効期間は30日
- `index.html` の有効期間は1時間

同じ URL のファイルを差し替えても、ブラウザに古い内容が残ることがあります。テーマの更新時は新しいバージョンの URL を使用してください。

`cache-rule.json` は適用済みの設定の記録です。編集しても自動反映されません。配信の確認には次のコマンドを複数回実行し、`CF-Cache-Status` が `HIT` になることを確認します。

```bash
curl -sS -D - -o /dev/null https://cdn.honokak.osaka/index.html
```

## LICENSE

MIT LICENSE

## Author

windyakin ([@MITLicense](https://twitter.com/MITLicense))
