# EVAL — speech-to-visuals

短期優先順位と Plan ID は [計画](ORDER.md)、Work ごとの具体的な受入条件は [docs/MILESTONES.md](docs/MILESTONES.md) に置く。

## 共通の評価方法

- Work の Acceptance を、指定された正本・出力・変更範囲に照らして判定する。コマンドの終了コードや文書の存在だけでは受入にしない。
- 挙動変更は対象を絞ったテストと [AGENTS.md](AGENTS.md) にある既存チェックで確認する。広い製品チェックは task が求める場合に実行する。
- 文書限定変更は記述を正本と照合し、影響する link と差分範囲を確認する。製品挙動を変えない場合は製品 suite を再実行しない。
- 各条件を verified / failed / unverified に分け、根拠を対応づける。未測定値を測定値として扱わず、placeholder を実推論と呼ばない。
- 失敗は範囲内で修正して影響する確認を再実行する。証拠が得られない条件は未確認のまま記録する。
