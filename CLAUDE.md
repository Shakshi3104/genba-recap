# CLAUDE.md

STARTO ENTERTAINMENT所属アーティストのファン向けに、今年行ったコンサート・ファンミを記録して1枚のリキャップ画像にする非公式Webサイト。韓国の「2026 CONCERT RECAP」（concertrecap2026.draw-changjo.workers.dev）を参考に、日本・STARTO向けに作り直したもの。

## 構成

- `public/index.html`：アプリ本体。HTML/CSS/JSを1ファイルに収めている。ビルドなし、外部依存はGoogle Fontsだけ（Dela Gothic One、Zen Kaku Gothic New）
- `public/tours.json`：2026年の公演データ。起動時に `fetch("tours.json")` で読み込む。読めなくても手入力で使える
- `wrangler.jsonc`：Cloudflare Workers の静的アセット配信（`./public`）
- 記録は localStorage（キー `starto-recap-v1`）にだけ保存。サーバーには何も送らない

## 動かし方・確認

- ローカル：`npx wrangler dev` か `python3 -m http.server -d public 8787`（fetch があるのでファイル直開きは不可）
- デプロイ：`npx wrangler deploy`。Cloudflare の GitHub 連携で main への push ごとに自動デプロイする想定
- 変更後は、スマホ幅（390px）で「公演を記録 → 公演検索 → 日付チップ選択 → 保存」と「画像で保存（9:16 / 1:1）」が動くことを確認する

## 決まっていること（ユーザーの判断）

- **STARTO公式サイト（starto.jp）はスクレイピングしない。** robots.txt で ClaudeBot / Claude-SearchBot が全面拒否されている。公演データはWikipedia・ニュース・日程まとめサイト（report-newage.com、live-events.a-jp.org、ticketjam など）から集める
- **舞台は収録しない。** 対象はコンサート・ファンミ・イベント・カウコン。種別は `コンサート / ファンミ / イベント / カウコン / 配信`
- **海外公演は収録する。** `pref` に国名（台湾・韓国・タイなど）を入れる。海外も遠征回数に数える
- **前年（2025-26）のカウコンは入れない。** 2026年12月31日開催分だけ
- **入れない機能**：チケットの入手経路（FC名義・同行など）、都道府県数の集計、同行者ランキング、当落記録、PWA
- **入れた機能**：昼夜／1部2部、座席、チケット代・遠征費・グッズ代、担当カラー、写真、リキャップ画像の共有（Web Share API）と保存（ダウンロード）、JSONバックアップ
- 非公式サイトである旨の表記を必ず残す。リポジトリ名やサイト名に社名を使わない

## 公演データ（tours.json）

1公演1行。書式は README を参照。

- `dates` はその会場の公演日（YYYY-MM-DD）。1日2公演でも1つ。昼夜などはユーザーが記録時に選ぶ
- 2026-2027 のようにまたぐツアーは2026年中の日程だけ入れる
- 日程が一部しか分からないものは `partial: true`、出演者未発表は `artists: []` と `noArtists: true`
- 2026-11-27 時点で49件。収録漏れとして分かっているもの：外部の舞台（対象外）、STARTO カウコン 2026-2027 の出演者（未発表）
- 追加時は出典URLを確認してから入れる。推測で日程を埋めない

## コードの注意

- 外部から来た値（tours.json、バックアップ、ユーザー入力）は必ず `esc()` を通してからHTMLに入れる
- 画像は canvas で直接描画している（html2canvas 不使用）。フォント読み込み待ちに `document.fonts.load` を使っている
- 文言・UIは日本語。ユーザーは日本語で会話する
