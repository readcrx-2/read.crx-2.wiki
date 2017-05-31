### ビルド環境
* nodejs 4.5～ (require npm)
* clamav

### 事前準備
* nodejs, clamavはインストール済みでパスが通っているという想定です。

```shell
flashclam

(setx read.crx-2-pem-path {read.crx 2の秘密鍵のパス})　#半角スペースにすると、秘密鍵なしでパックします
```

* Build

```shell
# ソースの取得
git clone git://github.com/readcrx-2/read.crx-2.git
cd read.crx-2

# 依存関係の解決
npm install

# ビルド
npm run build
```

* 以上の手順で、`read.crx-2/debug`にビルド済みのコードができるので、それをGoogle Chromeのパッケージ化されていない拡張機能を読み込む...より選択してください。