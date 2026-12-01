# 監査の再開（商品開発編 第6章1・全体の監査の2回目・Step 6.7 は行わない〔利用者の判断。最終報告に「日本語の点検はまだ（利用者の判断）」〕・ブラウザは見ないまま合格〔利用者の判断〕）

(a) 手順書（最初に Read で全文読む。大きいので offset を変えて最後まで）：
- /Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.claude/skills/imt-artifact-audit/SKILL.md
- ~/.imt-tools/imt/_system/skills/imt-artifact-audit/SKILL.md
(b) 章：商品開発編 第6章（章キー 商品開発_06）。この監査の対象は第6章1。この章に手順のステップ分割は無い（Step 1.5 は対象外）。中間ファイル・指示文・結果の名前には「6-1r2」を入れる
(c) 成果物：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/商品開発編_第6章1_ベネフィット一覧_EC新商品.html（参照用・書き換えない：成果物/商品開発編_第6章2_必要な機能一覧_EC新商品.html）
(d) 作業フォルダ：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo
(e) 続きの Step：Step 5-1 の結果の照合と和集合（prepare_audit_items.py --payload .imt-meta/tmp/audit_items_6-1r2.json --received …／--merge … --out .imt-meta/tmp/audit_kept_6-1r2.json）→ Step 5-2（kept の項目を100件ごとに判定。指示文は本体の手順書 Step 5-2 のとおり書く。渡す材料：packs の knowledge_商品開発_06.md・knowledge_商品開発.md・knowledge_構築_02.md・knowledge_理論.md・knowledge_レポートガイド.md、前の章の成果物 第1〜5章、参照用 第6章2）→ Step 5-3（過剰の列挙）→ Step 5.5 → Step 6-b の結果の処理（audit_6-b_6-1r2_result_1.json → verify_citations.py --artifact-only → 章のナレッジが決めている所を外す → .imt-meta/tmp/outputs/audit_kousei_mitame_6-1r2.json に書く。1回目の指摘 audit_kousei_mitame_6-1.json のうち本体が直した分と同じものが再び挙がっていないかを見る）→ Step 7 → Step 8 → Step 9（2回目なので合格の判定を .imt-meta/tmp/outputs/audit_passed_round2_商品開発編_第6章1_ベネフィット一覧_EC新商品.json に書き出す）→ Step 9.5（packs の本文を片付ける）→ Step 10（audit_runlog.py --check・内部記録は .imt-meta/audit/商品開発_06_1_2026-12-01_<時刻>_r2.json）。Step 6.7 は行わない
済んだもの：Step 1（SI は手元 2026-12-01_1522、理論サーバーは 2026-12-01_1725。利用者の決めにより設定一式の更新は行わない。内部記録に版の違いを残す）・Step 2（audit_runlog --start 済み）・Step 3（章のナレッジ 商品開発_06・商品開発編の全体・レポートガイド・構築_02・理論を packs に 1725 の版で取得。商品開発_06・商品開発・レポートガイド・理論の本文の指紋は 1522 で取った時と同じ。構築_02 の指紋は bfbfe2b40013 で字数は 58145、前回との比較は theory_version.json で）・Step 4・4-b（候補80件＝成果物22＋章全体58）・Step 6 の機械の照合（不合格0・警告1：SENTENCE_TOO_LONG 最長92字。1回目も同じで、短くすると意味が落ちるため乖離にしなかった。本文で同じ文かを確かめる）
(f) 起こしてほしい担当と書き出し先（3本を並行してよい）：
- Step 5-1 の1本目（imt-tanto・sonnet・effort medium）：.imt-meta/tmp/outputs/audit_request_5-1_6-1r2_1.md → .imt-meta/tmp/outputs/audit_5-1_6-1r2_result_1.json
- Step 5-1 の2本目（imt-tanto・sonnet・effort medium）：.imt-meta/tmp/outputs/audit_request_5-1_6-1r2_2.md → .imt-meta/tmp/outputs/audit_5-1_6-1r2_result_2.json
- Step 6-b の前提を持たない担当（Explore・model opus・effort medium。1回目に sonnet が安全のしくみで止まったため）：.imt-meta/tmp/outputs/audit_request_6-b_6-1r2_1.md → .imt-meta/tmp/outputs/audit_6-b_6-1r2_result_1.json
(g) 中間ファイル：.imt-meta/tmp/spec_6-1r2.json／.imt-meta/tmp/audit_items_6-1r2.json（80件）／.imt-meta/tmp/outputs/ch6-1r2_step6.json（Step 6 の結果）／1回目の内部記録 .imt-meta/audit/商品開発_06_1_2026-12-01_1752.json／1回目の指摘 .imt-meta/tmp/outputs/audit_kousei_mitame_6-1.json／直す前の写し .imt-meta/tmp/ch6-1_before_r1fix.html
(h) 担当として動いている時は、自分で担当を起こさず、起こしてほしい担当を本体に返す
