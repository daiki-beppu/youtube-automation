# `publishing` リカバリと `complete` 完了案内

## `publishing` → リカバリ（途中エラー再実行）

メインが `assets` フラグと実ファイルを突合して未完了ステップを特定し、同じ subagent 委譲から再実行する。
- `assets.master_video = null` → [`references/phase-mastered.md`](phase-mastered.md) の並列 A から
- `upload.video_id = null` → 初投稿プレイリスト初期化ゲート（`uv run yt-playlist-status` → 必要なら `--init --dry-run` → 確認後 `--init`）を通してから `/publish --upload` へ進む
- `upload.video_id != null` かつ phase / stage / live 移動が未完了 → `20-documentation/upload_tracking.json` が schema v3、全体と Complete Collection の status が `completed`、video ID が state と完全一致する場合だけ、remote upload と playlist assign を skip する。planning 側 collection を同名の `collections/live/` へ移動（同名 live が既にあれば停止）し、移動後の絶対 path で `COLLECTION_DIR` を固定し直して次の owner CLI を順に実行する。tracking 欠落・不一致なら `upload_state_inconsistent` で停止し、upload を再実行しない

  ```bash
  uv run yt-workflow-state --collection "$COLLECTION_DIR" set-stage live
  uv run yt-workflow-state --collection "$COLLECTION_DIR" set-phase complete
  ```

## `complete` → 完了案内

```
全工程完了済みです。
- `/analytics --analyze` で初週パフォーマンスを確認してください（T+7日後推奨）
```
