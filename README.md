# 文節はどのような単位か：データ

下地理則による発表「文節はどのような単位か：平均と分布から捉える「まとまり」」の分析に使った前処理済みデータです。

補足資料は、論文版に改稿後、数値などの確認を全て完了したのちに公開します。

| 内容 | ファイル |
|---|---|
| 発表スライド（筑紫日本語研究会、2026年12月27日） | [発表スライド.pdf](%E7%99%BA%E8%A1%A8%E3%82%B9%E3%83%A9%E3%82%A4%E3%83%89.pdf) |
| 前処理済み UD Japanese-GSD、1 行 1 文（8,100 文） | [data/matomonized_gsd_sentences.csv](data/matomonized_gsd_sentences.csv) |
| 同、1 行 1 形態素（188,723 形態素） | [data/matomonized_gsd_morphemes.csv](data/matomonized_gsd_morphemes.csv) |
| 列と記号の説明 | [data/README.md](data/README.md) |

まとめてダウンロードするには、このページの「Code」から「Download ZIP」を選んでください。

## 利用時のクレジット（必須）

この前処理済みデータ（Matomonized GSD、M-GSD）を使う場合は、必ず次のようにクレジットしてください。改変して使う場合や、一部だけを使う場合も同じです。

> Shimoji, Michinori (2026) Matomonized Japanese (GSD) ver.1.0: a retokenized UD Japanese GSD with root, affix, and clitic boundary information. GitHub. https://github.com/MichinoriShimoji/bunsetsu_project

M-GSD は UD Japanese-GSD をもとにしているので、もとの [UD Japanese-GSD](https://github.com/UniversalDependencies/UD_Japanese-GSD) の出典もあわせて示してください。

## ライセンス

`data/` の CSV は [UD Japanese-GSD](https://github.com/UniversalDependencies/UD_Japanese-GSD)（CC BY-SA 4.0）を改変したもので、[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) で提供します。このライセンスは `data/` にだけ適用します。

### もとの文の権利について

CC BY-SA 4.0 で提供されているのは、GSD の注釈の部分です。注釈の対象になった文（もとの文章）については、[GSD の README](https://github.com/UniversalDependencies/UD_Japanese-GSD#readme) に、Google は所有権も著作権も主張しないこと、一部またはすべての文が法域によっては著作権で保護されている可能性があることが記されています。このデータに含まれる文についても同じです。文そのものを利用するときは、この点に留意してください。データは現状のまま提供し、いかなる保証もしません。
