---
name: wf-next
purpose: 進める
description: "Use when 既存コレクション（collections/planning/）を一段進めるとき。「次どうする？」「続き進めて」で発動。進捗閲覧のみは /wf-status、新規は /wf-new"
---

## 前後工程

- `前工程`: `/wf-new`
- `後工程`: `/analytics`, `/analytics --flop`
- `委譲先`: `/music --master`, `/music --generate`, `/video --generate`, `/video --describe`, `/publish --playlist`, `/publish --upload`

## 成果物

- `書き込む`: `collections/<id>/workflow-state.json`, `collections/<id>/20-documentation/upload_tracking.json`

動画説明 JSON+HTML pair の書き込みは `/video --describe` owner へ委譲する。
- `読み込む`: `collections/<id>/workflow-state.json`, `collections/<id>/01-master/*`, `collections/<id>/10-assets/*`, `config/channel/workflow.json`

## Overview

既存コレクションを次工程へ進めるオーケストレーター。完了済みの素材を自動検出し、未完了のステップから再開する。
`/wf-new --auto` から固定 collection を委譲された場合も本スキルが state 更新の単一責務を持つ。統合 runner の `allow_external_publish = false` 制約ではローカル動画・metadata 生成まで進め、YouTube 書き込み直前で停止する。対話 gate の承認後は同じ run へ結果を返し、resolver が実成果物を再評価する。

## Hard Gates: subagent 委譲境界

1. メインエージェントだけが owner CLI 経由で `workflow-state.json` の `assets` と制御面の `phase` / `stage` / `upload` / `updated_at` を更新する。subagent は委譲先 skill の入力確認に必要な場合だけ state を読み、書き込まない。
2. AskUserQuestion、`skip_*_approval` の承認ゲート、候補選択、playlist 初期化などの承認はメインエージェントが完了させる。未承認の操作を subagent へ委譲しない。
3. 状態判定で選んだ一段（後述の公開フローを含む）を進め、その中の生成・変換処理は原則として Agent ツールで一作業ずつ subagent へ委譲する。唯一の並列例外は公開フローの「並列 A」で、動画生成と説明文生成の2 Agentだけを同時起動できる。別の段・collectionや他の作業へ並列許可を広げない。委譲プロンプトには入力パス、実行する skill / CLI、期待成果物、state 書き込み禁止、完了報告形式を明記する。
4. subagent 終了後（並列 A は両 Agent の終了後）、メインエージェントが期待成果物の存在と現在の `phase` / `assets` との整合を実ファイルで検証する。すべて PASS の場合だけ state を更新する。失敗、欠落、不整合時は state を変更せず、同じステップから再実行できる状態で停止する。

委譲プロンプトには上記 3 の要素を具体値で埋め、成果物は絶対パスで受け取る。subagent の `status: success` だけを更新根拠にせず、実ファイルで検証する。

### workflow-state 制御面の更新境界

対象 collection を確定したら、その絶対 path を `COLLECTION_DIR` として固定する。メインも制御面キー (`phase` / `stage` / `upload` / `updated_at`) を Edit / Write で直接変更しない。必要な更新は次の owner CLI だけを使い、各更新と同じ owner lock 内で `updated_at` も更新させる。CLI が非 0 の場合は state を再編集せず、同じ工程から再開できる状態で停止する。

```bash
uv run yt-workflow-state --collection "$COLLECTION_DIR" set-phase <planning|prepared|mastered|publishing|complete>
uv run yt-workflow-state --collection "$COLLECTION_DIR" set-stage <planning|live>
uv run yt-workflow-state --collection "$COLLECTION_DIR" set-upload --video-id <video-id> [--video-url <url>] [--publish-at <timestamp>]
uv run yt-workflow-state --collection "$COLLECTION_DIR" touch
```

資産系キー (`assets.*` / `planning.*`) も直接変更せず、`set-asset` / `set-planning` を使う。`yt-upload-collection` / `yt-upload-auto` や owner reference script が state を更新済みの場合は、同じ変更を CLI で重ねない。

> **このセッションで初めて `/wf-*` を呼ぶ場合は、先に [`docs/workflow-cheatsheet.md`](../../../docs/workflow-cheatsheet.md) の判定フローを 1 回だけユーザーに提示すること**。

## When to Use

| 状況 | 使う？ |
|---|---|
| 制作中コレクションがあり、次工程へ進める意思がある | ✅ 使う |
| 制作中コレクションがそもそも無い | ❌ `/wf-new` を使う（企画候補が未確定でも同じ入口） |
| 「進んでる？」と読み取りだけ求められた | ❌ `/wf-status` を使う |
| 公開済み動画の振り返り | ❌ `/analytics --analyze` または `/analytics --flop` |

`/wf-next` は `workflow-state.json::phase` を読み取り、対応する次工程を 1 段だけ実行して `assets` / `phase` を更新する。**冪等性あり**：途中エラーで停止しても、再実行で未完了ステップから再開する。ユーザーが `workflow-state.json` を手で編集すると冪等性の前提が崩れる（[扱い基準](../../../docs/workflow-cheatsheet.md#workflow-statejson-の扱い)）。

## 前提

`config/channel/` が存在すること（`load_config()` でロード可能）。

存在しない場合、ユーザーに確認:
- **新規チャンネル** → `/setup --channel` を案内
- **既存チャンネル**（YouTube で既に運営中）→ `/setup --import` を案内

## 承認ゲート（config 駆動）

`config/channel/workflow.json` の `workflow.wf_next` で、フェーズ進行前に承認を取るかをチャンネルごとに宣言できる。boolean は `skip_manual_mastering` と同じく **`true` = 手動工程（承認）を省いて自動進行** の向きに統一されている（#1744）。SKILL.md 本体を書き換える運用は不要（`yt-skills sync` の衝突を避けるためにも本ファイルは編集しない）。

```json
{
  "workflow": {
    "wf_next": {
      "skip_audio_approval": true,
      "skip_upload_approval": true,
      "skip_manual_mastering": false
    }
  }
}
```

- `skip_audio_approval` (default `true`): `false` にすると `prepared` フェーズ 2-B（音源承認ゲート）で、最終マスター候補を検出した時点で承認を取る
- `skip_upload_approval` (default `true`): `false` にすると `mastered` フェーズ 3-B（アップロード承認ゲート）で、`/publish --upload` 実行直前に承認を取る
- 既定値は両方 `true` で、`workflow.json` に未設定なら全自動で進行する
- 旧キー `approval_gates.audio` / `approval_gates.upload` は廃止済みで、設定に残っている場合は `ConfigError` で停止する。`skip_audio_approval` / `skip_upload_approval` へ移行する
- 値の解決は `youtube_automation.configuration.load_config().workflow.wf_next` 経由（`skip_audio_approval` / `skip_upload_approval` / `skip_manual_mastering`。コード側で参照可能）

`skip_*_approval = false` のゲートに到達したら、本 skill は AskUserQuestion で承認を取り、却下されたらフロー停止 + ガイダンスのみで終了する。

## raw master 直採用（`skip_manual_mastering`）

`workflow.wf_next.skip_manual_mastering`（default `false`）は、`prepared` フェーズ 2-B（マスター音源検出）で raw master と別の最終マスター候補が `01-master/` に見つからないときの挙動を切り替える。

- `true`: `assets.raw_master` のファイル名をそのまま `assets.master_audio` として採用し、`phase: "mastered"` へ進む。「raw（自動クロスフェード結合出力）を外部 DAW でマスタリングせずそのまま公開する」運用（raw=final）をチャンネル単位で宣言するためのオプション
- `false`（未設定含む）: ユーザーが最終マスターを `01-master/` に配置するまで停止する

`skip_audio_approval` とは独立した設定であることに注意。`skip_audio_approval` は「候補を採用する前に確認プロンプトを出すかどうか」だけを制御し、候補そのものの自動採用／スキップ判断には関与しない。`skip_manual_mastering: true` かつ `skip_audio_approval: false` の場合は、raw master を採用する前に承認を取る。

## 想定 API call 数

| API | call 数 / 実行 | 変動要因 |
|---|---|---|
| videos.insert（1,600 units / 本、mastered フェーズの yt-upload-collection / yt-upload-auto） | アップロード本数 | collection / release 型・進行フェーズ |
| playlists.insert / playlistItems.insert（各 50 units、yt-playlist-manager --init） | 新規プレイリスト数 + 割当本数 | プレイリスト構成 |
| Vertex AI Lyria（subagent `/music --generate` 委譲時） | `/music --generate` の「想定 API call 数」を参照 | API engine パス採否 |

- 上限 / 承認: upload 前に `--plan` で事前確認し、playlist 系は `--dry-run` を使う。/video --generate /music --master /video --describe はローカル処理で API 0。委譲先 skill の見積もりは各 skill の「想定 API call 数」を参照。

## Instructions

### 直接実行の canonical timing 契約

直接実行時の lease 取得・`plan` / `heartbeat`・`external-publish` 承認・resolver action 対応表・`record` / `release`、および `/wf-new --auto` からの実行文脈再利用は [`references/canonical-timing.md`](references/canonical-timing.md) に従う。

### 1. アクティブなコレクションの特定

- `collections/planning/` の `workflow-state.json` を探索
- 複数ある場合はユーザーに選択を促す
- 対象確定後、フェーズ処理へ進む前に骨格プリフライトを実行する（fail-loud、#1494）:

  ```bash
  uv run yt-collection-preflight <collection-dir-name>
  ```

  `[NG]`（`01-master/` 等の欠落）が報告されたら `uv run yt-collection-preflight <collection-dir-name> --fix` で補完してから続行する。欠落したまま後工程へ進むと `/music --master` / `/video --generate` がマスター音源の置き場を見失う

### 2. フェーズ別処理

`workflow-state.json::phase` に応じて対応する reference を読み、1 段だけ実行する。

| phase | 読む reference | 概要 |
|---|---|---|
| `prepared` | [`references/phase-prepared.md`](references/phase-prepared.md) | Suno / Lyria 段階的サポート、マスター音源検出（音源承認ゲート 2-B） |
| `mastered` | [`references/phase-mastered.md`](references/phase-mastered.md) | 尺確認・並列 A（動画 + 概要欄）・アップロード承認ゲート 3-B・初投稿プレイリスト初期化・公開 |
| `publishing` / `complete` | [`references/phase-publishing.md`](references/phase-publishing.md) | 途中エラー再実行リカバリ（`publishing`）と完了案内（`complete`） |

### 3. state ファイルの更新ルール

state を更新するのはメインエージェントだけとし、検証 PASS 後の制御面操作は owner CLI で `updated_at` と一体更新する。資産系だけを更新した場合は `touch` を使う。subagent が state を変更した場合は失敗として扱い、変更内容を確認してから同じステップを再実行する。スキーマ詳細は `.claude/skills/wf-new/references/schema.md` を参照。

## 障害時ガイダンス

各ステップは子スキルへ委譲する orchestration。失敗時は委譲先の障害が表面化する。

| 状況 | 兆候 | 対処 |
|---|---|---|
| 委譲先 skill の失敗 | 子 skill がエラー終了 | 各子 skill の「障害時ガイダンス」を参照して個別に対処 |

## Cross References

- 新規開始: `/wf-new`
- 進捗確認: `/wf-status`
