# skill-hub

<p align="center"><img src="assets/icon.png" alt="skill-hub icon" width="88"></p>

<p align="center">
  <a href="https://github.com/taisukey/skill-hub/blob/main/LICENSE"><img src="https://img.shields.io/github/license/taisukey/skill-hub" alt="License: MIT"></a>
</p>

<p align="center">
  <a href="README.en.md">English</a> · <b>日本語</b>
</p>

GitHub Starred から **Agent Skills（SKILL.md を含むリポジトリ）だけ** を抽出した
カタログと、それを Muse / Hermes / DeepSeek Harness (DSH) の各エージェントへ
配布するための CLI。スター 147 件 → SKILL.md 保有 82 リポジトリ / 380 スキルを分類済み。

## 分類

- `dedicated` — スキル自体が目的のリポジトリ（導入候補）
- `collection` — 大規模コレクション（Composio 等、指名したものだけ入れる）
- `agent-bundled` — エージェント本体同梱のスキルライブラリ
- `product-internal` — その製品の開発・利用専用（通常は入れない）

一覧は [CATALOG.md](CATALOG.md)、機械可読版は `catalog.json`。

## 使い方

```sh
bin/skillhub search <keyword>
bin/skillhub install <skill-name> [--agent Muse|hermes|dsh]
bin/skillhub installed
bin/skillhub remove <skill-name>
```

導入先（マシン上で自動判定）: Muse = `~/workspace/custom-skills`（VM）/ `~/.claude/skills`（Mac）、
Hermes = `~/.hermes/skills/starred/`、DSH = `~/.dsh/skills/`。
導入元のリポジトリは `cache/` に shallow clone され、状態は `installed.json` に記録されます（どちらも git 管理外）。

## エージェント向けメタスキル

`meta/skillhub/SKILL.md` を各エージェントのスキルフォルダに入れると、
エージェント自身がカタログ検索と導入を行えるようになります。

## カタログの再生成

`python3 build_catalog.py`（gh CLI が使えるマシンで実行。Starred 取得 → SKILL.md 走査 →
frontmatter 収集 → curated.json の分類上書きを適用）。

## ライセンスと出所

このリポジトリ自体の作成物（CLI・カタログ生成・キュレーション）は MIT License です。
カタログが参照する各スキルは上流リポジトリのライセンスに従います。
詳しくは [NOTICE.md](NOTICE.md) と [SOURCES.md](SOURCES.md) を参照してください。
上流のライセンスはカタログ再生成のたびに自動で記録され、`check_licenses.py` で監視しています。
