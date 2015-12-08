### 仕様

[@awef 氏のページを参照](http://idawef.com/read.crx-2/user-css.html) ※[念のため魚拓](http://megalodon.jp/2015-1209-0322-19/idawef.com/read.crx-2/user-css.html)

### 素敵なCSS

* NGレスあぼーん

```css
.ng {
  display: block !important;
}
.ng > .message {
  display: none;
}
.ng:after {
  content: 'あぼーん';
  margin-left: 10px;
}
```

* サムネイル表示の大きさを任意の大きさに変更

```css
.thumbnail {
  height: auto;
}
.thumbnail > a > img {
  max-height: 600px;
  max-width: 800px;
}
```

### その他
* [有志によるWiki](http://wikiwiki.jp/readcrx/?2%2FCSS)

### TODO
* 数が多くなってきたらジャンル別などにページを分ける