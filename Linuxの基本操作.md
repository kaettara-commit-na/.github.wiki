# はじめに
このページでは、Linux系の基本的なコマンド操作について解説します。

> ## もくじ
> [１．ファイル・ディレクトリ操作](https://github.com/kaettara-commit-na/.github/wiki/Linuxの基本操作#１ファイルディレクトリ操作)<br>
> [２．ファイルの中身確認・編集](https://github.com/kaettara-commit-na/.github/wiki/Linuxの基本操作#２ファイルの中身確認編集)<br>
> [３．ユーザー・権限関連](https://github.com/kaettara-commit-na/.github/wiki/Linuxの基本操作#３ユーザー権限関連)<br>
> [４．プロセス管理](https://github.com/kaettara-commit-na/.github/wiki/Linuxの基本操作#４プロセス管理)<br>
> [５．パッケージ管理](https://github.com/kaettara-commit-na/.github/wiki/Linuxの基本操作#５パッケージ管理)<br>
> [６．ネットワーク](https://github.com/kaettara-commit-na/.github/wiki/Linuxの基本操作#６ネットワーク)

<br>

---

<br>

# １．ファイル・ディレクトリ操作
### `pwd`：現在の場所を確認
今いるディレクトリ（パス）をすべて表示します。
```bash
pwd
```

<br>

### `ls`：ファイル・ディレクトリの一覧を表示
今いるディレクトリ内にあるファイルやディレクトリの一覧を表示します。
```bash
ls
ls -l
ls -a
```
`-l`は詳細表示、`-a`は隠しファイルも表示します。

<br>

### `cd`：ディレクトリ移動
ディレクトリを移動します。相対パス、絶対パスどちらも入力可能です。
```bash
cd ..                         # 一つ上へ
cd ./username/downloads/      # 相対パス
cd /home/username/project     # 絶対パス
```

<br>

### `touch`：新規ファイル作成
新しい空のファイルを作成します。拡張子を自由に指定できます。
```bash
touch new_file.txt
touch new_site.html
touch new_data.json
```

<br>

### `mkdir`：新規ディレクトリ作成
新しいディレクトリを作成します。
```bash
mkdir new_dir
```
<br>

### `rm`：ファイル・ディレクトリ削除
ファイルやディレクトリを削除します。ゴミ箱ファイルに移動するのではなく、即刻消滅させるので、操作には注意が必要です。
```bash
rm file.txt        # ファイルを削除
rm -r dir_name     # ディレクトリを削除
```
`-r`はディレクトリを削除するオプションで、その中身も同時に消えます。

<br>

### `cp`：ファイル・ディレクトリのコピー
ファイルやディレクトリをコピーします。
```bash
cp コピー元ファイル コピー先        　　# ファイルをコピー
cp -r コピー元ディレクトリ コピー先     # ディレクトリをコピー
```

<br>

### `mv`：ファイル・ディレクトリの移動または名前変更
ファイルやディレクトリを移動したり、名前を変更したりします。
```bash
mv 移動するファイル 移動先                     # ファイルを移動
mv -r 移動するディレクトリ 移動先      　　　　 # ディレクトリを移動

mv 名前変更するファイル 変更後の名前         　 # ファイル名を変更
mv -r 名前変更するディレクトリ 変更後の名前     # ディレクトリ名を変更
```

<br>

---

<br>

# ２．ファイルの中身確認・編集
### `cat`：中身を全部表示
ファイルの中身全てを表示します。
```bash
cat file.txt
```

<br>

### `less`：中身をページ単位で表示
ファイルの中身を、ページ単位で表示し、スクロールできます。スクロールは、`q`キーで解除できます。
```bash
less file.txt
```

<br>

### `head`：中身の最初を表示
ファイルの中身を、最初の10行だけ表示します。
```bash
head file.txt           # 最初の10行を表示
head -n 20 file.txt     # 最初の20行を表示
```
`-n`で表示する行数を変更できます。

<br>

### `tail`：中身の最後を表示
ファイルの中身を、最後の10行だけ表示します。
```bash
tail file.txt           # 最後の10行を表示
tail -n 20 file.txt     # 最後の20行を表示
```
`-n`で表示する行数を変更できます。

<br>

### ファイルの編集
これは、インストールされているエディタによってコマンドが変わります。
```bash
nano file.txt
vim file.txt
```
`nano`や`vim`が使われることが多いです。

<br>

---

<br>

# ３．ユーザー・権限関連
### `sudo`：管理者としてコマンドを実行
ユーザーが、管理者権限としてコマンドを実行します。
```bash
sudo command
```

<br>

### `ls -l`：ファイル・ディレクトリの権限確認
前述の`ls`コマンドでも紹介した、`-l`詳細表示オプションを使うことで、ファイルやディレクトリのアクセス・編集権限を確認することができます。
```bash
ls -l
```
表示される権限表記については、[[linuxの権限確認・設定]]を確認してください。

<br>

### `chmod`：ファイル・ディレクトリの権限設定
ファイルやディレクトリに権限を設定します。
```bash
chmod 755 script.sh
```
権限設定で使う番号については、[[linuxの権限確認・設定]]を確認してください。

<br>

---

<br>

# ４．プロセス管理
### `ps aux`：動いているプロセスを一覧表示
今動いているプロセスの詳細を1回だけ覧表示します。
```bash
ps aux
```

<br>

### `top`：動いてるプロセスをリアルタイム表示
今動いているプロセスの詳細をリアルタイムで表示し続けます。`q`キーで終了します。
```bash
top
```

<br>

### `kill`：プロセスを終了
今動いているプロセスを終了する。
```bash
kill プロセスID
```

<br>

---

<br>

# ５．パッケージ管理
パッケージ管理は、ディストリビューションによってコマンドが違います。

## Debian/Ubuntu系：`apt` `apt-get`
### アップデート
```bash
sudo apt update      # 情報更新
sudo apt upgrade     # 本体更新
```

### インストール
```bash
sudo apt install パッケージ名
```

### アンインストール
```bash
sudo apt remove パッケージ名
```

<br>

## RedHat系：`yum` `dnf`
### アップデート
```bash
sudo dnf makecache     # 情報更新
sudo dnf upgrade       # 本体更新
```

### インストール
```bash
sudo dnf install パッケージ名
```

### アンインストール
```bash
sudo dnf remove パッケージ名
```

<br>

## Arch Linux系：`pacman`
### アップデート
```bash
sudo pacman -Sy      # 情報更新
sudo pacman -Syu     # 情報更新 + 本体更新
```

### インストール
```bash
sudo pacman -S パッケージ名
```

### アンインストール
```bash
sudo pacman -R パッケージ名
```

<br>

---

<br>

# ６．ネットワーク
### IP確認
```bash
ip addr
```

<br>

### ネットワーク接続確認
```bash
ping URL
ping google.com     # googleとの接続確認
```

<br>

---

<br>
# 脚注
最終更新日：2025/09/25<br>
更新者：ryuta-iguchi