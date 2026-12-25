# 前処理済み UD Japanese-GSD（Matomonized GSD）CSV

UD Japanese-GSD r2.17 の全 8,100 文を、Zisk (2026) の一覧に沿って形態素に分け、語根（R）・接辞（A）・接語（C）に区分したものです。文字コードは UTF-8（BOM 付き）で、Excel でそのまま開けます。

| ファイル | 1 行 | 行数 |
|---|---|---:|
| [`matomonized_gsd_sentences.csv`](matomonized_gsd_sentences.csv) | 1 文（読むため） | 8,100 |
| [`matomonized_gsd_morphemes.csv`](matomonized_gsd_morphemes.csv) | 1 形態素（集計のため） | 188,723 |

## 文の表

`segmented` と `RAC` の記号：` | ` 文節境界、`-` 接辞との境界、`=` 接語の前、`+` 文節の中の語と語のあいだ（名詞連続、名詞＋する、テ形＋補助動詞など）。

例（train-s5818）：`私=ha | 店員-san=ni | kii-te | kime-mas-i-ta`、`R=C | R-A=C | R-A | R-A-A-A`

## 形態素の表

| 列 | 内容 |
|---|---|
| `sent_id` | GSD の文 ID |
| `morph_id`, `bunsetsu_id`, `luw_id` | 文の中の形態素・文節・長単位の番号（1 から）。文節と長単位は GSD の注釈による |
| `token_ids`, `surface` | もとの短単位の ID と表記。一つの短単位から複数の形態素が出るときは、同じ値が並ぶ |
| `morpheme` | 形態素。用言・機能形態素はローマ字、名詞などは表記のまま。j はわたり音、Q は促音、N は撥音、ø はゼロの連用形 |
| `RAC` | R 語根・自立的な語、A 接辞（接頭辞、語尾、語幹母音を含む）、C 接語、X 未区分（72 件。やすい・にくい・がたい・づらい・かねる、って、てく） |
| `prefix` | 接頭辞なら 1 |
| `gloss` | 機能の名前（NPS 非過去、PST 過去、SEQ テ形、SER 連用、THM 語幹母音、NEG 否定、POL 丁寧、PAS 受身・可能など） |
| `count_key` | 計数に使う名前。`§V:`・`§A:` は動詞・形容詞の語彙素、ほかの `§` は機能名、`§` なしは表記 |
| `juncture` | 直前の形態素との境界の種類 |
| `lemma`, `upos`, `xpos`, `head`, `deprel` | もとの短単位の GSD の注釈。`head` は GSD の短単位 ID（形態素の番号ではない） |
| `in_evaluation` | 評価に使った 4,189 文なら 1 |

- 記号と句読点は形態素に数えないので、形態素の表にはありません。
- `morpheme` は音便などを反映した形です（読んで → `joN-de`）。同じ語根であることは `count_key` で分かります（`§V:読む/ヨム`、`§SEQ`）。
- 文語の動詞など、切らずに残した活用語が全 8,100 文で 133 件あります。
- 自動変換の結果で、全件を人手で確認したものではありません。

## 利用時のクレジット（必須）

この前処理済みデータ（Matomonized GSD、M-GSD）を使う場合は、必ず次のようにクレジットしてください。改変して使う場合や、一部だけを使う場合も同じです。

> Shimoji, Michinori (2026) Matomonized Japanese (GSD) ver.1.0: a retokenized UD Japanese GSD with root, affix, and clitic boundary information. GitHub (https://github.com/MichinoriShimoji/bunsetsu_project)

M-GSD は UD Japanese-GSD をもとにしているので、もとの [UD Japanese-GSD](https://github.com/UniversalDependencies/UD_Japanese-GSD) の出典もあわせて示してください。

## 出典とライセンス

もとの資料は [UD Japanese-GSD](https://github.com/UniversalDependencies/UD_Japanese-GSD)（CC BY-SA 4.0）です。このデータはそれを改変したもの（形態素への分割と R・A・C の区分を追加、記号を除外）で、同じ [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) で提供します。

**もとの文の権利について**　CC BY-SA 4.0 で提供されているのは、GSD の注釈の部分です。注釈の対象になった文（もとの文章）については、[GSD の README](https://github.com/UniversalDependencies/UD_Japanese-GSD#readme) に、Google は所有権も著作権も主張しないこと、一部またはすべての文が法域によっては著作権で保護されている可能性があることが記されています。このデータに含まれる文についても同じです。文そのものを利用するときは、この点に留意してください。データは現状のまま提供し、いかなる保証もしません。

- Zisk, Matthew (2026) List of Japanese Functional Morphemes. 2026.07.28 版。
- Shimoji, Michinori (2026) Matomonized UD Japanese: Retokenization and morphological feature annotation. Manuscript, Kyushu University.
