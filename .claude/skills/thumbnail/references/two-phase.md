# Two-Phase モード（従来方式・フォールバック）

Two-Phase は旧チャンネル向けのフォールバック。使う場合も、テキスト付き `thumbnail.jpg` を先に承認し、承認済み `thumbnail.jpg` から textless `main.png/jpg` を後続生成する。最終契約は `thumbnail.jpg`（テキスト付き YouTube サムネ）と `main.png/jpg`（テキストなし動画背景）を別成果物として確定する。

#### Phase 1: 既存参照の選択（新規生成しない）
既存 `main.png/jpg`、`planning-preview.png`、または `reference_images` は、Phase 2 のテキスト付き候補生成の参照素材としてだけ使う。ここでは `yt-generate-image` を実行せず、textless 動画背景として承認・確定もしない。最終 `main.png/jpg` は Phase 3 で承認済み `thumbnail.jpg` から AI 再生成する。参照素材を選ぶ場合:
1. テーマに合う既存 `main.png/jpg`、`planning-preview.png`、または `reference_images` から 1 枚以上を選択する
2. `open` でプレビューし、Phase 2 のテキスト付き候補生成の参照に使えるかだけ確認する
3. 参照素材を `main.png/jpg` へコピーしない。`main.png/jpg` は Phase 3 でだけ確定する

#### Phase 2: テキストオーバーレイ（thumbnail.jpg）
1. `image_generation.gemini.thumbnail_text` からテキスト設定を取得
2. テキストオーバーレイプロンプトを構築:
**`thumbnail_text.text_overlay_prompt` が定義されている場合（推奨）:** テンプレート内の `{title_line1}`, `{title_line2}`, `{channel_name}` をコレクションのタイトルとチャンネル名で置換して使用。**未定義の場合（フォールバック）:** [generation workflow 詳細](generation-workflows.md) から正規の sample prompt へルーティングする。`text_overlay_prompt` が実質単一の入口。旧個別フィールド（`channel_name_style` / `title_format` / `title_prefix` / `copy_position` / `color` / `decoration`）は deprecated で、位置・色・装飾の意図は `text_overlay_prompt` の本文に直接書く（段階的廃止 #1702）。
3. 生成: `uv run yt-generate-image --reference <既存参照画像> --prompt <テキスト指示> --output 10-assets/thumbnail-v1.jpg -y`
4. テキスト付き候補は「手動候補の比較選択 Hard Gate」に従い、QA sidecar作成後に `yt-thumbnail-review --artifact thumbnail` でユーザーが指定した候補だけを `thumbnail.jpg` として確定・archiveする。

#### Phase 3: 承認済み thumbnail から textless main を再生成
1. 承認済み `thumbnail.jpg` を参照して textless `main-v1.png` を AI 再生成する。
2. QA結果をsidecarへ固定し、`yt-thumbnail-review --artifact main` のWeb reviewで承認して動画背景を確定する（JPEG候補は`main.jpg`へ揃え、拡張子を偽装しない）。
