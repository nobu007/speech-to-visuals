# speech-to-visuals — 長期方針

計画確認日: 2027-01-01。基準: `df10cb5d15e76a20c15cb8143a6e90133d085298`。
正本の役割: [PURPOSE.md](../PURPOSE.md) と [SYSTEM_CONSTITUTION.md](../SYSTEM_CONSTITUTION.md) が目的・境界、短期計画 [ORDER.md](../ORDER.md) がPlan ID、[MILESTONES.md](MILESTONES.md) がWorkと受入、[GOAL.md](GOAL.md) がreadyな一件、[DOT.md](DOT.md) が実行・再開手順を持つ。

## 目的と変更してはいけない条件

- 目的: 音声入力から内容に合った図解とアニメーション動画を自動生成する。根拠: [PURPOSE.md](../PURPOSE.md)、[SYSTEM_CONSTITUTION.md](../SYSTEM_CONSTITUTION.md)。
- 利用者の到達成果: 音声を取り込み、文字起こしと内容分析から図解を選び、配置して動画と対応形式を出力できる。現在の機能境界は [README.md](../README.md) と憲章を参照する。
- 保護条件: 手動動画編集、対話型生成、ユーザー管理、SNS/共有機能を加えない。権限・資源・既存driverを計画から拡張しない。
- 責務境界: 本repoはSpeech-to-Visuals TypeScript/React pipelineとrepo内の仕様・説明を所有する。外部依存の正本と変更規則は [relations memo](llm-wiki/relations.md) に従う。

## 事業参照と計画キー

Task Packetに許可済みbusiness_id、goal_id@revision、business_activity_id、Task/receipt参照はありません。事業目的を選び直さず、repoの既存PURPOSEに接続します。計画キーは `speech-to-visuals + stv-transcription-clarity` です。

|Plan ID|Business ID|Goal ID@Revision|Business Activity ID|許可済みTask/Receipt Ref|対象範囲|計画ノード|
|---|---|---|---|---|---|---|
|stv-transcription-clarity|none（Task Packetに提供なし）|none（Task Packetに提供なし）|none（Task Packetに提供なし）|none（Task Packetに提供なし）|README.md の transcribe 説明|利用者とworkerが実行条件とplaceholder結果を正しく判断できる|

Plan IDは安定させます。再評価は、対象説明または実装の条件が変わった時、現在のACを満たす公開証拠が得られた時、または同じ対象範囲の新しい証拠が計画の前提を反証した時に限ります。

## 全体経路と現在地

|実際の経路/責務|正本・実装|観測状態|証拠と観測日|残る原因|
|---|---|---|---|---|
|transcribeコマンドの利用者向け説明|README.md の「音声認識の現状」とコマンド表|コマンド表は固定文経路と断定。隣接説明はbinaryとmodelの両方がある時だけ実推論を試し、それ以外や失敗時は `placeholder: true` と記す|`df10cb5d15e76a20c15cb8143a6e90133d085298` の README.md、2027-01-01|コマンド表の説明を隣接説明と実装へ合わせる必要がある|
|サーバー文字起こし条件|`src/transcription/whisper-transcriber.ts`|コンパイル済みbinaryとggml modelの存在を確認し、両方ある場合だけ実推論を試す。gate不成立・推論失敗・空出力は開示付きplaceholderへ進む|同commitの `resolveWhisperInferencePaths`、`attemptRealInference`、`transcribe`、2027-01-01|この計画では実装変更なし|
|分析、図解、配置、render/export|PURPOSE.md、SYSTEM_CONSTITUTION.md と各担当module|目的と責務は定義済み。この計画ではpipeline全体の実装・運転を再評価していない|両正本と現行計画、2027-01-01|追加の実行・品質受入状況は未評価。証拠がない新Workは作らない|

## 以前の計画から変える判断

|以前の前提・順序|最新の事実|判断|理由・影響先|
|---|---|---|---|
|基準を `2f47404f905b09fc7cec92976a20e29adfc689f9` とし、README表記の不一致を記録|現基準 `df10cb5d15e76a20c15cb8143a6e90133d085298` でも、READMEのコマンド表は固定文経路と断定し、説明節と実装は条件付き経路を示す|Workを維持し、観測commitを更新|不一致が現行基準でも存在することを直接確認。ORDERとMILESTONESの根拠を現行基準に合わせる|
|DOTに過去のtask branchを固定|現在のtask packetがbranchと公開範囲を指定し、各dispatchで異なり得る|固定値を除き、現行Task Packetのrouteへ委譲|誤ったbranchへの公開を防ぎ、既存TAS routeを維持する|

過去の日付付き観測は当時の証拠として扱い、現在の状態へ転用しません。

## 到達状態と段階

|段階|利用者が得る成果|必要な証拠|未達原因・依存|次の実行波へ進む条件|
|---|---|---|---|---|
|説明と実装の整合|利用者とworkerが文字起こしの実行条件、実推論とplaceholderの違いを正しく判断する|READMEのコマンド行が実装gateとplaceholder開示に一致し、変更範囲が指定行のみである|READMEコマンド表の不一致|ready WorkのAC、必要な文書確認、Task Packetにある配達gateを満たす|
|pipeline成果の継続的な信頼性|音声から意図した図解動画と出力を生成し、品質と失敗条件を区別できる|repoが既に定める直接の実行・受入証拠|本runでは追加候補・不足証拠を評価していない|次の計画更新で目的に直結する観測済みギャップが得られた時だけ定義する|

現在の実行波は [MILESTONES.md](MILESTONES.md) の `readme-transcribe-status-align` 一件です。遠い段階の実装詳細や新しい検証suiteは、必要性と入力が確定してから分割します。
