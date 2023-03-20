# はじめに
ここでは jasmine-imagesim の基本的な使い方について述べますが、
基本的にパラメータを設定してコードを流すだけで難しくはありません。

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
　ここでは波面誤差を考慮しないものとして、`effect.wfe.val` は `"dummy"` としておきましょう (引用符を付けて下さい)。

* psf<br>
　`psf` は点像分布関数 (point spread function; psf) の計算方法を指定するパラメータです。`psf` の `value` には `gauss`, `real` のいずれかを記載して設定します。`gauss` は PSF をガウシアンとするもので、`real` は開口パターンや波面誤差を考慮して PSF を計算するものです。<br>
　ここでは開口パターンを考慮するために `effect.psf.val` を `"real"` に設定しましょう (引用符を付けて下さい)。

* ace<br>
　`ace` は姿勢制御誤差 (attitude control error; ace) の計算方法を指定するパラメータです。`ace` の `value` には `none`, `gauss`, `real` のいずれかを記載します。`none` は姿勢制御誤差を考慮しないもの、`gauss` は姿勢制御誤差による PSF の変化を理想的な PSF とガウス関数の畳み込みで計算するもの、`real` は ACE の特性をパワースペクトルで規定て計算するものです。<br>
　ここでは簡単のためにガウス関数を使って計算する `effect.ace.val` を `"gauss"` にしておきましょう (引用符を付けて下さい)。

* flat_interpix<br>
　`flat_interpix` はピクセル間フラットのばらつきを考慮するかどうか指定するパラメータです。考慮する場合はその `value` を `true` に、考慮しない場合は `false` とします。<br>
　ここでは考慮することにして `effect.flat_interpix.val` を `true` としておきましょう (引用符は不要です)。

* flat_intrapix<br>
　`flat_intrapix` はピクセル内フラットの分布を考慮するかどうか指定するパラメータです。考慮する場合はその `value` を `true` に、考慮しない場合は `false` とします。<br>
　ここでは考慮しないことにして `effect.flat_intrapix.val` を `false` としておきましょう (引用符は不要です)。

### 星像計算制御パラメータ群
　次の `M`, `DellPix`, `fN`, `PixNum`, `dx`, `dy` は星像計算を制御するパラメータですが、今回はデフォルト値のままにしておきます。

　`GaussPSFfwhm` は先述の `effect.ace.value` で `"gauss"` を設定した場合に星像に影響するパラメータです。`effect.ace.value` を `"gauss"` に設定した場合、ace による星像への影響を psf とガウス関数の畳み込み積分で計算しますが、その際のガウス関数の半値全幅 (fwhm) を `GaussPSFfwhm.val` で設定します。ここではとりあえずデフォルトの値を使うことにしましょう。

### WFEcontrol
　`WFEcontrol` には波面誤差計算のためのパラメータが格納されます。今回は先述の通り `effect.wfe.val` を `"dummy"` として波面誤差を考慮しませんので、何も変更する必要はありません。

### ACEcontrol
　`ACEcontrol` にはリアルな ace の計算を行うための制御パラメータが格納されます (`effect.ace.val` を `"real"` とする場合のみ使います)。今回は `effect.ace.val` を `"gauss"` にしますので何も変更する必要はありません。

### その他のパラメータ
　今回はこれらも変更する必要はありませんが、いかに説明を記述しますので参考になさってください (必要に応じて変えても構いません)。
* Nplate<br>
小フレームを構成する plate の数です (同領域露光回数)。
* tplate<br>
1プレートの露光時間です。
* Rv<br>
星間減光の減光則を規定する Rv パラメータです (Rv=Av/E(B-V))。
* J-H<br>
シミュレーションを行う星の見かけの色 (J-H の色指数) を規定するパラメータです。
* alpha (obsolete)<br>
J, H, Hw 等級を関連付けるのに使われていたパラメータです。通常使われなくなりました。

## 検出器設定 (`det.json`)
　検出器に関連するパラメータを格納しています。今回は特に変更する必要はありませんが、各項目の詳細については下記に記載しますので参考にしてください (必要に応じてご変更いただいても構いません)。

* pixsize<br>
ピクセルの物理サイズです (単位: ミクロン)。

* Npix<br>
一辺あたりのピクセル数です。正方形のフォーマットを仮定しており、リファレンスピクセルの扱いは 現在の imagesim にはありません。

* readnoise <br>
一回読み出しあたりの読み出しノイズです (単位: 電子数)。

* Idark <br>
背景光・迷光を含む暗電流設定値です (単位: 電子数/秒/ピクセル)。

* Fullwell<br>
フルウェルの設定値です (単位: 電子数)。現状、検出器応答の非線形性は考慮しませんが、「これ以上カウントが上がらない」という意味の飽和のみ考慮されており、そのレベルを設定するのがこの Fullwell の値です。

* QE<br>
量子効率の値です。`QE.wavelength.val` に波長グリッドの値 (単位: ミクロン)、`QE.qe_value.val` に量子効率の値を配列として記載します。

* spixdim<br>
ピクセル内フラットの計算のためのサブグリッドのグリッド数です。

* Nmargin<br>
リアルな ace を計算する際の psf 計算領域のマージンです。

* intrapix<br>
ピクセル内フラットの計算のための参照ファイル名の設定領域です。

* persistence<br>
パーシステンス計算の制御パラメータです。現在はパーシステンス計算機能は未実装です。

* readparams<br>
読み出しに関連するパラメータです。
    * fsmpl: サンプリング周波数です (単位: sampling/sec)。
    * ncol_ch: 読み出し ch 一個の担当領域の column 方向のピクセル数です。
    * nrow_ch: 読み出し ch 一個の担当領域の row 方向のピクセル数です。
    * npix_pre: 1 row 読み出し前に ref. level を取る場合のサンプリング回数です。
    * npix_post: 1 row 読み出し後に ref. level を取る場合のサンプリング回数です。
    * t_overhead: リセット後読み出し開始までの間の overhead 時間です (単位: 秒)。

* gain<br>
変換ゲインです (単位: 電子数/adu)。

* location<br>
焦点面上での検出器の位置です。

## 天体情報設定 (`star_plate.csv`)

## 望遠鏡設定 (`tel.json`)

# コードの実行