# git

## .gitconfig

```
[credential] 
    helper = store 
[user] 
    name = saka1029 
    email = saka1029@gmail.com 
[core] 
    quotepath = false
[init]
    defaultBranch = main
[pull]
	rebase = false
```

## mine, epub, miz, sozoku クローン
```
git clone git://minipc.local/mine.git
git clone git://minipc.local/epub.git
git clone git://minipc.local/miz.git
git clone git://minipc.local/sozoku.git
```

sshの場合

```
git clone saka1029@minipc.local:/srv/dev-disk-by-uuid-B45EDCD75EDC9388/git/mine.git
```
末尾を変えてepub, miz, sozoku

## 現在のリモートURL確認

```
git remote -v
```

## 新しいリモートURLに変更する(リポジトリ変更)

```
git remote set-url origin {new url}
```

## URLを指定してpush

<ローカルブランチ名>は通常`main`

```
git push <リモートURL> <ローカルブランチ名>
```

## minipc ドライブパス

* D=/srv/dev-disk-by-uuid-B45EDCD75EDC9388/
* WDSSD4T=/srv/dev-disk-by-uuid-8C04A56804A5564C/
* WDBLUE=/srv/dev-disk-by-uuid-A676F8A876F87A7F/
* BUR2T=/srv/dev-disk-by-uuid-0A72FB3772FB25DB/
* SDCARD=/srv/dev-disk-by-uuid-DAE47F04E47EE265/
* BACKUP_MINIPC_D=/srv/dev-disk-by-uuid-5E10649B10647C41/BACKUP-MINIPC-D/

## ソースコードの行数を数える

```
find src -name '*.java' | xargs wc -l
```

## MINIPCの$D/gitの下にbare repository 新規作成

### サーバー側
```
cd $D/git
git init --bare --shared {NAME}.git
cd {NAME}.git
git config --global --add safe.directory .
git config daemon.receivepack true            # pushで更新可とする
```

最後の`git config daemon.receivepack true`がエラーとなる(`fatal: not in a git directory`)場合
以下を実行する？

```
git config --global user.name saka1029
git config --global user.email "saka1029@gmail.com"
```

### クライアント側
```
cd git
git clone git://minipc.local/{NAME}.git 
```

## iplay60のgitリポジトリにアクセス

### iplay60上に空のリポジトリを作成する

```
cd ~/repository
git init --bare
```

## クライアントからiplay60にホスト名アクセスできるようにする

クライアントの`.ssh/config`に以下を追加する。

```
Host iplay60
    HostName 192.168.188.192
    Port 8022
Host iplay70
    HostName 192.168.188.115
    Port 8022
```

`ssh iplay60`で接続できるようになる。

### sshでログインする

```
ssh iply60
```

### クローンを作成する

```
git clone ssh://iplay60:8022/~/repository/test
```

パスワード入力を省略したい場合はsshの公開鍵をiplay60の~/.ssh/authorized_keyに貼り付ける。

## リポジトリをミラーする。

ミラー先の空のリポジトリを作成する。
ここではミラー先を`mirror`とする。

ミラー元のベアクローンを作成する。
(作成する先は一時ディレクトリ`temp`にする)
```
mkdir temp
cd temp
git clone --bare https://github.com/saka1029/origin.git
```

新しいリポジトリをミラープッシュする。
```
cd origin.git
git push --mirror https://github.com/saka1029/mirror.git
```

一時ディレクトリ以下を削除する。
```
cd ../..
rm -rf temp
```

