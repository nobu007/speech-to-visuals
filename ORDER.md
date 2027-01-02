# speech-to-visuals — 短期計画

長期方針: [docs/GOAL_LONG_TERM.md](docs/GOAL_LONG_TERM.md)。事業参照はTask Packetに提供・許可されていないため、repo目的に接続する。観測基準 `df10cb5d15e76a20c15cb8143a6e90133d085298` で確認したREADMEと実装の説明不一致を一件だけ解消する。

## 現在の計画ノード

- Plan ID: `stv-transcription-clarity`
- 到達点: 利用者とworkerが、文字起こしの実行条件とplaceholder結果をREADMEから正確に判断できる。
- 現行根拠: 基準commitのREADME.mdではコマンド表が固定文生成経路と断定する一方、「音声認識の現状」と `src/transcription/whisper-transcriber.ts` はbinaryとmodelの両方がある場合だけ実推論を試し、gate不成立または失敗時は `placeholder: true` の固定文経路になると示す。
- 順序: [MILESTONES.md](docs/MILESTONES.md) のWork `readme-transcribe-status-align` 一件。Work IDは再試行やcommitで変更しない。
- 対象と制約: README.mdの `npm run transcribe` コマンド表の説明だけを直す。コード、テスト、追跡済みSRT、他repoは対象外。文書だけの差分では製品suiteを再実行しない。
- 受入と配達: MILESTONESのWork ACとTask Packetが指定する検証・公開gateを満たす。現在のtask packetが明示したbranchだけを使う。非draft PRは既存TAS merge scopeへ渡し、mergeとCI処理はTASに委ねる。taskの配達権限を将来のWorkへ継承しない。

## Plan ID と Work ID

|Plan ID|Work ID|成果と受入正本|
|---|---|---|
|stv-transcription-clarity|readme-transcribe-status-align|[MILESTONES.md](docs/MILESTONES.md#work-readme-transcribe-status-align)|

現在のWorkがACと配達gateを満たすまでreadyとして示す。その後は同じPlan IDを保ち、LOOP.mdの候補順と現行の公開証拠から次の具体的成果が確認できた場合に限り再計画する。根拠のないready Work、runtime成果、実装状態を先に作らない。
