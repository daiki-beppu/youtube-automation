# 任意: パイロット検証確認

Phase 0 通過後、Phase 1 の企画生成に入る前に、初回制作前のパイロット検証を実施するか確認する。これは必須 gate ではない。ユーザーが「実施済み OK」または「今回はスキップ」を選んだ場合だけ、通常の `/wf-new` 本制作フローへ進む。

確認時に提示する選択肢:

| 選択 | `/wf-new` の動作 |
|---|---|
| 実施済み OK | Phase 1 へ進む |
| 今回はスキップ | Phase 1 へ進む |
| 今から実施 / NG 調整 | 本制作の `uv run yt-init-collection` は実行せず、下記のパイロット手順を案内して停止する |

パイロット手順:

```bash
uv run yt-init-collection "Pilot Direction Check" "pilot-direction-check" \
  --track-count 2 --selected-plan A --music-engine <suno|lyria> \
  --playlist <playlist_key>
```

分類プレイリストを定義しているチャンネルでは、パイロットを昇格した場合の割り当て先を `--playlist` で指定する。分類しないことが意図なら `--playlist` の代わりに `--no-playlist` を使う。分類プレイリストが無いチャンネルではどちらも省略する。

1. コマンド出力の `collections/planning/YYYYMMDD-<short>-pilot-direction-check-collection/` を控える。
2. `/thumbnail pilot-direction-check` を実行し、`10-assets/main.png` / `10-assets/main.jpg` と `10-assets/thumbnail.jpg` で色味・構図を確認する。
3. `/thumbnail --compare` を実行し、ベンチマーク競合との 320px 表示を確認する。現行の `yt-thumbnail-compare` は `collections/live/*/10-assets/thumbnail.jpg` を収集するため、仮コレクションの `thumbnail.jpg` を比較へ含める場合は一時的に `collections/live/_pilot-thumbnail-compare/10-assets/thumbnail.jpg` へコピーし、比較後に `collections/live/_pilot-thumbnail-compare/` を削除する。
4. `workflow-state.json::planning.music.engine` が `suno` なら `/music --prompt pilot-direction-check` でプロンプトを生成し、続けて `/music --generate` で Suno UI へ投入・音源生成して試聴する。`lyria` なら `/music --generate pilot-direction-check` を実行して生成音源を試聴し、ムード・テンポを確認する。
5. NG の場合は試作物を破棄し、サムネは `config/skills/thumbnail.yaml` の `image_generation.gemini.reference_images.default` / `composition_rules.*` / `diff_prompt_template`、Suno は `config/skills/music.yaml::prompt` の `genre_line` / `exclude_styles` / `style_influence` / `style_variation.*`、Lyria は `config/skills/lyria.yaml` の `prompt_prefix` / `style_hints` / `default_bpm` / `default_intensity` を調整して再試作する。
6. OK の場合は、仮コレクションを削除して `/wf-new` を再実行する。仮コレクションを本制作へ昇格する場合は削除せず、既存 `collections/planning/` の続きとして `/wf-next` を使う。
