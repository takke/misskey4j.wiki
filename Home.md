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
▼API users/reactions に対応：ユーザーが付けたリアクション一覧の取得 https://github.com/uakihir0/misskey4j/pull/13
pick e909d7d Add `users/reactions`

---- ここまでPR済み。下記は上記のPRが必要なのでマージされてからPRする(2023/6/11) => マージされた(6/17) ----


▼API notes/renotes に対応：リノート一覧の取得 https://github.com/uakihir0/misskey4j/pull/14
pick b0800ac Add `notes/renotes` (Request and Response are existed, just a method is missing)

▼Notification のプロパティ追加 https://github.com/uakihir0/misskey4j/pull/15
pick 4e7a79b Add some properties to Notification

---- ここまでPR済み。(6/17) ----



▼API users/recommendation に対応：おすすめユーザーAPI追加(サーバエラーになるが)
pick 5e9432b Add `users/recommendation`

▼チャンネル関連API追加
pick 9b7440a Add `channels/followed`
pick 7d12871 Add `channels/timeline`
pick bfbfad5 Add `channels/owned`
pick 0a2e5cf Add `channels/show`
pick 0ae1cab Add channelId to `notes/create`
pick 40a1575 use jsr305 annotations: NotesCreateRequest
pick 9416f1b Add `channels/my-favorites`
pick 3f5b876 use jsr305 annotations: Channel

▼リスト関連API追加
pick 3f76c35 Add `users/lists/push`
pick 238e8b2 Add `users/lists/pull`
pick eef312e Add `notes/replies`
pick 215c60a Add `ap/show`
pick 13424a0 Add `users/lists/create`, `users/lists/update`
pick a1171ab Add `users/lists/delete`
pick 39556d5 use jsr305 annotations: ListsResource, ListsResourceImpl
```

- [マージ済みのPR](マージ済みのPR)