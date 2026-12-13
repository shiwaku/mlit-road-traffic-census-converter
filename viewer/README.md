# 道路交通センサスマップ（ビューワ）

道路交通センサス（令和3年度 / 平成27年度）の PMTiles を Web 地図で表示するビューワ。このファイルはビューワを開発・デプロイする人向け。地図を見るだけなら公開版を使う。

公開版: <https://shiwaku.github.io/mlit-road-traffic-census-converter/>

## 機能

- 年度の切り替え（令和3年度 / 平成27年度）
- 5種類の主題図
  - 24時間交通量（全車・上下計）: 色＝道路種別、線の太さ＝交通量
  - 混雑度、大型車混入率: 値で段階的に色分け（昼間12時間交通量のラベル付き）
  - 混雑時旅行速度、昼間非混雑時旅行速度: 上り・下りの遅いほうで段階的に色分け
- 主題図に連動した凡例
- 道路をクリックすると区間全体を強調し、属性と時間帯別交通量のグラフをポップアップで表示
- 背景は地理院の淡色地図。空中写真（シームレス）を重ねられ、不透明度を変えられる
- ナビゲーション、全画面、現在地、縮尺の各コントロール。表示位置は URL に反映される
- PWA としてインストールできる

## 技術構成

Vite + TypeScript + MapLibre GL JS + PMTiles。PWA 化に vite-plugin-pwa を使う。

## 開発

```bash
cd viewer
npm install
npm run dev        # http://localhost:5173
```

開発サーバは、親リポジトリの `data/` にある成果物を HTTP Range 対応で配信する（`public/` へのコピーは不要）。先に親リポジトリで `run.py` を実行し、PMTiles と時間帯別 JSON を作っておく。

| URL パス | 実ファイル |
|---|---|
| `/pmtiles/r03.pmtiles` | `../data/r03/output/traffic_census_2021_converted.pmtiles` |
| `/pmtiles/h27.pmtiles` | `../data/h27/output/traffic_census_2015_converted.pmtiles` |
| `/jikantai/{r03,h27}/{NN}.json` | `../data/{year}/output/jikantai/{NN}.json` |

型チェックだけ行うときは `npm run typecheck`。

## データの配信元

PMTiles（数百MB）と時間帯別 JSON は Git に入れず、外部のホストに置いている。参照先は次の順で決まる。

1. 環境変数（下表）が設定されていればそれを使う。
2. 開発サーバでは、上の表のローカル配信を使う。
3. 本番ビルドでは、`src/config/years.ts` に書いた既定の URL（`shi-works.com`、Cloudflare R2）を使う。

| 環境変数 | 内容 | 既定値（本番ビルド） |
|---|---|---|
| `VITE_PMTILES_R03_URL` | R03 の PMTiles | `https://shi-works.com/pmtiles/mlit-road-traffic-census/traffic_census_2021_converted.pmtiles` |
| `VITE_PMTILES_H27_URL` | H27 の PMTiles | `https://shi-works.com/pmtiles/mlit-road-traffic-census/traffic_census_2015_converted.pmtiles` |
| `VITE_JIKANTAI_R03_BASE` | R03 の時間帯別 JSON のディレクトリ | `https://shi-works.com/json/mlit-road-traffic-census/jikantai/r03/` |
| `VITE_JIKANTAI_H27_BASE` | H27 の時間帯別 JSON のディレクトリ | `https://shi-works.com/json/mlit-road-traffic-census/jikantai/h27/` |

別のホストに移すときだけ、`.env.example` を `.env` にコピーして値を設定する。ホストは HTTP Range と CORS に対応している必要がある（GitHub Releases は CORS に対応していないので使えない）。

## ビルドとデプロイ

```bash
npm run build      # 型チェック + ビルド → dist/
npm run preview    # dist/ をローカルで確認
```

`main` ブランチの `viewer/` に変更を push すると、GitHub Actions（`.github/workflows/deploy-pages.yml`）がビルドして GitHub Pages に公開する。サブパス（`/<リポジトリ名>/`）は、ワークフローが `VITE_BASE` で指定する。

## ソースの構成

```
src/
  main.ts              エントリ（PMTiles プロトコルの登録、状態管理、イベントの配線）
  style.css
  config/
    years.ts           年度ごとの定義（source-layer、データの URL、速度の列名、ポップアップ項目）
    themes.ts          主題図の登録
  map/
    createMap.ts       地図とコントロールの作成
    basemap.ts         空中写真レイヤ
    sources.ts         両年度の PMTiles ソース
    roadStyle.ts       共通の式（道路種別の色、交通量 → 線幅、フィルタ）
    renderTheme.ts     年度・主題図に応じたレイヤの差し替え
    highlight.ts       クリックした区間の強調
  themes/              5種類の主題図のレイヤ定義
  data/
    jikantai.ts        時間帯別 JSON の取得
  ui/                  操作パネル、凡例、ポップアップ、グラフ、アイコン
  basemap/pale.json    地理院 淡色地図のスタイル
```

時間帯別交通量の結合の仕組みは [../DESIGN.md §8](../DESIGN.md#8-時間帯別交通量表の結合) を参照。

## データの出典とライセンス

表示しているデータは、国土交通省の道路交通センサスを加工したもので、[公共データ利用規約（PDL1.0）](https://www.mlit.go.jp/link.html)に従う。出典の表示と加工の明示が必要。詳しくは [../README.md](../README.md#ライセンスと出典) を参照。
