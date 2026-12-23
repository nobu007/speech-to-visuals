# MILESTONES — speech-to-visuals

> 長期成果と境界は [GOAL_LONG_TERM.md](GOAL_LONG_TERM.md)、[PURPOSE.md](../PURPOSE.md)、[SYSTEM_CONSTITUTION.md](../SYSTEM_CONSTITUTION.md) が正本。短期優先順位は [ORDER.md](../ORDER.md)、候補順は [LOOP.md](../LOOP.md)。本書は実行 Work の状態と受入証拠を記録する。

## 現在の証拠（2026-12-23、基準 commit `fe5bb9d840b11d03a615b2123e514ab17a324177`）

- tracked `LOOP.md` の候補順はテスト失敗、ソース内 TODO/FIXME、README/docs と実装の不一致。
- `README.md` の「音声認識の現状」節は、コンパイル済み binary と model の両方がある場合に実推論し、fallback では `placeholder: true` を開示すると説明する。一方、`npm run transcribe` のコマンド表行は固定文経路を無条件に断定している。
- `src/transcription/whisper-transcriber.ts` は binary と model の両方を確認してから whisper-node を読み込み、推論が segment を返したかで `placeholder` を設定する。
- 現行 Work は文書限定の修正。この readiness 適用では製品 suite を実行していない。

## 実行 Work

### Work readme-transcribe-status-align
Status: ready
Task: README.md の `npm run transcribe` コマンド表行だけを「音声認識の現状」節と `src/transcription/whisper-transcriber.ts` に合わせる。whisper.cpp binary と model の両方が存在する場合だけ実推論し、それ以外では `placeholder: true` を開示すると記す。コード、テスト、`public/srt/jfk.srt` は変更しない。
Acceptance: `grep -n 'npm run transcribe' README.md` が binary/model の存在条件と placeholder 開示を示し、無条件の固定文生成という記述が残っていないこと。Work の `git diff --stat` が `README.md` のみを示すこと。文書限定のため製品 suite の再実行は不要。

## 完了と handoff

- Work の受入後は実際の証拠を記録し、LOOP と公開済み証拠から次の具体的な候補を選び、同じ変更で [GOAL.md](GOAL.md) の単一 pointer を更新する。
- local commit や command 成功だけを受入にしない。repo 変更は設定済み TAS route で非 draft PR を既存 merge scope に渡す。
