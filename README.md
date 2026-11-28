# 現場記録 2026

今年行ったコンサート・ファンミを記録して、1枚のリキャップ画像（縦 9:16 / 正方形 1:1）にできるWebサイトです。STARTO ENTERTAINMENT所属アーティストの現場向けに作っています。

サイト：https://genba-recap.watchosastrom3104.workers.dev/

> このサイトはファンが個人で作った非公式サイトで、STARTO ENTERTAINMENTおよび各アーティストとは関係ありません。

## できること

- 2026年の主な公演（`public/tours.json`）から公演名で検索し、入った日をタップするだけで記録
- 昼・夜／1部・2部、座席、チケット代・遠征費・グッズ代、同行者、メモ、写真
- 公演数・日数・遠征回数・会場数・金額の集計、月別の表示、アーティスト・会場・座席のランキング
- 担当カラーでページ全体の色を変更
- リキャップ画像の生成・共有・保存
- バックアップ（JSONの書き出し・読み込み）

記録はブラウザの localStorage にだけ保存され、サーバーには送られません。

## 構成

```
public/
  index.html   # アプリ本体（HTML/CSS/JSを1ファイルに）
  tours.json   # 公演データ
wrangler.jsonc # Cloudflare Workers（静的アセット）の設定
```

ビルドは不要です。

## ローカルで動かす

`tours.json` を fetch で読み込むので、ファイルを直接開くのではなくHTTPサーバー経由で開いてください。

```sh
npx wrangler dev
# または
python3 -m http.server -d public 8787
```

## Cloudflare にデプロイ

```sh
npx wrangler deploy
```

Cloudflare ダッシュボードの Workers & Pages からこのリポジトリを連携すると、`main` への push ごとに自動でデプロイされます。

## 公演データの追加・修正

`public/tours.json` の `tours` に1公演1行で追加してください。

```json
{"title": "ツアー名", "artists": ["グループ名"], "type": "コンサート", "venues": [{"name": "会場名", "pref": "東京都", "dates": ["2026-12-24", "2026-12-25"]}]}
```

- `type`：`コンサート` / `ファンミ` / `イベント` / `カウコン` / `配信`
- `pref`：都道府県名。海外は `台湾` `韓国` `タイ` などの国名
- `dates`：その会場の公演日（YYYY-MM-DD）。1日2公演でも日付は1つ
- 日程が一部しか分からない公演は `"partial": true`、出演者が未発表なら `"artists": []` と `"noArtists": true`

データは公開ニュースや日程まとめサイトから集めています。STARTO公式サイトのデータは使っていません（robots.txt でAIによる収集が拒否されているため）。修正のPRは、出典のURLを添えてもらえると助かります。

## ライセンス

コードは [MIT License](LICENSE) です。
