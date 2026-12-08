# Single-Step / TTP モード（`generation_mode: "single_step"`、デフォルト・推奨）

> **経路の位置づけ**: この章の「テキスト付き候補を先に生成 → 承認済み `thumbnail.jpg` から textless 再生成」が、未設定 / `text_render.mode: ai_burn_in` の標準手順である。`text_render.mode: deterministic` の場合だけ、同じ TTP 機構（参照画像選定・差分プロンプト構築・CLI 引数）を textless 背景候補 `main-v*.png/jpg` の生成に流用し、テキストを `yt-thumbnail-text` で合成する。

ベンチマーク模倣（**TTP**: trace / imitate）の標準実装。テキスト付きベンチマーク参照画像（背景テクスチャ・オブジェクト配置・主役スケール・文字レイアウトを含む）を参照にして、**維持する勝ちパターンと差し替えるタイトルだけ**をプロンプトで指示する。1 回目の生成では、YouTube 用のテキスト付き `thumbnail-v*.jpg/png` 候補を作る。承認後、その `thumbnail.jpg` から textless `main-v*.png/jpg` を再生成する。**重要**: 参照画像と同じ要素（レイアウト、固定オブジェクト、テキスト配置）はプロンプトに含めない。差分のみを指示することで、参照画像のクオリティを維持しつつ変更が正しく反映される。コピーではなくバリエーションを作るのがゴール。**IP / 版権セーフティ (#569)**: TTP は参照画像のレイアウト・テクスチャ・オブジェクト配置を強く転写するため、ベンチマーク側に焼き込まれた**署名（サイン）・透かし・ロゴ・チャンネルバッジ・著作権表記等の識別マークがそのまま再現される事故が起きやすい**。プロンプト構築時は必ず標準除外 clause `no signature, no autograph, no watermark, no logo, no brand mark, clean corners` を含めること（config: `image_generation.gemini.single_step.ip_safety_clause`）。**参照元の識別マークはコピーしない — 版権 / IP リスクを生むため**、たとえ参照画像のスタイルガイドとして優秀でもサインや筆記体の署名は転写対象から外す。

#### プリフライト
`generation_mode: "single_step"` で `--reference` を指定せずに `uv run yt-generate-image` を起動するとエラー中断する。次の対処が必要:
1. **skill-config に `reference_images.default` が未設定** → `config/skills/thumbnail.yaml` の `image_generation.gemini.reference_images.default` にベンチマークサムネのパス（文字列 1 件 or list 複数件）を設定
2. **設定はあるが CLI 引数に展開していない** → `--reference <path>` で渡す。list なら `--reference A --reference B --reference C` のように複数指定
3. **`--max-attempts N` に参照画像が足りない** → 同じベンチマークチャンネル内の別サムネイル画像を N 枚以上に増やす。ローテーションで同じ参照へ戻す運用はしない

#### 参照画像（複数 + ローテーション）
`reference_images.default` は同じベンチマークチャンネル内の複数サムネ候補を list で指定する。`--max-attempts N` で N 候補を出す場合、各 attempt は別参照画像 1 枚を使う。参照画像が N 枚未満、同じ画像の重複、`--no-rotate` による先頭固定はいずれもエラーになる。`reference_images.dedup_recent_collections`（既定 `5`）は、各 collection の `20-documentation/thumbnail-prompts.md` に保存された `Reference Assignments` をローテーション履歴として使う。参照プールが候補数より大きい場合は、全参照が採用候補になる前に同じ先頭候補を再利用しない。プール自体が候補数未満なら参照画像の追加を促すエラーで停止し、履歴のない旧コレクションは無視、履歴ファイルの読取障害はエラーで停止する。`0` で履歴による除外を無効化できる。選定ロジックの正は `youtube_automation.domains.thumbnail.references.plan_ttp_reference_assignments` とする。別チャンネル由来の参照画像や stock 画像を混ぜる場合は、TTP 参照プールとは別スコープとして扱う。混在させるなら `config/skills/thumbnail.yaml` 側で明示し、生成ログの `benchmark_channel=` と `thumbnail-prompts.md` の attempt 別参照欄で追跡できるようにする。
| CLI 引数 | 用途 |
|---|---|
| `--max-attempts N` | 試行回数。各 attempt で別参照を 1 枚ずつ割当、出力は `-vN` で別保存 |
| `--no-rotate` | single_step の複数候補では使用不可（同一参照再利用になるためエラー） |
| `--reference-index N` | 特定の参照のみ使用（ローテーション無効、attempt=1） |
config 側のデフォルトは `image_generation.gemini.single_step.{max_attempts, rotate}` で設定可能。

#### プロンプト構築
テンプレート展開と provider 間の共通方針は [generation workflow 詳細](generation-workflows.md) を読む。実行時は以下の入力と安全ゲートを必ず適用する。
1. `image_generation.gemini.color_themes` からテーマのカラー設定を取得
2. `image_generation.gemini.diff_prompt_template` のプレースホルダーを置換してプロンプト構築:
   - `{background}`: カラーテーマの背景色（未指定時は `image_generation.gemini.brand_background` を使用）
   - `{candle}`, `{cocktail_description}` などオブジェクト系プレースホルダ: `ideate.objects` や `color_themes` 配下の値
   - `{title_line1}`, `{title_line2}`: コレクションタイトル
3. 既定で展開する clause は `${ip_safety_clause}` の 1 つだけ。**`ip_safety_clause` (#569) は TTP モードで常時挿入必須** — チャンネル側で `diff_prompt_template` を組み立てる場合も必ず展開し、参照元の署名・透かし・ロゴが焼き込まれないようにする。空文字に上書きしての無効化は版権 / IP リスクを生むため非推奨。その他の opt-in clause（`variation_clause` / `style_lock_clause` / `typography_clause` / `anatomy_clause`）は既定空文字で、必要なチャンネルだけ override に本文を設定して展開する。キャラ + 手が写る構図で指の破綻（融合・本数異常・溶融）が出る場合は `anatomy_clause` を設定して展開する（#570）。複数 clause の同時積み上げは避ける（「プロンプト構築」章の原則参照）
4. textless `main-v*.png/jpg` 再生成用プロンプトは、承認済み `thumbnail.jpg` を参照してから `single_step.text_strip_clause`（設定時）/ `Remove all text` 相当の除去指示を明示する。テキスト付き `thumbnail-v*.jpg/png` の初回生成プロンプトには展開しない

#### 生成コマンド
`reference_images.default` から `--reference` 引数を組み立てる。default では同じベンチマークチャンネル内の別サムネイル画像のみを使う。`config/skills/thumbnail.yaml` の `image_generation.gemini.reference_images.default` を Read tool で確認し、各パス（`CHANNEL_DIR` 相対）を絶対パスに解決して `--reference` を列挙する:
```bash
uv run yt-generate-image \
  --reference <CHANNEL_DIR>/<default[0]> \
  --reference <CHANNEL_DIR>/<default[1]> \
  --ttp-strict-references \
  --max-attempts 3 \
  --prompt "<diff_prompt_template を置換したプロンプト>" \
  --output <collection-path>/10-assets/thumbnail-v1.jpg -y
```
stock 画像を別スコープとして混ぜたい場合だけ、`config/skills/thumbnail.yaml` の `image_generation.gemini.reference_images.stock.enabled: true` を明示し、採用ログ stderr の `[INFO] stock 採用: ...` を保存する。stock を混ぜると「同じベンチマークチャンネルの別サムネ」ではなくなるため、生成後の `thumbnail-prompts.md` に attempt ごとの参照元を必ず記録する。
4. テキスト付き候補は「手動候補の比較選択 Hard Gate」に従い、QA sidecar作成後に `yt-thumbnail-review --artifact thumbnail` でユーザーが指定した候補だけを `thumbnail.jpg` として確定・archiveする。成功候補が1枚でも同じWeb reviewを使う。
5. 承認済み `thumbnail.jpg` を参照画像にして、textless 動画背景を AI 再生成:
```bash
COLLECTION_PATH="<collection-path>"
TEXTLESS_PROMPT="$(cat <<'PROMPT'
<textless background regeneration prompt>
PROMPT
)"
uv run yt-generate-image \
  --reference "${COLLECTION_PATH}/10-assets/thumbnail.jpg" \
  --prompt "$TEXTLESS_PROMPT" \
  --output "${COLLECTION_PATH}/10-assets/main-v1.png" -y
```
textless 再生成プロンプトでは、承認済みサムネの構図・主役スケール・光・色温度・背景テクスチャを維持し、タイトル文字・字幕・ロゴ・透かし・タイポグラフィだけを除去する。新しい文字や主役を追加しないことを明示する。
6. `uv run yt-thumbnail-check <collection-path>/10-assets/main-v1.png --json` と比較QAをsidecarへ固定し、`yt-thumbnail-review --artifact main` のWeb reviewで承認・確定する（JPEG候補は`main.jpg`へ揃え、拡張子を偽装しない）
7. `20-documentation/thumbnail-prompts.md` に、テキストなし背景生成プロンプトとテキスト付き生成プロンプトの両方を保存する

#### 運用上の注意
- **リトライ前提**: 画像生成プロバイダーは同一プロンプトでも瞬発的にエラーを返す。各 attempt 内で内蔵リトライ最大 2 回が走る
- **テキスト付き版の先行確定**: `thumbnail.jpg` は文字入り YouTube サムネとして最初に承認する。`main.png/jpg` は承認済み `thumbnail.jpg` から後続生成する動画背景素材
- **テキスト除去**: textless 再生成では、承認済みサムネ内のタイトル・字幕・チャンネル名・ロゴ・タイポグラフィが残りやすい。`text_strip_clause` / `Remove all text` を明示し、文字情報は `thumbnail.jpg` だけで扱う
- **コスト**: 事前見積もりは `config/skills/thumbnail.yaml` の `image_generation.<provider>.cost_per_image_usd` を指定したときのみ CLI 表示に出る。未指定なら「不明」と表示され、実コストは GCP Cloud Console > Billing で確認する（`max_attempts × 1 リクエスト` ＋ 各 attempt で内蔵リトライ最大 2 回）

#### 失敗時の対処
雰囲気が出ない場合、外部ツールで手動生成した画像を `main.png` にコピーしない。ツール内で完結する代替策:
1. `--reference-index N` で特定のベンチマーク参照に固定して試す
2. `reference_images.default` の list を見直し、別のベンチマーク候補を追加
3. `diff_prompt_template` の差分指示を見直し（特に `variation_clause` / `style_lock_clause` のオン/オフ）
差分プロンプトの具体例は skill-config の `image_generation.gemini.diff_prompt_template` を参照し、チャンネル固有のオブジェクト・カラーを埋める。
> **参考（オペレーター向け・実行時は無視してよい）**: `daiki-beppu/rjn` の `config/skills/thumbnail.yaml` が参考になる（jazzgak チャンネルの 5 サムネを `color_themes.<theme>.reference_image` で多軸切替）。private リポジトリのため下流リポジトリの実行者はアクセスできない。取得を試みないこと。

#### TTP プリフライト・チェックリスト
コレクション着手時は、本章上部のプロンプト構築や生成コマンドへ進む**前**に必ずここを通す。1 項目でも欠けると TTP モードの再現性が落ちる。
- [ ] `reference_images.default` が設定済みで、同じベンチマークチャンネル内の別サムネイル画像を `--max-attempts` 以上の枚数だけ指している（`config/skills/thumbnail.yaml` の `image_generation.gemini.reference_images.default` を Read tool で確認する）
- [ ] `image_generation.gemini.generation_mode` が `generation_mode: "single_step"` になっている。`two_phase` / `diff_from_reference` を使うなら理由を明示する
- [ ] 同じ参照画像の重複、参照不足、`--no-rotate` による複数候補生成になっていない
- [ ] `diff_prompt_template` に参照と重複する要素（レイアウト・固定オブジェクト・テキスト配置・既知の色味）を書いていない。差分のみを記述する
- [ ] `diff_prompt_template` に `${ip_safety_clause}` 相当の除外句（`no signature, no autograph, no watermark, no logo, no brand mark, clean corners`）を含めている (#569)。参照元ベンチマークサムネに署名・サイン・透かし・チャンネルロゴ等の識別マークがある場合は特に必須
- [ ] `workflow-state.json::planning.music.*`（`atmosphere` / `style` 等）は**音楽用フィールド**であり、その値を image prompt に転写していない (#1664)。画像の情景・被写体は `diff_prompt_template` とチャンネル規約（`fixed_character` / `composition_rules`）から組み立てる。音楽ムードを画像に反映したい場合も文言をそのままコピーせず、チャンネル規約に適合する表現へ翻訳する
- [ ] `image_generation.gemini.forbid_keywords` にチャンネル規約違反の NG ワード（過去に混入事故のあった表現）が登録されているか確認した。未登録のチャンネルは no-op のまま進めてよい
- [ ] stock 合成（#364）の扱いを確認し、`image_generation.gemini.reference_images.stock.enabled` が意図どおりになっている
- [ ] ベンチマーク参照からテキスト付き `thumbnail-v1.jpg/png` を生成し、構図・色温度・背景テクスチャ・タイトル可読性をユーザー承認する段取りになっている
- [ ] 承認済み `thumbnail.jpg` を参照して textless `main-v1.png/jpg` を再生成する段取りになっている
- [ ] サムネ承認**前**に `/thumbnail --compare` を実行し、320px 縮小時の文字可読性・コントラスト・主役認識を検証する段取りになっている
- [ ] `20-documentation/thumbnail-prompts.md` にテキストなし背景生成プロンプトとテキスト付き生成プロンプトの両方を保存する段取りになっている
チェック通過後に本章上部の手順へ戻って `/thumbnail` を進める。CLI エラーで止まったときは、このチェックリストではなく本章上部の `#### プリフライト` を参照する。
