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
pick 9d21e36 Fix NPE of Emoji.aliases

▼Note にいくつかのプロパティを追加
pick f8edc1f Add url and uri to Note (it seems to be remote users only) ▼Note.url と Note.uri のパースに対応
pick 2c97a45 Add localOnly to Note                                      ▼Note.localOnly のパースに対応

▼API notes/reactions に対応：リアクションしたノート一覧の取得
pick ad3c2f3 Add `notes/reactions`

▼API users/reactions に対応：ユーザーが付けたリアクション一覧の取得
pick c7e4325 Add `users/reactions`

▼API notes/renotes に対応：リノート一覧の取得
pick 1e3f3b6 Add `notes/renotes` (Request and Response are existed, just a method is missing)

▼@Nullable 追加
pick a23f9c0 Add @Nullable to Instance, Note, Notification, Poll, User

▼Notification のプロパティ追加
pick 382dc89 Add some properties to Notification

▼API users/recommendation に対応：おすすめユーザーAPI追加(サーバエラーになるが)
pick 0bc76cb Add `users/recommendation`

▼チャンネル関連API追加
pick 068d778 Add `channels/followed`
pick 4db2283 Add `channels/timeline`
pick 27edc2d Add `channels/owned`
pick c55bb50 Add `channels/show`
pick 2006e43 Add channelId to `notes/create`
pick 3b11e53 Add `channels/my-favorites`
```