# Repository Relations — speech-to-visuals

現 repo から観測された外部依存・関連 repo のメモ (根拠: 実 file / 実 hash)。
実装で新たな外部関係が生じた際に更新する。

## Dependencies

### nobu007/stv-core (`@stv/core`)

- 関係: npm dependency (`package.json`: `"@stv/core": "github:nobu007/stv-core#v1.0.7"`)
- 消費規模: repo src 365 file が `@stv/core/*` を import (guards の `walkProductionSurface`
  も core-four を生産 surface に含める — REQ-391〜394)
- 実測 hash (今回の run で確認): `node_modules/@stv/core/package.json`
  sha256 先頭 16 = `918f3389b1f62783` (version 1.0.7)
- ローカル checkout なし (node_modules 経由のみ)

### jinno0/tas-repository-standard

- Status: confirmed
- 関係: source/copy。`tools/commit_guard.py` は共有標準 repo の pinned bundle
  (commit `ab573808baa5087a4ba9e76430e7d23450601e66`,
  `skills/repository-standard-maintenance/commit_guard.py`) の複製であり、
  `COMMIT_GUARD.json` の標準ルール ID `registered-entrypoints` /
  `canonical-goal-and-milestones` も同じ bundle の baseline が正本。
- Responsibility: 共有標準 repo がランナー・baseline ルール・skill を所有し、
  本 repo はコピーと repo 固有ルール (`COMMIT_GUARD.json`) を所有する。
- Canonical sources: tas-repository-standard `registry/standards.yaml`,
  `skills/repository-standard-maintenance/SKILL.md`
- Change rule: 共有 bundle の commit が更新されたら、同じ rollout で
  `tools/commit_guard.py` と `COMMIT_GUARD.json` の標準ルールを照合し、
  `python3 tools/commit_guard.py --install` を再実行する
  (SKILL.md「Commit-time guard rules」)。
- Evidence: speech-to-visuals:tools/commit_guard.py sha256:50c4410e3567b530ff3845dfe04620e361156c2195dc3eb790a15546111378bd
- Evidence: tas-repository-standard:skills/repository-standard-maintenance/commit_guard.py sha256:50c4410e3567b530ff3845dfe04620e361156c2195dc3eb790a15546111378bd
- Observation: 対象 blob は `d5a670e97d6f74be9af92c45bfbc144487d7d6f8`
  (run 入力として実行器が照合済みの pinned snapshot と一致。
  2026-12-29 の rollout で旧 blob `10d29132eb6908288e4668dd0671982319537e61`
  から更新し `--install` を再実行した)。
- Follow-up: [ ] tas-repository-standard, 共有 bundle の改訂, 次回 rollout で
  `tools/commit_guard.py` の blob を新しい pinned blob と照合し差分があれば更新する,
  `git hash-object tools/commit_guard.py` が pinned blob と一致すること

### その他

- 上記以外の証拠の付いた他 repo 関係は今のところ無し (AI Hub chain の instruction は
  別系統の管理 repo 由来だが、本 repo の code/specs には依存しない)

## 階層関係（エスカレーション経路）

- 親: business_operation_notes（jinno確定 2026-09-26）
- 根拠: 図解動画生成システム（開発ツール）であり特定事業のコンテンツ本体ではない
- 出典: contracts registry `registry/organization/repositories/speech-to-visuals.yaml` の spec.parent（contracts commit ecbc226）。2026-09-26 の一括レビュー表output/repo-parent-review-2026-09-26.md（ローカル output ディレクトリ）を jinno が現状案で承認。
