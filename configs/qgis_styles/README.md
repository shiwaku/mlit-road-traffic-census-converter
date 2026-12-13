# QGIS スタイル

GeoParquet を QGIS で主題図として表示するためのスタイル。前半は QGIS で使う人向け、後半（[スタイルを作り直す](#スタイルを作り直す)以降）はスタイルを変更する人向け。

## 主題図

[road-traffic-census-map-2021](https://github.com/shiwaku/road-traffic-census-map-2021) ビューワと同じ5種類の主題図を、R03・H27 の両年度分用意している。区分と色は両年度で共通。

| # | 主題図 | 区分 | 色 |
|---|---|---|---|
| 1 | 24時間交通量（全車・上下計） | 色＝道路種別、線の太さ＝交通量6段階（5千 / 1万 / 2万 / 4万 / 8万台で区切る） | 高速＝青、一般国道＝赤（直轄以外はマゼンタ）、主要地方道＝緑、都道府県道・市道＝暗赤 |
| 2 | 混雑度 | 1.0 未満 / 1.0〜1.25 / 1.25〜1.75 / 1.75 以上 | 緑 → 黄 → 橙 → 赤 |
| 3 | 大型車混入率（%） | 10 未満 / 10〜15 / 15〜20 / 20 以上 | 緑 → 黄 → 橙 → 赤 |
| 4 | 混雑時旅行速度 | 上り・下りの遅いほうを 10 未満〜50 以上の6段階 | 赤 → 橙 → 黄 → 緑 → 水 → 青 |
| 5 | 昼間非混雑時旅行速度 | 同上 | 同上 |

ファイル名の先頭で年度を区別する。R03 は `traffic_census_2021_`、H27 は `traffic_census_2015_`。

## 使い方

### いちばん簡単な方法: リリースの zip を使う

[Releases](https://github.com/shiwaku/mlit-road-traffic-census-converter/releases) から `traffic_census_<年>_qgis.zip` をダウンロードし、任意の場所に解凍して `.qgz` を開く。5主題図と背景地図（地理院淡色地図）がスタイル適用済みで表示される。表示する主題図はレイヤパネルのチェックで切り替える。

zip には次の14ファイルが入っている。

- GeoParquet（`<prefix>_converted.parquet`）
- プロジェクト（`<prefix>.qgz`）
- レイヤ定義5つ（`<prefix>_N_<theme>.qlr`）
- 主題図スタイル5つ（`<prefix>_N_<theme>.qml`）
- サイドカースタイル（`<prefix>_converted.qml`）
- README.txt

### 手元の GeoParquet にスタイルを当てる

自分で変換した GeoParquet や、単体でダウンロードした GeoParquet に使う方法。

| 方法 | 手順 | 結果 |
|---|---|---|
| `.qlr` を使う | `bundle/` の `.qlr` を parquet と同じフォルダに置き、QGIS へドラッグ&ドロップ | その主題図のレイヤが1つ追加される |
| サイドカー `.qml` を使う | `bundle/` の `<prefix>_converted.qml` を parquet と同じフォルダに置き、parquet を QGIS に追加 | 24時間交通量図のスタイルが自動で当たる |
| 主題図 `.qml` を読み込む | レイヤを右クリック → プロパティ → シンボロジ → 下の「スタイル ▾」→「スタイルを読み込む…」で、このフォルダの `.qml` を選ぶ | 選んだ主題図のスタイルが当たる |

> [!IMPORTANT]
> `.qgz` と `.qlr` は、同じフォルダにある `<prefix>_converted.parquet` を読みに行く。別のフォルダに置くとレイヤが「利用不可」になる。

### うまく表示されないとき

- `.parquet` がブラウザパネルに出ない、または開けない: QGIS の GDAL に Parquet ドライバがない。「ヘルプ → QGIS について」で確認する。
- レイヤが「利用不可」になる: `.qgz` / `.qlr` と parquet が同じフォルダにない。

## スタイルを作り直す

区分値と色は `generate_qml.py` の冒頭で定義している。変更したら、次の2つを必ず続けて実行する。

```bash
python configs/qgis_styles/generate_qml.py           # 主題図 QML（このフォルダの10ファイル）
python configs/qgis_styles/generate_qgis_bundle.py   # 同梱物（bundle/）
```

`bundle/` の `.qlr` と `.qgz` には QML の中身が埋め込まれている。2つ目を忘れると `bundle/` だけ古いスタイルのまま残る。この更新漏れは CI（[`.github/workflows/check-qgis-styles.yml`](../../.github/workflows/check-qgis-styles.yml)）が両方を再生成して `git diff --exit-code` で検知する。CI が失敗したら、上の2コマンドを実行して差分をコミットする。

列名の年度差（旅行速度の列名だけが異なる）は `generate_qml.py` が吸収している。

### generate_qgis_bundle.py のオプション

```bash
python configs/qgis_styles/generate_qgis_bundle.py                    # bundle/ を生成
python configs/qgis_styles/generate_qgis_bundle.py --install-to-data  # data/<year>/output/ にもコピー
python configs/qgis_styles/generate_qgis_bundle.py --pack <出力先>     # リリース用 zip を作る
```

- `--install-to-data`: `run.py` で作った parquet の横に同梱物を置く。そのまま `.qgz` を開いて確認できる。
- `--pack`: リリース用の `<prefix>_qgis.zip` を作る。`data/<year>/output/<prefix>_converted.parquet` を同梱するので、先に `python run.py --year <year> --step all` が必要（ないとエラーで止まる）。サイズは R03 約81MB、H27 約99MB。

リリース資産をまとめて作るときは [scripts/build_release_assets.py](../../scripts/README.md#リリース資産の作成) を使う。

## 実装メモ（QGIS の落とし穴）

XML の細部は、実際に配布・動作している [mlit-urban-planning-converter](https://github.com/shiwaku/mlit-urban-planning-converter) の `src/tosiko_pmtiles/qgis_project.py`（QGIS 3.34 の実出力に合わせたもの）に倣っている。背景地図レイヤは属性・子要素までそちらと一致させてある。

- 線幅をデータ定義（data-defined）で変えると、「スタイルを読み込む」で反映されないことがある。24時間交通量図は当初「ルール（色＝道路種別）＋式で線幅」で作ったが、線幅が一律のままになった。そこで入れ子ルール（親＝道路種別で色、子＝交通量の区分で固定の線幅、6 × 6 = 36ルール）に変えた。
- 速度図の分類式には `min()` / `max()` を使う。QGIS の式に `least()` / `greatest()` はなく、使うと「式が不正です」となって全地物が未分類（非表示）になる。
- `.qgz` は `<properties><Paths><Absolute>false` で相対パスにしている。`.qlr` は読み込み元のパスを基準に解決される。zip はフォルダを作らないフラットな構造にしており、Windows / macOS の既定の展開で zip 名のフォルダができるため、結果として1フォルダにそろう。
- `<properties><SpatialRefSys><ProjectionsEnabled>1` がないと `<projectCrs>` が読まれない。QGIS は `readNumEntry("SpatialRefSys", "/ProjectionsEnabled", 0)` が偽なら projectCrs を見ない（qgsproject.cpp）。プロジェクトの CRS が「CRS なし」になり、投影変換ができないので EPSG:3857 の背景地図も描かれない。初版でこれを踏んだ。
- 背景地図（XYZ）は QGIS の実出力を写す。手書きの最小構成では、読み込めても描画されなかった。要点は次のとおり。
  - URI を `http-header:referer=&type=xyz&url=…&zmax=18&zmin=0` にする（`{z}` などはパーセントエンコード）。
  - レイヤの CRS と範囲を EPSG:3857・Web メルカトル全球で書く。プロジェクトの経緯度を流用すると、メートル値が度として扱われて表示されない。
  - `<extent>`、`<wgs84extent>`、`<noData>`、`<flags>`、`<temporal>`、`<customproperties>`、`<pipe>` を省かない。
- プロジェクトの CRS はデータと同じ（R03 は EPSG:4612、H27 は EPSG:4326、単位は度）。背景地図は EPSG:3857 のまま、QGIS がオンザフライで変換して重ねる。
- datasource に `|layername=` を付けない。Parquet のレイヤ名はファイル名で決まるので、付けても取り違えの元になるだけ。
