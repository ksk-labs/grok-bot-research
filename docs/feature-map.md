# feature map（機能地図）

このファイルは生成物である。生成は `scripts/generate_feature_map.py` がリポジトリの構造と README・docs から機械的に行う。手で編集しない。
再生成: `python3 scripts/generate_feature_map.py`、照合のみ: 同スクリプトに `--check`。
生成が決定的であるため、コードベースが変化したら再生成して差分を確認する（変化駆動）。あわせて日次確認（lauren-tan-toolstack-freshness-daily）が`--check` で鮮度を点検する。

- 対象リポジトリ: grok-bot-research
- 収録ファイル数: 36

## 主要機能（README の節見出し）

- 構成（所在: README.md）
- 記録（所在: README.md）

## 機能の一覧（所在別）

### .github

| 機能名 | 所在 | 説明 |
| --- | --- | --- |
| actionlint.yaml | `.github/actionlint.yaml` | actionlint の設定。 |
| dependabot.yml | `.github/dependabot.yml` | Dependabot の設定 |
| checks.yml | `.github/workflows/checks.yml` | 検査ワークフロー |

### .pysa-models

| 機能名 | 所在 | 説明 |
| --- | --- | --- |
| models.pysa | `.pysa-models/models.pysa` | （説明の抽出対象外） |

### data

| 機能名 | 所在 | 説明 |
| --- | --- | --- |
| sources.json | `data/sources.json` | Grok Bot（xAI / SpaceXAI の製品）製品仕様調査の情報源台帳。第1回（2026-11-03）で79件を登録。第2回（同日）で未読だった公式ドキュメント8ページを全て読了し、プラットフォーム横断収集（フォーラム、動画、第三 |

### docs

| 機能名 | 所在 | 説明 |
| --- | --- | --- |
| decision-record-template.md | `docs/decision-record-template.md` | 決定記録テンプレート |
| design-inference.md | `docs/design-inference.md` | Grok Bot の設計推測 |
| grok-bot-spec-details.md | `docs/grok-bot-spec-details.md` | Grok Bot の仕様（詳細） |
| grok-bot-spec.md | `docs/grok-bot-spec.md` | Grok Bot の仕様（公開情報からの調査） |
| project-record-template.md | `docs/project-record-template.md` | プロジェクト記録テンプレート |
| project-record.md | `docs/project-record.md` | プロジェクト記録: grok-bot-research |
| readme-template.md | `docs/readme-template.md` | <プロジェクト名> |
| release-qa-procedure.md | `docs/release-qa-procedure.md` | リリースと QA の自動化手順 |
| research-capture-template.md | `docs/research-capture-template.md` | 調査取得の雛形（research-capture-template） |
| research-report-template.md | `docs/research-report-template.md` | 調査レポートテンプレート |

### scripts

| 機能名 | 所在 | 説明 |
| --- | --- | --- |
| check-suppressions.sh | `scripts/check-suppressions.sh` | !/bin/sh |
| check_doc_accompaniment.py | `scripts/check_doc_accompaniment.py` | 差分連動の文書更新チェック（仕組みの変更に文書の同伴を求める機械検査）。 |
| check_line_counts.py | `scripts/check_line_counts.py` | ファイル行数の決定的チェック（読み手負荷の規約の機械検査）。 |
| generate_feature_map.py | `scripts/generate_feature_map.py` | リポジトリの構造と README・docs から feature map（機能地図）を生成する。 |
| commit-msg | `scripts/hooks/commit-msg` | （説明の抽出対象外） |
| pre-commit | `scripts/hooks/pre-commit` | （説明の抽出対象外） |
| pre-push | `scripts/hooks/pre-push` | （説明の抽出対象外） |
| install-hooks.sh | `scripts/install-hooks.sh` | !/bin/sh |
| line-count-baseline.json | `scripts/line-count-baseline.json` | キー: exceptions, excluded, hard_cap, over_cap, soft_target, version |
| setup-env.sh | `scripts/setup-env.sh` | !/usr/bin/env bash |
| test_line_counts.py | `scripts/test_line_counts.py` | 行数チェック（scripts/check_line_counts.py）の恒常テスト。 |

### （ルート）

| 機能名 | 所在 | 説明 |
| --- | --- | --- |
| .editorconfig | `.editorconfig` | （説明の抽出対象外） |
| .env.example | `.env.example` | （説明の抽出対象外） |
| .gitignore | `.gitignore` | （説明の抽出対象外） |
| .pyre_configuration | `.pyre_configuration` | （説明の抽出対象外） |
| .python-version | `.python-version` | （説明の抽出対象外） |
| AGENTS.md | `AGENTS.md` | AGENTS.md（常駐命令） |
| CHANGELOG.md | `CHANGELOG.md` | 変更履歴 |
| README.md | `README.md` | grok-bot-research |
| pyproject.toml | `pyproject.toml` | Python の標準ツール設定（ruff）。 |
| requirements.txt | `requirements.txt` | （説明の抽出対象外） |

## docs の見出し索引

- 決定記録テンプレート（所在: `docs/decision-record-template.md`）
- Grok Bot の設計推測（所在: `docs/design-inference.md`）
- Grok Bot の仕様（詳細）（所在: `docs/grok-bot-spec-details.md`）
- Grok Bot の仕様（公開情報からの調査）（所在: `docs/grok-bot-spec.md`）
- プロジェクト記録テンプレート（所在: `docs/project-record-template.md`）
- プロジェクト記録: grok-bot-research（所在: `docs/project-record.md`）
- <プロジェクト名>（所在: `docs/readme-template.md`）
- リリースと QA の自動化手順（所在: `docs/release-qa-procedure.md`）
- 調査取得の雛形（research-capture-template）（所在: `docs/research-capture-template.md`）
- 調査レポートテンプレート（所在: `docs/research-report-template.md`）
