# sheltermatch

要支援者本人の住所についてハザードの影響を確認し、**直線距離が近い避難所候補** を職員へ提示するための
一次資料を作成するツールです。Google Colab で動く Notebook として提供しています（対応自治体は設定ファイルで切り替え、
現在リポジトリに用意している実設定は糸満市のものです）。

> **重要**: 避難所や経路を機械的に決定するツールではありません。最終的な避難先と、実際にどの経路を使うかは、
> 本人への聞き取り等をもとに職員が判断します。候補の順位は本人住所から避難所までの **直線距離だけ** で決まり
> （道路距離ではありません）、ハザードの判定は **本人住所だけ** が対象です。

## できること・できないこと

| できること | 内容 |
| --- | --- |
| 本人住所のハザード確認 | 要支援者本人の住所が、ハザード区域（洪水・土砂災害・津波・高潮など）の中にあるかを確認する |
| 近い避難所候補1〜3 | 本人住所から避難所までの直線距離が近い順に、候補3件と直線距離（メートル）を示す |
| ハザード別の人数集計 | ハザードの大分類（津波・高潮・洪水・土砂災害）ごとに、住所が該当する人数を集計する |
| 住所→座標変換（前処理） | 住所だけの一覧に、ABR公式データを使って緯度・経度を付ける（`address_geocode.ipynb`） |

**行わないこと**: 避難先・避難経路の自動決定、避難所や経路の安全性の評価、避難所の地点・本人と避難所を結ぶ線・
道路経路についてのハザード判定、ハザード判定による候補の除外・順位の変更、危険度のスコア化。

## 使い方（Google Colab）

1. `sheltermatch.ipynb` を Google Colab で開く

   [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YanTKYS/sheltermatch/blob/main/sheltermatch.ipynb)
2. 冒頭の「利用者設定」セルを確認する。既定の `itoman-city`（糸満市）の通常利用では **変更不要** です。
   別の自治体で使うとき（`CONFIG_NAME`）や、今回だけハザード確認をしない・避難所一覧CSVを使うとき
   （`ENABLE_HAZARD_CHECK = False`・`SHELTER_SOURCE = "csv"`）は、このセルを書き換えます。
   設定の項目・優先順位・別の自治体の追加方法は [configs/README.md](configs/README.md) を参照してください
3. 「ランタイム → すべてのセルを実行」
4. 画面の指示に従って、要支援者CSV（と、必要ならハザードデータ）をアップロードする。ハザードデータは、対象地域に必要な
   ファイルを **すべてまとめて** 選ぶ（糸満市の例と、投入前後の確認は [docs/hazard-data.md](docs/hazard-data.md) の「7」）
5. `assigned_shelters.csv` と `sheltermatch_review.zip` をダウンロードする

要支援者CSVに住所しかない場合は、先に `address_geocode.ipynb` で緯度・経度を付けてください（手順・必要なABRデータ・
`geocode_status` の読み方は [docs/address-data.md](docs/address-data.md)）。

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YanTKYS/sheltermatch/blob/main/address_geocode.ipynb)

```text
templates/residents.csv（要支援者一覧CSVのテンプレート）
  ↓
address_geocode.ipynb（住所→座標変換。住所だけの場合）
  ↓  同じ5列のCSV
sheltermatch.ipynb（避難所候補の算出・ハザードの確認・集計）
  ↓
assigned_shelters.csv / sheltermatch_review.zip
```

## 入力と出力

### 入力

| 入力 | 内容 | 詳細 |
| --- | --- | --- |
| 要支援者一覧CSV | 5列 `resident_id,address,latitude,longitude,geocode_status`（[テンプレート](templates/residents.csv)）。`resident_id` は空欄・重複不可。座標が空欄・不正な行も削除せず、入力値をそのまま結果CSVへ残す | [docs/address-data.md](docs/address-data.md) の「7」 |
| 避難所一覧 | 設定ファイルで指定した自治体の BODIK Data API（自治体標準オープンデータ・指定緊急避難場所）から取得。失敗した場合はCSVアップロードへ自動で切り替わる。使うのは名称・緯度・経度だけ | [docs/project-status.md](docs/project-status.md) の「4.2」 |
| ハザード区域データ（任意） | `ENABLE_HAZARD_CHECK = True` のときだけ使う。`.geojson` 単体、または国・県等の公式配布ZIPをそのままアップロードする。津波は国土数値情報A40を第一候補とし、種別名の入力欄に `津波` と入力する | [docs/hazard-data.md](docs/hazard-data.md) |

### 出力

| 出力 | 位置付け |
| --- | --- |
| `assigned_shelters.csv` | **正式な成果物**。入力の5列に、座標の状態（`match_status`）、本人住所のハザード判定（`resident_in_hazard`・`resident_hazard_types`）、候補1〜3と直線距離を加えた14列（UTF-8 BOM付き。入力CSVの独自の列は14列の後ろへ残る）。列の仕様は [docs/project-status.md](docs/project-status.md) の「4.5」 |
| `sheltermatch_review.zip` | 補助成果物。展開して `review.html` を開くと、ハザード別の人数集計と、要支援者ごとの本人地点・ハザード・候補1〜3・直線・ハザード区域を地図で確認できる（地図の線は直線で、実際の経路ではない）。地図ライブラリ・背景地図・ハザード画像を同梱し、**展開したフォルダだけで外部通信なしに開ける**（閉域環境を想定）。仕様は [docs/project-status.md](docs/project-status.md) の「6.3」 |

読み方の注意（詳細は [docs/hazard-data.md](docs/hazard-data.md) の「9」）:

- `resident_in_hazard` は、有効な座標で実際に判定できたときだけ `True` / `False` になる。**空欄は「判定できなかった」
  （座標が使えない、またはハザード判定を実施していない）であり、「区域外」ではない**
- `True` は、読み込んだ区域に該当した（境界上を含む）という意味。**`False`（「ハザード該当なし」）は、読み込んで判定対象とした
  区域に該当しなかったという意味で、「安全」ではない**。投入していない災害・地域・区分は判定していない
- 座標が使えない行は、行を削除せず、`match_status` に理由を残し、ハザード・候補・距離を空欄にする
  （曖昧な座標や近い住所での補完はしない）
- ハザード別の人数は大分類ごとに「人」を数える。複数の大分類に該当する人はそれぞれに1人ずつ数えるため、各分類の合計は
  「いずれかに該当」と一致しない場合がある。「ハザード該当なし」に、座標未取得の人は含めない

## 実データを扱うときの注意

- **実際の要支援者データ・住所データは、いかなる形式でもこのリポジトリへコミットしないでください。**
  サンプルを追加する場合は完全な架空データを使用してください。国・県等から取得した公式GISデータ本体
  （GeoJSON・Shapefile ZIP等）も、コミットしません（必要になった時点で公式配布元から取得します）
- 出力される `assigned_shelters.csv` と `sheltermatch_review.zip` には住所・座標等の個人情報が含まれ得ます。
  保存先・共有方法・保管期間を、所属団体の規程に従って取り扱ってください
- 変換・算出できなかった行は削除されず、`geocode_status` / `match_status` に理由が残ります。**曖昧な住所を推測して
  `matched` 扱いにすることはありません。** 該当行は元データを確認して対応してください
- 候補の距離は直線距離です。道路距離・避難経路ではないため、資料として配布する際は誤解されないようご注意ください
- 実行時は、Google Colab から GitHub・BODIK・国土地理院タイル・Leaflet の配布元へ通信します。生成済みの
  `sheltermatch_review.zip` は外部通信なしで使えます

## リポジトリの構成

| パス | 内容 |
| --- | --- |
| `sheltermatch.ipynb` | 本体。避難所候補・ハザード判定・集計からCSV・レビューHTML出力まで（職員が行う操作だけを残し、処理の実装は `src/` へ切り出している） |
| `address_geocode.ipynb` | 前処理。ABR公式CSVを使った住所→座標変換 |
| `src/assignment/shelter_assignment.py` | 避難所候補（直線距離）・本人住所のハザード判定・ハザード大分類別の集計・結果CSVの組み立て |
| `src/hazard/hazard_loader.py` | ハザードデータの読込・正規化・統合 |
| `src/review/review_builder.py` | レビュー成果物（PNG・HTML・ZIP）の生成。ZIPへのライセンス・第三者通知の同梱を含む |
| `src/review/review_template.html` | `review.html` の画面（HTML / CSS / JavaScript） |
| `src/config/municipality_config.py` | 自治体ごとの設定ファイル（`configs/`）の読込・検証 |
| `configs/` | 自治体ごとの設定ファイル（`itoman-city.json`）と [説明](configs/README.md) |
| `templates/residents.csv` | 要支援者一覧CSVのテンプレート |
| `test/` | 回帰テストと、個人情報を含まない確認用サンプル（[test/README.md](test/README.md)） |
| `.github/workflows/ci.yml` | GitHub Actions。`main` 向けのPull Requestと `main` への push で自動テストを実行する |
| [`experiments/`](experiments/README.md) | 本番処理ではない検証・調査・PoC（住所変換方式の検証、ハザードのジオメトリ調査、性能確認用の架空データ、BODIK/GSI比較） |
| `docs/` | データ取得手順・現状整理などの詳細ドキュメント（下の「ドキュメント」） |
| `LICENSE` / `THIRD_PARTY_NOTICES.md` | 自作部分のMIT License全文／ライセンスの適用範囲と第三者の著作物・データの整理 |

## コード参照版とリリース

`sheltermatch.ipynb` と `address_geocode.ipynb` は、Google Colab での実行時に `src/` 配下のファイルと自治体の設定ファイルを
GitHub から取得して読み込みます。取得するのは **版（タグ。Notebook 内の `SHELTERMATCH_CODE_REF`）で固定** しており、
現在は `v1.2.1` です。実行時に「外部モジュール: v1.2.1」と表示します。

- `main` へ変更を取り込んでも、取得する版を更新するまで、運用で実行されるコードは変わりません
  （`main` の `src/` は `v1.2.1` より新しく、取得先を更新するまで運用には反映されません）
- Notebook 自体は `main` 上のファイルです。それ以前に Google Drive 等へ保存した Notebook は取得する版が古いままの場合が
  あるため、最新の `main` の Notebook を使い、「外部モジュール: v1.2.1」と表示されることを確認してください
- 作成済みのタグ（`v1.0.0`・`v1.1.0`・`v1.2.0`・`v1.2.1`）は、付け直し・削除をしません。版の更新方法・リリースの経緯は
  [docs/project-status.md](docs/project-status.md) の「6.4」、各版の変更は [CHANGELOG.md](CHANGELOG.md) を参照してください

## 開発・テスト

開発を再開するときは、まず [docs/project-status.md](docs/project-status.md)（現行仕様・完成範囲・実装済み機能・確認の状況・
優先順位・開発上のガードレール）を読んでください。

```bash
python3 -m pip install -r test/requirements.txt   # 初回のみ
python3 -m unittest discover -s test
```

- テストは、住所変換・候補算出・本人住所のハザード判定と集計・結果CSVの列・レビューHTMLの内容・Notebookの通し実行・
  外部モジュールの取得先・設定ファイルなどの回帰を確認します。すべて完全な架空データを使い、外部通信は行いません
  （詳細は [test/README.md](test/README.md)）
- 自動テストが成功していても、Google Colab での実行・実際の公開データ・実運用データでの確認の代わりにはなりません。
  実機確認の実績と残りは [docs/project-status.md](docs/project-status.md) の「7.2」「7.3」に記録しています
- 変更するとき: 計算・出力CSVの列・判定の仕様は `src/assignment/`、ハザードの読込は `src/hazard/`、レビュー画面は
  `src/review/`、自治体の設定は `configs/` です。変更の経緯は [CHANGELOG.md](CHANGELOG.md) に追記します

## ライセンス

このリポジトリの自作部分（Notebook・Pythonモジュール・レビュー画面のHTML/CSS/JavaScript・設定・テスト・文書）は、
[MIT License](LICENSE) で提供します（Copyright (c) 2026 YanTKYS）。

次のものには、MIT License を **適用しません**。それぞれの提供元の著作権表示・ライセンス・利用条件に従ってください。
範囲と、確認が済んでいない事項は [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) にまとめています。

- 外部のデータ（BODIK の指定緊急避難場所、国土数値情報 A31a / A33 / A40、沖縄県のハザードデータ、デジタル庁ABR、
  国土地理院タイルなど）。リポジトリには含めていません。データごとに利用条件・出典表示が異なります
- 地図ライブラリ Leaflet（BSD-2-Clause。`sheltermatch_review.zip` の `assets/leaflet-LICENSE.txt` を維持）、
  Python / Google Colab の依存ライブラリ
- 要支援者の氏名・住所・座標等、`assigned_shelters.csv`、`sheltermatch_review.zip` 内の利用者データ
- `docs/images/` のスクリーンショットなど、第三者の画像・データを含む一部のファイル（一覧は THIRD_PARTY_NOTICES.md）

`sheltermatch_review.zip` には、自作の画面部分の MIT License 全文（`LICENSE.txt`）と、同梱物ごとの権利の整理
（`THIRD_PARTY_NOTICES.txt`）を入れています（取得するコードの版にこの変更が入ってから作るZIPから。現在の取得先
`v1.2.1` のままでは入りません）。

## ドキュメント

| ドキュメント | 内容 |
| --- | --- |
| [docs/project-status.md](docs/project-status.md) | 現状整理・開発方針・実装済み機能の詳細（結果CSVの列、レビュー画面、リリース・版の更新、確認の状況） |
| [docs/address-data.md](docs/address-data.md) | ABR公式データの取得手順、共通住民CSV、`geocode_status` の読み方、ABR更新時の再変換手順 |
| [docs/hazard-data.md](docs/hazard-data.md) | ハザードデータの取得元と投入手順、出力の読み方、ハザード別集計の数え方 |
| [configs/README.md](configs/README.md) | 自治体ごとの設定ファイルの形・優先順位・別の自治体で使う方法 |
| [test/README.md](test/README.md) | 自動テスト・CIと実機確認の分担、テストの一覧 |
| [experiments/README.md](experiments/README.md) | 検証・調査・PoC（通常運用では使わない） |
| [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) | ライセンスの適用範囲、外部データ・ライブラリの権利と確認状況 |
| [CHANGELOG.md](CHANGELOG.md) | 変更履歴 |
| [docs/notes/v1.0.0-extended-features.md](docs/notes/v1.0.0-extended-features.md) | v1.0.0 で実装し、v1.1.0 の通常運用から外した機能の記録（v1.1.0 は、担当部署の業務要件に合わせて必要な情報へ絞り込んだ版） |
| [docs/operation-check.md](docs/operation-check.md) / [docs/performance-test.md](docs/performance-test.md) / [docs/road-routes-check.md](docs/road-routes-check.md) | 操作導線・処理時間・道路経路の確認記録（いずれも v1.0.0 時点） |
| [docs/pre-production-check-2026-09-28.md](docs/pre-production-check-2026-09-28.md) | 実データ投入前の事前確認（その後の対応状況・実機確認の結果を追記） |
| [docs/bugfix-2026-10-04.md](docs/bugfix-2026-10-04.md) ほか `docs/bugfix-*.md` | 通常業務で支障となる不具合の修正記録 |
