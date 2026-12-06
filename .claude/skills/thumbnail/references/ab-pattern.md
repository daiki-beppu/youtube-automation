# Test & compare 用 A/B pattern（opt-in）

`ab_test` 未設定または `enabled: false` では、この節を実行せず標準の `thumbnail.jpg` 1 枚だけを確定する。既存コマンド・ファイル・承認・state 契約は変えない。有効化はチャンネル側 `config/skills/thumbnail.yaml` で行う。`patterns` は YouTube Studio の上限に合わせて 1〜3 件、`name` は英小文字・数字・ハイフン・アンダースコアの一意な名前、`variation` は空でない pattern 固有 clause とする。0 件・4 件以上・不正 name・重複 name・空 variation は、画像生成 API を呼ぶ前に `ConfigError` で理由付き停止する。

```yaml
ab_test:
  enabled: true
  patterns: [{name: a, variation: "Use a close-up composition with a larger subject."}, {name: b, variation: "Keep the composition and use a cool blue color palette."}, {name: c, variation: "Keep the visual treatment and use a shorter title copy."}]
```

有効時は次の順序で進める。

1. 各 pattern の base prompt は同じ `image_generation.gemini.diff_prompt_template` 合成結果を使う。`yt-generate-image --ab-pattern <name>` が対応する `variation` をその最終プロンプト末尾へ追加する。pattern 間で base prompt、TTP / anatomy / IP safety clause を削除・変更しない。
2. pattern ごとに候補を別名で生成する。AI 焼き込み経路の例:
```bash
uv run yt-generate-image \
  --ttp-strict-references \
  --reference <ref-a> --prompt "<diff_prompt_template 展開済み base prompt>" \
  --ab-pattern a --output <collection-path>/10-assets/thumbnail-a-v1.jpg -y
```
   決定的合成経路では `variation` の構図・配色を textless 背景候補の生成へ反映し、コピー差分は pattern ごとの `yt-thumbnail-text --title ... --output thumbnail-<name>-v1.jpg` に反映する。`mode: full` 以外では各 pattern で `/thumbnail --compare` と目視確認を行い、個別にユーザー承認を得る。`full` では AskUserQuestion を省略し、期待候補が存在することを検証して自動確定した後、全 pattern を `/thumbnail --compare` へ回す。
3. `full` 以外では承認済み候補だけを、`full` では存在検証に成功した候補だけを `10-assets/thumbnail-<name>.jpg` へ確定する。全 pattern の承認が揃うまでは `assets.thumbnail` を `true` にしない（`full` では全 pattern の自動確定完了を承認完了として扱う）。
4. 全 pattern 確定後、先頭 pattern を互換出力へコピーする（例: `cmp thumbnail-a.jpg thumbnail.jpg` が成功する内容にする）。`/publish --upload` は従来どおり `thumbnail.jpg` を使うため変更不要。
5. `20-documentation/thumbnail-prompts.md` の `A/B Test Pattern Prompts` に、全 pattern の name / final output / variation / API へ渡した最終プロンプトを保存する。
6. YouTube Studio で対象動画のサムネイル編集を開き、**Test & compare** から最大 3 枚の `thumbnail-<name>.jpg` を手動登録する。公式 API はないため、このスキルから自動登録しない。
