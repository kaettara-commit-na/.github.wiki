# はじめに
このページでは、GitHubと自身のPCをSSH接続させる方法について解説します。GitHubアカウントなどは作ってあることを前提としています。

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
>```

<br>

