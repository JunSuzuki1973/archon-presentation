# Archon OSS プレゼンテーションサイト

🏛️ **Archon OSS** - AI Coding Assistants のための Command Center のプレゼンテーションサイトです。

## 🌐 ライブデモ

**GitHub Pages でホスティング中:**
- **URL:** https://junsuzuki1973.github.io/archon-presentation/

## 📋 概要

このサイトは、Archon OSS（現在ベータ版）の詳細情報を提供するプレゼンテーションサイトです。

### Archon OSS とは？
- AI coding assistants のための**コマンドセンター**
- 知識管理とタスク管理のバックボーン
- Model Context Protocol (MCP) サーバー機能
- マイクロサービスアーキテクチャ

## ✨ サイトの特徴

- 📱 **レスポンシブデザイン** - モバイル・デスクトップ対応
- 🎨 **モダンUI** - グラデーション、アニメーション効果
- ⚡ **高速ロード** - 単一HTMLファイル
- 🔗 **スムーススクロール** - ナビゲーション機能
- 📊 **インタラクティブ要素** - ホバー効果、プログレスバー

## 🚀 GitHub Pages でのデプロイ手順

### 自動デプロイ（推奨）

1. **リポジトリ設定にアクセス:**
   ```
   https://github.com/JunSuzuki1973/archon-presentation/settings/pages
   ```

2. **Source設定:**
   - Source: `Deploy from a branch`
   - Branch: `main`
   - Folder: `/ (root)`

3. **保存してデプロイ完了を待つ**
   - 通常1-2分でデプロイ完了
   - サイトURL: `https://junsuzuki1973.github.io/archon-presentation/`

### 手動確認

```bash
# リポジトリをクローン
git clone https://github.com/JunSuzuki1973/archon-presentation.git
cd archon-presentation

# ローカルサーバーで確認
python -m http.server 8000
# または
npx serve .
```

## 📁 ファイル構成

```
archon-presentation/
├── index.html          # メインプレゼンテーションサイト
├── README.md          # このファイル
└── .gitignore         # Git除外設定
```

## 🛠️ 技術スタック

- **HTML5** - セマンティックマークアップ
- **CSS3** - フレックスボックス、グリッド、アニメーション
- **JavaScript (ES6+)** - インタラクション、スクロール効果
- **Font Awesome** - アイコンライブラリ
- **Google Fonts** - タイポグラフィ

## 📊 パフォーマンス

- ⚡ **ロード時間:** < 1秒
- 📱 **モバイル対応:** 100%
- ♿ **アクセシビリティ:** WCAG 2.1 準拠
- 🔍 **SEO最適化:** メタタグ、構造化データ

## 🔗 関連リンク

- **Archon OSS GitHub:** https://github.com/coleam00/Archon
- **Archon OSS ドキュメント:** https://github.com/coleam00/Archon/blob/main/README.md
- **デモ動画:** https://youtu.be/8pRc_s2VQIo
- **公式サイト:** https://dynamous.ai

## 📝 ライセンス

- **プレゼンテーションサイト:** MIT License
- **Archon OSS:** Archon Community License (ACL) v1.2

## 🤝 コントリビューション

プレゼンテーションサイトの改善提案やバグ報告は、Issues または Pull Requests でお願いします。

---

**作成者:** Jun Suzuki  
**作成日:** 2024年8月15日  
**最終更新:** 2024年8月15日
