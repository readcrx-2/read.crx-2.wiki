### ビルド環境
* nodejs 4.5～ (require npm)
* clamav

### RedHat系 (Fedora 25で確認)

```shell
# npmとclamavのインストール
dnf install npm clamav clamav-update
# Exampleを削除
sed -i'' -e 's/Example//g' /etc/freshclam.conf
# clamavのウイルス定義ファイルを更新
freshclam
```

### Debian系
* 誰か書いてください。

### 共通
* Build

```shell
# ソースの取得
git clone git://github.com/readcrx-2/read.crx-2.git
cd read.crx-2

# 依存関係の解決
npm install

# ビルド
gulp
```

* 以上の手順で、`read.crx-2/debug`にビルド済みのコードができるので、それをGoogle Chromeのパッケージ化されていない拡張機能を読み込む...より選択してください。