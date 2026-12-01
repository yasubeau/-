# 監査の再開（商品開発編 第7章・全体の監査の2回目・Step 6.7 は行わない〔利用者の判断。最終報告に「日本語の点検はまだ（利用者の判断）」〕・ブラウザは見ないまま合格〔利用者の判断〕）

(a) 手順書（最初に Read で全文読む。大きいので offset を変えて最後まで）：
- /Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.claude/skills/imt-artifact-audit/SKILL.md
- ~/.imt-tools/imt/_system/skills/imt-artifact-audit/SKILL.md
(b) 章：商品開発編 第7章（章キー 商品開発_07。成果物キー 商品開発_07_1）。中間ファイル・指示文・結果の名前には「7r2」を入れる。理論の版：作り始め 2026-12-01_1725／取り寄せた本文 2026-12-01_1831（設定一式は更新しない。内部記録に版の違いを残す）
(c) 成果物：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/商品開発編_第7章_提供価値案一覧_EC新商品.html
(d) 作業フォルダ：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo
(e) 続きの Step：Step 5-2 の結果の処理から。Step 5.5（5-2 の判定と、5-3 の過剰〔audit_5-3_7r2_result_1.json〕を1つの JSON にまとめて verify_citations.py。ただし 5-3 の過剰2件は本体が作り方から直すので、Step 7 の削除にはせず、audit_kousei_mitame_7r2.json にすでに入れてある）→ Step 6 の結果（guide_7r2.json。不合格は DUPLICATE_TEXT 18件のみで、章の ⑥4 が決めている所なので乖離に含めず、ぶつかった2つの文を内部記録に残す）→ Step 7 → Step 8 → Step 9（2回目なので合格の判定を .imt-meta/tmp/outputs/audit_passed_round2_商品開発編_第7章_提供価値案一覧_EC新商品.json に書き出す）→ Step 9.5 → Step 10（audit_runlog.py --check・内部記録は .imt-meta/audit/商品開発_07_1_2026-12-01_<時刻>_r2.json）。Step 6.7 は行わない
済んだもの：Step 1〜4-b・Step 5-1 の2本と和集合（受け取り130／1本目 残した51・2本目 残した59／照合は一致／合併：両方が残した39・1本目だけ12・2本目だけ20・合わせて残した71・落とした59／書き出し先 .imt-meta/tmp/audit_kept_7r2.json）・Step 5-3・Step 6 の機械の照合・Step 6a・Step 6-b（誤り4のうち統合提供価値の写しは章の ⑥4 が決めているので外し、改善の提案のうち市場規模の足し算の文は ⑥2 が決めているので外した。残りは audit_kousei_mitame_7r2.json に書き出し済み。引用は成果物にすべてある）
(f) 起こしてほしい担当と書き出し先：
- Step 5-2（imt-tanto・sonnet・effort medium。kept 71件なので1本）：.imt-meta/tmp/outputs/audit_request_5-2_7r2_1.md → .imt-meta/tmp/outputs/audit_5-2_7r2_result_1.json
(g) 中間ファイル：.imt-meta/tmp/spec_7r2.json／.imt-meta/tmp/audit_items_7r2.json（130件）／.imt-meta/tmp/audit_kept_7r2.json（71件）／.imt-meta/tmp/outputs/audit_5-2_7r2_items.json（5-2 の担当する71件）／.imt-meta/tmp/guide_7r2.json／.imt-meta/tmp/outputs/audit_5-1_7r2_result_1.json・_2.json／audit_5-3_7r2_result_1.json／audit_6a_7r2_result_1.json／audit_6-b_7r2_result_1.md／.imt-meta/tmp/outputs/audit_kousei_mitame_7r2.json（作った側に返す指摘・18件）／1回目の指摘 audit_kousei_mitame_7.json
(h) 担当として動いている時は、自分で担当を起こさず、起こしてほしい担当を本体に返す
