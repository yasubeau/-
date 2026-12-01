# 成果物監査（第6章2）の起こし直し依頼文（全体の監査の2回目）

(a) 手順書（最初に全文を Read する。大きいので offset を変えて最後まで）：
- /Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.claude/skills/imt-artifact-audit/SKILL.md
- ~/.imt-tools/imt/_system/skills/imt-artifact-audit/SKILL.md

(b) 対象：商品開発編 第6章、章キー 商品開発_06。全体の監査の2回目。監査対象は第6章2。この章に手順のステップ分割は無い（Step 1.5 は対象外）

(c) 成果物：
- /Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/商品開発編_第6章2_必要な機能一覧_EC新商品.html
- 参照用（書き換えない）：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/商品開発編_第6章1_ベネフィット一覧_EC新商品.html
- 材料：.imt-meta/tmp/outputs/ch6_data.json

(d) 作業フォルダ：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo

利用者が決めたこと：Step 6.7（日本語監査）は行わない（最終報告に「日本語の点検はまだ（利用者の判断）」と添える）。ブラウザでの見た目は見ないまま合格（Step 6-b の5。unresolved に入れず、報告に「ブラウザでは見ていません〔利用者の判断で合格〕」）。見込み客に直接聞く調べは行わない。Step 9.5 の片付けは第6章1の監査が終わるまで行わない。中間ファイル・指示文・結果の名前には「6-2」を入れる（audit_items.json・audit_kept.json は第6章1が使う）。

(e) 続きの Step：Step 5-1 の2本の結果の回収（prepare_audit_items.py の --payload .imt-meta/tmp/audit_items_6-2_r2.json --received と --merge → .imt-meta/tmp/audit_kept_6-2_r2.json）から。そのあと Step 5-2（kept の項目だけで audit_request_5-2_6-2r2_1.md を書く。前回の audit_request_5-2_6-2_1.md が型）→ 5-3 と 6-b の結果の回収 → Step 5.5（audit_5-2 と audit_5-3 の判定をまとめて verify_citations.py）→ 6-b の結果の処理（verify_citations.py --artifact-only → ナレッジが決めている所を外す → .imt-meta/tmp/outputs/audit_kousei_mitame_6-2_r2.json に書く。1回目の9件のうち直した分が再び挙がっていないかを見る）→ Step 7 → Step 8 → Step 9（2回目なので合格の判定を .imt-meta/tmp/outputs/audit_passed_round2_商品開発編_第6章2_必要な機能一覧_EC新商品.json に書き出す）→ Step 10（audit_runlog.py --check・内部記録は .imt-meta/audit/商品開発_06_6-2_2026-12-01_<時刻>_r2.json）

済んだもの：Step 1（SI・設定とも 2026-12-01_1522 で最新）・Step 2（audit_runlog --start 済み）・Step 3（章のナレッジ knowledge_商品開発_06.md・商品開発編の全体 knowledge_商品開発.md・レポートガイドを .imt-meta/tmp/packs/ に取得済み。直さないと決めた欠落の記録は PyYAML が無く読めず0件扱い）・Step 4（.imt-meta/tmp/outputs/spec_6-2.json）・Step 4-b（候補80件・.imt-meta/tmp/audit_items_6-2_r2.json）・Step 6 の機械の照合（.imt-meta/tmp/outputs/step6_6-2_r2.json：不合格0・警告1。警告 SENTENCE_TOO_LONG は91字の1文「見込み客に直接聞く調べ…第5章の条件から導きました」で、調べを行っていない理由と材料の列挙が入っており、短くすると意味が落ちるので乖離に含めない）

(f) 起こしてほしい担当と書き出し先（5-1 の2本・5-3・6-b は互いに独立なので並列で起こす）：
- 5-1 の1本目（imt-tanto・sonnet・medium）：.imt-meta/tmp/outputs/audit_request_5-1_6-2r2_1.md → .imt-meta/tmp/outputs/audit_5-1_6-2r2_result_1.json
- 5-1 の2本目（imt-tanto・sonnet・medium）：.imt-meta/tmp/outputs/audit_request_5-1_6-2r2_2.md → .imt-meta/tmp/outputs/audit_5-1_6-2r2_result_2.json
- 5-3 の過剰の列挙（imt-tanto・sonnet・medium）：.imt-meta/tmp/outputs/audit_request_5-3_6-2r2_1.md → .imt-meta/tmp/outputs/audit_5-3_6-2r2_result_1.json
- 6-b の前提を持たない担当（Explore・sonnet・medium）：.imt-meta/tmp/outputs/audit_request_6-b_6-2r2_1.md → .imt-meta/tmp/outputs/audit_6-b_6-2r2_result_1.md
- 5-2 の判定は、5-1 の結果をまとめたあとに、続きの担当（私）が指示文を書いて返す

(g) 中間ファイル：.imt-meta/tmp/audit_items_6-2_r2.json／.imt-meta/tmp/outputs/spec_6-2.json／.imt-meta/tmp/outputs/step6_6-2_r2.json／1回目の記録 .imt-meta/audit/商品開発_06_6-2_2026-12-01_1700.json／1回目の指摘 .imt-meta/tmp/outputs/audit_kousei_mitame_6-2.json（9件。本体が直した後）／1回目の候補・絞り込みの写し .imt-meta/tmp/audit_items_6-2_round1.json・audit_kept_6-2_round1.json

(h) 担当として動いている時は、自分で担当を起こさず、起こしてほしい担当を本体に返す
