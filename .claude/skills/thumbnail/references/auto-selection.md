# 自動選択（auto-selection・opt-in）

TTP 参照画像が固定されているチャンネルでは、候補生成後のユーザー承認を省略し、`uv run yt-thumbnail-auto-select` で `10-assets/thumbnail.jpg` を自動確定できる。自動化範囲は deep-merge 後の `auto_selection.mode` で分岐する。

| 実効設定 | テーマ確認 | 生成可否 | textless 背景承認 | 候補承認 |
|---|---|---|---|---|
| `enabled: false` / 未設定 | 実行 | 実行 | 実行 | 実行 |
| `enabled: true`, `mode: selection_only` または mode 未設定 | 実行 | 実行 | 実行 | **省略** |
| `enabled: true`, `mode: full` | **省略** | **省略**（生成 CLI に `-y`） | **省略** | **省略** |

`selection_only` の既存手順は変更しない。参照プールに `max_reference_distance`（既定 0.40）超過があれば参照ごとの構造化診断を出して警告継続し、`full` は strict 参照生成の API 呼び出し前と自動選択前に停止する。prompt の色・背景指定は参照プール外れ値の代替対策にしない。`auto_selection.enabled` が false / 未設定のチャンネルも従来の手動承認フローを使う。有効化キーと採点パラメータは [quality / operations 詳細](quality-and-operations.md) を読む。

### `mode: full` のテーマ自動決定
`$ARGUMENTS` があればその値を最優先し、テーマ確認は行わない。`$ARGUMENTS` 省略時は次の順で 1 件に決定する。空値や複数候補を推測で補完しない。
1. **config のテーマ設定**: deep-merge 後の `image_generation.gemini.color_themes` にキーが 1 件だけなら、そのキーを使う。複数キーの場合は、collection ディレクトリ名または `workflow-state.json::collection_name` に完全なハイフン区切り語として一致するキーが 1 件だけならそれを使う
2. **collection metadata**: 1 で決まらない場合は対象 collection の `workflow-state.json::theme` を使う
解決した値とソース（`arguments` / `config.color_themes` / `workflow-state.theme`）をログへ 1 行表示して生成へ進む。候補が 0 件、複数一致、metadata 欠落、または config のテーマキーと metadata が矛盾する場合は質問で解決せず、「full モード失敗時の手動切替」を表示して停止する。

### 実行手順
`auto_selection.enabled: true` のチャンネルのみ実行する。無効チャンネルで実行すると終了コード 2 の明示エラーになる。
1. `mode: selection_only` は候補生成前のテーマ・生成可否・textless 背景承認を従来どおり実行する。`mode: full` はテーマを上記手順で自動決定し、生成 CLI に `-y` を渡す。生成コマンドが非 0 または期待候補が 0 件なら手動切替を表示して停止する。
2. 候補生成後、dry-run で採点とランキングを確認する:
```bash
uv run yt-thumbnail-auto-select <collection-path> --dry-run
```
3. dry-run が成功したら、どちらの mode も質問を挟まず apply で確定する（`--json` で選択理由を構造化出力できる）:
```bash
uv run yt-thumbnail-auto-select <collection-path> --apply
```
採点は deterministic・学習なしで、16:9 と最小解像度を満たす候補から参照群に最も近い候補を選ぶ。特徴量、centroid、distance、監査ログの詳細は [quality / operations 詳細](quality-and-operations.md) を読む。失敗時は silent fallback しない（終了コード 1 / 2 の明示エラー）:
- 候補なし / 参照画像なし / 適格候補なし（全候補が 16:9 逸脱・解像度不足）
- 確定済み `thumbnail.jpg` / `thumbnail.png` が既に存在（上書きは `--force` の明示が必要）
- `auto_selection.enabled` が false のまま実行

### full モード失敗時の手動切替
`mode: full` でテーマ解決、画像生成、dry-run、または apply のいずれかが失敗したら、確定済みとして state を更新せず次を表示して停止する。
1. `config/skills/thumbnail.yaml` の `image_generation.auto_selection.mode` を `selection_only` に変更する（または `mode` を削除して既定へ戻す）
2. `/thumbnail <theme>` を再実行し、テーマ確認・生成可否・textless 背景承認を含む手動フローで候補を再生成する。候補確定だけは従来どおり自動選択される
3. 自動選択自体を使わず候補も手動承認する場合は `image_generation.auto_selection.enabled: false` にして `/thumbnail <theme>` を再実行する
CLI が「適格候補がありません」と返した場合も、エラー内の `selection_only` / 手動フロー案内と同じこの手順を使う。設定を自動で書き換えたり、不適格候補を `--force` で採用したりしない。自動確定後も `/thumbnail --compare` の 320px 視認性検証と下記の品質チェックリストは通すこと。textless `main.png` 再生成以降の後工程は従来どおり。
