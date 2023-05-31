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

▼Emoji の修正 https://github.com/uakihir0/misskey4j/pull/9 pr_update_emoji_parser
pick 7b67600 Parse emojis in "name:url" format         ▼name:url 形式の emoji に対応(EmojisDeserializer)
pick 1fd6ede Parse reactionEmojis for remote emojis    ▼reactionEmojisのパース対応(Note)

▼Note にいくつかのプロパティを追加 https://github.com/uakihir0/misskey4j/pull/10 pr_add_note_properties
pick cb468e4 Add url and uri to Note (it seems to be remote users only) ▼Note.url と Note.uri のパースに対応
pick 7bfda0f Add localOnly to Note                                      ▼Note.localOnly のパースに対応


---- ここまでPR済み。下記は上記のPRが必要なのでマージされてからPRする ----


▼@Nullable 追加
pick 85467c6 Add @Nullable to Instance, Note, Notification, Poll, User
pick 9b5b705 Fix NPE of Emoji.aliases

▼Emoji に width, height を追加
pick f4a2f51 Add width, height to Emoji for calckey.jp

▼API notes/reactions に対応：リアクションしたノート一覧の取得
pick e63c2a7 Add `notes/reactions`

▼API users/reactions に対応：ユーザーが付けたリアクション一覧の取得
pick 0ac0bb9 Add `users/reactions`

▼API notes/renotes に対応：リノート一覧の取得
pick 12f72e8 Add `notes/renotes` (Request and Response are existed, just a method is missing)

▼Notification のプロパティ追加
pick 639c688 Add some properties to Notification

▼API users/recommendation に対応：おすすめユーザーAPI追加(サーバエラーになるが)
pick 62dfce2 Add `users/recommendation`

▼チャンネル関連API追加
pick ea56df0 Add `channels/followed`
pick 2544d8b Add `channels/timeline`
pick 9d9cd1e Add `channels/owned`
pick 3448669 Add `channels/show`
pick 62671da Add channelId to `notes/create`
pick 2653b3c Add `channels/my-favorites`
```