# はじめに
このページでは、GitHubと自身のPCをSSH接続させる方法について解説します。GitHubアカウントなどは作ってあることを前提としています。

<br>

SSH接続の流れを最初に解説しておきます。<br>
> １．SSHキーを自身のPCで生成する。<br>
> ２．SSHの公開鍵をコピーする。<br>
> ３．GitHubなどSSH接続先に、公開鍵を登録する。<br>
> ４．接続確認をする。<br>

<br>

---

<br>

# １．SSHキーを生成する
ターミナルを開き、以下のコマンドを実行します。
```bash
ssh-keygen -t ed25519
```
これだけで、sshキーを生成することができます。
> [!IMPORTANT]
> `ed25519`の部分で、暗号アルゴリズムを指定しています。<br>
> `rsa`を使うことも可能で、一部サイトなどでは`rsa`が紹介されていますが、現在では`ed25519`が推奨されています。<br>
> 特別に古いシステムなどでは、`rsa`が必要でない場合もあります。

<br>

> [!NOTE]
> GitHubやGitLabなど、複数SSH接続する場合、セキュリティ上の理由から、SSHキーは分けて接続するのが一般的です。<br>
> その場合、以下のようにコマンドを書くことで、SSHキーを分けることができます。
> ```bash
> ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519_github
> ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519_gitlab
> ```
> `~/.ssh/id_ed25519_github`の部分でSSHキーのファイル名を自由に決められます。
> 
> 鍵を分けた場合、`~/.ssh/config`を以下のように編集してください。
> ```bash
> Host github.com
>     HostName github.com
>     User git
>     IdentityFile ~/.ssh/id_ed25519_github
>
> Host gitlab.com
>     HostName gitlab.com
>     User git
>     IdentityFile ~/.ssh/id_ed25519_gitlab
> ```
> `IdentityFile ~/.ssh/id_ed25519_github`の部分は、先ほど生成したSSHキーファイルのパスを指定してください。

<br>

---

<br>

# ２．SSHキーをコピーする
次に、SSH接続先に公開鍵を渡す必要があるため、公開鍵をコピーします。<br>
以下のコマンドで公開鍵を表示することができます。表示されたものを全てコピーして、次へ進みます。
```bash
cat ~/.ssh/id_ed25519.pub
```
`~/.ssh/id_ed25519.pub`の部分は、生成した鍵のパスを指定してください。

> [!CAUTION]
> SSHキーを生成すると、秘密鍵と公開鍵の2つが生成されます。<br>
> そして、サービスに登録するためコピーするのは、**公開鍵**の方です。これは`.pub`のついている物が公開鍵です。<br>
> 秘密鍵は、絶対に誰にも見せず、細心の注意を払い厳重に保管してください。<br>
> ※基本的には生成された場所から移動させず、中身を開かないようにすれば大丈夫です。
> 
> Linuxなどの場合、権限設定から`~/.ssh`に対して`chmod 700`をかけておくべきです。<br>
> 権限コマンドの詳細は、[[Linuxの権限確認・設定]]から確認できます。

<br>

---

<br>

# ３．公開鍵をサービス（GitHub）に登録する
先ほどコピーした公開鍵を、各種サービスで公開鍵登録すればSSH接続が可能になります。ここではGitHubを例にして解説していきます。

> <img alt="image" src="https://github.com/user-attachments/assets/de7de596-8be1-490c-859a-ed64bd147cc4" />　

<br>

GitHubにアクセスし、右上の自身のアイコンをクリックし、その中の「Settings」を押し、次に「SSH and GPG keys」をクリックします。

> <img width="293" height="490" alt="image" src="https://github.com/user-attachments/assets/e32da232-8fc4-49b0-91f0-9b686623e5ff" />

「New SSH Key」を押します。

> <img width="938" height="104" alt="image" src="https://github.com/user-attachments/assets/e3793da7-9130-4529-a659-4bfd5df2f836" />

次の項目を入力します。
- Title: 自由に入力できます。PC名や用途を書く事が一般的です。例「Windows11-PC」「会社用PC」
- Key type: 「Authentication Key」
- Key: 先ほどコピーした公開鍵を全て張り付ける。

入力し終わったら、「Add SSH key」をクリックします。

> <img width="900" alt="image" src="https://github.com/user-attachments/assets/adbaf536-6385-4a10-a919-ac9338b9d86f" />

自身のパソコンのターミナルに戻り、以下のコマンドを実行します。
```
ssh -T git@github.com
```
「Hi ○○! You've successfully authenticated...」と表示されれば、接続が完了しています。

> [!IMPORTANT]
> GitHubに初めて登録した場合、次のような確認が表示されます。
> ```
> The authenticity of host 'github.com (20.27.177.113)' can't be established.
> ED25519 key fingerprint is SHA256:+XXXXXXXXXXxxxxxx/XXXXXXXXXXxxxxxxxxx.
> This key is not known by any other names.
> Are you sure you want to continue connecting (yes/no/[fingerprint])?
> ```
> これは、「github.comを信頼してアクセスしますか？」といった確認です。初回のみ表示されるので、「yes」と入力しましょう。