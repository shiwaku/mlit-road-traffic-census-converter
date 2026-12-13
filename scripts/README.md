# scripts

本体のパイプライン（`run.py`）とは別に、単独で使うスクリプト。

| スクリプト | 用途 | 使う人 |
|---|---|---|
| `download_geojson_tiles.py` | GeoJSON タイルだけを取得する | 入力データを取り直したい人 |
| `download_kasho_csv.py` | 箇所別基本表だけを取得する | 同上 |
| `download_jikantai_csv.py` | 時間帯別交通量表だけを取得する | 同上 |
| `build_release_assets.py` | GitHub Releases に載せるファイル一式を作る | リリースする人 |

## 個別ダウンロード

通常は `python run.py --year r03 --step download` で3種類をまとめて取得すれば足りる。特定の種類だけ取り直したいときに、これらのスクリプトを使う。中身は `census_converter/download.py` を呼ぶだけで、処理は同じ。

```bash
python scripts/download_geojson_tiles.py --year r03
python scripts/download_kasho_csv.py     --year r03
python scripts/download_jikantai_csv.py  --year h27

python scripts/download_kasho_csv.py --year r03 --force   # 取得済みのファイルも取り直す
```

| スクリプト | 保存先 | 取得元（R03 の例） |
|---|---|---|
| `download_geojson_tiles.py` | `data/{year}/geojson_tiles/` | `census_visualizationR3/{道路種別}/{z}/{x}/{y}.geojson` |
| `download_kasho_csv.py` | `data/{year}/csv/kasho/` | `road/census/r3/data/csv/kasyo{NN}.csv` |
| `download_jikantai_csv.py` | `data/{year}/csv/jikantai/` | `road/census/r3/data/csv/zkntrf{NN}.csv` |

- `--year` には `r03` または `h27` を指定する。URL などは `configs/{year}.yaml` から読む。
- 既定では、取得済みで空でないファイルは飛ばす。`--force` を付けるとすべて取り直す。
- `download_jikantai_csv.py` は、config の `jikantai_csv_url_template` が空ならエラーで止まる。

## リリース資産の作成

`build_release_assets.py` は、GitHub Releases に載せるファイル一式と `SHA256SUMS.txt` を作る。先に両年度で `python run.py --year <year> --step all --formats parquet,pmtiles` を実行し、`data/{r03,h27}/output/` に parquet・pmtiles・時間帯別 JSON がそろっている必要がある。

```bash
python scripts/build_release_assets.py                              # dist/release/ に出力
python scripts/build_release_assets.py --dest <出力先> --tag data-v2  # 出力先と表示するタグを指定
```

年度ごとに次の5ファイル（両年度で10ファイル）と `SHA256SUMS.txt` を扱う。

| ファイル | 扱い |
|---|---|
| `<prefix>_qgis.zip` | 作る（GeoParquet 同梱。[QGIS スタイル](../configs/qgis_styles/README.md)を参照） |
| `<prefix>_jikantai.tar.gz` | 作る（展開すると `jikantai/<year>/{01..47,index}.json`） |
| `<prefix>_converted.parquet` / `.pmtiles` | 数百MBあるのでコピーせず、`data/<year>/output/` のものを参照する |
| `<prefix>_converted.qml` | `configs/qgis_styles/bundle/` のものを参照する |
| `SHA256SUMS.txt` | 作る（上記10ファイル分） |

最後に `gh release upload <tag> --clobber ...` のコマンドを表示する。スクリプト自身はアップロードしないので、内容を確認してから実行する。

> [!IMPORTANT]
> `SHA256SUMS.txt` は全ファイルをまとめてアップロードする前提で、10ファイルすべての値を書く。一部のファイルだけ差し替える場合は、公開中の `SHA256SUMS.txt` の該当行だけを直す。

zip と tar.gz はタイムスタンプなどを固定しているので、同じ入力からは毎回同じハッシュになる。ただし `data-v1` で公開中の `*_jikantai.tar.gz` は、このスクリプトを作る前に手作業で作ったものである。中の48ファイルは同じだが、アーカイブとしてのバイト列（ハッシュ）は一致しない。
