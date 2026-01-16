# GitHub Pagesで公開する手順

## 📋 必要なファイル

- `index.html` - メインアプリケーション
- `README.md` - 説明書

## 🚀 公開手順

### 1. GitHubアカウントを作成

https://github.com/ でアカウントを作成（既にある場合はスキップ）

### 2. 新しいリポジトリを作成

1. GitHubにログイン
2. 右上の「+」→「New repository」をクリック
3. リポジトリ名を入力（例：`millsheet-renamer`）
4. 「Public」を選択
5. 「Create repository」をクリック

### 3. ファイルをアップロード

#### 方法A: ブラウザから直接アップロード（簡単）

1. 作成したリポジトリのページで「Add file」→「Upload files」をクリック
2. `index.html` をドラッグ&ドロップ
3. 「Commit changes」をクリック
4. 再度「Add file」→「Upload files」で `README.md` もアップロード

#### 方法B: Git コマンドを使用

```bash
# リポジトリをクローン
git clone https://github.com/あなたのユーザー名/millsheet-renamer.git
cd millsheet-renamer

# ファイルをコピー
# index.html と README.md をこのフォルダにコピー

# コミット＆プッシュ
git add .
git commit -m "Initial commit"
git push origin main
```

### 4. GitHub Pagesを有効化

1. リポジトリのページで「Settings」タブをクリック
2. 左サイドバーから「Pages」をクリック
3. 「Source」セクションで：
   - Branch: `main` を選択
   - Folder: `/ (root)` を選択
4. 「Save」をクリック

### 5. 公開完了！

数分後、以下のURLでアクセスできます：

```
https://あなたのユーザー名.github.io/millsheet-renamer/
```

緑色のチェックマークが表示されたら、デプロイ完了です。

## 🎉 完成

これで世界中どこからでもアクセスできるようになりました！

### 確認事項

✅ `file://` プロトコルではなく `https://` でアクセス
✅ Claude APIへの通信が可能
✅ ブラウザでそのまま動作

### URLの共有

このURLを同僚やチームメンバーに共有すれば、誰でも使えます！

**注意**: API Keyは各自で取得・入力する必要があります。

## 💡 Tips

### カスタムドメインを使う

1. 独自ドメインを取得（例：お名前.comなど）
2. GitHub Pagesの設定で「Custom domain」に入力
3. DNSレコードを設定

### プライベートにする

- リポジトリをPrivateにすることも可能
- ただし、GitHub Pagesは有料プラン（GitHub Pro）が必要

### 更新方法

ファイルを更新したい場合：
1. GitHubのリポジトリページで該当ファイルをクリック
2. 鉛筆アイコン（Edit）をクリック
3. 編集して「Commit changes」

自動的に再デプロイされます！

---

## ❓ トラブルシューティング

### Q: 404 Not Found が表示される
A: 数分待ってから再度アクセスしてください（初回デプロイは5-10分かかることがあります）

### Q: ページは表示されるが機能しない
A: ブラウザのコンソール（F12キー）でエラーを確認してください

### Q: API Keyエラーが出る
A: console.anthropic.com で有効なAPI Keyを取得してください

---

これで完璧です！🎊
