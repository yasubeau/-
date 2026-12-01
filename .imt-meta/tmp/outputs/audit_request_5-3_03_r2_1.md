# Step 5-3 過剰の列挙担当（商品開発編 第3章・全体の監査の2回目）

あなた自身が作業し、別の担当を起こさないでください。model: sonnet・effort: medium。

## 材料

- 担当成果物（絶対パス）：`/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/商品開発編_第3章_競合調査_EC新商品.html`
- Step 5-2 が判定する要求の一覧（43件）：`/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/outputs/audit_items_03_r2_kept.json` を Read で読んでください（`items` 配列、各要素は `item_id`・`kind`・`text`・`source_line`）
- 該当章のナレッジ本文の読み方（要求の背景を確認したい時）：

```bash
bash ~/.imt-tools/imt/_system/tools/execution_check/imt_py.sh ~/.imt-tools/imt/_system/tools/execution_check/build_step_pack.py --show /Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/packs/knowledge_商品開発.md
```

- 該当章（第3章）のナレッジ本文：`bash ~/.imt-tools/imt/_system/tools/execution_check/imt_py.sh ~/.imt-tools/imt/_system/tools/execution_check/build_step_pack.py --show /Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/packs/knowledge_商品開発_03.md`
- 結果の書き出し先：`/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/outputs/audit_excess_03_r2_1.json`

## やること

成果物（HTML）を全文読み、見出し・表・欄・セクション・本文の記述を1つずつ並べてください。そのうえで、`audit_items_03_r2_kept.json` にある43件の要求のどれにも対応しない記述を列挙してください。

- 対応する＝その要求が指す内容を、成果物のその箇所が実際に満たしている
- 対応しない＝その箇所の記述内容が、43件のどの要求にも紐づかない（ナレッジが求めていないのに成果物にだけある）

1件ごとに次を書いてください。

- `artifact_quote`：成果物側の原文（1続きの部分をそのままコピー。省略しない）
- `location`：成果物内のどこか（見出し名・セクション名など）
- `verdict`：固定で `"過剰"`
- `note`：何がどのように要求に対応していないかの説明（1〜2文）

**禁止**：この Step で削除・修正を実行すること（判断は後続の Step で行います。あなたは列挙するだけです）。

列挙が無い場合（成果物の全箇所が43件のいずれかに対応している場合）は、空の配列を返してください（無理に過剰を作り出さない）。

結果は戻り値として返すことに加え、指定されたパスにも同じ内容を JSON で書き出してください。

```json
{
  "excess_items": [
    {"artifact_quote": "...", "location": "...", "verdict": "過剰", "note": "..."}
  ]
}
```

## 進め方の注意

必要なデータは最初に一度で取り出してください。同じファイルを何度も開き直さないこと。
3,000字を超える中身を画面に出さないでください。一覧は件数と先頭2〜3件だけにしてください。

返事には、書き出したパスと、列挙した件数だけを書いてください（JSON の中身を返事に貼らない）。
