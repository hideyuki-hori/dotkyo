# dotkyo

書籍『ドット絵教室』で勉強するためのシェルスクリプトです。
次に描くお手本の色をパレットに入れた新規 `.ase` ファイルを作って開きます。
LibreSprite のパレットに色を1つずつコピペする手間をなくすために作りました。

## 動作

1. `studies` 内の `.ase` を調べ、いちばん進んだ番号（例: `2-1-6.ase`）を見つけます
2. `examples` から、その次のお手本（例: `2-1-7`）を探します
3. お手本の完成品 BMP で使われている色をすべて取り出します
4. その色をパレットに入れた `.ase` を、お手本と同じ名前（例: `studies/2-1-7.ase`）で作ります
5. お手本の完成品 BMP と作ったファイルを `open` で開きます（BMP は macOS の既定のアプリで開きます）

`studies` が空の場合は最初のお手本から始めます。

引数でお手本を指定した場合は、1 と 2 を飛ばして、指定したお手本で 3 以降を行います。

### お手本の完成品

`examples/Chapter<N>/N1-N2-N3/N1-N2-N3-N4.bmp` のうち、`N4` が最大のものを完成品として扱います。
連番のファイルがないお手本（`7-1`、`8-1` など）は、フォルダと同名の BMP（`7-1.bmp`）を使います。

各章の `ex` フォルダにあるバリエーション作例（`examples/Chapter<N>/ex/N-exM/`）も対象です。
その章の通常のお手本をすべて終えたあとに、`N-ex1`、`N-ex2` … の順で出てきます（例: `2-2-5` → `2-ex1` → … → `2-ex6` → `3-1-1`）。
`column` フォルダは対象外です。

### 作成されるスプライト

| 項目 | 値 |
| --- | --- |
| サイズ | お手本の完成品と同じ |
| カラーモード | RGBA |
| 背景 | 透明 |
| レイヤー | 1枚（`Layer 1`、空） |
| フレーム | 1 |
| パレット | 完成品で使われている色（BMP のパレット順、重複なし） |
| グリッド | 1 × 1 px |

### グリッドの表示

LibreSprite は、グリッドの大きさと表示・非表示を `.ase` ではなくアプリ側の設定（`~/Library/Application Support/libresprite/files/` 内のファイルごとの `.ini`）に保存します。
そのため、`.ase` を作るときにこの設定ファイルも一緒に書き出し、開いた時点で 1 × 1 px のグリッドが表示されるようにしています。
すでに同じファイル名の設定がある場合は上書きしません。LibreSprite の設定フォルダがない環境では何もしません。

### ズーム

LibreSprite には、開いたときのズーム倍率を保存する設定がありません。
そこで、`~/Library/Application Support/libresprite/scripts/dotkyo-zoom.js` というスクリプトを置き、`studies` 内のファイルを開いたときに自動で 1200% にしています。

- スクリプトは `dotkyo` の実行時に自動で置かれます。LibreSprite は起動時にスクリプトを読み込むので、初回だけ LibreSprite の再起動が必要です
- 倍率を変えるのは、LibreSprite を起動してからそのファイルを最初に表示したときの1回だけです。そのあと手動で変えた倍率は維持されます
- 倍率を変えたい場合は、`dotkyo` 内の `ZOOM_PERCENT` を編集してください

## 準備

`examples` に『ドット絵教室』のダウンロードデータを置きます。
ダウンロードデータは再配布が禁止されているため、このリポジトリには含めていません（`.gitignore` で除外しています）。

```
dotkyo/
├── dotkyo
├── examples/
│   ├── Chapter2/
│   │   ├── 2-1-1/
│   │   │   ├── 2-1-1-1.bmp
│   │   │   └── ...
│   │   └── ...
│   └── ...
└── studies/
    ├── 2-1-1.ase
    └── ...
```

## インストール

```sh
chmod +x ~/h/dotkyo/dotkyo
```

.zshrc に `export PATH="$HOME/h/dotkyo:$PATH"` を追加する。

## 使い方

```sh
dotkyo
# => 7/82 /Users/you/h/dotkyo/studies/2-1-7.ase (お手本: examples/Chapter2/2-1-7/2-1-7-8.bmp, 32x32, 15 colors)
```

お手本を指定することもできます。

```sh
dotkyo 3-1-1
dotkyo 2-ex3
```

指定できるのは `examples` にあるお手本のフォルダ名です。
指定したお手本の `.ase` がすでに `studies` にある場合は、上書きせずにエラーで終了します。

お手本を指定して先へ飛んだ場合、次に引数なしで実行すると、`studies` のいちばん進んだ番号の次が作られます（飛ばしたお手本には戻りません）。

## 必要環境

- bash（macOS 標準の bash 3.2 で動作）
- `od` / `awk` / `head` / `wc` / `mktemp` などの標準コマンドのみ。追加の依存はありません

## 制限

- 新規作成専用です。既存の `.ase` ファイルのパレットを書き換えることはできません
- 読める BMP は無圧縮の 16 色（4bit）と 256 色（8bit）のみです

## ファイル形式

[Aseprite File Format (.ase/.aseprite) Specifications](https://github.com/aseprite/aseprite/blob/main/docs/ase-file-specs.md) に沿って、次のチャンクを書き出します。

- Old palette chunk (`0x0004`) — 互換用
- Palette chunk (`0x2019`)
- Layer chunk (`0x2004`)
