# Worker Instructions — speech-to-visuals

## 対象と正本

- 対象 repo は `speech-to-visuals`。割り当てられた worktree を使い、他 writer の変更・index・未公開 commit を保全する。
- 長期成果は [GOAL_LONG_TERM.md](GOAL_LONG_TERM.md)、短期優先順位は [ORDER.md](../ORDER.md)。現在の作業は [GOAL.md](GOAL.md) の単一 `## Next Action` が指す [MILESTONES.md](MILESTONES.md) の ready Work と dispatch 指示が正本。
- 製品目的・境界は [PURPOSE.md](../PURPOSE.md) と [SYSTEM_CONSTITUTION.md](../SYSTEM_CONSTITUTION.md)、worker 入口は [AGENTS.md](../AGENTS.md)、自律候補順は [LOOP.md](../LOOP.md) を参照する。
- 発火・実行枠・停止は TAS が担う。本書は新しい driver・台帳・通知経路を作らない。

## 起動・再開

1. `git status --short --branch` と HEAD を確認し、割り当てられた branch・base を確かめる。
2. GOAL の単一 pointer を MILESTONES の ready Work と照合し、Task と Acceptance をそのまま作業境界にする。
3. 実装の根拠はコード・テスト・製品文書から集める。task が不要な backlog や隣接 repo には広げない。

## 作業と検証

- Work の指定ファイルだけを変更し、Task と Acceptance に書かれていない製品コード・テスト・追跡成果物を触らない。
- 共通の評価方法は [EVAL.md](../EVAL.md)、Work 固有の条件と確認コマンドは [MILESTONES.md](MILESTONES.md) に置く。コード変更は task が求める既存 npm gate を使い、文書限定変更は製品 suite を再実行しない。
- テストがソースを直接読む場合は `import.meta.url` 基準でパスを解決する（`process.cwd()` 基準は構造 guard が FAIL する）。
- commit guard のルール／runner を変更した場合は、`python3 tools/commit_guard.py --install` で preflight と hook を更新し、staged 内容には `python3 tools/commit_guard.py` を実行する。

## 安全境界と handoff

- Contracts の `task-outcome-acceptance` と `tas-fleet-scope` に従い、通常のコード・文書変更は設定済み TAS publish route で非 draft PR を公開し、既存 merge scope に渡す。local commit や clean tree だけを完了条件にしない。
- default branch へ直接 push しない。force-push・履歴改変・タグ・release・deploy・対外送信は行わない。明示的な即時 merge 要件がある場合のみ既存 TAS merge route を使う。
- 認証・remote・scope を変更して権限を迂回しない。秘密を出力・commit せず、本番 API を呼び出さない。
- `SYSTEM_CONSTITUTION.md` の禁止リストと TypeScript 規約を守る。
- 任務のファイルだけを commit し、PR URL、実行した検証と結果、未達の受入条件を報告する。CI 状態は handoff と分け、未確認なら緑と主張しない。
