# Wordpress開発wiki

## ファイル構成

```
theme/
├── 404.php
├── comments.php
├── editor-style.css
├── footer.php
├── functions.php
├── header.php
├── images
│   ├── header-image.jpg
│   ├── noimage-side.jpg
│   ├── noimage.jpg
│   ├── sample
│   │   ├── sample_custom-menu.png
│   │   ├── sample_customize.png
│   │   ├── sample_eye-catching.png
│   │   ├── sample_header.png
│   │   ├── sample_malachite.jpg
│   │   ├── sample_page.jpg
│   │   ├── sample_thumnails.png
│   │   └── sample_widgets.png
│   ├── search.png
│   ├── search@2x.png
│   ├── select_button.png
│   └── select_button@2x.png
├── index.php
├── js
│   └── jquery.fitvids.js
├── malachite
├── page.php
├── reset.css
├── screenshot.png
├── search.php
├── sidebar.php
├── single.php
└── style.css
```

## ページテンプレート

| ファイル | 説明 |
|---|---|
| 404.php | 404ページ |
| comments.php | コメントページ |
| category.php | カテゴリアーカイブページ |
| index.php | インデックスページ |
| page.php | 固定ページ |
| search.php | 検索結果ページ |
| single.php | 記事詳細ページ |

## パーツモジュール

| ファイル | 説明 |
|---|---|
| header.php | `<head>` 、 `<header>` 共通箇所 |
| footer.php | `<footer>` タグ以下 |
| sidebar.php | サイドバー |

## その他

| ファイル | 説明 |
|---|---|
| functions.php | 関数定義や管理画面のカスタマイズ |

## 未使用ファイル

| ファイル | 説明 |
|---|---|
| editor-style.css | ビジュアルエディタ用スタイル |

## スタイル

| ファイル | 説明 |
|---|---|
| reset.css | resetスタイル |
| style.css | テーマ定義用、ビジュアルエディタ用スタイル |

## 画像

| ファイル | 説明 |
|---|---|
| images/ | 画像ファイル群 |

## JavaScript

| ファイル | 説明 |
|---|---|
| jquery.fitvids.js | video embedsレスポンシブ対応 |