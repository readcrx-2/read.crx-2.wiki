### ビルド環境
* homebrew
* ruby 2.1.5 (current 2.1.x stable)
* nodejs (require npm)
* ImageMagick
* clamav

### 事前準備
* homebrewはインストール済みという想定です。

```shell
# nodejs, ImageMagick, clamav, rbenv, ruby-buildのインストール
brew install node clamav rbenv ruby-build
brew reinstall imagemagick --with-librsvg --with-webp
# 使っているshellに合わせて、リダイレクト先は調整してください。
echo 'if which rbenv > /dev/null; then eval "$(rbenv init -)"; fi' >> ~/.bash_profile

# clamavの設定ファイルのコピー
cp /usr/local/etc/clamav/freshclam.conf{.sample,}
# Exampleを削除
/usr/bin/sed -i '' -e 's/Example//g' /usr/local/etc/clamav/freshclam.conf
# 定義ファイルの更新で失敗するので、ByteCodeのウイルス定義を未使用に
/usr/bin/sed -i '' -e 's/#Bytecode yes/Bytecode no/g' /usr/local/etc/clamav/freshclam.conf

#clamavのウイルス検知ファイルの更新
freshclam

# ruby 2.1.5のインストールとbundlerのインストール
rbenv install 2.1.5
# ユーザ環境全体に反映させたくない場合には適宜rbenv localを使ってください
rbenv global 2.1.5
rbenv rehash
rbenv exec gem install bundler
```

* Build

```shell
# ソースの取得
git clone git://github.com/eru/read.crx-2.git
cd read.crx-2

# 依存関係の解決
npm install
node_modules/.bin/typings install
bundle install

# ビルド
bundle exec rake
```

* 以上の手順で、`read.crx-2/debug`にビルド済みのコードができるので、それをGoogle Chromeのパッケージ化されていない拡張機能を読み込む...より選択してください。