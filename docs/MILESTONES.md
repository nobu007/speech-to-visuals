# MILESTONES — speech-to-visuals

> 実行用の作業台帳。長期成果は [GOAL_LONG_TERM.md](GOAL_LONG_TERM.md)、短期Plan IDは [../ORDER.md](../ORDER.md)、目的と保護境界は [../PURPOSE.md](../PURPOSE.md) と [../SYSTEM_CONSTITUTION.md](../SYSTEM_CONSTITUTION.md) が正本。GOALはready Workを一件示し、DOTは実行・再開手順を持つ。

計画基準: 2027-01-01 / `df10cb5d15e76a20c15cb8143a6e90133d085298`。
現在観測したsourceの状態であり、実行時は同じWorkの公開main/PR/run証拠を照合する。

## 構造と実行する範囲

本repoは音声入力から文字起こし、内容分析、図解、動画と対応形式の出力を担う。今回の計画は利用者向けREADME説明とサーバー文字起こし実装の一つの不一致だけを解消する。READMEの記述を所有するのは本repo、実行条件の技術的正本は `src/transcription/whisper-transcriber.ts`。外部依存の変更は含めない。

## Plan ID と Work ID

|Plan ID|計画ノード|Work IDs|
|---|---|---|
|stv-transcription-clarity|利用者とworkerが文字起こしの実行条件とplaceholder結果を正確に判断できる|readme-transcribe-status-align|

Workの `Plan Ref` は上記Plan IDを一つだけ指す。Task Packetに事業ID・goal revision・activity・receipt参照は提供されていないため、この計画はrepoの既存PURPOSEに接続する。

## 選定根拠と観測

基準 `df10cb5d15e76a20c15cb8143a6e90133d085298` のREADMEでは「音声認識の現状」がbinaryとmodelの両方がある場合に実推論を試し、条件不成立または失敗時に `placeholder: true` を返すと説明する。一方、`npm run transcribe` のコマンド表行は「現行は固定文生成経路を通る」と無条件に断定する。`src/transcription/whisper-transcriber.ts` の `resolveWhisperInferencePaths` はbinaryとmodel両方の存在を要求し、`transcribe` は実推論が得られない時にplaceholderを開示する。よって表の行を直すWorkは不要ではない。

2026-12-11の選定根拠記録は当時の履歴として保持する。今回の状態判定には上記2027-01-01の現行基準を使い、過去のCI状態や実行証拠を現在へ付け替えない。

## マイルストーン

|ID|利用者が得る能力・成果|対象WP|完了ゲート|標準作業枠|
|---|---|---|---|---|
|stv-transcription-clarity|READMEからtranscribeの実行条件とplaceholder結果を判断できる|readme-transcribe-status-align|コマンド表の説明が実装gateとplaceholder開示に一致し、差分はREADME.mdの指定行だけ|1 × 約30分（必要検証・配達準備を含む）|

## 依存と境界

- 依存: なし。READMEと実装の現行条件は確認済み。
- 対象: `README.md` の `npm run transcribe` コマンド表の説明。
- 非対象: ソース、テスト、`public/srt/jfk.srt`、新しい実行suite、実推論、他repo。
- 所有境界: 本repoがREADME説明を所有し、実装条件は `src/transcription/whisper-transcriber.ts` が持つ。
- 配達: 現行Task Packetのbranch・認証route・必要gateに従う。PR公開が許可された場合、非draft PRをTAS merge scopeへ渡す。直接mergeやmerge待ちを完了条件にしない。
- 独立作業: なし。別の作業を増やさない。

## 作業カード

### Work readme-transcribe-status-align
Status: ready
Task: README.mdの`npm run transcribe`コマンド表の説明を、同じREADMEの「音声認識の現状」と`src/transcription/whisper-transcriber.ts`の実装条件に揃える。binaryとmodelの両方が存在する場合だけ実推論を試し、条件不成立または推論失敗時は`placeholder: true`の固定文経路になると記す。変更対象は当該コマンド表行のみ。
Acceptance: コマンド表行がbinary/model存在gateとplaceholder開示を正確に説明し、無条件の固定文生成という断定がない。変更差分はREADME.mdの当該行のみ。

## Work details and evidence: readme-transcribe-status-align

- **主旨**: README利用者に現在の条件付き文字起こし経路を正確に伝える。
- **Plan Ref**: `stv-transcription-clarity`。
- **成果物**: 条件を正しく説明するREADMEのコマンド表1行。
- **入力・対象**: README.mdの「音声認識の現状」とコマンド表、`src/transcription/whisper-transcriber.ts` のbinary/model gateとplaceholder経路。
- **作業**: 実装条件を根拠に当該行だけを修正し、隣接説明との意味整合を確認する。
- **必要検証・証拠**: `rg -n 'npm run transcribe|固定文生成経路' README.md` と `git diff --stat`。当該行の内容とREADME.mdだけの差分を確認する。コードを変えない場合は製品suiteを起動しない。
- **依存・着手条件**: なし。作業開始時に最新main/PR/runからこのWorkが未完了であることを確認する。
- **担当・変更範囲**: speech-to-visualsのREADME.md該当行。外部の認証、PR、CI担当は現行TAS routeの所有者。
- **待ち・失敗・再開**: PRやCI待ちは現在の証拠に従って記録し、merge済みと扱わない。原因を修正可能なら変更を伴う別案で再試行する。外部拒否は局所化し独立Workがないため完了扱いにしない。
- **条件付き不要の判定**: 実装gateと説明が変わり、表の文言が既に正確であることを現行sourceで確認できた場合だけnot_neededとする。

## 完了と再計画

- Workは文書の意味を正確にする。実装変更や製品suiteを成果に混ぜない。
- `done` はAC、最小文書確認、Task Packetで要求された配達gateを満たした後に限る。PR作成だけをmerge済みと表現しない。
- `pending`、`ready`、`in_progress`、`waiting`、`done`、`not_needed`を区別し、待機は解除条件を持つ。
- 実行時のcommit/PR/run/状態は既存のTAS記録から取得し、Markdownにruntime日誌を追記しない。
- 現在の実行波はこのWork一件。終了後は同じPlan IDを維持し、LOOP.mdの既存順と新しい公開証拠から次の具体的成果が確認できた時だけ再計画する。
