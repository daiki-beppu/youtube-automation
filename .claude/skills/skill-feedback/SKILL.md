---
name: skill-feedback
purpose: 振り返る
description: "Use when 下流チャンネルリポジトリでスキル実行中の不具合・摩擦・改善案を構造化記録するとき、または記録済み feedback を上流 issue に還流するとき。「/skill-feedback」「摩擦を記録」「改善案を残す」「feedback を上流に還流して」「今週の feedback 還流して」で発動。分析の学びは analytics の analyze / flop mode を使う"
---

## 前後工程

- `前工程`: `なし`
- `後工程`: `なし`
- `委譲先`: `なし`

## 成果物

- `書き込む`: `data/feedback/feedback-log.jsonl`
- `読み込む`: `data/feedback/feedback-log.jsonl`

## 修飾フラグ

| modifier | 効果 |
|---|---|
| `--analyze` | 運営上の学びは `/analytics` の分析へ委譲する |

## Overview

下流チャンネルリポジトリの `data/feedback/feedback-log.jsonl` に、不具合・摩擦・
改善案を記録する。または、記録済み entry をユーザー承認後に上流
`daiki-beppu/youtube-automation` の GitHub issue へ還流する。

## Hard Gates

- 記録モードでは既存行を変更せず、schema 準拠の JSON object を末尾に 1 行だけ追加する
- 還流モードでは `status="recorded"` の行だけを候補にする。`filed` / `resolved` / `wontfix` は終端状態として表示・選択・起票・変更の対象にしない
- schema-invalid 行は行番号と schema または JSON parse の失敗理由を警告し、候補から除外する。valid な `recorded` entry の処理は継続する
- `resolved` / `wontfix` への更新は、ユーザーが対象行と disposition を明示的に確認した場合だけ行う。空でない簡潔な `disposition_reason` と更新時刻 `disposition_at` を必須とする
- issue 起票前に open issue のタイトルを照合し、類似候補ごとに新規起票かスキップかをユーザーに確認する
- 起票対象、件数、タイトルを表示し、`AskUserQuestion` で「起票する / 中止」の明示 2 択を提示する。承認されるまで `gh issue create` を絶対に実行しない
- GitHub issue は外部へ反映され、起票後はこのスキルから取り消せないことを承認時に警告する
- entry の `context` と issue のタイトル・本文に、未マスクの機密情報を含めない
- `gh issue create` が成功して issue URL を返した entry だけを `status="filed"` に更新し、同じ URL を `issue_url` に記録する

## 完了条件

### 記録モード

- `feedback-log.jsonl` の末尾に schema 準拠の JSONL が 1 行だけ追加されている
- 新規 entry の `status` は `"recorded"` で、`issue_url` はない
- `context` 内の機密情報は `***REDACTED***` に置換されている

### 還流モード

- ユーザーが承認した entry ごとに、上流へ `feedback` ラベル付き issue が 1 件起票されている
- 起票に成功した行だけが `status="filed"` と `issue_url` を持つ
- ユーザーが確認した解決済みの行だけが `status="resolved"`、意図的に起票しないと確認した行だけが `status="wontfix"` となり、`disposition_reason` と `disposition_at` を持つ
- 未選択、スキップ、起票失敗の行は変更されていない
- 更新した行が entry schema に準拠し、JSONL の行数と順序が更新前と同じである
- invalid 行、terminal entry、未選択、スキップ、起票失敗の行は byte-for-byte で変更されていない

## References

- Entry schema: `references/feedback-entry.schema.json`
- Upstream issue body: `references/upstream-issue-template.md`
- 還流モード詳細手順: `references/filing-mode.md`

## モード選択

| ユーザーの意図 | モード |
|---|---|
| 「さっきの `/thumbnail` の摩擦を記録して」 | 記録 |
| 「このスキル、ここでエラーになった」 | 記録 |
| 「feedback を上流に還流して」 | 還流（`references/filing-mode.md` を読む） |
| 「今週の feedback 還流して」 | 還流（`references/filing-mode.md` を読む） |
| YouTube Analytics や投稿結果から得た運営上の学びを残す | 対象外。`/analytics --analyze` や `/analytics --flop` を使う |

## Entry Schema

1 entry は JSON object 1 行で、次のフィールドを持つ。

| field | required | value |
|---|---:|---|
| `date` | yes | 記録日時。ISO 8601 の date-time 文字列 |
| `skill` | yes | 対象スキル名。例: `thumbnail` |
| `category` | yes | `bug` / `friction` / `idea` のいずれか |
| `summary` | yes | 1 文の要約 |
| `context` | yes | 再現状況・エラー抜粋・期待と実際の差分 |
| `status` | yes | 未還流は `recorded`、起票済みは `filed`、解決確認済みは `resolved`、意図的な見送りは `wontfix` |
| `issue_url` | filed only | `filed` にした GitHub issue の URL |
| `disposition_reason` | resolved / wontfix only | 終端 disposition にした根拠を 1 文で簡潔に記録する |
| `disposition_at` | resolved / wontfix only | disposition 更新日時。ISO 8601 の date-time 文字列 |

## Entry lifecycle contract

| status | filing candidate | terminal | required metadata |
|---|---|---|---|
| recorded | yes | no | none |
| filed | no | yes | issue_url |
| resolved | no | yes | disposition_reason, disposition_at |
| wontfix | no | yes | disposition_reason, disposition_at |

`recorded` だけが還流候補である。`filed` / `resolved` / `wontfix` は終端状態であり、
次回以降の還流モードで一覧表示、選択、起票、変更を行わない。

## Schema-invalid line contract

| line classification | filing candidate | mutable | required action |
|---|---|---|---|
| schema-invalid | no | no | warn with line number and reason; continue |
| valid recorded | yes | after approval only | continue filing flow |
| valid terminal | no | no | leave unchanged |

schema-invalid には JSON として parse できない行と、parse できても entry schema に準拠しない行を
含む。invalid 行と terminal entry は変更しない。警告理由は error class、schema keyword、JSON pointer、line、column
のうち該当する safe metadata だけから組み立てる。invalid raw bytes、instance value、validator の raw message
は、未マスクの secret-like value や object 全体を含み得るため表示しない。たとえば `summary` が空の
7 行目は `line 7: schema keyword=minLength pointer=/summary` と表示し、実際の値は付けない。

## 共通: 機密情報のマスク

`context` に次の情報が含まれる場合は、値全体を `***REDACTED***` に置換する。

- OAuth token / refresh token / access token / bearer token
- API key / secret / password / private key
- `.env` 由来の値
- `auth/client_secrets.json` / `auth/token.json` の中身
- `op://` 参照そのものを除く、1Password から取得した secret 値

記録モードではマスク後の `context` だけを保存する。還流モードでも、既存 entry を
信用してそのまま転記せず、タイトルと本文の組み立て前に同じ規則で再確認・再マスクする。
未マスクの値をログ、画面、issue のタイトル・本文へ出してはならない。

## 記録モード

### Step 1: 記録内容を確定

ユーザー発話と直近の作業文脈から、次を確定する。

- `skill`: 対象スキル名。明示されていなければ、直近で実行中だったスキル名を使う。特定できない場合はユーザーに確認して停止する
- `category`: `bug` / `friction` / `idea` から 1 つ選ぶ
- `summary`: 1 文に要約する
- `context`: 再現状況、エラー抜粋、期待した挙動、実際の挙動を含める

### Step 2: 追記先を用意

下流リポジトリのルートを基準に、`data/feedback/` が存在しなければ作成する。
`data/feedback/feedback-log.jsonl` が存在しなければ新規作成する。

### Step 3: append-only で 1 行追記

既存の `feedback-log.jsonl` がある場合は、既存行を変更せず、末尾に 1 行だけ追記する。
pretty print した複数行 JSON は使わない。

記録例:

```json
{"date":"2026-07-11T15:02:24Z","skill":"thumbnail","category":"friction","summary":"生成結果が期待した構図から外れた","context":"ユーザーが夜景寄りのサムネを期待したが、出力は昼の室内風だった。エラーはなし。","status":"recorded"}
```

### Step 4: 追記後チェック

- `uv run python3 .claude/skills/skill-feedback/references/validate_feedback.py data/feedback/feedback-log.jsonl` が exit 0 である
- 追加されたのは末尾 1 行だけである
- 追加行は `references/feedback-entry.schema.json` のフィールド要件に合っている
- `status` は `"recorded"` で、`issue_url` は含まない
- `context` に未マスクの token / secret / password / private key / API key が残っていない

完了報告では、追記したファイルパス、対象スキル、category、summary だけを伝える。
機密値や長い error log は再掲しない。

## 還流モード

還流モードの詳細手順（Step 1〜6、Step 1a の非起票 disposition 確定、snapshot / atomic rewrite 契約、重複照合、`created-unrecorded` recovery、`AskUserQuestion` 最終承認ゲート、`gh issue create`、完了報告）は `references/filing-mode.md` を読んで従う。

## Non-goals

- 起票された上流 issue のトリアージ・優先度付け
- Analytics の analyze / flop mode 由来の運営知見の記録
- status enum と disposition metadata の追加・変更
- feedback JSONL を処理する runtime Python 実装の追加
