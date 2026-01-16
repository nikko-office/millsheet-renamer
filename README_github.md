# ミルシートPDF自動リネームツール

Claude APIを使用して、ミルシート（鋼材検査証明書）PDFを自動でリネームするWebアプリケーションです。

## 🌐 オンライン版

**すぐに使える！** → [https://あなたのユーザー名.github.io/millsheet-renamer/](https://あなたのユーザー名.github.io/millsheet-renamer/)

## 🚀 使い方

1. 上記URLにアクセス
2. Claude API Keyを入力（[console.anthropic.com](https://console.anthropic.com/)から取得）
3. PDFファイルをドラッグ&ドロップ
4. 自動で情報が抽出されます
5. ダウンロードボタンでリネーム済みファイルを保存

## 📋 生成されるファイル名

```
発行日_規格_寸法_鋼番_工事名_メーカー名.pdf
```

例：`251125_SS400_19.00x1540xCOIL_AE4652_ほぼゼロ_東京製鉄.pdf`

## 🔑 Claude API Keyについて

- https://console.anthropic.com/ から取得
- 初回のみ入力が必要（ブラウザに保存されます）
- APIキーはブラウザ内でのみ使用され、外部に送信されません

## 💰 料金

- Claude Sonnet 4使用
- ミルシート1枚あたり約0.5〜2円（従量課金）

## 🔒 セキュリティ

- 完全クライアントサイドで動作
- PDFはClaude APIにのみ送信
- 第三者サーバーには一切送信されません

## 📦 ローカルで使用する場合

1. このリポジトリをクローンまたはダウンロード
2. ローカルサーバーを起動（例：`python -m http.server 8000`）
3. ブラウザで `http://localhost:8000/index.html` を開く

**注意**: `file://` プロトコルでは動作しません。必ず `http://` または `https://` 経由でアクセスしてください。

## 🛠️ GitHub Pagesで公開する方法

1. このリポジトリをフォーク
2. リポジトリの Settings → Pages に移動
3. Source を「Deploy from a branch」に設定
4. Branch を「main」、フォルダを「/ (root)」に設定
5. Save をクリック
6. 数分後、`https://ユーザー名.github.io/リポジトリ名/` でアクセス可能

## 📝 ライセンス

MIT License

## 🙏 謝辞

- [Claude API](https://www.anthropic.com/) - 高精度なOCR・情報抽出
- PDFの処理とリネーム機能

---

Made with ❤️ using Claude API
