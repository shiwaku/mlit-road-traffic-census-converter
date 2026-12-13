# mlit-road-traffic-census-converter

国土交通省「全国道路・街路交通情勢調査（道路交通センサス）一般交通量調査」の GIS データを、地図配信・分析に使える形式へ変換するツール。

可視化ツールから取得した道路の GeoJSON に箇所別基本表 CSV の属性を結合し、GeoParquet / PMTiles / FlatGeobuf / GeoJSON を出力する。あわせて、時間帯別交通量表を Web 地図のグラフ用 JSON に変換する。

- 対象年度: 令和3年度（R03）、平成27年度（H27）。令和7年度（R07）は公開待ちで、設定のひな形だけ用意している。
- 年度ごとの違いは `configs/{year}.yaml` に書き、処理は年度に依存しない共通エンジンで行う。

## データの中身

1つの地物が道路の1区間（交通調査基本区間）で、その区間の調査結果が属性として付いている。主な属性は次のとおり（R03 は約160列、H27 は約120列）。

- 道路の情報: 路線名、道路種別、管理区分、幅員構成など
- 交通量: 24時間交通量、昼間12時間交通量、大型車混入率、混雑度
- 旅行速度: 混雑時・昼間非混雑時の旅行速度（上り・下り）

元データの用語:

| 用語 | 意味 |
|---|---|
| 可視化ツール | 国交省が公開している Web 地図。道路の線形を GeoJSON で配信しており、本ツールはこれを形状データとして使う |
| 箇所別基本表 | 道路区間ごとの調査結果をまとめた CSV（都道府県別）。属性の出どころ |
| 時間帯別交通量表 | 観測区間ごとの1時間単位の交通量 CSV（都道府県別）。ビューワのグラフに使う |
| 交通調査基本区間番号 | 道路区間を表す11桁の番号。GeoJSON では `census` という名前で入っており、両者を結ぶキーになる |

## ドキュメント

| ファイル | 書くこと |
|---|---|
| README.md（本書） | 何ができるか、成果物の入手方法、実行方法、ライセンス |
| [DESIGN.md](DESIGN.md) | 設計判断とその理由（方式の選択、年度差分、ディレクトリ構成、時間帯別交通量の結合、配布物の設計） |
| [VERIFICATION.md](VERIFICATION.md) | 検証の記録（取得漏れ、結合率、配布物の動作確認） |
| [viewer/README.md](viewer/README.md) | Web ビューワの開発・ビルド・デプロイ |
| [configs/qgis_styles/README.md](configs/qgis_styles/README.md) | QGIS スタイルの使い方・再生成手順・実装上の注意 |
| [scripts/README.md](scripts/README.md) | 個別ダウンロードとリリース資産作成のスクリプト |

## 成果物を使う

変換を自分で実行しなくても、成果物は次の方法で使える。

### Web で見る

ビューワ: <https://shiwaku.github.io/mlit-road-traffic-census-converter/>

年度（R03 / H27）と次の5種類の主題図を切り替えられる。道路をクリックすると、属性と時間帯別交通量のグラフが出る。

1. 24時間交通量（色＝道路種別、線の太さ＝交通量）
2. 混雑度
3. 大型車混入率
4. 混雑時旅行速度
5. 昼間非混雑時旅行速度

QGIS 用のスタイルも同じ5種類で、色分けをそろえている。

### ダウンロードする（GitHub Releases）

[Releases](../../releases) の `data-v1` から取得できる。ファイル名の `<年>` は R03 が `2021`、H27 が `2015`。

| ファイル | 内容 | サイズ（R03 / H27） |
|---|---|---|
| `traffic_census_<年>_qgis.zip` | QGIS 一式（GeoParquet 同梱） | 81MB / 99MB |
| `traffic_census_<年>_converted.parquet` | GeoParquet | 95MB / 111MB |
| `traffic_census_<年>_converted.pmtiles` | PMTiles | 655MB / 521MB |
| `traffic_census_<年>_jikantai.tar.gz` | 時間帯別交通量 JSON（都道府県別） | 展開後 各約20MB |
| `traffic_census_<年>_converted.qml` | QGIS のサイドカースタイル | — |
| `SHA256SUMS.txt` | 上記のチェックサム | — |

GeoJSON は大きすぎる（1.4GB / 4.0GB）ため配布していない。

```bash
gh release download data-v1                                             # 全部
gh release download data-v1 -p 'traffic_census_2021_qgis.zip'           # QGIS 一式だけ
sha256sum -c SHA256SUMS.txt --ignore-missing                            # 整合性の確認
```

> [!NOTE]
> GitHub のリリースアセットは CORS ヘッダを返さないため、PMTiles の URL をブラウザから直接読むことはできない。Web 地図で使う場合は CORS に対応したホスト（Cloudflare R2、S3 など）に置き直す。

### QGIS で開く

`traffic_census_<年>_qgis.zip` を任意の場所に解凍し、中の `.qgz` を開く。5種類の主題図と背景地図（地理院淡色地図）が、スタイル適用済みの状態で表示される。

QGIS で GeoParquet を読むには GDAL の Parquet ドライバが必要（「ヘルプ → QGIS について」で確認できる）。スタイルを手動で当てる方法や同梱物の詳細は [configs/qgis_styles/README.md](configs/qgis_styles/README.md) を参照。

## 自分で変換する

### セットアップ

```bash
pip install -r requirements.txt
```

FlatGeobuf の出力には GDAL（`ogr2ogr`）、PMTiles の出力には tippecanoe が必要。

### 実行

```bash
python run.py --year r03 --step all                            # 全ステップ（出力形式は既定で fgb,parquet）
python run.py --year r03 --step all --formats parquet,pmtiles  # 出力形式を指定
python run.py --year r03 --step export --formats pmtiles       # 一部のステップだけ
python run.py --year h27 --step all                            # H27 も同じ
```

`--formats` の既定は `fgb,parquet` で、PMTiles は指定したときだけ作る。作業ファイルと成果物は `data/{year}/` に置かれる（`data/` は Git 管理外）。

### ステップ

`--step` にはカンマ区切りで次を指定できる。`all` は全ステップを上から順に実行する。

| ステップ | 処理 |
|---|---|
| `download` | GeoJSON タイル、箇所別基本表 CSV、時間帯別交通量表 CSV を取得 |
| `merge` | 分割された GeoJSON を1ファイルに結合 |
| `normalize` | ジオメトリを MultiLineString に統一 |
| `mergecsv` | 都道府県別の箇所別基本表 CSV を結合 |
| `transform` | コード値をラベルに変換し、型をそろえる |
| `join` | GeoJSON の `census` と CSV の `交通調査基本区間番号` で属性を結合 |
| `export` | GeoParquet / PMTiles / FlatGeobuf に変換 |
| `jikantai` | 時間帯別交通量表を都道府県別 JSON に変換 |
| `verify` | 結合率と取得タイルを点検（オフライン） |

種類ごとに取り直したいときは [scripts/](scripts/README.md) の個別ダウンロードスクリプトを使う。

### 出力

`data/{year}/output/` に次のファイルができる。

| ファイル | R03 | H27 |
|---|---|---|
| `traffic_census_<年>_converted.geojson` | 1.4GB | 4.0GB |
| `traffic_census_<年>_converted.parquet` | 95MB | 111MB |
| `traffic_census_<年>_converted.pmtiles` | 655MB | 521MB |
| `jikantai/{01..47}.json`, `index.json` | 計約20MB | 計約20MB |

- すべての地物に箇所別基本表の属性が結合されている（結合率 100%、[VERIFICATION.md](VERIFICATION.md)）。
- PMTiles はズーム4〜14で、地物を間引かずに全件保持している。
- H27 の GeoJSON・GeoParquet が R03 より大きいのは、元データで1区間が細かい線分に分かれているため（[DESIGN.md §3.3](DESIGN.md#33-成果物のサイズ差)）。

### 新しい年度を追加する（例: R07）

1. `configs/r07.yaml` の TODO を実データで確認して埋める（URL、タイル、キーの0埋めの要否）。
2. `configs/mappings/r07_mappings.yaml`（コード → ラベルの辞書）を用意する。
3. `configs/schema/r07_schema.csv`（`Name,TypeName`）を用意する。
4. `python run.py --year r07 --step all` を実行する。

## ライセンスと出典

- ソースコード: [MIT License](LICENSE)
- データ（入力・成果物）: 元データの利用条件に従う。データ自体は本リポジトリに含めない。

元データは国土交通省ウェブサイトの利用ルール（[公共データ利用規約 第1.0版（PDL1.0）](https://www.mlit.go.jp/link.html)、CC BY 4.0 互換）に従う。利用時は出典を表示し（例:「出典：国土交通省ウェブサイト（URL）」）、加工した場合はその旨を明示する。国が作成したかのような態様で公表してはならない。道路の形状データも同じ条件で扱えることを確認している（[DESIGN.md §7](DESIGN.md#7-形状データの利用条件)）。

- 令和3年度: [箇所別基本表](https://www.mlit.go.jp/road/census/r3/index.html) / [可視化ツール](https://www.mlit.go.jp/road/ir/ir-data/census_visualizationR3/index.html)
- 平成27年度: [可視化ツール](https://www.mlit.go.jp/road/ir/ir-data/census_visualization2/index.html)
- 関連リポジトリ: [road-traffic-census-map-2021](https://github.com/shiwaku/road-traffic-census-map-2021) / [road-traffic-census-map-2015](https://github.com/shiwaku/road-traffic-census-map-2015)

## 免責

本リポジトリのコードと生成物は現状有姿（AS IS）で提供し、正確性・完全性・特定目的への適合性を保証しない。利用により生じた損害について、作成者とコントリビューターは責任を負わない。元データの利用条件（出典表示・加工の明示）は、利用者自身の責任で確認・対応すること。
