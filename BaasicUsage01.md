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
ctl.json には計算に関する総合的なパラメータが記載されます。
以下、その設定の仕方について記述します。

### effect
`effect` の項にはどういった効果を考慮する/しないという設定を記述します。

* wfe<br>
　`wfe` は波面誤差 (wavefront error; wfe) をどのように考慮するかを指定するパラメータです。`wfe` の `value` に `dummy`, `random`, `fringe37` のいずれかを記載して設定を行います。`dummy` を書くと波面誤差はないものとされます。`random` を書くとランダムな波面誤差を生成します。`fringe37` は光学計算で生成した波面誤差パラメータファイルを入力として波面誤差を考慮するものです。<br>
　ここでは波面誤差を考慮しないものとして、`effect.wfe.value` は `"dummy"` としておきましょう (引用符を付けて下さい)。

* psf<br>
　`psf` は点像分布関数 (point spread function; psf) の計算方法を指定するパラメータです。`psf` の `value` には `gauss`, `real` のいずれかを記載して設定します。`gauss` は PSF をガウシアンとするもので、`real` は開口パターンや波面誤差を考慮して PSF を計算するものです。<br>
　ここでは開口パターンを考慮するために `effect.psf.value` を `"real"` に設定しましょう (引用符を付けて下さい)。

* ace<br>
　`ace` は姿勢制御誤差 (attitude control error; ace) の計算方法を指定するパラメータです。`ace` の `value` には `none`, `gauss`, `real` のいずれかを記載します。`none` は姿勢制御誤差を考慮しないもの、`gauss` は姿勢制御誤差による PSF の変化を理想的な PSF とガウス関数の畳み込みで計算するもの、`real` は ACE の特性をパワースペクトルで規定て計算するものです。<br>
　ここでは簡単のためにガウス関数を使って計算する `effect.ace.value` を `"gauss"` にしておきましょう (引用符を付けて下さい)。

* flat_interpix<br>
　`flat_interpix` はピクセル間フラットのばらつきを考慮するかどうか指定するパラメータです。考慮する場合はその `value` を `true` に、考慮しない場合は `false` とします。<br>
　ここでは考慮することにして `effect.flat_interpix.value` を `true` としておきましょう (引用符は不要です)。

* flat_intrapix<br>
　`flat_intrapix` はピクセル内フラットの分布を考慮するかどうか指定するパラメータです。考慮する場合はその `value` を `true` に、考慮しない場合は `false` とします。<br>
　ここでは考慮しないことにして `effect.flat_intrapix.value` を `false` としておきましょう (引用符は不要です)。




## 検出器設定 (`det.json`)

## 天体情報設定 (`star_plate.csv`)

## 望遠鏡設定 (`tel.json`)

# コードの実行