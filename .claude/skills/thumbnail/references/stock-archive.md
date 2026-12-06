# ファイル命名と stock 退避・再利用

## ファイル命名ルール（上書き禁止）

| ファイル | 用途 |
|---------|------|
| `thumbnail.jpg` | YouTube アップロード用のテキスト付き最終サムネ |
| `thumbnail-<name>.jpg` | `ab_test.enabled: true` の Test & compare 用最終サムネ（最大 3 枚） |
| `thumbnail-<name>-v{N}.jpg` / `.png` | pattern 別の承認前候補 |
| `thumbnail-v{N}.jpg` / `thumbnail-v{N}.png` / `thumbnail-codex-v{N}.png` | テキスト付き候補 |
| `main.png` / `main.jpg` | 動画背景・`/thumbnail --loop` 入力用のテキストなし最終画像 |
| `main-v{N}.png` / `main-v{N}.jpg` | テキストなし背景候補 |
| `loop.mp4` | `loop-video` 有効チャンネルだけで生成する動画背景。無効チャンネルでは作らない |

### クリーンアップ（承認後に必ず実行・stock 退避）
不採用候補は `<channel_dir>/assets/stock/<theme>/` に隣接メタデータ付きで退避する（#364）。
```bash
THEME="<theme-slug>"   # 例: tavern / library / jazz-bar
uv run yt-stock-archive \
  10-assets/main-v*.png 10-assets/main-v*.jpg \
  10-assets/thumbnail-v*.jpg 10-assets/thumbnail-v*.png 10-assets/thumbnail-codex-v*.png \
  --theme "$THEME" \
  --source-collection "$(pwd)" \
  --source-role thumbnail_candidate \
  --meta-json - <<JSON
{
  "provider": "<provider>",
  "model": "<model>",
  "generation_mode": "<mode>",
  "prompt": "<最終生成プロンプト>",
  "reference_images": ["<参照画像 1>", "<参照画像 2>"]
}
JSON
```
`config/skills/thumbnail.yaml` の `image_generation.stock.enabled: false` に設定するとこの CLI は退避せず単純削除する。

## stock 退避と再利用
不採用画像は `<channel_dir>/assets/stock/<theme-slug>/` に画像と隣接メタデータを退避する。メタデータの schema、retention、参照プールへの合成条件は [quality / operations 詳細](quality-and-operations.md) を読む。stock の操作 CLI:
| CLI | 用途 |
|---|---|
| `uv run yt-stock-list [--theme T] [--source-role R] [--limit N] [--format table\|json]` | stock 一覧（新しい順） |
| `uv run yt-stock-preview [--theme T] [--limit N]` | macOS `open` でプレビュー起動 |
| `uv run yt-stock-prune [--retention-days N] [--max-per-theme N] [--dry-run]` | 古い画像 / 上限超過分を削除（config 既定値あり） |

### stock 再利用（参照画像プールへの自動合成）
stock 合成は default OFF。TTP strict 候補生成では stock を混ぜない。必要なチャンネルだけ `image_generation.gemini.reference_images.stock.enabled: true` を明示し、TTP strict ではない汎用参照生成に限る。設定例と採用ログの読み方は [quality / operations 詳細](quality-and-operations.md) を読む。
