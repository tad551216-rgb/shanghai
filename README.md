# 方眼上海 — つくる手帖

## 公開手順
1. GitHubに `shanghai` リポジトリを作成（公開URL: https://tad551216-rgb.github.io/shanghai/）
2. このフォルダの中身（index.html, manifest.json, sw.js, PNG 4点, README.md）をすべてルートにアップロード
3. Settings → Pages → Branch: main / (root) で公開

## ファイル構成
- index.html …… ゲーム本体（単一ファイル・外部通信なし）
- manifest.json …… PWAマニフェスト
- sw.js …… Service Worker（オフラインキャッシュ、キャッシュ名 shanghai-v1）
- icon-192.png / icon-512.png …… 通常アイコン
- icon-512-maskable.png …… Android用マスカブルアイコン
- apple-touch-icon.png …… iOSホーム画面用（180px）

## 更新時の注意
index.html を更新したら sw.js の `CACHE = "shanghai-v2"` の番号を
v2, v3… と上げると、利用者側のキャッシュが確実に入れ替わります。

## v2（本格デザイン版）での変更
- 牌の絵柄を文字からSVG描画へ（筒子・索子・一索の鳥・花牌・季節牌）
- 濃紺フェルトの盤面と、牌の厚み・影による立体表現
- 操作を下部に集約（メニュー／ヒント／待った）
- メニューで 盤面サイズ・牌の絵柄・盤の色（濃紺／クリーム）を切替
