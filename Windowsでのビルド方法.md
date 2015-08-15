### ビルド環境
* ruby 2.1.5 (current 2.1.x stable)
* nodejs (require npm)
* ImageMagick
* clamav
* MinGW (必要かもしれません)

### 事前準備
* ruby, nodejs, ImageMagick, clamav, ruby gemsはインストール済みでパスが通っているという想定です。

> ※ImageMagickのPATHは`%SystemRoot%\system32`より前に来るようにする必要があります(`convert`コマンドが被っているため)

```shell
flashclam

gem install bundler

setx CHROME_LOCATION {chrome.exeのあるパス}
(setx read.crx-2-id {read.crx 2のデバッグ時のid}) #不要かもしれない(一度ビルドした後、ビルド済みコードを読み込んだときのid)
(setx read.crx-2-pem-path {read.crx 2の秘密鍵のパス}　#sync2ch-betaより実装(半角スペースにすると、秘密鍵なしでパックします)
```

* Build

```shell
# ソースとサブモジュールの取得
git clone --recursive git://github.com/eru/read.crx-2.git
cd read.crx-2

# 依存関係の解決
npm install
bundle install

# ビルド
bundle exec rake
```

* 以上の手順で、`read.crx-2/debug`にビルド済みのコードができるので、それをGoogle Chromeのパッケージ化されていない拡張機能を読み込む...より選択してください。