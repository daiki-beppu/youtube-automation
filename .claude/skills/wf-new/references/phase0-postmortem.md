# Phase 0: 直近サイクルの振り返り

Hard Gates 通過後、企画候補、preselected plan の初期化、任意のパイロット検証より前に、チャンネルルートで次を実行する。これは対象の列挙だけを行う read-only CLI であり、postmortem の分析ロジックを持たない。

```bash
uv run yt-postmortem-pending --json
```

JSON の `pending` と `unanalyzable` を次の順に処理する。CLI 自体が非 0 の場合は設定・入力エラーを表示し、collection を作成せず同じコマンドから再開できる状態で停止する。

1. `pending が 0 件`なら、`unanalyzable` の件数と reason ごとの内訳を 1 行で表示して Phase 0 を通過する。`unanalyzable` は停止理由にしない。reason は CLI の固定値 `upload_tracking_missing` / `video_id_missing` / `analytics_data_missing` / `video_not_in_analytics` をそのまま表示し、推測で補完しない。live collection がない新規チャンネルでは両方 0 件となり、表示だけで次へ進む。
2. pending が 1 件以上なら、メインが AskUserQuestion で対象 collection 名と pending 件数を提示する。選択肢は `実行する` / `今回はスキップ` の2択とし、前者だけが手順3へ進む。`今回はスキップ`では skip 理由と pending 件数を表示し、`postmortem.md` と `data/insights.jsonl` を変更せず、既存 open insights だけでパイロット確認と Phase 1 へ進む。
3. 実行の承認後、pending を JSON の出力順に、Agent ツールで canonical な `/analytics --flop <collection>` へ1件ずつ委譲する。並列 Agent は使わない。対象 collection の絶対 path、CLI が返した video_id、期待成果物の絶対 pathを渡す。subagent は `workflow-state.json` を書き込まず AskUserQuestion を実行しない。子 skill 固有の承認が必要になった場合は、subagent が選択肢と差分案を未適用で返し、メインが AskUserQuestion で確認して回答を同じ委譲へ戻す。初回の分析実行承認を別の変更承認として流用しない。症状判定、仮説検証、insights 還元、制作制約還流を `/wf-new` に複製せず、すべて `/analytics --flop` の責務に残す。
4. 各委譲の直後にメインが `collections/live/<collection>/20-documentation/postmortem.md` の実在と subagent の成功を検証する。失敗または欠落時は残りの pending を実行しない。失敗した collection 名、理由、同じ `/wf-new` を再実行すれば `yt-postmortem-pending` が完成済みを除外して最初の未完了 collection から再開することを表示して停止する。この停止では `uv run yt-init-collection` を実行せず、`collections/planning/`、`workflow-state.json`、`assets.*` を新規作成・更新しない。
5. 全件成功後、次の validator が exit 0 であることを確認する。非 0 なら理由と再開手順を表示し、Phase 1 へ進まず、企画・collection state を作成しない。exit 0 の場合だけパイロット確認と Phase 1 へ進む。

```bash
uv run python3 .claude/skills/analytics/references/validate_insights.py data/insights.jsonl
```

無人実行（`/wf-new --auto` の自己委譲、`scheduled_automation` など）で pending が 1 件以上あり AskUserQuestion を利用できない場合は、承認を省略しない。collection 未確定の canonical timing 契約（[canonical-timing.md](canonical-timing.md)）に従い、pending 件数を含む reason で `record-bootstrap --status blocked` を記録し、Phase 1 や `yt-init-collection` へ進まず停止する。対話でのスキップは postmortem を完了扱いにせず、次回も CLI が同じ pending を返す。実行済み collection は postmortem の実在によって列挙から外れるため、Phase 0 は再実行しても完了成果物を再生成しない。

Phase 0 は対象列挙、実行承認、順次委譲、成果物検証、停止判断だけを所有し、学びの生成・検証を再実装しない。
