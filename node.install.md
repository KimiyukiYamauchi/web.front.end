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

- バージョン管理ツールを使い続ける場合：そのツールで新しいバージョンをインストールして切り替える（例：`nvm install 26`、`proto install node 26 --pin global`）
- apt で入れた Node.js を使う場合：`~/.bashrc` などにあるバージョン管理ツールの設定をコメントアウトし、ターミナルを開き直す
