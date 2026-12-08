# 障害時ガイダンス

`distrokid-helper` 実行時およびローカルサーバー配信時の代表的な障害と対処一覧。

| 状況 | 兆候 | 対処 |
|---|---|---|
| ffprobe 不在 | `command not found: ffprobe` または `FileNotFoundError: ffprobe` | `nix develop` で devShell に入るか `brew install ffmpeg` を実行してから再試行 |
| codex 生成が非正方形 | `cover-src.png` が正方形でない | `cover --crop` を付けて中央クロップ処理を行う |
| disc が 35 曲超になる | build 時に ValidationError | `plan --discs N` で disc 数を増やして spec を作り直す。`--max-per-disc` を小さくする方法でも可 |
| 既存 30-distrokid がある | build 時に「disc dir already exists」エラー | `build --force` で spec 記載の disc だけ再生成される。`cover_art_3000.jpg` は `--force` でも上書きされない（cover は `cover --force` で別途上書き）。`spec.json` は build が毎回上書きする（`--force` 有無問わず） |
| `distrokid.enabled` が false | ConfigError または plan 実行時エラー | `config/channel/distrokid.json` の `distrokid.enabled` を `true` に設定してからリトライ |
| タイトル重複エラー | build 時に「duplicate title across discs」エラー | spec.json を開き `needs_unique: true` のトラックに em-dash サフィックスを付与して再度 build |
| `/distrokid/collections` が 404 | single file mode で起動している、または collections root が違う | `extension/references/serve.md` の `--distrokid` 契約で起動し直す |
| `distrokid dir mode enabled` が出ない | `config/channel/distrokid.json` が読めない、または `enabled=false` | `CHANNEL_DIR` がチャンネルルートを指していることと `distrokid.enabled` を確認してからサーバーを再起動 |
| `distrokid releases` が disabled または POST が 404 | capture root が未指定、またはチャンネルルート以外を指している | `extension/references/serve.md` の `--distrokid` 契約で再起動 |
