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
▼API users/recommendation に対応：おすすめユーザーAPI追加(サーバエラーになるが) https://github.com/uakihir0/misskey4j/pull/16
pick 5e9432b Add `users/recommendation`

▼リスト関連API追加 https://github.com/uakihir0/misskey4j/pull/18
pick 3f76c35 Add `users/lists/push`
pick 238e8b2 Add `users/lists/pull`
pick f0d15f6 Add `users/lists/create`, `users/lists/update`
pick 6258633 Add `users/lists/delete`
pick e8ef616 use jsr305 annotations: ListsResource, ListsResourceImpl

---- ここまでPR済み(6/17) ----

▼API `notes/replies` に対応 https://github.com/uakihir0/misskey4j/pull/19
pick 16010ae Add `notes/replies`

▼API `ap/show` に対応 https://github.com/uakihir0/misskey4j/pull/20
pick aabc250 Add `ap/show`

▼API `users/search-by-username-and-host` に対応 https://github.com/uakihir0/misskey4j/pull/21
pick 07d6ef6 Add `users/search-by-username-and-host`

▼`Note` にチャンネル関連プロパティを追加 https://github.com/uakihir0/misskey4j/pull/22
pick 1e9f6bf Add `Note.channelId` and `Note.channel`

---- ここまでPR済み(6/24) ----

```

- [マージ済みのPR](マージ済みのPR)