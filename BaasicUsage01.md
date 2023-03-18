# はじめに
ここでは jasmine-imagesim の基本的な使い方について述べるが、
基本的にパラメータを設定してコードを流すだけである。

# 作業領域の設定
これから作業するための領域 ([WORKDIR]) を作りましょう。
```
mkdir [WORKDIR]
```
この領域にパラメータファイル、計算結果を置いていきます。

# パラメータの設定
## ひな形のコピー
パラメータファイルのひな形 jasmine-imagesim のホームディレクトリ ([JIS_HOME]) の下の params/templates にあります。これをディレクトリごと作業領域にコピーして [WORKDIR]/[PARDIR] としましょう。
```
cp [JIS_HOME]/params/templates [WORKDIR]/[PARDIR] -rf
```
中には以下のようなファイルがあります。詳細は以後に述べます。
* `ace*.json`: 指向エラー (ACE) 設定ファイル
* `ctl.json`: 計算諸設定ファイル
* `det.json`: 検出器関連設定ファイル
* `drift.json`: 指向ドリフト設定ファイル
* `spc.json`: 
* `src.json`:
* `star_plate.csv`: 天体情報ファイル
* `tel.json`: 望遠鏡設定ファイル
* `variability.json`: 変光設定ファイル
* `wfe.json`: 波面誤差設定ファイル

## 計算諸設定 (`ctl.json`)

## 検出器設定 (`det.json`)

## 天体情報設定 (`star_plate.csv`)

## 望遠鏡設定 (`tel.json`)

# コードの実行