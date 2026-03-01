# 🇩🇰 デンマーク自治体再編検索 / Danmarks kommunalreform 2007

デンマークが2007年1月1日に実施した自治体再編（Kommunalreformen）の合併前後の自治体を検索できるWebアプリです。

**🔗 デモ:** [GitHub Pages で公開後のURL]

## 機能

| タブ | 説明 |
|------|------|
| ① 合併前 → 合併後 | 旧自治体（2007年以前）を選ぶと、どの新自治体になったかを表示 |
| ② 合併後 → 合併前 | 新自治体（2007年以降）を選ぶと、どの旧自治体から構成されたかを表示 |

## 背景

2007年のデンマーク構造改革（Strukturreformen）により：

- 旧自治体（kommuner）：271 → **98**に削減
- 旧県（amter）：13 → **5つの広域行政区（regioner）**に再編
- 5つの広域行政区：Region Hovedstaden / Region Sjælland / Region Syddanmark / Region Midtjylland / Region Nordjylland

## ファイル構成

```
├── index.html   # Webアプリ本体（CSVを読み込んで動作）
├── data.csv     # 合併前後の自治体マッピングデータ
└── README.md    # このファイル
```

## データ形式（data.csv）

```csv
old_name,new_name,region
Albertslund,Albertslund,Region Hovedstaden
Birkerød,Rudersdal,Region Hovedstaden
...
```

| カラム | 説明 |
|--------|------|
| `old_name` | 旧自治体名（2007年以前） |
| `new_name` | 新自治体名（2007年以降） |
| `region` | 広域行政区（5 regioner） |

## GitHub Pages での公開方法

1. このリポジトリを GitHub にプッシュ
2. **Settings → Pages → Source** を `main` ブランチの `/ (root)` に設定
3. 数分後に `https://<username>.github.io/<repo-name>/` で公開される

## ローカルでの実行

HTMLファイルをブラウザで直接開いても動作しません（CSVのfetchがブロックされるため）。
簡易サーバーを使って起動してください：

```bash
# Python 3
python3 -m http.server 8000
# → http://localhost:8000 で開く

# Node.js (npx)
npx serve .
```

## データについて

- データは2007年の改革時点の情報を基に作成しています
- ボルンホルム（Bornholm）は2003年に既に5自治体が合併済みのため、旧自治体名として「Bornholm」を掲載
- 一部の小規模自治体が含まれていない場合があります

### データの修正・追加

`data.csv` を直接編集してください。フォーマットは上記の通りです。
正確なデータは以下の公式資料をご参照ください：
- [Indenrigs- og Sundhedsministeriet](https://www.im.dk)
- [Danmarks Statistik](https://www.dst.dk)
- [Wikipedia: Strukturreformen](https://en.wikipedia.org/wiki/Strukturreformen)

## ライセンス

MIT License
