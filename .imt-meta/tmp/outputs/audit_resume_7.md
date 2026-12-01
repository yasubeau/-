統合マーケ理論の成果物監査（変わった所だけを確かめる回・7r3）の続きです。

(a) 手順書（最初に Read で全文読む）：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.claude/skills/imt-artifact-audit/SKILL.md と ~/.imt-tools/imt/_system/skills/imt-artifact-audit/SKILL.md
(b) 対象：商品開発編 第7章（章キー 商品開発_07。成果物キー 商品開発_07_1）。理論の版：作り始め 2026-12-01_1725／取り寄せた本文 2026-12-01_1831（設定一式は更新しない。内部記録に版の違いを残す）
(c) 成果物：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/商品開発編_第7章_提供価値案一覧_EC新商品.html
(d) 作業フォルダ：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo
(e) 続きの Step：Step 9 (c) の1の続き（3項目の判定のやり直し → Step 5.5 → Step 7・8 → Step 9.5 → Step 10）
(f) 起こしてほしい担当と書き出し先：
  - .imt-meta/tmp/outputs/audit_request_5-2_7r3_1.md → .imt-meta/tmp/outputs/audit_5-2_7r3_result_1.json（imt-tanto・model sonnet・effort medium）
(g) ここまでの中間ファイル：
  - .imt-meta/tmp/outputs/verify_7r3.json（2回目の合格の判定51件の再検証。kept 48・dropped 3＝商品開発_07-W019・W035・W103）
  - .imt-meta/tmp/outputs/guide_7r3.json（Step 6 の機械照合の最初の結果。HEADING_REPEAT 1件を直した後は、不合格は DUPLICATE_TEXT 18件のみ＝章のナレッジ 7 ⑥4 に従い乖離に含めない。前の回と同じ扱い）
  - .imt-meta/tmp/outputs/audit_5-2_7r3_items.json（やり直す3項目）
  - 直した所（成果物）：統合提供価値の区切りの導入文ではなく、「商品の要件を合わせる案」の枠の中の「統合-001」の説明文から、見出しと同じ「統合-001：」を外した（HEADING_REPEAT の解消）
(h) 担当として動いている時は、自分で担当を起こさず、起こしてほしい担当を本体に返す。
(i) Step 2 の --start は打たない。Step 1.5 は対象外。Step 6.7（日本語監査）は行わない（利用者の判断）。ブラウザでは見ない（利用者の判断で合格）。
(j) 結果が返ったら：audit_5-2_7r3_result_1.json を、audit_passed_round2 の kept 48件と合わせずに、そのまま verify_citations.py（--knowledge knowledge_商品開発_07.md --artifact 成果物）にかけ、kept に合格以外・dropped が残らないかを見る。直す乖離が無ければ Step 9.5（build_step_pack.py --cleanup）→ Step 10（audit_runlog.py --check → 内部記録 .imt-meta/audit/商品開発_07_1_<日付>_r3.json）。PyYAML が無く、決着済み項目の記録（settled_gaps.yaml）が読めない警告が出ているので、内部記録に残す
