# `prepared` → 段階的サポート

完了済みの素材と音楽エンジンを確認し、未完了の作業を案内・実行。

## Suno パス

1. `assets.music_prompts = true` + `assets.raw_master = null`:
   - `workflow-state.json::planning.music.suno_playlist_url` の記録有無と `02-Individual-music/` の音声ファイル（mp3 / m4a / wav）実在を確認する
   - **`02-Individual-music/` に音声ファイルが 1 件以上存在（URL 記録の有無は問わない）**:
     - AskUserQuestion による URL 入力はスキップする。title list は `/music --master` Step 1.6 がローカルファイル名から自動復元するため playlist URL は不要。メインが `/music --master` の dry-run / Step 5.1 以外の検証ゲートを実行し、選曲・混入許容・over-max 例外などの承認分岐をすべて解決する。ラウドネス全曲走査は subagent 内の Step 5.1 で1回だけ行う
     - Agent ツールで subagent を起動し、対象 collection、（記録があれば）playlist URL、承認済み選択条件を入力として `/music --master` の Subagent Contract を実行させる。`workflow-state.json` 更新と雨レイヤー後処理は実行させない
     - 期待成果物 `01-master/master.*`、`01-master/.selection.log`、`01-master/.loudness-receipt.json` の存在をメインが確認する。`yt-raw-master-check --apply --loudness-receipt <receipt>` で receipt と現在の collection / 入力 SHA-256 / 閾値 / PASS 判定を検証する。この CLI が `assets.raw_master` と `updated_at` を owner 経由で更新するため、`yt-workflow-state` で重ねて更新しない。検証時に FFmpeg の全曲走査を再実行しない。雨レイヤーが有効なら、その後にメインが `/music --master` Step 5.6 を実行し、出力と state を再検証する
     - ガイダンス: 「raw master をミキシング+マスタリングし、最終マスターを 01-master/ に配置後、`/wf-next` を再実行してください」
     - **ここでフロー停止**
   - **URL 記録済みだが `02-Individual-music/` に音声ファイルが無い**:
     - URL 再入力は要求せず、「ダウンロードが完了していない可能性があります。`/music --generate` を再開するか手動でダウンロードしてから `/wf-next` を再実行してください」を表示
     - **ここでフロー停止**（`/music --master` は自動実行しない）
   - **URL 未記録（キー自体が無い、または `null`）かつ `02-Individual-music/` に音声ファイルも無い**:
     - ユーザーにプレイリスト URL を AskUserQuestion で取得
     - URL 取得後、上記と同じくメインが `/music --master` の承認分岐を解決し、Agent ツールで Subagent Contract を委譲する
     - メインが `01-master/master.*`、`01-master/.selection.log`、`01-master/.loudness-receipt.json` を検証し、上記と同じ receipt 付き `yt-raw-master-check --apply` を実行する。この CLI が owner 経由で state を更新するため重ねて変更しない
     - ガイダンス: 「raw master をミキシング+マスタリングし、最終マスターを 01-master/ に配置後、`/wf-next` を再実行してください」
     - **ここでフロー停止**

## Lyria パス

1. `assets.music_prompts = true` + `assets.raw_master = null`:
   - Agent ツールで subagent を起動し、対象 collection と theme を入力に `/music --generate <theme>` の Lyria 3 API セグメント生成だけを実行させる（最大 ~184 秒/リクエスト）。state 書き込みと承認取得は禁止する
   - 委譲前に期待する `02-Individual-music/` の音声ファイルと `01-master/` の raw master パスを列挙する。メインが実在を確認し、成功時だけ生成ファイル名を JSON string として `yt-workflow-state --collection "$COLLECTION_DIR" set-asset raw_master <json-value>` へ渡す
   - ガイダンス: 「生成されたセグメントをミキシング+マスタリングし、最終マスターを 01-master/ に配置後、`/wf-next` を再実行してください」
   - **ここでフロー停止**

## マスター音源検出（音源承認ゲート 2-B）

2. `assets.raw_master != null` + `assets.master_audio = null`:
   - **判定・state 更新は共通 review lifecycle の `yt-master-audio-review` を使う**。このCLIは worktree/main の候補へ `source:filename` IDを付け、固定名 `tmp/reviews/master-audio.html` に標準audio playerと検査情報をatomic生成する。HTMLは表示専用で、任意path・command・state patchを受け付けない。

     ```bash
     SKIP_MANUAL_MASTERING="$(python3 -c 'from youtube_automation.configuration import load_config; print(str(load_config().workflow.wf_next.skip_manual_mastering).lower())')"
     SKIP_AUDIO_APPROVAL="$(python3 -c 'from youtube_automation.configuration import load_config; print(str(load_config().workflow.wf_next.skip_audio_approval).lower())')"
     uv run yt-master-audio-review \
       --collection "$COLLECTION_DIR" \
       --skip-manual-mastering "$SKIP_MANUAL_MASTERING" \
       --skip-audio-approval "$SKIP_AUDIO_APPROVAL"
     ```

     web reviewを利用できないときは黙って自動承認せず、Codex / Claude の同じsessionで `--transport terminal` を付け、返された候補から `--candidate-id <source:filename>` を明示して再実行する。terminal fallbackも同じdigest再検証とstate確定ownerを通る。`skip_audio_approval = true` はHTMLとbrokerを起動せず、一意な候補だけ自動確定する。
   - **走査対象**:
     - worktree 内 `01-master/` を必ず走査
     - **worktree 検知**: `git rev-parse --git-common-dir` がカレント `.git` と異なる絶対パスを返したら worktree 内とみなし、メインリポルート（`git-common-dir` の親ディレクトリ）の `collections/planning/<collection-name>/01-master/` も確認する。採用するファイルが main repo 側にある場合は、state 更新前に worktree 側 `01-master/` へコピーする（state 更新後の動画化が worktree 内で完結するように）
   - **候補抽出**: raw_master と異なるファイルのうち `.m4a` / `.wav` / `.flac` / `.aac` / `.mp3` を最終マスター候補として列挙
   - 検出できた場合:
     - 複数候補があればユーザーに採用ファイルを確認（worktree 内と main repo 側で同名ファイルが両方ある場合も含む）
     - 採用ファイルが worktree 外（main repo 側）にあるときは worktree 側 `01-master/` にコピーしてから処理（state 更新後の動画化が worktree 内で完結するように）
     - **承認ゲート（`skip_audio_approval = false` のとき）**: 採用ファイル名を提示して AskUserQuestion で「この音源で `mastered` に進めてよいか」を確認する。承認されたら下記の state 更新へ進む。却下されたら `assets.master_audio` を更新せず、ガイダンス「最終マスターを差し替えて `/wf-next` を再実行してください」を表示して停止
     - `assets.master_audio` にファイル名のみ記録 → `phase: "mastered"` → 自動的に公開フローへ進む（`skip_audio_approval = true` のときは確認なし）
   - 検出できない場合:
     - `workflow.wf_next.skip_manual_mastering = true` のとき（raw=final 運用）: `assets.raw_master` のファイル名をそのまま最終マスターとして採用する。**承認ゲート（`skip_audio_approval = false`）が有効なら**、raw master 直採用であることを明示して AskUserQuestion で確認してから進む。`assets.master_audio` に `assets.raw_master` と同じファイル名を記録 → `phase: "mastered"` → 自動的に公開フローへ進む
     - `skip_manual_mastering = false`（未設定含む、デフォルト）: ガイダンス「最終マスターを 01-master/ に配置後、`/wf-next` を再実行してください」を表示して停止
