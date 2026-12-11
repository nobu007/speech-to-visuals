# MILESTONES — speech-to-visuals

> 実行用の作業台帳。長期の目的・非目標・境界は [../PURPOSE.md](../PURPOSE.md) と
> [../SYSTEM_CONSTITUTION.md](../SYSTEM_CONSTITUTION.md)、候補の選び方は [../LOOP.md](../LOOP.md) が正本。
> 本ファイルは正本を複製せず、TAS 通常巡回が実行する ready 作業の ID・Task・Acceptance だけを管理する。

## 現状（2026-12-11 観測、基準 commit `a195a4a2e374558bdf1b7bae9ee3e228eae07f98`）

- LOOP.md の候補順は ①`npm test` の失敗 ②ソース内の TODO/FIXME ③README/docs の手順と実装の不一致。
- ②について、`src/` 内の TODO/FIXME 言及は 2 件のみで、どちらも「解決済み」の記述
  （`src/pipeline/main-pipeline.ts`、`src/framework/iteration-logger.ts`）。
- ③について、`README.md` 内で `npm run transcribe` の説明が 2 箇所で一致していない。
  「音声認識の現状」節は「whisper.cpp バイナリと ggml モデルが両方存在するときのみ実推論、
  無い環境では `placeholder: true` を明示する固定文経路」と記載し、
  コマンド表の同じ行は「⚠️ 現行は固定文生成経路を通る」と無条件に断定している。
- ①は公開状態からは未確認（この readiness 適用では製品 suite を実行していない）。

## 実行項目

### Work readme-transcribe-status-align
Status: ready
Task: README.md のコマンド表 `npm run transcribe` の行を、同ファイル「音声認識の現状」節と実装（`src/transcription/whisper-transcriber.ts` のバイナリ/モデル存在ゲートと `placeholder` 開示）に整合させる。コード・テスト・追跡成果物（`public/srt/jfk.srt`）は変更しない。環境によって経路が分かれる条件を正確に書き、無条件の断定を残さない。
Acceptance: `grep -n 'npm run transcribe' README.md` でコマンド表の行が「音声認識の現状」節と同じ条件（バイナリ/モデルの存在ゲートと placeholder 開示）を記述し、無条件の固定文生成という表現が残っていないこと。差分が README.md のみであること（`git diff --stat`）。コード変更が無いため製品 suite の再実行は不要。

## 更新と完了

- Work の完了時は、結果を本ファイルに記録し、LOOP.md の候補順と公開証拠から次の ready Work を 1 件定義して
  [GOAL.md](GOAL.md) の `## Next Action` の単一ポインタを移す。
- exit 0 や文書の存在だけを完了扱いにしない。受入条件と実物・観測を結ぶ。
