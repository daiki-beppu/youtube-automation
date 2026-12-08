# 還流モード手順（skill-feedback）

`SKILL.md` の `## Hard Gates`、`## Entry lifecycle contract`、`## Schema-invalid line contract`、`## 共通: 機密情報のマスク` を前提に、記録済み feedback を上流 `daiki-beppu/youtube-automation` の GitHub issue へ還流する詳細手順。

## Step 1: 前提確認と未還流 entry の一覧提示

`data/feedback/feedback-log.jsonl` の存在を確認する。存在しない場合は、先に記録モードで
feedback を記録するよう案内して停止する。ファイル全体を bytes の snapshot として読み、
各 physical line の元の bytes と line terminator を行番号に対応づけて保持する。全行を先に走査し、
JSON parse と `references/feedback-entry.schema.json` の検証結果から各行を `SKILL.md` の contract に分類する。
検証には `references/validate_feedback.py`（共通 schema registry 接続済み）を使う。
schema-invalid 行ごとに `line <行番号>: <簡潔な理由>` を警告し、候補から除外して処理を続ける。

走査後、元 snapshot と同一内容を一時ファイルへ書き、同じディレクトリで atomic replace できる
ことと、置換後に行数、行順、対象外行の byte-for-byte 同一性を検証できることを、外部副作用を
始める前に事前確認する。読取エラーなどで全 physical line を分類できない、元 bytes と line
terminator を保持できない、または atomic rewrite の事前検証を完了できない場合は、
issue 起票や disposition 更新を開始せず fail-closed に停止する。事前確認用の一時ファイルで元ログを置換せず、
確認後に削除する。

保持状態は、最新 snapshot、全行の bytes、各 line terminator、valid entry の行番号と JSON object で
構成する。atomic rewrite が成功するたびに更新するため、置換後のファイルを読み直して全行を再分類し、
期待した対象行だけが変わり、それ以外の bytes が保存されたことを検証してから、保持状態全体を新しい
内容へ置き換える。検証または保持状態の更新に失敗した場合は、次の disposition 更新や issue 起票へ
進まず停止する。

この progression は処理種別をまたいで適用する。disposition rewrite の成功後も filing flow の前に最新状態へ進める。
その際に最新 snapshot、全行の bytes、未処理 entry の保持値を置換後の内容から再構築し、処理済み entry は
候補から除く。各 filing candidate の atomic rewrite 成功後にも同じ更新を行い、次の candidate は更新済みの最新 snapshot を基準に処理する。

`status` が `"recorded"` の行だけを、元の行番号、`date`、`skill`、`category`、
`summary` とともに一覧表示する。`context` は一覧に表示しない。候補が 0 件なら
「未還流 feedback は 0 件」と報告して終了する。

`filed` / `resolved` / `wontfix` の行は終端 entry のため、一覧表示、選択、起票、
状態更新のいずれにも含めない。

ユーザーに各 `recorded` entry の扱いを「起票候補 / 解決済み / 意図的に見送り / 今回は保留」
から選んでもらう。選択した各行について、行番号と元の JSON object 全体を保持する。
以後の更新対象はこの組で識別し、同内容の entry が複数あっても混同しない。

## Step 1a: 非起票の終端 disposition を確定

「解決済み」は現行版で問題が解決していると検証できた entry だけに使い、`resolved` とする。
「意図的に見送り」は問題を確認した上で起票しないと判断した entry だけに使い、`wontfix` とする。
各 entry について、空でない 1 文の簡潔な理由をユーザーに確認する。推測で理由を補わない。

対象行、更新後の status、理由を表示し、`AskUserQuestion` で「disposition を記録する / 中止」の
明示 2 択を提示する。確認された場合だけ、保持した行番号の現在値が元 JSON object と完全一致する
ことを確認し、次のフィールドを 1 回の atomic rewrite で更新する。

- `status`: `resolved` または `wontfix`
- `disposition_reason`: ユーザーが確認した簡潔な理由
- `disposition_at`: 更新時点の UTC を ISO 8601 date-time で記録した値

terminal entry に `issue_url` を追加しない。更新対象行が schema に準拠し、行数と行順が同じで、
対象外の行が byte-for-byte で同一であることを確認してから元ファイルを置換する。具体的には、
更新対象だけを schema-valid な JSON 1 行へ serialize し、invalid 行、terminal entry、未選択行を元の bytes のまま複写する。
更新直前にファイル全体が保持した bytes snapshot と同一であることも確認する。確認失敗、元 snapshot
の不一致、更新対象の schema 検証失敗ではログを変更せず停止する。既存の schema-invalid 行は
検証対象から除外して元 bytes のまま保持する。更新済みの terminal entry は Step 2
以降へ渡さず、起票も行わない。「今回は保留」の entry は `recorded` のまま変更しない。

## Step 2: 本文案を確認

各選択 entry から、タイトルを `[feedback][<skill>] <summary>` の形で作る。
`references/upstream-issue-template.md` の全セクションを埋める。entry に独立したエラー
抜粋がなければ「なし」と書き、情報を推測で補わない。

タイトルと本文へ共通のマスク規則を再適用した後、ユーザーへ全文を提示する。

## Step 3: open issue の重複照合

起票前に上流の open issue を全件取得する。

```bash
gh api --paginate --method GET \
  repos/daiki-beppu/youtube-automation/issues \
  -f state=open \
  -f per_page=100 \
  --jq '.[] | select(has("pull_request") | not) | {number, title, url: .html_url}'
```

候補タイトルと open issue タイトルを、前後空白の除去、連続空白の 1 文字化、英字の
小文字化をした文字列で照合する。次のどちらかなら類似候補として警告する。

- 正規化後のタイトルが完全一致する
- 同じ `[feedback][<skill>]` prefix を持ち、一方の prefix 後の全文が他方に含まれる

類似候補の番号、タイトル、URL を表示し、`AskUserQuestion` で「それでも新規起票する /
この entry をスキップ」の明示 2 択を提示する。ユーザーが選ぶまでその entry を起票しない。
スキップした entry はログも変更しない。

同じ entry の前回処理で issue 作成だけが成功した可能性があり、open issue のタイトルとマスク済み本文が
今回の生成物に完全一致する場合は `created-unrecorded` の recovery 候補として扱う。この場合は
「それでも新規起票する」を提示せず、既存 issue URL を使う recovery rewrite を Step 5 の更新契約で
行うか、中止するかを確認する。完全一致を証明できなければ新規起票せず fail-closed に停止する。

## Step 4: 最終承認ゲート

スキップを除いた起票対象について、件数と各タイトルを表示する。
「GitHub issue として外部へ反映され、このスキルからは取り消せない」と警告し、
`AskUserQuestion` で次の 2 択を提示する。

1. 起票する
2. 中止

「起票する」が明示的に選ばれた場合だけ Step 5 へ進む。「中止」、無回答、曖昧な回答では
`gh issue create` を実行せず、ログも変更しない。

## Step 5: issue 起票と直後のログ更新

承認済み entry を 1 件ずつ処理する。各 `gh issue create` の直前にファイル全体を再読し、current bytes が最新 snapshot と完全一致
することを検証する。不一致ならコマンドを実行せず fail-closed に停止する。一致した場合だけ、マスク済み本文を
一時ファイルへ保存し、次を実行する。

```bash
gh issue create \
  --repo daiki-beppu/youtube-automation \
  --label feedback \
  --title "<承認済みタイトル>" \
  --body-file "<マスク済み本文の一時ファイル>"
```

exit code が 0 で、標準出力から当該 issue URL を取得できた場合だけ、該当する元の行を
`status: "filed"`、`issue_url: "<取得した URL>"` に置換する。更新直前に、保持した行番号の
現在値が保持した元 JSON object と完全一致することを確認する。一致しなければログを
変更せず停止し、起票済み URL と状態更新失敗を報告する。

ログ更新は一時ファイルに全行を JSONL 形式で書き出し、次をすべて確認してから元ファイルへ
置換する。

- 更新対象は保持した行番号の 1 行だけである
- 更新後の対象行は `status="filed"` と取得した `issue_url` を持つ
- 更新対象行が `references/feedback-entry.schema.json` に準拠する
- 行数と行順は更新前と同じである
- invalid 行、terminal entry、未選択行を含む対象以外の行は byte-for-byte で同じである

一時ファイルは、更新対象行だけを JSON 1 行へ serialize し、ほかの行は保持した元 bytes と line
terminator を連結して構成する。置換直前に現在のファイル全体が保持した snapshot と同一であることを
再確認し、不一致なら置換せず停止する。

1 件の起票またはログ更新が失敗したら後続 entry を起票せず停止する。`gh issue create` が成功した後に
ログ更新だけが失敗した場合は、その entry を `created-unrecorded` として行番号、作成済み issue URL、
失敗箇所とともに報告する。同じ entry で `gh issue create` を再実行してはならない。再開時は Step 3 で
作成済み issue のタイトルとマスク済み本文の完全一致を確認し、既存 issue URL を使う recovery rewrite
だけを行う。recovery rewrite も current bytes と新しく取得した snapshot の一致、対象 entry の元 JSON
object 一致、schema、行数、行順、対象外 bytes を通常更新と同じ条件で検証し、成功後は保持状態を進める。
対応する issue を一意に証明できなければ新規起票もログ更新も行わず停止する。

issue が作成されていない失敗では entry は `recorded` のままとし、未処理 entry と失敗箇所を報告する。

## Step 6: 完了報告

起票した issue のタイトルと URL、`filed` に更新した行番号、`resolved` / `wontfix` に更新した
行番号と理由、スキップした entry を報告する。
機密値、本文全文、長い error log は再掲しない。
