# 監査の再開 その2（商品開発編 第8章2 商品要件定義書・全体の監査の2回目・Step 6.7 は行わない〔利用者の判断。最終報告に「日本語の点検はまだ（利用者の判断）」〕・ブラウザは見ないまま合格〔利用者の判断〕）

(a) 手順書（最初に Read で全文読む。大きいので offset を変えて最後まで）：
- /Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.claude/skills/imt-artifact-audit/SKILL.md
- ~/.imt-tools/imt/_system/skills/imt-artifact-audit/SKILL.md
(b) 章：商品開発編 第8章（章キー 商品開発_08。成果物キー 商品開発_08_1）。中間ファイル・指示文・結果の名前には「8-2r2」を入れる。理論の版：2026-12-01_1831。第8章1 は別の担当が2回目を監査中（書き換えない）。Step 9.5 の片付けは第8章1 の2回目の監査が終わるまで行わない
(c) 成果物：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/商品開発編_第8章2_商品要件定義書_EC新商品.html
(d) 作業フォルダ：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo
(e) 続きの Step：Step 5-2 の結果ができてから、Step 5-3（5-2 の結果ができてから起こす）→ Step 5.5（5-2 と 5-3 を1つの JSON にして verify_citations.py）→ Step 6 の結果の扱い（6a の差分は Step 7 へ。6-b の指摘は作った側に返す）→ Step 6-b の結果の機械検証（verify_citations.py --artifact-only。外し方は手順書 Step 6-b の4。入力は .imt-meta/tmp/outputs/audit_6b_8-2r2_result_1.json）→ Step 7 → Step 8（成果物は本体が作り方から直すので、Edit で直さず返す指摘に入れる）→ Step 9（2回目なので合格の判定を .imt-meta/tmp/outputs/audit_passed_round2_商品開発編_第8章2_商品要件定義書_EC新商品.json に書き出す）→ Step 10（audit_runlog.py --check・内部記録は .imt-meta/audit/商品開発_08_8-2_2026-12-01_<時刻>_r2.json）。Step 6.7 は行わない。Step 9.5 は行わない
済んだもの：Step 1〜4-b・Step 6 の機械の照合（guide_8-2r2.json）・Step 5-1（2本の件数照合は両方「一致」。両方が残した27／1本目だけ4／2本目だけ22／合わせて53残し・78落とし。.imt-meta/tmp/audit_kept_8-2r2.json）・担当の結果 6a（7件）と 6-b がファイルにある
(f) 起こしてほしい担当と書き出し先：
- Step 5-2（imt-tanto・sonnet・medium・1本）：.imt-meta/tmp/outputs/audit_request_5-2_8-2r2_1.md → .imt-meta/tmp/outputs/audit_5-2_8-2r2_result_1.json
- Step 5-3（imt-tanto・sonnet・medium）は、5-2 の結果が書き出されてから起こす：.imt-meta/tmp/outputs/audit_request_5-3_8-2r2_1.md → .imt-meta/tmp/outputs/audit_5-3_8-2r2_result_1.json
(g) 中間ファイル：.imt-meta/tmp/spec_8-2r2.json／.imt-meta/tmp/audit_items_8-2r2.json（131件）／.imt-meta/tmp/audit_kept_8-2r2.json（53件）／.imt-meta/tmp/outputs/audit_5-2_8-2r2_items.json（53件）／.imt-meta/tmp/guide_8-2r2.json／.imt-meta/tmp/outputs/audit_6a_8-2r2_result_1.json／.imt-meta/tmp/outputs/audit_6b_8-2r2_result_1.json／1回目の記録 .imt-meta/audit/商品開発_08_8-2_2026-12-01_1950.json
(h) 担当として動いている時は、自分で担当を起こさず、起こしてほしい担当を本体に返す
