# open-dictionary

ビルド不要・静的ファイルのみで動作する、ブラウザ向けの英和辞書 Web アプリ（PWA 対応）です。約 53,000 語の辞書データと 1,700 件以上の例文を同梱しており、ローカルサーバーや静的ホスティング上に配置するだけで利用できます。

## 主な機能

- **見出語検索・全文検索**
  - **見出語検索**: 前方一致 → 部分一致 → 変化形（複数形・過去形・過去分詞）の優先順で最大 160 件を表示します。
  - **全文検索**: 見出語・日本語訳・変化形を対象に、スペース区切りの複数キーワード（AND 検索）で検索し、一致度と頻度ランクで並べ替えます。
  - 検索語句のハイライト表示および、一致なし時の候補サジェストに対応しています。
- **ブックマーク・閲覧履歴**
  - 単語ごとのスター登録（ブックマーク）と、直近 100 件までの閲覧履歴を自動保存します。
  - 一覧上部のチップ（`すべて` / `ブックマーク` / `履歴`）で絞り込みが可能です。
- **例文表示・ユーザー例文登録**
  - 同梱の `sentence.txt` から見出し語に一致する例文を自動抽出し、見出し語を強調表示します（最大 8 件）。
  - ヘッダーの「例文登録」から、選択中の単語に対して独自の英語例文・日本語訳を追加できます。
- **音声読み上げ (TTS)**
  - 見出し語および例文の読み上げに対応しています。
  - [`kokoro-js`](https://www.npmjs.com/package/kokoro-js)（`onnx-community/Kokoro-82M-ONNX` / WebGPU、非対応環境では WASM へ自動切替）を利用し、読み込みや再生に失敗した場合はブラウザ標準の Web Speech API（`speechSynthesis`）へ自動フォールバックします。
- **キーボード操作 & レスポンシブ UI**
  - PC の 2 ペイン表示とモバイル端末の縦分割表示の両方に対応しています。

## キーボードショートカット

| キー | 動作 |
| :--- | :--- |
| `/` | 検索ボックスにフォーカス |
| `↑` / `↓` | 検索結果リストの選択を上下に移動 |
| `Enter` | 選択中の単語を確定（履歴に記録） |
| `Esc` | 検索ワードをクリア / 例文登録モーダルを閉じる |

## クイックスタート

`index.html` は `fetch()` で `maindata.json` と `sentence.txt` を読み込むため、`file://` で直接開くのではなくローカルの HTTP サーバー経由でアクセスしてください。

```bash
git clone https://github.com/choko510/open-dictionary.git
cd open-dictionary
python3 -m http.server 8000
```

起動後、ブラウザで `http://localhost:8000` を開きます。

Node.js 環境がある場合は、以下でも起動できます。

```bash
npx serve .
```

## ファイル構成

```text
open-dictionary/
├── index.html          # アプリ本体（HTML / CSS / JavaScript）
├── maindata.json       # 英和辞書データ（53,060 語）
├── sentence.txt        # 例文データ（1,717 件、日本語訳|英語例文 形式）
├── manifest.json       # PWA マニフェスト
├── sw.js               # Service Worker
├── icons/
│   ├── icon-192x192.png
│   └── icon-512x512.png
├── CONTRIBUTING.md     # コントリビューションガイド
└── README.md
```

## データ形式

### `maindata.json`

見出し語をキーとした JSON オブジェクトです。

```json
{
  "example": {
    "ja": ["例", "見本"],
    "rank": 123,
    "pos": "名",
    "singular": "examples",
    "past_tense": "",
    "past_participle": ""
  }
}
```

| フィールド | 必須 | 説明 |
| :--- | :---: | :--- |
| `ja` | 必須 | 日本語訳の配列 |
| `rank` | 任意 | 頻度ランク（昇順ソートおよび全文検索スコアに使用） |
| `pos` | 任意 | 品詞ラベル（例: `名`, `動`, `形`, `副`, `限` など） |
| `singular` | 任意 | 関連形（複数形などの語形変化） |
| `past_tense` | 任意 | 過去形 |
| `past_participle` | 任意 | 過去分詞 |

### `sentence.txt`

1 行につき 1 例文をパイプ（`|`）区切りで記述します。

```text
この本は私の人生を変えた。|This book changed my life.
```

## ブラウザ保存データ (`localStorage`)

ユーザーデータはお使いのブラウザの `localStorage` にのみ保存され、外部サーバーには送信されません。

| キー | 内容 |
| :--- | :--- |
| `dict_bookmarks` | ブックマーク登録した単語キーの配列 |
| `dict_recent_history` | 閲覧履歴の単語キー配列（最大 100 件） |
| `dict_user_examples` | ユーザーが登録した例文（`word`, `en`, `ja`）の配列 |

## 外部リソース（CDN）

以下のリソースは実行時に外部 CDN から読み込まれます。

- **Font Awesome 6.4.0**（アイコン表示、cdnjs）
- **kokoro-js**（初回音声読み上げ時に jsDelivr 経由でロードし、`onnx-community/Kokoro-82M-ONNX` モデルを取得）

オフライン環境や CDN にアクセスできない場合でも、辞書検索およびブラウザ標準の Web Speech API による読み上げは利用できます。

## コントリビューション

バグ報告・機能提案・辞書データや例文の改善は歓迎します。手順や確認事項については [CONTRIBUTING.md](./CONTRIBUTING.md) を参照してください。

## ライセンス

現在このリポジトリにはライセンスファイルが設定されていません。コードおよび同梱データ（`maindata.json`、`sentence.txt`）の取り扱いについては、リポジトリ管理者にお問い合わせください。