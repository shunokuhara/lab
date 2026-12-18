# 奥原研究室サイト（Google Sites からの移行版）

## 構成
- `public/index.html` … 本文（全セクション1ページ）
- `public/style.css` … デザイン
- `public/images/` … 写真
- `wrangler.jsonc` … Cloudflare Workers 用設定（`public/` をそのまま配信）

## 公開手順（ターミナル不要）
1. GitHub（sokuhara アカウント）で新規リポジトリ `okuharalab-site` を作成
2. 「uploading an existing file」から、このフォルダの中身をすべてドラッグしてコミット
3. Cloudflare ダッシュボード → Workers & Pages → Create → Import a repository → `okuharalab-site` を選択
   - ビルドコマンドは空欄、デプロイコマンドは既定（`npx wrangler deploy`）のまま
4. 作成された Worker の Settings → Domains & Routes → Custom domain に `okuharalab.com`（必要なら `www.okuharalab.com` も）を追加

## 更新のしかた
- 文章やメンバー：GitHub 上で `public/index.html` を開き、鉛筆アイコンで編集してコミット。数十秒で自動反映
- 写真の追加：`public/images/` にアップロードし、`index.html` に `<img src="images/ファイル名.jpg" alt="">` を1行追加
- 年度替わりのメンバー更新は「学生メンバー」の `<dd>` 行を書き換えるだけ
