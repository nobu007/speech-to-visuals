# Long-Term Goal — speech-to-visuals

## 長期成果

音声ファイルから文字起こし、内容分析、図解選択・配置、動画生成までを自動でつなぎ、利用者が使える図解動画を出力する。文字起こしの推論状態と限界も正確に伝える。

## 製品境界

- 目的と非目標は [PURPOSE.md](../PURPOSE.md)、機能境界は [SYSTEM_CONSTITUTION.md](../SYSTEM_CONSTITUTION.md) に従う。
- 製品挙動と受入証拠は既存の実装・テスト・[pipeline flow](architecture/PIPELINE_FLOW.md)・[quality metrics](architecture/QUALITY_METRICS.md) を正本とする。
- 実推論の証拠なしに文字起こし精度を主張しない。placeholder は placeholder として開示する。
- `@stv/core` は外部依存であり、そのコード変更は所管 repo で行う。

## 長期受入

- 音声入力から図解動画出力までの各 pipeline 段階が実装と対象テストで確認でき、対応する export が利用できる。
- 推論失敗や placeholder 経路を含む限界が利用者に誤解なく示される。実音声の精度は、実推論と参照文字起こしに基づく測定証拠が揃った場合だけ評価済みとする。

## 証拠と見直し条件

- 機能の主張は実装と対象を絞ったテストで確認し、既存の品質・検証手順は [AGENTS.md](../AGENTS.md) に従う。
- 測定値は入力、環境、出力に結びつける。過去の phase 記録を現状の測定値として扱わない。
- 目的、憲法、pipeline 境界、依存の所管、受入証拠が変わったときに本計画を見直す。実行中の成果と順序は [ORDER.md](../ORDER.md)、[GOAL.md](GOAL.md)、[MILESTONES.md](MILESTONES.md) に置く。
