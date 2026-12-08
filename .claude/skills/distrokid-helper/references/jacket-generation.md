# ジャケット新規生成（Step 5 詳細）

`distrokid-helper` のステップ 5 で `<collection>/30-distrokid/cover-src.png` を新規生成し、ユーザー承認を得るための詳細手順。

## プロンプト組み立て

前提チェックで検証した `load_skill_config("thumbnail")` の実効設定から以下を読み取る:

- `image_generation.gemini.brand_background` — チャンネル統一の背景テクスチャ・色味
- `image_generation.gemini.single_step.style_lock_clause` — スタイル固定 clause

プロンプトに **必ず以下を含める**（テキスト完全排除宣言）:

```
square album cover, NO text, NO typography, NO logo, NO letters, NO watermark, NO signature
```

コレクションのテーマ・ムードに合わせてビジュアル要素を加える（例: coding focus → 静寂・集中・柔らかい光）。

## provider 分岐

同じ実効設定の `image_generation.provider` を確認する:

**provider が `gemini` または `openai` の場合:**

```bash
uv run yt-generate-image \
  --prompt "square album cover, NO text, NO typography, NO logo, NO letters, <brand_background>, <theme description>, painterly style, 1:1 aspect ratio" \
  --output <collection>/30-distrokid/cover-src.png \
  --aspect-ratio 1:1 \
  --size 2K \
  -y
```

**provider が `codex` の場合:**

```bash
bash .claude/skills/thumbnail/references/codex-image.sh \
  "square album cover art for an instrumental <theme> album, strictly square 1:1 composition, <brand_background>, <style_lock_clause のエッセンス>, NO text, NO letters, NO watermark, NO logo, NO signature, clean painterly illustration" \
  <collection>/30-distrokid/cover-src.png
```

codex は aspect 引数を持たないため **prompt で正方形を明示する**こと。非正方形になった場合はステップ 6 で `--crop` を使う。

## 生成画像の確認チェックリスト

`<collection>/30-distrokid/cover-src.png` を Read ツールでユーザーに提示し、以下を確認して承認を得る:

- テキスト・文字・ロゴ・透かし・署名が一切含まれていないこと
- 1:1 正方形であること（非正方形の場合はステップ 6 の `--crop` 中央クロップ後に構図が破綻しないこと）
- チャンネル統一の背景・スタイルおよびコレクションのテーマ・ムードに合致していること
