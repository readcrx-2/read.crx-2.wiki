### ビルド環境
* ruby 2.1.5 (current 2.1.x stable)
* nodejs (require npm)
* ImageMagick (require svg, webp support)

   ```
# imagemagick サポートフォーマットの確認
identify -list format | egrep \(SVG\|WEBP\)
 SVG  SVG       rw+   Scalable Vector Graphics (RSVG 2.40.12)
WEBP* WEBP      rw-   WebP Image Format (libwebp 0.4.4[0203])
   ```
* clamav

### RedHat系 (Fedora 23で確認)

```shell
# npmとImageMagickとclamavのインストール
yum install npm ImageMagick clamav clamav-update
# Exampleを削除
sed -i'' -e 's/Example//g' /etc/freshclam.conf
# clamavのウイルス定義ファイルを更新
freshclam
```

### Debian系
* 誰か書いてください。

### 共通
* rbenvを使ったrubyのインストール

```shell
git clone https://github.com/sstephenson/rbenv.git ~/.rbenv
git clone https://github.com/sstephenson/ruby-build.git ~/.rbenv/plugins/ruby-build
# 使っているshellに合わせて、リダイレクト先は調整してください。
echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bash_profile
echo 'if which rbenv > /dev/null; then eval "$(rbenv init -)"; fi' >> ~/.bash_profile
source ~/.bash_profile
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

* 以上の手順で、read.crx-2/debugにビルド済みのコードができるので、それをGoogle Chromeのパッケージ化されていない拡張機能を読み込む...より選択してください。