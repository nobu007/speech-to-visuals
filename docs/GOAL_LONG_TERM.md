# speech-to-visuals — 長期方針

計画確認日: 2026-12-26。基準: `2f47404f905b09fc7cec92976a20e29adfc689f9`。
正本の役割: PURPOSEとSYSTEM_CONSTITUTIONが目的・境界、長期計画が利用者成果への段階、ORDERが短期Plan ID、MILESTONESがWork/AC、GOALがreadyな一件、DOTが実行・再開を定める。

## 目的と変更してはいけない条件

- 目的: 音声入力から内容に合った図解とアニメーション動画を自動生成する。根拠: [PURPOSE.md](../PURPOSE.md)、[SYSTEM_CONSTITUTION.md](../SYSTEM_CONSTITUTION.md)。
- 到達成果: 音声を取り込み、文字起こしと内容分析から図解を選び、重なりを避けて配置し、動画と対応形式を出力できる。既存の構成・機能記述は [README.md](../README.md) と憲章を参照する。
- 保護条件: 手動動画編集、対話型生成、ユーザー管理、SNS/共有機能を加えない。権限・資源・既存driverを計画から拡張しない。
- 責務境界: 本repoはSpeech-to-Visuals TypeScript/React pipelineとrepo内の仕様・説明を所有する。外部依存の正本と変更規則は [relations memo](llm-wiki/relations.md) に従う。

## 事業参照と計画キー

Task Packetにbusiness_id、goal_id@revision、business_activity_id、Task/receipt参照は提供・許可されていません。事業目的を選び直さず、repoの既存PURPOSEに接続します。

## 全体経路と現在地

|実際の経路/責務|正本・実装|観測状態|証拠と観測日|残る原因|
|---|---|---|---|---|
|音声入力・transcription|READMEの「音声認識の現状」、`src/transcription/whisper-transcriber.ts`|実推論はbinaryとmodelの存在gateの後で試行。gate不成立または失敗時はplaceholder結果を返す|投入commitのREADMEと実装を2026-12-26に確認|READMEコマンド表の説明が条件付き経路を無条件の固定文と誤っている|
|内容分析、図解選択、配置、render/export|PURPOSEとSYSTEM_CONSTITUTIONに定めたpipeline、実装は各repo moduleが所有|目的と構成は文書化済み。この計画ではruntime全体の再評価・再測定をしていない|PURPOSE.md、SYSTEM_CONSTITUTION.mdを2026-12-26に確認|追加の実行・品質受入状況はこの任務の範囲外であり未評価|

## 到達状態と段階

|段階|利用者が得る成果|必要な証拠|未達原因・依存|次の段階へ進む条件|
|---|---|---|---|---|
|説明と実装の整合|利用者・workerが入力条件、処理経路、placeholderの有無を正しく判断する|各公開説明を対応する実装条件と照合したAC|現時点でREADMEのtranscribe表に一つの条件不一致を確認|ready WorkのACを満たし、PRを既存TAS routeへhandoffする|
|pipeline成果の継続的な信頼性|音声から意図した図解動画・出力を自動生成し、品質と失敗条件を区別できる|repoが既に定める検証と実行証拠|追加候補・不足証拠は現行runで未調査|次の計画更新で目的に直結する観測済みギャップがあるときだけ計画する|

短期の現在作業は [MILESTONES.md](MILESTONES.md) の `readme-transcribe-status-align`。遠い段階の作業詳細や新しい検証suiteは、根拠が確定するまで追加しません。
