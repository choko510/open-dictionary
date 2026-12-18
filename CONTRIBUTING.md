# コントリビューションガイド

`open-dictionary` へのコントリビューションありがとうございます！バグ報告、機能提案、UI/UX の改善、辞書データや例文の拡充など、あらゆる貢献を歓迎します。

## 開発環境のセットアップ

このプロジェクトはビルドステップを持たない静的 Web アプリです。リポジトリをクローンし、任意のローカル HTTP サーバーで配信するだけで動作確認ができます。

```bash
git clone https://github.com/choko510/open-dictionary.git
cd open-dictionary
python3 -m http.server 8000
```

ブラウザで `http://localhost:8000` にアクセスして動作を確認してください。

## 変更の種類ごとのポイント

### UI / ロジックの変更 (`index.html`, `manifest.json`, `sw.js`)
- 外部ビルドツールやバンドラに依存せず、ブラウザでそのまま動作する構成を維持してください。
- デスクトップ幅とモバイル幅（768px 以下）の両方でレイアウト崩れがないか確認してください。
- ブラウザの開発者ツール（Console）にエラーが出ていないか確認してください。

### 辞書データの編集 (`maindata.json`)
- JSON として正しくパースできることを必ず確認してください。
- 各エントリは最低限 `ja`（日本語訳の文字列配列）を持つ形式にしてください。

### 例文データの追加・修正 (`sentence.txt`)
- 1 行につき 1 件、`日本語訳|英語例文` のパイプ区切り形式で記述してください。
- 空行やパイプ区切りの欠落がないようにしてください。

## Pull Request の手順

1. `main` ブランチから作業用ブランチを作成します。
   ```bash
   git checkout -b feat/your-feature-name
   ```
2. 変更を加え、ローカルサーバー上で動作を確認します。
3. データや構文の検証を実行します。
   ```bash
   python3 -c "import json; json.load(open('maindata.json', encoding='utf-8')); json.load(open('manifest.json', encoding='utf-8'))"
   node --check sw.js
   ```
4. 変更内容をわかりやすくまとめたコミットを作成し、Pull Request を作成してください。
