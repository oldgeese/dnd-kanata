# ルールの参照元: SRD5J

D&D のルールを確かめるときは SRD5J を参照する。

- リポジトリ: https://github.com/paladin-nekohaus/SRD5J
- 内容: System Reference Document 5.1（SRD 5.1）の日本語訳。Markdown。
- ライセンス: CC-BY 4.0。本文をこのリポジトリに転載するときは、SRD5J の README にある出典表記を付ける。

## 読み方

ローカルの clone を優先して読む。Web から取得するのはローカルに無いときだけにする。

- 場所: `~/ghq/github.com/paladin-nekohaus/SRD5J`
- 無ければ `ghq get paladin-nekohaus/SRD5J` で取得する。古いと思ったら `git -C ~/ghq/github.com/paladin-nekohaus/SRD5J pull` で更新する。
- 用語を探すときは `grep -rn '<用語>' ~/ghq/github.com/paladin-nekohaus/SRD5J --include='*.md'` を使う。

## 構成

| ディレクトリ | 内容 |
|---|---|
| `01-RacesJ` | 種族 |
| `02-ClassesJ` | クラス |
| `03-OptionsJ` | レベルアップ、マルチクラス、属性、言語、インスピレーション、背景 |
| `04-EquipmentJ` | 装備 |
| `05-FeatsJ` | 特技 |
| `06-PlayingTheGameJ` | 能力値の使用、冒険、戦闘 |
| `07-SpellsJ` | 呪文の使い方、呪文リスト、呪文（五十音順） |
| `08-AppendixPHJ` | 状態、神格、次元界 |
| `09-GameMasterJ` | 罠、病気、狂気、物体、毒 |
| `10-MagicItemsJ` | 魔法のアイテム |
| `11-MonstersJ` | モンスター |

訳語の方針は SRD5J の `translation-rules.md` にある。
