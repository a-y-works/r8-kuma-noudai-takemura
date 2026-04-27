# 農大研修ノート — TiddlyWiki

環境配慮型農業 8ヶ月研修の記録を TiddlyWiki 形式でまとめたものです。

**公開URL**: https://a-y-works.github.io/r8-kuma-noudai-takemura

---

## このリポジトリの構成

```
index.html    ← TiddlyWiki 本体（全コンテンツ入り）
.nojekyll     ← GitHub Pages の Jekyll 処理を無効化
README.md     ← このファイル
```

---

## GitHub Pages へのデプロイ手順

### 1. GitHubでリポジトリを作成

1. https://github.com/new を開く
2. Repository name に `r8-kuma-noudai-takemura` と入力
3. Public を選択
4. **「Add a README file」はチェックしない**（ファイルが上書きされるため）
5. 「Create repository」をクリック

### 2. ファイルをpush

ターミナル（またはGit Bash）でこのフォルダに移動して実行：

```bash
cd path/to/github-pages-deploy

git init
git add .
git commit -m "初回デプロイ：農大研修TiddlyWiki"
git branch -M main
git remote add origin https://github.com/a-y-works/r8-kuma-noudai-takemura.git
git push -u origin main
```

### 3. GitHub Pages を有効化

1. リポジトリの「Settings」タブを開く
2. 左メニューの「Pages」をクリック
3. Source → **「Deploy from a branch」** を選択
4. Branch → **`main`** / `/ (root)` を選択
5. 「Save」をクリック

数分後、以下のURLでアクセスできます：

👉 https://a-y-works.github.io/r8-kuma-noudai-takemura

---

## コンテンツを更新したい場合

新しいマークダウンファイルを追加したら、Claudeに  
「github-pages-deploy フォルダを更新して」と依頼してください。再ビルドします。
