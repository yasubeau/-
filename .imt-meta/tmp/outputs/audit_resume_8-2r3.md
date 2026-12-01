# 監査の再開（商品開発編 第8章2 商品要件定義書・変わった所だけを確かめる回 r3。Step 6.7 は行わない〔利用者の判断。最終報告に「日本語の点検はまだ（利用者の判断）」〕・ブラウザは見ないまま合格〔利用者の判断〕）

(a) 手順書（最初に Read で全文読む。大きいので offset を変えて最後まで）：
- /Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.claude/skills/imt-artifact-audit/SKILL.md
- ~/.imt-tools/imt/_system/skills/imt-artifact-audit/SKILL.md
  使う所は Step 9 (c)「変わった所だけを確かめる回」。Step 2 の --start は打たない。Step 1.5 は対象外。
(b) 章：商品開発編 第8章（章キー 商品開発_08。成果物キー 商品開発_08_1）。中間ファイル・指示文・結果の名前には「8-2r3」を入れる。理論の版：2026-12-01_1831
(c) 成果物：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/商品開発編_第8章2_商品要件定義書_EC新商品.html
(d) 作業フォルダ：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo
(e) 続きの Step：(c) の1「dropped の5件だけを Step 5-2 で判定し直す」の結果ができてから、Step 5.5（verify_citations.py）→ 要修正・欠落があれば Step 7・Step 8 → 直した所に (c) をもう一度 → Step 10（audit_runlog.py --check と内部記録の書き出し）。Step 9.5 の片付けは、第8章1 の確認が終わっていなければ行わない
済んだもの：Step 1（SI・設定とも最新 2026-12-01_1831）／Step 3（商品開発_08・レポートガイド・規制コスト・製造サイド連携・商品開発の本文を .imt-meta/tmp/packs/ に取得済み）／(c) の1（verify_citations.py を 2回目の合格の判定 33件にかけた。28件は合格のまま、5件が dropped：.imt-meta/tmp/outputs/audit_c1_8-2r3.json）／(c) の2（check_report_guide.py：不合格0件・警告2件〔SENTENCE_TOO_LONG 5件は ID の並びと引用を含む文・複数の事実を1文に載せた文で、短くすると意味が落ちるため乖離にしない／REFERENCE_ONLY 1件は内容を書いた文なので乖離にしない〕：.imt-meta/tmp/outputs/audit_c2_8-2r3.json）
(f) 起こしてほしい担当と書き出し先：
- Step 5-2（imt-tanto・sonnet・medium・1本・5件）：.imt-meta/tmp/outputs/audit_request_5-2_8-2r3_1.md → .imt-meta/tmp/outputs/audit_5-2_8-2r3_result_1.json
(g) 中間ファイル：.imt-meta/tmp/outputs/audit_5-2_8-2r3_items.json（5件）／audit_c1_8-2r3.json／audit_c2_8-2r3.json／2回目の合格の判定 .imt-meta/tmp/outputs/audit_passed_round2_商品開発編_第8章2_商品要件定義書_EC新商品.json
(h) 担当として動いている時は、自分で担当を起こさず、起こしてほしい担当を本体に返す
