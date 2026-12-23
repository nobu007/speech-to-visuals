# ORDER — speech-to-visuals

長期成果と見直し条件は [docs/GOAL_LONG_TERM.md](docs/GOAL_LONG_TERM.md)、共通の評価方法は [評価](EVAL.md) を参照する。

## 現在の短期計画

- Plan ID: `readme-transcribe-status-align`。
- 成果: `npm run transcribe` の実挙動を README に正確に記し、実推論と開示済み placeholder を worker が区別できるようにする。
- 優先順位: 現行 [LOOP.md](LOOP.md) の候補順に沿った README と実装の不一致。readiness 更新では製品 Work を開始しない。
- 制約: 対象 Work は `README.md` のみを変更し、コード・テスト・`public/srt/jfk.srt` を変更しない。placeholder 出力から精度を推定しない。
- 受入: [docs/MILESTONES.md](docs/MILESTONES.md#work-readme-transcribe-status-align) の Work に記した確認。

現在の実行 pointer は [docs/GOAL.md](docs/GOAL.md)。Work ID を維持し、検証済み完了または根拠のある再計画と同じ変更で pointer を更新する。
