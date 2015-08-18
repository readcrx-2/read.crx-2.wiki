# 同期の種類
- history(閲覧履歴)
- post_history(投稿履歴)(未実装)
- open(開いているタブ)(未確認)
- favorite(お気に入り)(未実装)

# 注意
- 終了時の既読情報保存(終了前に最後に見ていたタブの既読情報が保存されていないときに実行される(保存するにはリロードが必要))と並行して同期を行うため、最後に見ていたタブの既読情報が保存されていないと、Sync2chへ同期されない
- Sync2ch側とread.crx側の既読情報の前後を見ていないため、Sync2ch側の方が古くても適応されてしまう(修正予定)
- openの同期がうまく作動していない？
- 取得してから同期できないものを捨てているため、historyが最大まで同期されない(修正予定)
- 常に起動時/終了時に同期されてしまう(手動同期設定を設けて修正予定)

# issueリンク
[[S--Minecraft#16|https://github.com/S--Minecraft/read.crx-2/issues/16]]  
[[readcrx-2#20|https://github.com/readcrx-2/read.crx-2/issues/20]]