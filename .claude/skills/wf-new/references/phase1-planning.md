# Phase 1: 企画（自動実行 + 入力モードに応じた一時停止）

preselected batch plan entry（[preselected-batch-entry.md](preselected-batch-entry.md)）では manifest gate と 1 案への投影が Phase 1 の代わりになるため、この Phase 1 を実行しない。通常入口は以下を変更せず実行する。

```
Step 1（企画）を自動実行中...
```

1. **入力ファイルの予備確認** — メインは以下の候補だけを確認する。入力モード、JSON ペア、validator、stale 判定、自動更新、再検証は内部企画工程が一貫して確定する

| モード | 判定条件 | 内部企画工程の入力 |
|---|---|---|
| analytics mode | 同日付 report ペアの validator と鮮度判定が成功する | 日次収集データ + 構造化分析 JSON + ベンチマーク + config |
| benchmark fallback mode | 検証済み `reports/analysis_*.json` が存在せず、`data/benchmark_*.json` が存在する | ベンチマークデータ + config |
| minimal mode | 検証済み `reports/analysis_*.json` と `data/benchmark_*.json` がどちらも存在しない | `ttp_mode: false` はユーザー直接入力（テーマ / ジャンル / 雰囲気）+ config。`true` は `/channel-research --benchmark` を案内して停止 |

1-b. **蓄積 insights の収集（open エントリ、gate ではない）** — Phase 0 で `data/insights.jsonl` を最新化した後、入力モードの予備確認と合わせて、メインは同ファイルの存在を確認する。存在する場合は `uv run python3 .claude/skills/analytics/references/validate_insights.py data/insights.jsonl` が exit 0 であることを確認し、`jq -c 'select(.status == "open")' data/insights.jsonl` で open エントリだけを選別して Step 2 の内部企画工程への委譲プロンプトへ企画入力として渡す。Phase 1-b が担うのは蓄積済み insights の選別と受け渡しだけで、Phase 0 が委譲する `/analytics --flop` の学びの生成・検証や企画生成（内部企画工程のロジック）を再実装しない。

   - `data/insights.jsonl` が存在しない、validator が失敗する、または open エントリが 0 件の場合は、insights なしとして既存の analytics / benchmark fallback / minimal mode のフローを阻害せず継続する（前提ガードにしない。validator 失敗時は失敗内容を警告表示だけする）
   - Phase 1-b 自体は `/analytics --flop` を起動しない。Phase 0 が承認済み pending を全件委譲し、その成果物検証後に、ここでは還元済みエントリを読む。1-b の validator 警告、open 0 件時の継続、非 gate 性は変更しない

入力モード、JSON ペア検証、stale 判定、自動更新、再検証の完全な定義は [freshness-rules.md](freshness-rules.md)`::stale report の自動更新` を正とする。`.claude/skills/wf-new/references/collection-ideate.config.default.yaml` + `config/skills/collection-ideate.yaml` の deep-merge も内部企画工程に委譲し、ここでは判定ロジックや更新シーケンスを再定義しない。subagent が stale を検出した場合は SSOT の自動更新シーケンスを完了してから同日付ペア、validator、鮮度、入力モードを再判定し、成功時は中断せず同じ企画フローを続ける。skill 呼び出しまたは再検証に失敗した場合は、失敗した skill / 検証項目、理由、`/wf-new` を再実行できる再開条件を表示し、古い report を採用せず停止する。fresh / benchmark fallback mode / minimal mode では stale 更新用の Analytics skill を追加で呼ばない。`ttp_mode: false` の minimal mode ではテーマ / ジャンル / 雰囲気と、プレビューを生成する場合の候補・枚数・コスト承認を subagent が選択肢を返した後にメインが確定する。`true` の minimal mode では直接入力を確認せず、`/channel-research --benchmark` を案内して停止する。

2. **Agent ツールで内部企画工程を委譲** — [企画工程の契約](ideate.md) に従い、入力候補パス、`ttp_mode`、プレビュー生成条件、deep-merge 後の `preview.skip_cost_confirm`、1-b で選別した open insights（存在する場合）、現在の固定制約の入力候補（`config/channel/*.json` と規定文書の path）を列挙し、入力モード判定、SSOT に従う stale 自動更新、再検証、固定制約の解決、企画候補とプレビュー生成を同じ subagent 作業に実行させる。入力モードはメインが事前確定せず、subagent が再検証後の値を返す。`ttp_mode: false` の minimal mode だけで使う直接入力は、subagent が同 mode を返した後にメインが確認し、再開入力として渡す。AskUserQuestion と state 書き込みは禁止する。返却契約には、解決した規定一覧、候補ごとの適合結果・適用規定・適合根拠、候補文書の絶対 path を含める。`preview.skip_cost_confirm: false` でコスト承認が必要になった場合は生成せずメインへ返し、`true` なら生成条件と call 数を記録して確認なしで進める
   - analytics mode: 日次収集データ + 構造化分析 JSON + ベンチマークを基に分析 + ペルソナ別候補を生成
   - benchmark fallback mode: 自チャンネル分析をスキップし、ベンチマークデータ + config から初回候補を生成
   - minimal mode: テーマ / ジャンル / 雰囲気をユーザーに確認し、その直接入力 + config から初回候補を生成する既存挙動は `ttp_mode: false` の場合だけ適用。`true` は候補生成せず `/channel-research --benchmark` を案内して停止

メインが候補文書と、画像生成を実施した場合はプレビュー画像の存在を検証する。さらに、返された解決済み規定の全件に対して、必要数の全候補が PASS し、各候補に適用規定と適合根拠が保存されていることを確認する。未検証、FAIL、または候補文書・適合結果の期待成果物欠落時は理由と `/wf-new` の再開条件を表示し、候補を提示せず state を更新せず停止する。検証成功後だけ、入力モードと `config.workflow.wf_new.skip_plan_selection` で分岐する:

- `skip_plan_selection: true` かつ analytics mode / benchmark fallback mode: [collection plan documents](collection-plan-documents.md) のdraft pairを保存し、`yt-collection-plan-select --automatic` で推奨順1位を同じ確定ownerへ渡してから Phase 2 へ進む
- 未設定または `false`: 同referenceのdraft pairを保存し、通常入口・統合modeとも `yt-collection-plan-select --collection <collection-path>` で永続HTMLを開いて企画選択だけを求める。Web失敗からterminalへ自動fallbackしない
- minimal mode: `skip_plan_selection` の値に関係なく従来の直接入力確認を維持し、無人実行では `blocked` を記録する

いずれの分岐でもトラック数・音楽エンジンは確認せず、`config/channel/*.json` の設定に従う。

**エラーハンドリング:**
- analytics mode で内部企画工程がエラー → エラー内容を表示して中断。分析データの確認を案内
- benchmark fallback mode / minimal mode で内部企画工程がエラー → エラー内容を表示して中断。入力モード、`ttp_mode`、不足データを明示する。`ttp_mode: true` の minimal mode は再入力へ進めず `/channel-research --benchmark` を案内
