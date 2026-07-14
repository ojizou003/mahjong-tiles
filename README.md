# mahjong_tile

Gutenberg Labo の麻雀牌フォント（GL-MahjongTile）を使って、牌を Web 上に表示するサンプルです。

## 使い方

`mahjong-font-sample.html` をブラウザで開いてください。

```bash
# 例: ローカルサーバ経由で開く場合
npx serve .
```

HTML 内で次のようにキー文字を書くと、対応する牌が表示されます。

```html
<div class="tile">q</div>  <!-- 一萬 -->
<div class="tile">1</div>  <!-- 東 -->
<div class="tile">6</div>  <!-- 發 -->
```

キーと牌の対応表は [GL-MahjongTile-keymap.md](./GL-MahjongTile-keymap.md) を参照してください。

## ファイル構成

```
majang_tile/
├── mahjong-font-sample.html   # 表示サンプル
├── GL-MahjongTile-keymap.md   # キー割り当て一覧
├── README.md
└── fonts/
    ├── woff/                  # カラー版（Web フォント）
    │   ├── GL-MahjongTile-Clr.woff2
    │   └── GL-MahjongTile-Clr.woff
    ├── ttf/                   # 通常版（モノクロ）
    └── otf/                   # 通常版（モノクロ）
```

## フォントについて

サンプルはカラー版 `GL-MahjongTile-Clr` を使用しています（woff2 優先、woff フォールバック）。

| ファイル | 内容 |
|----------|------|
| `fonts/woff/GL-MahjongTile-Clr.*` | カラー版 Web フォント |
| `fonts/ttf/GL-MahjongTile.ttf` | モノクロ版 |
| `fonts/otf/GL-MahjongTile.otf` | モノクロ版 |

### ブラウザ対応（カラー版）

カラー版は SVG カラーフォントの試験公開です。

- 色付き表示: **Firefox / Microsoft Edge**
- それ以外のブラウザでは色が出ないことがあります
- デバイスへのインストールは想定されていません

## サンプルの表示仕様

- 手牌は `.tiles` 内に横並び
- ツモ牌は `.tile-stack` で牌の上に「ツモ」ラベルを表示
- 牌同士の間隔は負マージン（`-0.22em`）で詰めています

## フォントの入手元・ライセンス

フォントは [Gutenberg-Labo/DingbatFonts](https://github.com/Gutenberg-Labo/DingbatFonts) 配布です。

フリー（自由）ソフトウェアとして、改変の有無や商用・非商用を問わず利用・複製・再配布できます（無保証）。
