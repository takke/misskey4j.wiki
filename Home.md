Welcome to the misskey4j wiki!

# ブランチまとめ

- master: もう使わない
- for_zonepane: ZonePane開発用のメインブランチ
- upstream_master: [https://github.com/uakihir0/misskey4j] に同期するブランチ
- old_master_20230531: 2023/5/31 時点の master ブランチ(ZonePane開発で随時コミットしていたブランチ。大幅に rebase して for_zonepane に移行した)


# 各コミットの概要

- 各コミットの概要を再確認する
```
▼original json取得に対応 https://github.com/uakihir0/misskey4j/pull/8 pr_store_original_json
pick f06dd6c Provides raw json in Response

▼Emoji の修正
pick 7b67600 Parse emojis in "name:url" format         ▼name:url 形式の emoji に対応(EmojisDeserializer)
pick 1fd6ede Parse reactionEmojis for remote emojis    ▼reactionEmojisのパース対応(Note)
pick 1ed8a5d Add width, height to Emoji for calckey.jp

▼Note にいくつかのプロパティを追加
pick 8386679 Add url and uri to Note (it seems to be remote users only) ▼Note.url と Note.uri のパースに対応
pick 8e975fa Add localOnly to Note                                      ▼Note.localOnly のパースに対応

▼@Nullable 追加
pick cb5ff24 Add @Nullable to Instance, Note, Notification, Poll, User
pick f59010f Fix NPE of Emoji.aliases

▼API notes/reactions に対応：リアクションしたノート一覧の取得
pick a5f290d Add `notes/reactions`

▼API users/reactions に対応：ユーザーが付けたリアクション一覧の取得
pick 34249d5 Add `users/reactions`

▼API notes/renotes に対応：リノート一覧の取得
pick f4fc2e3 Add `notes/renotes` (Request and Response are existed, just a method is missing)

▼Notification のプロパティ追加
pick 69b1df0 Add some properties to Notification

▼API users/recommendation に対応：おすすめユーザーAPI追加(サーバエラーになるが)
pick a5067ad Add `users/recommendation`

▼チャンネル関連API追加
pick d80c3bf Add `channels/followed`
pick f0a209d Add `channels/timeline`
pick d91cc06 Add `channels/owned`
pick af83f28 Add `channels/show`
pick ea4af06 Add channelId to `notes/create`
pick 648146d Add `channels/my-favorites`

```