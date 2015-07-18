### ビルド環境
* homebrew
* ruby 2.1.5 (current 2.1.x stable)
* nodejs (require npm)
* ImageMagick
* clamav

### 事前準備
* homebrewはインストール済みという想定です。

```shell
# nodejs, ImageMagick, clamav,rbenv, ruby-buildのインストール
brew install node imagemagick clamav rbenv ruby-build
# 使っているshellに合わせて、リダイレクト先は調整してください。
echo 'if which rbenv > /dev/null; then eval "$(rbenv init -)"; fi'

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