# speech-to-visuals — 短期計画

長期方針: [docs/GOAL_LONG_TERM.md](docs/GOAL_LONG_TERM.md)。この短期計画はrepo目的に沿って一つの観測済み文書不一致を解消する。事業参照はTask Packetに提供・許可されていない。

## 現在の計画ノード

- Plan ID: `stv-transcription-clarity`
- 到達点: 利用者とworkerが、文字起こしの実行条件とplaceholder結果をREADMEから正確に判断できる。
- 根拠: 投入commit `2f47404f905b09fc7cec92976a20e29adfc689f9` のREADME表記と `src/transcription/whisper-transcriber.ts` のbinary/model gate。
- 順序: MILESTONESのWork `readme-transcribe-status-align` 一件。Work IDは変更や再試行で変えない。
- 対象と制約: READMEの該当コマンド表の説明だけを直す。コード・テスト・追跡済みSRTは対象外。文書だけの差分では製品suiteを再実行しない。
- 受入と配達: [MILESTONES.md](docs/MILESTONES.md) のWork ACを満たし、指定branchから非draft PRを既存TAS merge scopeへ渡す。mergeとCI処理はTAS。

## Plan ID と Work ID

|Plan ID|Work ID|成果と受入正本|
|---|---|---|
|stv-transcription-clarity|readme-transcribe-status-align|[MILESTONES.md](docs/MILESTONES.md#work-readme-transcribe-status-align)|

この計画は一件の文書作業で完結する。完了後は同じPlan IDの過去判断を保ち、LOOP.mdの既存候補順と公開証拠に基づき次の一件を選ぶ。新しいready Workやruntime成果を先に捏造しない。
