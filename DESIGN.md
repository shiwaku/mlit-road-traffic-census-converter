# 設計書

このリポジトリを改修する人向けに、設計判断とその理由をまとめる。使い方は [README.md](README.md)、検証の記録は [VERIFICATION.md](VERIFICATION.md) を参照。

## 目次

1. [データ取得の方式](#1-データ取得の方式)
2. [方針](#2-方針)
3. [年度差分](#3-年度差分)
4. [ディレクトリ構成](#4-ディレクトリ構成)
5. [パイプライン](#5-パイプライン)
6. [決定事項](#6-決定事項)
7. [形状データの利用条件](#7-形状データの利用条件)
8. [時間帯別交通量表の結合](#8-時間帯別交通量表の結合)
9. [QGIS 向け配布物とリリース](#9-qgis-向け配布物とリリース)

---

## 1. データ取得の方式

道路の形状データの取り方は2通りある。本ツールは方式Aを採用した。

### 方式A: 可視化ツールの GeoJSON を取得する（採用）

国交省の可視化ツールが配信する GeoJSON（道路種別 × ズーム12タイル）を直接ダウンロードし、箇所別基本表 CSV を結合する。元の緯度経度がそのまま入っているので、座標の精度が落ちない。

### 方式B: 国土交通データプラットフォームのベクトルタイルを変換する（不採用）

PBF（ベクトルタイル）をダウンロードし、`tippecanoe-decode` で GeoJSON に戻す方式。PBF はタイル内の座標に量子化されているため、緯度経度に戻しても元の精度は復元できず、折れ線がタイルのグリッドにスナップして劣化する。このため採用しなかった。

## 2. 方針

- 方式A を正式な手順とし、H27 も方式A の成果物を正とする。
- 年度で変わる部分は config に出し、処理の骨格（エンジン）は共通にする。
- R03 の設計（スキーマ CSV で型変換を決める）を標準とし、H27 の違いは config 側で吸収する。
- R07 が同じ形式で公開されれば、config を追加するだけで処理できるようにする。

## 3. 年度差分

### 3.1 config で吸収している差分

| 項目 | H27 | R03 | R07（想定） |
|---|---|---|---|
| GeoJSON の URL | `census_visualization2` | `census_visualizationR3` | `census_visualizationR7`？ |
| 箇所別基本表の URL | `road/census/h27/data/csv/kasyo{ken}.csv` | `road/census/r3/data/csv/kasyo{ken}.csv` | `road/census/r7/data/csv/`？ |
| タイル | ズーム12 | ズーム12 | 12 |
| 道路種別 | drm10 / drm20 / drm31 / drm32 / drm40_50 / drm60_70 | 同左 | 同左 |
| CSV のキーの0埋め | 必要（11桁） | 不要 | 要確認 |
| コード → ラベル辞書 | 方向の区別なし | 上り・下りで別の列 | 要確認 |
| 型の決め方 | コード内の既定処理 | スキーマ CSV | 同形式 |
| 結合キー | GeoJSON の `census` ⇔ CSV の `交通調査基本区間番号` | 同左 | 同左 |

### 3.2 元の GeoJSON の違い

ダウンロード直後のタイル（H27: 255ファイル・5,140地物、R03: 54ファイル・374地物を抽出）を比べた結果。

| 項目 | H27 | R03 |
|---|---|---|
| 属性 | `census`, `color`, `kanri`, `roadtype`, `keycode` | `census`, `color` のみ |
| `crs` | なし（GeoJSON の仕様上 WGS84） | `EPSG:4612`（JGD2000） |
| ジオメトリ | LineString と MultiLineString が混在（LineString が多い） | 混在 |
| `census` | 11桁（0埋め済み） | 11桁（0埋め済み） |

ここから次のように決めた。

- 属性は CSV の結合だけで付ける。GeoJSON 側で使うのは `census` と `color` だけにし、H27 の `kanri` / `roadtype` は使わない。
- 出力の CRS は元のまま（`crs: null`）にする。R03 は EPSG:4612、H27 は EPSG:4326 になる。実用上はほぼ同じ座標だが、測地系の名目は異なる。
- 0埋めは CSV を読むときにキー列へかける。GeoJSON 側は両年度とも11桁で揃っているが、H27 の CSV は先頭の0が落ちている。
- 両年度とも MultiLineString にそろえる処理を入れる。

### 3.3 成果物のサイズ差

成果物の GeoJSON は H27 のほうが約3倍大きい。

| | 地物数 | 区間数（census） | 地物/区間 | 列数 | GeoJSON |
|---|---|---|---|---|---|
| R03 | 127,363 | 99,064 | 1.29 | 161 | 1.41GB |
| H27 | 559,414 | 94,175 | 5.94 | 124 | 4.25GB |

区間数はほぼ同じで、列数は R03 のほうが多い。それでも H27 が大きいのは、元データで1区間が平均約6本の短い線分に分かれており、結合時に同じ属性（約120列）が線分ごとに複製されるためである。

影響を受けるのは GeoJSON と GeoParquet だけで、PMTiles は tippecanoe がズームごとに簡略化するのでほとんど影響しない。H27 を軽くしたい場合は、同じ `census` の線分を1本の MultiLineString にまとめる（dissolve）後処理を足せばよい。現状は元データの分割をそのまま残している。

## 4. ディレクトリ構成

```
mlit-road-traffic-census-converter/
├── run.py                       … CLI
├── requirements.txt
├── census_converter/            … 共通エンジン（年度に依存しない）
│   ├── config.py                … 年度 config の読み込み、作業パスの解決
│   ├── download.py              … GeoJSON タイル、箇所別基本表、時間帯別交通量表の取得
│   ├── merge_geojson.py         … 分割 GeoJSON の結合（壊れたファイルは飛ばす）
│   ├── normalize_geometry.py    … MultiLineString への統一
│   ├── merge_csv.py             … 都道府県別 CSV の結合（文字コード自動判定、空行除去、キーの0埋め）
│   ├── transform_csv.py         … コード → ラベル変換、型変換
│   ├── join.py                  … census ⇔ 交通調査基本区間番号 の属性結合
│   ├── export.py                … GeoParquet / PMTiles / FlatGeobuf への変換
│   ├── jikantai.py              … 時間帯別交通量表 → 都道府県別 JSON（§8）
│   └── verify.py                … 結合率・取得タイルの点検
├── configs/                     … 年度ごとの差分
│   ├── h27.yaml / r03.yaml / r07.yaml（R07 はひな形）
│   ├── mappings/                … コード → ラベル辞書
│   ├── schema/                  … 年度ごとの列名と型（Name,TypeName）
│   ├── tileindex/               … タイル一覧（ズーム12）、都道府県コード
│   └── qgis_styles/             … QGIS 主題図スタイルと生成スクリプト（§9）
│       └── bundle/              … QGIS 同梱物（生成物をコミットしている）
├── scripts/                     … 個別ダウンロード、リリース資産の作成
├── viewer/                      … Web ビューワ（Vite + TypeScript + MapLibre GL JS）
├── .github/workflows/
│   ├── check-qgis-styles.yml    … QGIS スタイル生成物の更新漏れ検知（§9.3）
│   └── deploy-pages.yml         … ビューワを GitHub Pages に公開
└── data/                        … 入力・中間・成果物（Git 管理外）
    └── {r03,h27}/
        ├── geojson_tiles/       … 入力: 分割 GeoJSON
        ├── csv/kasho/           … 入力: 箇所別基本表 kasyo{NN}.csv
        ├── csv/jikantai/        … 入力: 時間帯別交通量表 zkntrf{NN}.csv
        ├── work/                … 中間生成物
        └── output/              … 成果物 traffic_census_{YYYY}_converted.*
```

- `csv/kasho/` と `csv/jikantai/` を分けているのは、2つの CSV は列構成が違い、`merge_csv.py` が `csv/kasho/*.csv` をすべて結合するため。
- 出力ファイル名の末尾（`converted`）は config の `output_suffix` で変えられる。
- リポジトリ直下の旧データフォルダ（`H27道路交通センサス…` など）は旧コンバーターの保全用で、Git 管理外。削除してよい。

## 5. パイプライン

| # | ステップ | モジュール | 処理 | config で変わるもの |
|---|---|---|---|---|
| 1 | download | `download.py` | GeoJSON タイル、箇所別基本表、時間帯別交通量表を取得 | URL、タイル一覧、道路種別、都道府県コード |
| 2 | merge | `merge_geojson.py` | 分割 GeoJSON をストリームで結合 | — |
| 3 | normalize | `normalize_geometry.py` | MultiLineString に統一 | — |
| 4 | mergecsv | `merge_csv.py` | 都道府県別 CSV を結合（utf-8 / shift_jis / cp932 を自動判定） | 0埋め桁数 |
| 5 | transform | `transform_csv.py` | コード → ラベル、Integer / Real への型変換 | コード辞書、スキーマ |
| 6 | join | `join.py` | `census` ⇔ `交通調査基本区間番号` で結合 | キー列名 |
| 7 | export | `export.py` | GeoParquet（geopandas）、PMTiles（tippecanoe）、FlatGeobuf（ogr2ogr） | 出力名、CRS |
| 8 | jikantai | `jikantai.py` | 時間帯別交通量表を都道府県別 JSON に変換（§8） | URL |
| 9 | verify | `verify.py` | 結合率、取得タイルの点検（サーバに問い合わせない） | — |

PMTiles は `tippecanoe -Z4 -z14 -pk -pf` で作る。`-pk`（タイルサイズ上限なし）と `-pf`（地物数上限なし）で、地物を間引かずに全件残す。`--drop-densest-as-needed` は使わない。

## 6. 決定事項

1. 入力データ: GeoJSON タイルと CSV は `data/{year}/` に実ファイルで置き、旧フォルダには依存しない。
2. 公開範囲: GitHub にはコードと config だけを置く。成果物は Releases で配布する。
3. 出力ファイル名: 末尾を `_converted` にそろえる。
4. PMTiles: 地物を間引かない（間引き版は作らない）。
5. 取得の完全性: 全件監査を行い、R03 は漏れていた3件を取得した。H27 の1件はサーバ側のファイルが壊れていたため除外した（[VERIFICATION.md §2](VERIFICATION.md#2-取得の完全性)）。
6. R07: 公開後に URL とスキーマを確認して `configs/r07.yaml` などを確定する。

## 7. 形状データの利用条件

道路の形状データ（線形）も、属性と同じく公共データ利用規約（PDL1.0）で扱えると判断した（2026-07-26 に一次資料で確認）。

- 国交省サイトの利用ルールは「権利表記の記載がない限り PDL1.0 に準拠」と定めている。形状データについて、権利表記や第三者の権利（デジタル道路地図＝DRM）に触れた記載は、一次資料のどこにもなかった。確認した資料は、センサスのページ、可視化ツールのトップ、地図本体 `webmap.html` の attribution（操作マニュアルへのリンクのみ）、操作マニュアル PDF、[xROAD のツール紹介ページ](https://www.xroad.mlit.go.jp/dxsystem/236/)。
- [道路データプラットフォーム公開データ利用規約](https://www.xroad.mlit.go.jp/policy/terms_of_use_public_access.html) 第3条1項も「複製、公衆送信、翻訳・変形等の翻案等、自由に利用でき、商用利用も可能」としている。

したがって、ベクトルタイルにして Web で公開すること（形状の公衆送信）は許諾の範囲内で、条件は出典表示と加工の明示だけである。

## 8. 時間帯別交通量表の結合

R03・H27 とも、箇所別基本表（`kasyo{NN}.csv`）とは別に時間帯別交通量表（`zkntrf{NN}.csv`、都道府県別）が公開されている。これを使い、ビューワで道路をクリックしたときに時間帯別交通量のグラフを出す。

### 8.1 2段階で結合する

時間帯別交通量表には、ジオメトリの結合キー `交通調査基本区間番号` がない。キーは `都道府県指定市コード` + `交通量調査単位区間番号`（交通量を実測した単位＝調査単位区間）の組み合わせである。箇所別基本表は両方のキーを持つので、これを橋渡しにする。

```
ジオメトリ ──census──▶ 箇所別基本表 ──(都道府県指定市コード + 調査単位区間番号)──▶ 時間帯別交通量表
```

### 8.2 キーの粒度が違う（N 対 1）

基本区間のほうが調査単位区間より細かい。北海道では基本区間 4,883 に対し、調査単位区間は 2,582 だった。1つの調査単位区間に属する基本区間の数は、1本が 1,339、2本が 694、3本が 283、4本が 140、5本が 68、6本以上が 58 以上。

つまり1つの観測値を複数の基本区間が共有しており、同じグラフが複数の道路区間に出る。これはセンサスの仕様どおりである。

### 8.3 時間帯別交通量表の構造

- 1つの調査単位区間は4行（上り・下り × 小型・大型）。一部は2行。
- 時間帯の列は「7時台」から始まり「6時台」で終わる24列（7 → 23 → 0 → 6 の順）。
- ほかに昼間12時間交通量と24時間交通量の列がある。

### 8.4 外部ルックアップ方式を採った

PMTiles には結合キーの列（R03 は `交通量／都道府県指定市コード`・`交通量／調査単位区間番号`、H27 は `交通量調査単位区間番号／…`）が残っている。そこで PMTiles は変えず、時間帯別のデータを都道府県別の JSON として別に持ち、クリック時にキーで引く方式にした。

もう一つの案は、時間帯別の値（最大 上下 × 車種 × 24 = 96列）を各地物に焼き込んでから tippecanoe にかける方式だった。追加の取得が要らない一方、PMTiles が太り、観測値の重複も増えるため採らなかった。

### 8.5 実装

- 取得: `download.py` の `download_jikantai_csv()`。URL は config の `jikantai_csv_url_template`。R03・H27 とも47都道府県分を取得済み（各約26MB、欠落なし）。
- 変換: `jikantai.py`（`--step jikantai`）が `data/{year}/output/jikantai/{NN}.json` と `index.json` を作る。キーは `"<都道府県指定市コード>_<交通量調査単位区間番号>"`、値は `{up, down}`（それぞれ小型 `s`・大型 `l` の24値）と `t12`・`t24`。時間帯は 0〜23時の順に並べ替えて保存する。`t12`・`t24` は車種ごとに上下を合算した値。
- 読むファイルの決め方: 都道府県指定市コードはどれか1つの都道府県ファイルにしか出てこないので、`NN = コード // 1000` で一意に決まる（全81コードで確認）。
- 結合率: R03 97.0%、H27 98.2%（地物数で加重）。
- ビューワ: クリックした地物のコードから都道府県別 JSON を遅延取得し、上り・下り（全車）の折れ線グラフを SVG で描く。多くの区間は12時間観測なので、夜間は欠測（null）で線が切れ、`t24` の代わりに `t12` を表示する。関連ファイルは `viewer/src/data/jikantai.ts`、`viewer/src/ui/chart.ts`、`viewer/src/ui/popup.ts`、`viewer/src/config/years.ts`。
- 本番配信: JSON は `https://shi-works.com/json/mlit-road-traffic-census/jikantai/{r03,h27}/{NN}.json` に置いている。`years.ts` の `JIKANTAI_PROD_BASE` が既定値で、`VITE_JIKANTAI_{R03,H27}_BASE` で上書きできる。

## 9. QGIS 向け配布物とリリース

GeoParquet を QGIS で開いたときに、主題図として色分けされた状態にするための仕組み。手順は [configs/qgis_styles/README.md](configs/qgis_styles/README.md) と [scripts/README.md](scripts/README.md) にある。

### 9.1 スタイルは1か所で管理する

`generate_qml.py` が主題図 QML（5主題図 × 2年度 = 10ファイル）を作り、`generate_qgis_bundle.py` がその QML を埋め込んで次の3形式を作る。色と区分の定義は `generate_qml.py` の1か所だけにある。

| 形式 | 役割 |
|---|---|
| `<prefix>_converted.qml` | サイドカー。parquet と同じ名前・同じフォルダに置くと、QGIS が既定スタイルとして自動で当てる |
| `<prefix>_N_<theme>.qlr` | レイヤ定義。ドラッグ&ドロップで主題図を1つ追加する |
| `<prefix>.qgz` | 5主題図と背景地図をまとめたプロジェクト |

### 9.2 配布 zip に GeoParquet を入れる

`.qgz` と `.qlr` はデータの場所を相対パス（`./<prefix>_converted.parquet`）で持ち、QGIS はファイル自身の位置を基準に解決する。そのため、同梱物と GeoParquet が別のフォルダにあると、レイヤが「利用不可」になる。

当初は「parquet と同じフォルダに解凍する」よう案内していたが、案内では防ぎきれない失敗だったため、配布 zip に GeoParquet 自体を入れて構造的に防ぐことにした。利用者は「zip を解凍して `.qgz` を開く」だけで済む。動作確認は [VERIFICATION.md §6](VERIFICATION.md#6-配布物qgis-zipの動作確認) に記録した。

### 9.3 生成物をコミットし、CI で更新漏れを検知する

`bundle/` の生成物は、リリース配布物の元であり、リポジトリから直接取れるようにするためコミットしている。zip は `ZIP_EPOCH`、tar.gz は mtime / uid / gid と gzip ヘッダを固定しているので、同じ入力からは同じバイト列が出る（再現ビルド）。

これを使い、`.github/workflows/check-qgis-styles.yml` が両方のジェネレータを再実行して `git diff --exit-code` で差分を調べる。`generate_qml.py` を直したあとに `generate_qgis_bundle.py` を実行し忘れると `bundle/` だけが古くなるが、それを CI で止められる。

### 9.4 リリース資産はスクリプトで組み立てる

`scripts/build_release_assets.py` が配布アセット（QGIS zip、時間帯別 JSON の tar.gz）を作り、全10アセットの `SHA256SUMS.txt` を書き出す。数百MBある parquet と pmtiles はコピーせず、置いてある場所のまま参照する。アップロードは人が確認してから行うため、スクリプトは `gh release upload` のコマンドを表示するだけにしている。
