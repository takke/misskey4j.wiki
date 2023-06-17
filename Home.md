Welcome to the misskey4j wiki!

# ブランチまとめ

- master: もう使わない
- for_zonepane: ZonePane開発用のメインブランチ
- upstream_master: [https://github.com/uakihir0/misskey4j] に同期するブランチ
- old_master_20230531: 2023/5/31 時点の master ブランチ(ZonePane開発で随時コミットしていたブランチ。大幅に rebase して for_zonepane に移行した)


# 作業メモ

## 上流と同期する(upstream_masterブランチ)
```
$ git fetch upstream master
$ git switch upstream_master
$ git merge upstream/master
$ git push
```

## 上流にrebaseする(for_zonepaneブランチ)
```
$ git switch for_zonepane
$ git rebase upstream/master
```


## PRを送る

- PR用ブランチを作る
```
$ git switch -c pr_nullable
```

- PRしたいコミットだけを抽出する
```
$ git rebase -i upstream/master
```

- PR用ブランチをpushする
```
$ git push --set-upstream origin pr_nullable
```

- PRを作成する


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


---- ここまでPR済み。下記は上記のPRが必要なのでマージされてからPRする(2023/5/31) => マージされた(6/11) ----

▼@Nullable 追加 https://github.com/uakihir0/misskey4j/pull/11
pick 08066f3 Add @Nullable to Instance, Note, Notification, Poll, User
pick 11cba8f Fix NPE of Emoji.aliases
pick 8976320 change nullable annotation to jsr305.
pick 0108738 add missing import.
pick 5518352 Add @Nullable to Instance.faviconUrl
pick 9e91fe8 Add @Nullable to User.emojis

▼Emoji に width, height を追加 https://github.com/uakihir0/misskey4j/pull/12
pick 6a169b5 Add width, height to Emoji for calckey.jp

▼API notes/reactions に対応：リアクションしたノート一覧の取得 https://github.com/uakihir0/misskey4j/pull/13
pick 7bd26ab Add `notes/reactions`

▼API users/reactions に対応：ユーザーが付けたリアクション一覧の取得 https://github.com/uakihir0/misskey4j/pull/13
pick e909d7d Add `users/reactions`

---- ここまでPR済み。下記は上記のPRが必要なのでマージされてからPRする(2023/6/11) => マージされた(6/17) ----


▼API notes/renotes に対応：リノート一覧の取得
pick b0800ac Add `notes/renotes` (Request and Response are existed, just a method is missing)

▼Notification のプロパティ追加
pick 22cd747 Add some properties to Notification

▼API users/recommendation に対応：おすすめユーザーAPI追加(サーバエラーになるが)
pick 55644a9 Add `users/recommendation`

▼チャンネル関連API追加
pick 97eb8c6 Add `channels/followed`
pick cbaf0a8 Add `channels/timeline`
pick d056fb2 Add `channels/owned`
pick 024c570 Add `channels/show`
pick 3b92165 Add channelId to `notes/create`
pick cc58f60 use jsr305 annotations: NotesCreateRequest
pick a6063fc Add `channels/my-favorites`
pick 609c940 use jsr305 annotations: Channel

▼リスト関連API追加
pick f1f8814 Add `users/lists/push`
pick 9e36a0d Add `users/lists/pull`
pick 76569d2 Add `notes/replies`
pick 1b525d7 Add `ap/show`
pick 93643fc Add `users/lists/create`, `users/lists/update`
pick 99cce1d Add `users/lists/delete`
pick 312c481 use jsr305 annotations: ListsResource, ListsResourceImpl
```
