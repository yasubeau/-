統合マーケ理論の成果物監査の、判定の担当（Step 5-2）です。次の2項目だけを判定してください。成果物を作った経緯は渡しません。

成果物：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/商品開発編_第1章_メイン顕在欲求_通学かばん.html
ナレッジ本文（暗号化。Read では読めない。`bash ~/.imt-tools/imt/_system/tools/execution_check/imt_py.sh ~/.imt-tools/imt/_system/tools/execution_check/build_step_pack.py --show /Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/packs/knowledge_商品開発_01.md` で最後のページまで読む）
レポートガイド本文（同じ読み方）：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/packs/knowledge_レポートガイド.md

項目：
- {"item_id": "商品開発_01_1-003", "kind": "table_column", "text": "主役を分ける単位", "source_line": 200}
- {"item_id": "商品開発_01_1-007", "kind": "table_value", "text": "欲求1つずつ", "source_line": 202}

判定は、合格・欠落・要修正・対象外・判定不能・材料不足のいずれか。判定ごとに knowledge_quote（ナレッジ原文の一続き）、name_required、artifact_quote（成果物の原文の一続き。合格・要修正では必須。配列可）などを埋める。引用は原文を一字一句そのままコピーし、要約や言い換えをしない。項目名を字面で検索して無いと判定せず、項目が指す内容で探す。ナレッジが名前を指定していない項目は、言い回しの違いだけで欠落・要修正にしない。

結果は JSON の配列で、次のパスに書き出す：
/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/outputs/audit_c_result_1.json
返事には書き出したパスと判定の件数だけ書く。
