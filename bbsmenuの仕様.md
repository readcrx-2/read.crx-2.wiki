## URL
- 1行に1つのURLを指定します。
- `//`で始まる行はコメントとして無視します。
- https://egg.5ch.net/test/read.cgi/software/1339477664/ の845さんが用意された http://kyoran.php.xdomain.jp/readcrx/bbsmenu.html も使用することが出来ます。

   ```
   // 5chとbbspink
   https://menu.5ch.net/bbsmenu.html
   // 2ch.scとまちBBS
   https://menu.2ch.sc/bbsmenu.html
   // おーぷん2ちゃんねる
   https://menu.open2ch.net/bbsmenu.html
   
   // または
   http://kyoran.php.xdomain.jp/readcrx/bbsmenu.html
   ```

### メニューから除外するドメインの指定
- メニューに表示したくないドメインを1行に1つ指定します。
- `//`で始まる行はコメントとして無視します。

   ```
   // 5chは表示するがbbspinkは表示しない
   bbspink.com
   
   // まちBBSは表示するが2ch.scは表示しない
   2ch.sc
   ```