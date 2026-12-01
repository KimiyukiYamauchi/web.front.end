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
