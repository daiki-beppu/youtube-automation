---
name: wf-new
purpose: 進める
description: "Use when 新規コレクション制作を立ち上げるとき、--auto で公開後処理まで継続するとき、--batch で複数コレクションを一括企画するとき、または --schedule で定期実行を設定・確認・停止するとき。「新しいコレクション始めたい」「制作を最初から最後まで」「複数コレクション制作」「定期実行」「スケジュール設定」で発動。一段だけ進める場合は /wf-next"
---

## 前後工程

- `前工程`: `/setup --channel`, `/setup`
- `後工程`: `/wf-next`, `/music --generate`, `/publish`, `/analytics`
- `委譲先`: `/analytics --flop`, `/analytics`, `/thumbnail`, `/music --prompt`, `/music --generate`, `/thumbnail --loop`, `/music --master`, `/wf-next`, `/publish`

## 成果物

- `書き込む`: `.automation-run/history.json`, `config/channel/workflow.json`, `reports/wf-new-batches/<batch-id>/plan-manifest.json`, `reports/wf-new-batches/<batch-id>/batch-ledger.json`, `reports/wf-new-batches/<batch-id>/contact-sheet.png`, `data/insights.jsonl`, `collections/live/<id>/20-documentation/postmortem.md`, `collections/<id>/workflow-state.json`, `collections/<id>/20-documentation/plan_proposals.{json,html}`, `collections/<id>/20-documentation/thumbnail-prompts.md`, `collections/<id>/20-documentation/suno-patterns.yaml`, `collections/<id>/10-assets/thumbnail.jpg`, `collections/<id>/10-assets/main.png`, `collections/<id>/10-assets/main.jpg`, `collections/<id>/10-assets/loop.mp4`
- `読み込む`: `config/channel/*.json`, `config/localizations.json`, `data/analytics_data_*.json`, `data/benchmark_*.json`, `reports/analysis_*.json`, `data/insights.jsonl`, `collections/live/<id>/20-documentation/upload_tracking.json`, `collections/<id>/workflow-state.json`, 検証済み `collections/<id>/20-documentation/suno-prompts.json`, `collections/<id>/20-documentation/community-post.txt`, `pinned_comment_history.json`

## モード判定

`$ARGUMENTS` から排他 mode の `--auto`、`--batch`、`--schedule` を完全一致で抽出し、その合計個数を最初に数える。前方一致は禁止し、通常入口の preselected 引数 `--batch-id` / `--plan-id` は `--batch` として数えない。

- 2 個以上なら排他違反として停止し、1 つだけ指定するよう促す。state・lease・成果物は一切変更しない
- 1 個なら対応する reference を読み、その mode だけを実行する。残りの引数はその mode の引数として扱う
- 0 個なら従来の通常入口（新規コレクション立ち上げ）をそのまま実行する

| mode | 読む reference |
|---|---|
| `--auto` | `references/auto.md` |
| `--batch` | `references/batch.md` |
| `--schedule` | `references/schedule.md` |

`--schedule` の実行場所は能力ベースで判定する。local の本来条件は**人間のブラウザ工程（Suno UI）**だけで、企画・プロンプト作成と軽量レジームのメディア・公開工程は cloud とする。基盤制約による暫定例外として、`overlays.enabled: true` の重量レジームだけはメディア工程から publishAt upload まで local とする。OAuth、ffmpeg、ローカルファイルの存在自体は local の理由にしない。詳細と判定 CLI は `references/schedule.md` を正とする。

## 修飾フラグ

| flag | 対象 mode | 用途 |
|---|---|---|
| `--count <N>` | `--batch` | 2 件以上の初回 batch を開始する |
| `--resume <batch-id>` | `--batch` | 中断済み batch を再開する |

## Overview

新コレクション開始オーケストレーター。フラグなしの通常入口は Hard Gates 後の Phase 0 で未 postmortem を全件振り返ってから、[`references/ideate.md`](references/ideate.md) の企画工程へ進む。通常は Phase 0 の実行確認 + 企画選択 + サムネイル承認で一時停止する。Phase 0 に pending がなければ最初の確認は省略し、`workflow.wf_new.skip_plan_selection: true` の analytics mode / benchmark fallback mode では企画選択だけを自動化する。
`/wf-new --auto` から同一 SKILL.md の通常入口へ入った場合も既存 gate と完了条件を維持し、auto mode 側で工程を再実装しない。新規初期化後は作成した collection 名を返し、同じ run 内の再評価へ接続する。
`image_generation.auto_selection.enabled: true` かつ `mode: full` のチャンネルでは、サムネイル工程のテーマ確認・生成可否・textless 背景承認・候補承認を省略する。`planning-preview.png` があればそれを無人で最終サムネイルへ確定し、無ければ企画で確定した theme を `/thumbnail` へ渡して無人で確定する。
Suno チャンネルではプロンプト生成後、`.claude/skills/extension/references/serve.md` の `--suno` 契約を直接読んで server の再利用または起動と疎通確認まで行い、続きは `/music --generate` が browser use で Suno タブ上の拡張 overlay を操作できる状態にする。
minimal mode では企画候補生成前にテーマ / ジャンル / 雰囲気の直接入力確認が追加される既存挙動を、`ttp_mode: false` の場合だけ適用する。`true` の場合は `/channel-research --benchmark` を案内して停止する。
アナリティクス未収集の新チャンネルでも、ベンチマークから初回企画を開始する。`ttp_mode: false` の場合だけ、ベンチマークも無ければユーザー直接入力を使う。
新規チャンネルの初回制作では、本制作 state を作る前に任意のパイロット検証を実施済みか確認し、未実施でもユーザーがスキップを選べば通常フローへ進める。

> **このセッションで初めて `/wf-*` を呼ぶ場合は、先に [`docs/workflow-cheatsheet.md`](../../../docs/workflow-cheatsheet.md) の判定フローを 1 回だけユーザーに提示すること**。

## 前提

以下を確認し、満たさなければ前工程を案内して停止する（機械的な停止条件は直下の Hard Gates が正）:

- `config/channel/` が存在しない場合は `/setup --channel` を案内して停止する
- `config/channel/` が存在しても `load_config()` が失敗する場合は `/setup --import` を案内して停止する
- `/setup` が完了していること（ffmpeg / uv / automation パッケージ / OAuth）。未完なら `/setup` を案内して停止する
- Suno チャンネルで `/music --prompt` を呼ぶ場合は、collection の確定企画と書き込み先 `20-documentation/suno-patterns.yaml` を明示する。channel config と `suno_preset` は fallback / 推奨入力として扱う（詳細は Hard Gates 3）

## Hard Gates

`/wf-new` は以下の前提を最初に確認し、1 つでも満たさなければ停止する。満たすまで後続 Step へ進まない。

1. **channel config gate**: `config/channel/` が存在し、`load_config()` でロードできること。
   - 存在しない場合は `/setup --channel` を案内して停止する。
   - `load_config()` が失敗する場合は `/setup --import` を案内して停止する。
   この状態では内部企画工程、`/thumbnail`、`/music --prompt`、`/music --generate` を呼ばない。
2. **前提未達時の state 変更禁止**: channel config gate で停止した場合、`uv run yt-init-collection` を実行しない。`collections/planning/`、`workflow-state.json`、`assets.*` を新規作成・更新しない。
3. **Suno collection Style boundary**: Suno チャンネルで `/music --prompt` を呼ぶときは、対象 collection の絶対 path、確定企画、theme、書き込み先 `20-documentation/suno-patterns.yaml` を subagent へ渡す。collection 固有の `genre_line` / `exclude_styles` / `style_variants` / `vocal_gender` は同ファイルの root に書き、共有 `config/skills/music.yaml::prompt` を書き換えない。root に無い値だけが channel config へ fallback する。`suno_preset` は推奨入力であり、不在だけを理由に停止しない。利用可能なら TTP 根拠として渡し、無ければ `/music --prompt` が確定企画と制約から collection-local Style を設計する。`assets.music_prompts = true` は subagent 報告だけで更新せず、成果物、`yt-suno-verify`、semantic review をメインが検証した後に限る。
4. **analytics input gate**: 入力モード判定、同日付 JSON、validator、stale 判定、自動更新、再検証は `references/freshness-rules.md::stale report の自動更新` に一元化する。メインは判定ロジックを再定義せず、stale 判定や AskUserQuestion を先行実行しない。subagent が stale を検出した場合は、同 SSOT が返す自動更新シーケンスを同じ subagent 作業内で順次実行し、全呼び出し成功後に入力モード判定を先頭からやり直す。`yt-doctor` の `analytics_report` は予備確認にだけ使い、analytics mode の最終判定には使わない。
5. **subagent state boundary**: 各フェーズの生成処理は Agent ツールで subagent へ一作業ずつ委譲する。Phase 2c の thumbnail / music が両方未完了の場合だけは、独立した 2 call を同じ message で同時起動する。Phase 2c それ以外と他 phase は一作業ずつ順次委譲する。subagent は `workflow-state.json` を書き込まず AskUserQuestion を実行しない。メインエージェントだけが承認、成果物検証、`assets` 更新と、owner CLI による制御面更新を行う。
6. **failure boundary**: subagent の失敗、期待成果物欠落、現在の phase との不整合時は state を更新しない。同じ未完了ステップから再実行できる状態で停止する。Phase 2c の thumbnail / music だけは独立 branch とし、[`references/phase-2c-artifact-contract.md`](references/phase-2c-artifact-contract.md) の実成果物検証に成功した側だけを反映して、失敗側だけを再開する。
7. **thumbnail full-mode gate**: `.claude/skills/thumbnail/config.default.yaml` と、存在する場合は `config/skills/thumbnail.yaml` を読み、deep-merge 後の `image_generation.auto_selection.enabled` / `mode` を Phase 2c より前に確定する。`enabled: true` かつ `mode: full` のときだけ Phase 2c のサムネイル AskUserQuestion をすべて省略する。mode 未設定は `selection_only` として扱い、従来の候補承認だけを省略する。full で生成・QA・自動選択に失敗した場合は state を更新せず `/thumbnail` の「full モード失敗時の手動切替」を表示して停止する。
8. **企画選択 skip gate**: `load_config()` の `config.workflow.wf_new.skip_plan_selection` を Phase 1 より前に確定する。`true` かつ analytics mode / benchmark fallback mode のときだけ、内部企画工程が返した推奨順 1 位を自動採用できる。minimal mode のテーマ / ジャンル / 雰囲気入力は省略せず、無人実行では `blocked` とする。
9. **preselected manifest gate**: `--batch-id` / `--plan-id` を受け取った場合は [`references/preselected-batch-entry.md`](references/preselected-batch-entry.md) の opt-in 契約を state mutation 前に通す。不正な manifest を通常の Phase 1 へ fallback させない。
10. **channel constraint verification gate**: 通常入口では内部企画工程（[references/ideate.md](references/ideate.md)）が現在のチャンネル規定を固定制約として解決し、候補ごとの適合結果を返すこと。未検証、FAIL、または適合結果を含む期待成果物欠落時は候補を提示・自動採用せず、state を更新せず停止する。規定の解決・候補検証ロジックは `references/planning-rules.md` に一元化し、メインで再定義しない。

委譲時は入力パス、実行作業、期待成果物、禁止事項、完了報告形式をすべて具体値で埋める。成果物は絶対パスで受け取る。

### workflow-state 制御面の更新境界

対象 collection を確定したら、その絶対 path を `COLLECTION_DIR` として固定する。メインも制御面キー (`phase` / `stage` / `upload` / `updated_at`) を Edit / Write で直接変更しない。`phase` / `stage` / `upload` は必ず `uv run yt-workflow-state --collection "$COLLECTION_DIR" ...` を使い、各更新と同じ owner lock 内で `updated_at` も更新させる。制御面を変えず時刻だけ更新する必要がある場合は `uv run yt-workflow-state --collection "$COLLECTION_DIR" touch` を使う。CLI が非 0 の場合は state 更新失敗として停止し、後続へ進まない。

資産系キー (`assets.*` / `planning.*`) も直接変更せず、`set-asset` / `set-planning` を使う。共通の文書 writer や owner reference script が state を更新済みの場合は、同じ変更を CLI で重ねない。

## When to Use

| 状況 | 使う？ |
|---|---|
| 制作中コレクションが無い + 新しく始めたい | ✅ 使う |
| 「次なに作る？」とだけ聞かれた（企画候補が未確定） | ✅ 通常入口の gate 通過後、[内部企画工程](references/ideate.md) に委譲して候補を出す |
| 既存コレクションを次工程へ進めたい | ❌ `/wf-next` を使う |
| 進捗だけ知りたい | ❌ `/wf-status` を使う |

`/wf-new` は `workflow-state.json` を **新規作成し自動更新する**。ユーザーが手で編集してはいけない（[扱い基準](../../../docs/workflow-cheatsheet.md#workflow-statejson-の扱い)）。

## 想定 API call 数

| API | call 数 / 実行 | 変動要因 |
|---|---|---|
| Phase 0 の `/analytics --flop` 委譲 | Vertex AI 0 call（ローカル CLI + agent 推論のみ） | pending 件数 |
| 直接実行 CLI（yt-init-collection / yt-populate-scene-phrases / yt-collection-preflight / yt-collection-serve） | 0 call（ローカル処理のみ） | — |
| 内部企画工程（YouTube Data 数 units + Analytics、任意で Gemini） | 1 回分 | 企画プレビュー画像の実施有無 |
| 委譲先 /thumbnail（Gemini 画像生成 + Vision） | 1 回分 | 候補枚数 / 再生成回数 |
| 委譲先 /thumbnail --loop（Veo 3.1） | 1 call | `enabled: true` のチャンネルのみ。/music --generate は本スキルでは設計のみで実行は /wf-next |

- 上限 / 承認: 課金はすべて subagent 委譲先で発生するため、各委譲先 skill の「想定 API call 数」と承認ゲートに従う。各 skill-config で明示 opt-in された skip は承認済み設定として扱い、call 数・生成条件を成果物へ残す。

## Instructions

`/wf-new` は「順番にスキルを呼ぶ」ための薄いオーケストレーターである。各工程の詳細ロジックは子スキルへ寄せ、ここでは呼び出し順、停止点、成果物確認、`workflow-state.json` 更新だけを持つ。

定期的なデータ収集は `/analytics --collect`（`uv run yt-analytics` のラッパー）が担当し、通常時は workflow から呼び出さない。stale report の自動更新時だけは `references/freshness-rules.md` が指定するシーケンスに従って subagent が呼び出す。必要に応じた cron / launchd 登録はユーザー側の運用とする。テーマは企画の結果で決定されるため、最初に手入力しない。

### 直接実行の canonical timing 契約

フラグなしで直接呼んだ場合の lease 取得・`plan` / `heartbeat`・`record-bootstrap` / `record`・`release`、および `/wf-new --auto` からの実行文脈再利用は [`references/canonical-timing.md`](references/canonical-timing.md) に従う。

### 呼び出しルール

- **順次実行 + Phase 2c 限定例外**: 子スキルは必ず上から順に呼び、Agent ツールで起動する subagent も一作業ずつ呼ぶ。唯一、Phase 2c で thumbnail / music が両方未完了の場合は 2 call を同じ message で同時起動する。それ以外は Phase 2c の片側再開を含め、一作業ずつ順次実行する
- **責務分離**: 子スキルの内部手順を `/wf-new` で再実装しない。必要な前提チェックだけを行い、失敗時は子スキルの障害時ガイダンスへ誘導する
- **停止点**: user 入力で止めるのは原則として (1) Phase 0 の pending 分析承認 (2) 企画選択 (3) サムネイル承認。pending 0 件では (1)、`workflow.wf_new.skip_plan_selection: true` の analytics mode / benchmark fallback mode では (2)、thumbnail の `mode: full` では (3) を省略する。minimal mode の直接入力確認は `skip_plan_selection` の対象外で、`ttp_mode: true` なら `/channel-research --benchmark` の案内で停止する
- **状態更新**: メインが期待成果物を実ファイルで検証した後だけ `workflow-state.json` の該当 `assets` を更新し、直後に owner CLI の `touch` で `updated_at` を更新する。subagent とユーザーには編集させない
- **再開性**: 途中失敗時は完了済み成果物を再生成せず、未完了ステップから再開できるように次に呼ぶ skill / CLI を明示する

### 実行シーケンス

| 順番 | 呼び出し先 | `/wf-new` の責務 | 主な成果物 |
|---|---|---|---|
| 0 | `yt-postmortem-pending` → subagent: `/analytics --flop` | 未 postmortem を列挙し、承認後に全件を直列委譲して成果物と insights を検証 | live の `postmortem.md`, `data/insights.jsonl` |
| 1 | subagent: 内部企画工程（`references/ideate.md`） | 入力モード候補を渡し、成果物検証後にメインが企画選択で停止 | 選択企画、プレビュー画像 |
| 2 | `uv run yt-init-collection` | 選択企画から collection dir と初期 state を作る | `workflow-state.json` |
| 3 | `uv run yt-populate-scene-phrases` | 多言語チャンネルの scene phrases を初期化 | `scene_phrases` |
| 4 | Phase 2c initial dispatch: thumbnail + music | preview status を固定し、両方未完了なら thumbnail branch と `/music --prompt` または `/music --generate` branch の exactly two Agent calls を同時起動する | `10-assets/thumbnail.jpg` または候補、Suno prompts または Lyria 設計 |
| 5 | Phase 2c join + quality gate + textless subagent | 両初期 Agent を join し、メインが thumbnail の承認・QA・textless 確定と両 branch の成果物検証、直列 state 適用を行う。片側再開では未完了側だけを委譲する | `10-assets/thumbnail.jpg`, `10-assets/main.png/jpg`, music prompts |
| 6 | subagent: `/thumbnail --loop` または静止背景運用 | `loop-video.enabled=true` なら生成を委譲しメインが検証。`enabled=false` なら Veo を呼ばず、メインが既存 textless `main.png/jpg` を静止背景として使う | `10-assets/loop.mp4` または textless `10-assets/main.png/jpg` |
| 7 | `extension/references/serve.md`（Suno のみ） | 共有契約を直接読み、server 再利用または起動と疎通確認を行う | `http://localhost:<PORT>` |

`/music --generate` の Chrome 操作と `/wf-next` は `/wf-new` 内では実行しない。`/wf-new` は Suno 用 server 起動までを担い、次工程として `/music --generate` の browser use 主導フローを案内する。

### Preselected batch plan entry（opt-in）

`--batch-id <batch-id> --plan-id <plan-id>` が明示された場合は、Phase 1 の代わりに [`references/preselected-batch-entry.md`](references/preselected-batch-entry.md) を読み、manifest 検証と 1 案への投影を state mutation 前に通す。

### Phase 0: 直近サイクルの振り返り

Hard Gates 通過後、パイロット検証確認と企画生成より前に [`references/phase0-postmortem.md`](references/phase0-postmortem.md) を読み、未 postmortem の列挙・承認・順次委譲・insights 検証を完了する。

### 任意: パイロット検証確認

Phase 0 通過後、Phase 1 の企画生成に入る前に [`references/pilot-check.md`](references/pilot-check.md) を読み、初回制作前のパイロット検証を確認する（任意・必須 gate ではない）。

### Phase 1: 企画（自動実行 + 入力モードに応じた一時停止）

preselected batch plan entry 以外の通常入口では [`references/phase1-planning.md`](references/phase1-planning.md) を読み、入力ファイルの予備確認、蓄積 insights の選別、内部企画工程（[`references/ideate.md`](references/ideate.md)）への委譲、適合結果検証、企画選択（自動または永続 HTML）を実行する。

### Phase 2: 選択後の順次オーケストレーション

ユーザー選択または設定による自動選択で企画が確定したら、[`references/phase2.md`](references/phase2.md) を読み、記載された 2a / 2b / 2c / 2e / 2f / 2g を上から順に実行する。

cloud planning runner から scope の停止指示が付いている場合だけ、同 reference の cloud 専用契約を優先する。企画と engine 別 prompt の検証済み pair、`planning.generated = true`、`assets.music_prompts = true` を確定した時点で `phase = "planning"` のまま完了し、Vertex AI 経路では ADC を使う thumbnail / loop-video と `set-phase prepared` は local 再開へ残す。

完了条件は、成果物を検証したメインが次の owner CLI を実行し、再読込で `phase = "prepared"` を確認してから 2g の完了ガイダンスを表示すること。

```bash
uv run yt-workflow-state --collection "$COLLECTION_DIR" set-phase prepared
```

Suno helper server の起動・疎通確認に失敗しても、CLI で検証・更新済みの `phase = "prepared"` は維持し、再実行手順を案内して `/wf-new` 自体は完了扱いにする。

## 障害時ガイダンス

| 状況 | 兆候 | 対処 |
|---|---|---|
| GCP ADC 未取得/失効 | `ConfigError` / ADC 認証エラー | `gcloud auth application-default login`（必要なら `set-quota-project`）を再実行 |
| Vertex AI rate | HTTP 429 | 時間を置いて再実行。並列実行を避け順次処理する |
| API 障害 / サービス停止 | HTTP 503 / タイムアウト | Google Cloud（Vertex AI）のステータスを確認し、時間を置いて再実行 |
| 委譲先 skill の失敗 | 子 skill がエラー終了 | 各子 skill の「障害時ガイダンス」を参照して個別に対処 |

## Cross References

- 企画生成: `references/ideate.md`（内部企画工程）
  - 蓄積 insights: `data/insights.jsonl` の open エントリ（書き手は `/analytics --analyze`、`/analytics --flop`、`yt-experiment judge`、schema は `.claude/skills/analytics/references/insights-entry.schema.json` が単一ソース）を `source` にかかわらず Phase 1 で選別して渡す。無ければ渡さずに続行
  - analytics mode: validator 成功済みの同日付 `reports/analysis_*.json` / `.html` ペア + ベンチマーク + config を使用し、AI入力は JSON に限定
  - benchmark fallback mode: `data/benchmark_*.json` + config のみで初回企画を生成
  - minimal mode: `ttp_mode: false` はユーザー直接入力（テーマ / ジャンル / 雰囲気）+ config のみで初回企画を生成。`true` は `/channel-research --benchmark` を案内して停止
- サムネイル生成: `/thumbnail` スキル
- ループ動画生成: `/thumbnail --loop` スキル
- 音楽プロンプト生成: `/music --prompt` スキル
- 音楽: `/music --generate` スキル（Suno UI への連続注入 + playlist 一括追加 / 音楽プロンプト設計 + Lyria 3 API 呼び出し）
- 後続ステップ管理: `/wf-next`
- 進捗確認: `/wf-status`
