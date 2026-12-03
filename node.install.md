## node、npm インストール

### 旧パッケージを念のため除去（標準 apt 由来の場合）

```
sudo apt purge -y nodejs npm
sudo apt update
```

### NodeSource の LTS（例：26.x）を追加してインストール

最新の LTS バージョンは https://nodejs.org で確認できます。

```
curl -fsSL https://deb.nodesource.com/setup_26.x | sudo -E bash -
sudo apt install -y nodejs
```

各コマンドの意味は [node.install.explain.md](node.install.explain.md) で解説しています。

```
node -v
npm -v
```

### `node -v` が古いバージョンのままの場合

インストールは正常に終わったのに `node -v` で古いバージョンが表示される場合は、nvm・proto・Volta などのバージョン管理ツールで入れた別の Node.js が先に使われている可能性があります。

次のコマンドで、どの `node` が使われているかを確認します（一番上に表示されたものが実際に使われます）。

```
which -a node
```

`/usr/bin/node` より上に `~/.nvm/...` や `~/.proto/...` などが表示された場合は、そのツール側の Node.js が使われています。apt で入れた Node.js のバージョンは、次のコマンドで確認できます。

```
/usr/bin/node -v
```

対処方法は次のどちらかです。

- バージョン管理ツールを使い続ける場合：そのツールで新しいバージョンをインストールして切り替える（例：`nvm install 26`、`proto install node 26 --pin global`、`volta install node@26`）
- apt で入れた Node.js を使う場合：`~/.bashrc` などにあるバージョン管理ツールの設定をコメントアウトし、ターミナルを開き直す

#### Volta で Node.js をアップグレードする場合

Volta では、`volta install` を実行すると、そのバージョンがインストールされ、同時に普段使うバージョン（デフォルト）として設定されます。

```
volta install node@26   # メジャーバージョン 26 の最新版にする
volta install node      # その時点の最新の LTS 版にする
```

古いバージョンはアンインストールされずに残りますが、デフォルトが切り替わるので問題ありません。切り替わったかどうかは、次のコマンドで確認します。

```
volta list node
node -v
```

なお、プロジェクトの `package.json` に `"volta": { "node": "..." }` の設定（`volta pin` で書き込まれるもの）がある場合、そのフォルダの中では `package.json` に書かれたバージョンが優先されます。プロジェクトで使うバージョンも上げたいときは、そのフォルダで次のコマンドを実行します。

```
volta pin node@26
```

### 設定をコメントアウトしても古い `node` が使われる場合

`~/.bashrc` の設定をコメントアウトしても `~/.volta/...` などが残る場合は、次の2点を確認します。

**1. `~/.bashrc` 以外のファイルにも設定が書かれていないか**

バージョン管理ツールのインストーラは、`~/.profile` や `~/.bash_profile` などにも PATH の設定を書き込むことがあります。次のコマンドで探します（Volta の例。nvm や proto の場合は `volta` の部分を置き換えます）。

```
grep -n -i volta ~/.bashrc ~/.profile ~/.bash_profile ~/.bash_login ~/.zshrc ~/.zprofile 2>/dev/null
```

次のような行が見つかったら、それもコメントアウトします。

```
export VOLTA_HOME="$HOME/.volta"
export PATH="$VOLTA_HOME/bin:$PATH"
```

`~/.profile` や `~/.bash_profile` はログインしたときに読み込まれるので、直したあとは一度ログアウトしてログインし直します。

**2. 古い PATH を引き継いだままになっていないか**

- すでに開いているターミナルの PATH は変わりません。新しいターミナルを開きます（`source ~/.bashrc` では、すでに追加された PATH は消えません）。
- VSCode の中のターミナルは、VSCode を起動したときの PATH を引き継ぎます。VSCode のウィンドウをすべて閉じて、起動し直します。

最後に次のコマンドで確認し、`.volta` などが出てこなくなり、`which -a node` の一番上が `/usr/bin/node` になっていれば完了です。

```
echo $PATH | tr ':' '\n'
which -a node
```
