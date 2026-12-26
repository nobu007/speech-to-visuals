# MILESTONES — speech-to-visuals

> 実行用の作業台帳。長期の目的・到達状態は [GOAL_LONG_TERM.md](GOAL_LONG_TERM.md)、短期計画は [../ORDER.md](../ORDER.md)、目的と保護境界は [../PURPOSE.md](../PURPOSE.md) と [../SYSTEM_CONSTITUTION.md](../SYSTEM_CONSTITUTION.md) が正本。
> `GOAL.md` は ready Work を1件選び、[DOT.md](DOT.md) は実行と再開の手順を持つ。

## Plan ID と Work ID

|Plan ID|計画ノード|Work IDs|
|---|---|---|
|stv-transcription-clarity|利用者とworkerが、音声認識の実際の実行条件を正しく判断できる|readme-transcribe-status-align|

canonical planが適用されるWorkのPlan Refは上記Plan IDを一つだけ指す。事業ID/goal/activity参照はTask Packetに提供・許可されていないため、この計画はリポジトリの既存目的に接続する。

## 選定根拠の履歴

2026-12-11の記録では、LOOP.mdの候補順は `npm test` の失敗、ソース内TODO/FIXME、README/docsと実装の不一致だった。`src/`のTODO/FIXME言及2件は解決済みの記述で、READMEの `npm run transcribe` 説明には実行条件の不一致が記録されていた。製品suiteの公開状態は未確認だった。この日付付き記録は過去の観測として保持し、今回確認したREADMEと実装の根拠は下に記す。

## マイルストーン

|ID|利用者が得る能力・成果|対象WP|完了ゲート|標準作業枠|
|---|---|---|---|---|
|stv-transcription-clarity|READMEからtranscribeの実行条件とplaceholder結果を判断できる|readme-transcribe-status-align|READMEの表記が実装のbinary/model gateとplaceholder開示に一致し、差分がREADME.mdだけ|1 × 約30分|

## 依存と範囲

- 依存: なし。WorkはREADMEと実装の現状を照合して完結する。
- 対象: `README.md` の `npm run transcribe` コマンド表の説明のみ。
- 非対象: 実装、テスト、`public/srt/jfk.srt`、製品suite。コードを変更しないため製品suiteは実行しない。
- 所有境界: speech-to-visualsがREADMEを所有し、実装の真実は `src/transcription/whisper-transcriber.ts` が持つ。
- 実行・配達: [DOT.md](DOT.md) とこのtaskの指定routeに従う。workerはPRを公開してTASへhandoffし、mergeはTASに委ねる。

## 必要な証拠

現在の観測基準は投入commit `2f47404f905b09fc7cec92976a20e29adfc689f9`。READMEの「音声認識の現状」はwhisper.cpp binaryとggml modelが両方ある場合に実推論を試し、それ以外または失敗時は `placeholder: true` の固定文経路と説明する。実装のbinary/model存在gateは `src/transcription/whisper-transcriber.ts` にある。コマンド表には無条件の固定文生成という記述が残る。

### Work readme-transcribe-status-align
Status: ready
Task: README.md の `npm run transcribe` コマンド表の説明を、同じREADMEの「音声認識の現状」と `src/transcription/whisper-transcriber.ts` の実装条件に揃える。binaryとmodelの両方が存在する場合に実推論を試し、条件不成立または推論失敗時は `placeholder: true` の固定文経路になることを明記する。変更対象はREADME.mdの当該行のみ。
Acceptance: `npm run transcribe` のコマンド表行がbinary/model存在gateとplaceholder開示を記述し、無条件の固定文生成という断定がなく、差分がREADME.mdのみであることを確認する。

## 検証と証拠

- Plan Ref: `stv-transcription-clarity`。
- 入力: `README.md` の「音声認識の現状」とコマンド表、`src/transcription/whisper-transcriber.ts` のbinary/model gateおよびplaceholder経路。
- 検証: `rg -n 'npm run transcribe|固定文生成経路' README.md` と `git diff --stat`。差分はREADME.mdのみであること。
- 配達証拠: taskの指定する専用branch上のcommitと、設定済みTAS routeで作成した非draft PR。CI確認とmergeは既存TAS担当。
- 不要判定: 現在のREADMEに条件不一致が確認できるためWorkは不要ではない。

## 完了と再計画

- このWorkは文書を正確にすることが成果であり、コード変更や製品suiteの実行を完了条件にしない。
- ACを満たし公開PRが既存TAS merge scopeへhandoffされた後に完了とし、PR/CI待ちをmerge済みと扱わない。
- この一件の完了後、同じPlan IDを維持し、LOOP.mdの候補順と公開証拠から次の一件を選ぶ。まだ根拠のない次Workは作らない。
