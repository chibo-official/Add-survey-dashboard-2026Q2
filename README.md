# 千房ホールディングス｜社内報 KPI測定ダッシュボード 2026 Q2

Google Forms アンケート結果（n=120）を可視化したスタティック HTML ダッシュボードです。

## 🔗 デモ（GitHub Pages）

```
https://<your-username>.github.io/<repo-name>/
```

## 📊 ダッシュボードの内容

| タブ | 内容 |
|------|------|
| 📊 サマリー | 主要KPI一覧・強み/課題ハイライト |
| 👥 回答者プロフィール | 雇用形態・性別・年代・言語 |
| 📰 閲覧行動 | Q1読み方・Q2読む理由 |
| 🎯 主要KPI | Q4〜Q14 スコア分布 |
| 💬 エンゲージメント | Q3会話・Q6理解・Q7尊敬・Q13紹介 |
| 📝 コンテンツ需要 | Q16読みたい記事・Q9理念浸透 |
| 🗣 フリーコメント | Q15印象記事・Q17改善提案 |
| 💡 課題と提言 | 強み分析・課題・次回Q3アクション |

## 🚀 使い方

### GitHub Pages で公開

1. このリポジトリをフォーク or クローン
2. `Settings → Pages → Source: Deploy from a branch → main / root`
3. 数分後に `https://<username>.github.io/<repo>/` で公開

### ローカルで開く

```bash
git clone https://github.com/<username>/<repo>.git
cd <repo>
open index.html   # macOS
# または
python3 -m http.server 8000   # ブラウザで localhost:8000 を開く
```

## 📁 ファイル構成

```
.
├── index.html       # メインダッシュボード（単一ファイル・依存なし）
└── README.md
```

> **注意**: `index.html` は外部CDN（Google Fonts・Chart.js）を使用しています。  
> オフライン利用の場合は以下のライブラリをローカルに配置してください：
> - [Chart.js v4.4.1](https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.1/chart.umd.min.js)
> - [Noto Sans JP](https://fonts.google.com/noto/specimen/Noto+Sans+JP)

## 📝 データ更新方法

`index.html` 内の `/* DATA */` セクション（`<script>` タグ内）の数値を  
Google Forms の最新エクスポート結果に合わせて更新してください。

### 主な更新箇所

```javascript
// radarOverview の data を更新
data: [3.85, 3.75, 4.01, 3.99, 3.47, 3.80, 2.73],

// kpiDistChart の data を更新（各スコアの人数分布）
// ageChart, employChart なども同様
```

## 🎨 カラースキーム

| 用途 | カラー |
|------|--------|
| ブランドカラー（エンジ） | `#8B0000` |
| 高評価 | `#1B6B35` |
| 課題・注意 | `#E67E22` / `#C0392B` |
| 背景 | `#F7F5F3` |

## 📄 ライセンス

社内利用に限ります。千房ホールディングス株式会社 営業推進本部。
