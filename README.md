# VNJPINDEX ベトナム製造業・輸出サプライヤー オープンデータ（2026-Q4）

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25620931.svg)](https://doi.org/10.5281/zenodo.25620931)

日本企業・在越日系企業の海外調達および現地調達検討に向けた、ベトナム製造業・輸出サプライヤーのマクロ集計データセットです。個人情報・個別企業の非公開連絡先は一切含まず、業種・主要省・認証区分（Web掲載・自己申告）単位の統計CSVおよびJSONを **CC BY 4.0** で公開しています。

- 公開ポータル（GitHub Pages）：https://vnjpindex.github.io/
- 永久アーカイブ（CERN / Zenodo）：[https://zenodo.org/records/25620931](https://zenodo.org/records/25620931)（DOI: `10.5281/zenodo.25620931` / Concept DOI: `10.5281/zenodo.25620930`）
- 原典データベース（日本語）：[VNJPINDEX（ベトナム企業・工場データベース）](https://vnjpindex.com/ja)
- サプライヤー検索：[ベトナム工場・サプライヤー検索](https://vnjpindex.com/ja/suppliers)
- 調達実務ガイド：[ベトナム主要工業団地マップ（2026年版）](https://vnjpindex.com/ja/guides/vietnam-industrial-parks-supply-chain-map) ／ [工場選定・品質管理15項目チェックリスト](https://vnjpindex.com/ja/guides/vietnam-local-supplier-checklist)
- ベトナム企業向けポータル：[VNJPINDEX Tiếng Việt](https://vnjpindex.com/vi)
- 運営法人：[TQC株式会社](https://tqc-jp.com)（東京都豊島区・法人番号 `4013301048678`・[Wikidata Q143007768](https://www.wikidata.org/wiki/Q143007768)）

## 主要サマリー（2026-12-24時点）

- 日本語版 表示対象サプライヤー：**3,187社**（公開総数 3,196社 / DB収録 3,439社）
- インデックス基準達成（日本語）：**835社**
- 対象業種・加工分類ハブ：**16分野**
- 対象エリア：**12省・18主要工業団地**（その他・未分類 912社）
- ベトナム税コード（MST）収録：**803社**（公開企業ベース）
- 国際認証（Web掲載・自己申告・未照合）：**931社** / 延べ **1,513件**（12区分）

> 注記：本データセットの認証件数は各企業の公式サイト掲載情報（Web掲載・自己申告）に基づく集計であり、証書原本照合前のデータを含みます。

## 収録ファイル

| ファイル | 内容 | 行数 | 文字コード |
| :--- | :--- | :---: | :--- |
| `data/industries-16-summary-2026q4.csv` | 16業種・加工工程別の掲載サプライヤー数・基準達成数 | 16 | UTF-8 BOM |
| `data/provinces-12-summary-2026q4.csv` | 主要12省・18工業団地別の公開企業数・基準達成数 | 12 | UTF-8 BOM |
| `data/certifications-12-summary-2026q4.csv` | 12認証区分（Web掲載・自己申告）の該当企業数 | 12 | UTF-8 BOM |
| `metadata.json` | 集計時点・出典・ライセンス・サマリー指標JSON | 1 | UTF-8 |

## 引用表記例（CC BY 4.0）

> 出典：VNJPINDEX「ベトナム製造業・輸出サプライヤー 業種・地域・認証オープンデータ（2026-Q4）」（https://vnjpindex.com/ja）／オープンデータ：https://vnjpindex.github.io/

## English Summary

This repository publishes privacy-free, aggregated macro statistics covering **3,187** displayed Vietnam manufacturing and export suppliers (**835** JA index-qualified) across **16 industry hubs**, **12 major provinces / 18 industrial parks**, and **12 self-declared certification categories** extracted from public corporate websites. Licensed under **CC BY 4.0**. Operated by **TQC Co., Ltd. (Tokyo, Japan)**.
