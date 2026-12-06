# `mastered` → 公開フロー（アップロード承認ゲートあり）

以下を一気通貫実行する。実作業は subagent、成果物検証と各ステップ完了時の `workflow-state.json` 更新はメインが担当し、途中で中断しても同じ状態から再開できる。

0. `01-master/<assets.master_audio>` を ffprobe し、`config.audio.target_duration_min` / `target_duration_max` と比較する。この確認は全尺動画を生成する Agent 1 の起動前に行う。目標外なら実尺と目標尺を提示して AskUserQuestion で例外承認を取り、承認時は owner token に保存して再 plan する。却下時は動画を生成せず blocked で終了する。

   ```bash
   uv run python "$STATE_SCRIPT" approve --channel-dir . --token <token> --approval duration-outside-target
   uv run python "$STATE_SCRIPT" plan --channel-dir . --collection <fixed-name> --token <token>
   ```

1. **並列 A**（2 Agent 同時起動）:
   - Agent 1: 対象 collection、`01-master/<assets.master_audio>`、`10-assets/main.png/jpg` または `loop.mp4` を入力に Skill `/video --generate` の Subagent Contract を実行。thumbnail skill-config も渡し、`textless.enabled: false` の共有 `main.jpg` を textless 再生成へ戻さない。期待成果物は `01-master/*.mp4`。返却には同じ生成実行で解決した背景経路、effect、overlay、Full output outlookを含める
   - Agent 2 の起動前に、メインが `/video --describe` の重複トラック名を検出し、必要な表示名 mapping を確定するが、まだ `apply_track_display_names()` は呼ばない。その mapping、planning / localization、skill-config、benchmark 入力を列挙し、Agent 2 には `/video --describe` の Step 1 から品質チェック、`yt-title-duplicate-check`、検証済み `20-documentation/descriptions.json` + 同 basename HTML 保存までを実行させる（pair 公開は `yt-document-migrate --no-project` を使う）。`apply_track_display_names()` と `workflow-state.json` の `assets.description` 更新は実行させない
   - 両 Agent とも state は入力確認に必要な範囲だけ読み、書き込まず、AskUserQuestion を実行しない。片方でも失敗または成果物欠落なら state を更新せず停止する
2. 並列 A 完了後:
   - メインが両成果物の存在と `phase: "mastered"` との整合を確認する
   - HTML生成直後、メイン（親 orchestrator）は `descriptions.html` の絶対pathをユーザーが開けるMarkdown linkで提示し、title、概要欄、tag、localizationを確認対象として要約する。自動進行でもこのlinkと要約を完了報告へ残す。`skip_upload_approval = false` では、この概要欄確認を後述のアップロード承認ゲート 3-B に含め、確認完了まで `assets.description` と phase を更新しない
   - PASS 後だけ、メインが Agent 1 の解決済み表示値を `/video --generate` の `master-video-review.md` に従ってfull reviewへ渡す。probe・digest・承認成功時に同CLIが `assets.master_video` を確定する。`skip_upload_approval = false` なら、ここでアップロード承認ゲート 3-B を先に実行し、承認後だけこの項目の残りへ進む。次に確定済み表示名 mapping を `apply_track_display_names()` で永続化し、概要欄完了を正準キー `assets.description` へ保存する `set-description-generated true` owner CLI を実行してから、次の owner CLI で phase と `updated_at` を一体更新する

     ```bash
     uv run yt-workflow-state --collection "$COLLECTION_DIR" set-phase publishing
     ```
3. **アップロード承認ゲート 3-B（`skip_upload_approval = false` のとき）**:
   - Step 2 から呼ぶゲートであり、承認されるまで `assets.description` と phase は `mastered` のまま保持する
   - full review PASS 後、ユーザーに公開方法を提示する前に必ず `uv run yt-upload-collection --plan [-c <collection-name>] [--allow-duration-outside-target]` を実行し、`config/schedule_config.json` / `config/channel/youtube.json` を反映した実際の公開タイミングを確定する
   - resolver の `allow_duration_outside_target` が true の場合は、アップロード承認ゲートの plan に `--allow-duration-outside-target` を渡す。false の場合は渡さない。会話上の承認だけからフラグを組み立てず、owner 管理の attempt context を正とする
   - plan 結果が `📅 公開設定: 非公開でアップロード（即時公開は行いません）` の場合は、予約設定または YouTube Studio での手動公開を案内する。`📅 公開設定: 限定公開 (unlisted)` / `📅 公開設定: 非公開 (private)` が出た場合は、その公開範囲でアップロードされることを AskUserQuestion の文面に含める。`📅 公開予定: <日時>` が出た場合は「今アップロード → `<日時>` に自動で一般公開」と、実際の予約時刻を AskUserQuestion の文面に含める
   - `/publish --upload` を呼ぶ前に AskUserQuestion で「YouTube にアップロード + live 移行してよいか」を確認する。このとき、plan 結果に基づく公開タイミングまたは公開範囲（非公開アップロード / 限定公開 / 非公開 / 予約公開日時）を必ず明示する
   - 承認されたら次ステップへ進む。却下されたら `phase` を `mastered` のままにして停止し、ガイダンス「準備が整ったら `/wf-next` を再実行してください」を表示
   - `skip_upload_approval = true` のときは確認なしでそのまま進む
4. **初投稿プレイリスト初期化**:
   - `config/channel/playlists.json` が存在する場合、Skill `/publish --playlist` で `uv run yt-playlist-status` を実行する
   - `playlist_id` 未設定の `(未作成)` がある場合は、`uv run yt-playlist-manager --init --dry-run` を表示し、ユーザー確認後に `uv run yt-playlist-manager --init` を実行してから `/publish --upload` へ進む
   - この確認は `skip_upload_approval` とは別の playlist 作成ゲート。`skip_upload_approval = true` でも、YouTube 上の playlist 作成と `config/channel/playlists.json` 書き戻しを伴うため未作成 playlist がある場合は確認を省略しない
   - ユーザーが playlist 初期化を却下した場合は `/publish --upload` を実行せず停止し、`/publish --playlist` で初期化してから `/wf-next` を再実行するよう案内する
   - これは YouTube 上の playlist 作成と `playlist_id` 書き戻しが目的。初回動画の追加は次の `/publish --upload` 内部の自動 assign (`assign_video()`) に任せる
   - `config/channel/playlists.json` が無い、または全 playlist に `playlist_id` がある場合はスキップ
5. **順次**: Agent ツールで subagent を起動し、対象 collection、動画、thumbnail、description を明示して Skill `/publish --upload` の Subagent Contract の `plan` / preflight だけを実行させる。state / tracking 更新と実アップロードは実行させない
   - resolver の `allow_duration_outside_target` が true の場合は、subagent の plan / preflight とメインの実 CLI の両方へ `--allow-duration-outside-target` を渡す。false の場合は渡さない。会話上の承認だけからフラグを組み立てず、owner 管理の attempt context を正とする
   - メインが完了報告の動画・メタデータパスと plan 結果を実ファイルおよび Step 3 の承認済み公開条件と突合する。不整合なら state を更新せず停止する
   - PASS 後、メインが `uv run yt-upload-collection [-c <collection-name>] [--allow-duration-outside-target]`（release 型は `uv run yt-upload-auto`）を実行する。実 CLI が upload tracking、state 更新、collection 型の planning → live 移行を一体で行うため、メインは同じ変更を手作業で重ねない
   - 実行後、メインが `20-documentation/upload_tracking.json`、対象動画、移動先 collection の state に記録された `upload.video_id` / `upload.video_url`、`stage: "live"`、`phase: "complete"` を検証する。いずれかが欠落・不整合なら完了扱いにしない
