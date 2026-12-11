# Worker Instructions — speech-to-visuals

## 対象と正本

- 対象 repo は `speech-to-visuals`。作業 tree は実行基盤が割り当てた worktree/checkout とし、共有 checkout の他 writer の変更を壊さない。
- 目的是 [PURPOSE.md](../PURPOSE.md)、境界は [SYSTEM_CONSTITUTION.md](../SYSTEM_CONSTITUTION.md)、AI 作業の規約は [AGENTS.md](../AGENTS.md)、自律 run の手順は [LOOP.md](../LOOP.md) を正本とする。
- いまの作業と受入条件は [GOAL.md](GOAL.md) の `## Next Action` が指す [MILESTONES.md](MILESTONES.md) の ready Work と、dispatch 指示が正本である。途中で目的を探し直さない。
- 発火・実行枠・停止は TAS が担う。本書は新しい driver・台帳・通知経路を作らない。

## 起動・再開

1. `git status` と HEAD を確認し、他担当の変更・index・未公開 commit を保全する。
2. GOAL/MILESTONES と最新の run 結果から done / waiting / ready を復元し、完了済みの仕事を再生成しない。
3. ready な作業を 1 件選び、目的・成果・受入条件・変更範囲・必要検証を確定する。

## 作業と検証

- 1 run = 1 改善。変更ファイルを必要最小限にし、依存追加・大規模リファクタ・複数領域横断の変更を 1 run に混ぜない。
- 検証は repo 既存の npm script を使う。
  - `npm run verify:all` — push 前のフルゲート（CI と同構成）。
  - `npm test -- "<path-regex>"` — 対象テストのみ（coverage は既定で off）。
  - `npm run type-check` / `npm run lint` / `npm run audit:code-size` — 部分検証。
- テストがソースを直接読む場合は `import.meta.url` 基準でパスを解決する（`process.cwd()` 基準は構造ガードが FAIL する）。
- 既存テストを壊したまま commit しない。壊れたら修正するか変更を取り消す。
- コードを変更しない作業では製品 suite を再実行しない。

## 安全境界

- push / force-push / 履歴改変 / タグ・リリース操作 / deploy / 対外送信は、dispatch と repo 規約が明示する経路以外では行わない。
- 秘密（`.env`・トークン・認証情報）を読み出さず、commit せず、本番 API を実呼び出ししない（モックで検証する）。
- `SYSTEM_CONSTITUTION.md` の禁止リスト（動画編集・高度アニメーション・画像認識・対話システム・配信共有・多言語対応など）を越える機能を追加しない。
- `any`・`@ts-ignore`・無理由の `eslint-disable`・テストなしの実装を残さない。

## 引き継ぎ

- 現在の任務のファイルだけを commit する。PR と着地経路は任務の指定に従い、repo 規約で gate を迂回しない。
- 変更ファイル、実際の検証結果、公開状態、未達の受入条件を報告する。exit 0 だけを完了の証拠にしない。
