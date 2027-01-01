# grok-bot-research

製品としての Grok Bot（xAI）の公開仕様を、一次情報（xAI の公式ドキュメント・公式発表）を最優先に調査し、実態に迫るためのプロジェクト。

このプロジェクトは、ローレン・タン氏の調査（`ksk-muse-bot/lauren-tan-research`）とは無関係の別トラックである。彼女個人の利用環境・投稿は本プロジェクトの対象外であり、記録を相互に混ぜない。

## 構成

- `docs/project-record.md`: プロジェクト記録（目的、範囲、決定履歴、進捗、課題、次のアクション）
- `docs/grok-bot-spec.md`: 仕様文書（初心者向けの説明＋仕様の詳細＋「公開情報からは確定できない部分」）
- `data/sources.json`: 情報源台帳（主張ごとに一次情報／第三者／推測の格付けを付ける元データ）
- `AGENTS.md`: このプロジェクトで作業するエージェントへの常駐命令
- CI（`.github/workflows/checks.yml`）: 秘密情報スキャンは gitleaks CLI を版と SHA-256 固定で取得して直接実行し、ライセンス判定を持つ Action 経由は使わない。また、actionlint・semgrep・Pysa の実行で `$RUNNER_TEMP` とキャッシュ済み仮想環境（`/opt/actions-runner/tools/` 配下）を使い、`actions/setup-go` は `v7.0.0`（SHA 固定）で固定し、muse-template の最新仕様に追随している。版更新手順は checks.yml のコメントが正

## 記録

- プロジェクト記録: docs/project-record.md（目的、範囲、決定履歴、進捗、課題、次のアクション）
- 規約の正本: ksk-muse-bot/muse-workspace の README

CIはGitHub-hosted runner（ubuntu-latest）で実行します。
