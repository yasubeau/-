# 監査の再開（商品開発編 第8章1 製造サイドに渡す要件定義書・全体の監査の2回目・Step 6.7 は行わない〔利用者の判断。最終報告に「日本語の点検はまだ（利用者の判断）」〕・ブラウザは見ないまま合格〔利用者の判断〕）

(a) 手順書（最初に Read で全文読む。大きいので offset を変えて最後まで）：
- /Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.claude/skills/imt-artifact-audit/SKILL.md
- ~/.imt-tools/imt/_system/skills/imt-artifact-audit/SKILL.md
(b) 章：商品開発編 第8章（章キー 商品開発_08。成果物キー 商品開発_08_1）。全体の監査の2回目。中間ファイル・指示文・結果の名前には「8-1r2」を入れる
(c) 成果物：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/商品開発編_第8章1_製造サイドに渡す要件定義書_EC新商品.html
    参照のみ（書き換えない）：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/商品開発編_第8章2_商品要件定義書_EC新商品.html
(d) 作業フォルダ：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo
(e) 続きの Step：Step 5-1 の処理は済み（audit_kept_8-1r2.json 59件）。Step 5-2 と 5-3 の結果の処理から → Step 5.5（100件ごと・imt-tanto・sonnet・medium。材料は (g)）→ Step 5-3（過剰の列挙）→ Step 5.5 → Step 7 → Step 8 → Step 9 (b)（合格の判定を audit_passed_round2_商品開発編_第8章1_製造サイドに渡す要件定義書_EC新商品.json に書き出す）→ Step 6-b の結果の処理（audit_kousei_mitame_8-1r2.json に書き出す）→ Step 10。Step 6.7 は行わない。Step 9.5 の片付けは行わない（第8章2 の監査が終わるまで）
済んだもの：Step 1（SI・設定とも 2026-12-01_1831 で最新）・Step 1.5（対象外）・Step 2（audit_runlog.py --start 済み）・Step 3（本文の取り直し 済み）・Step 4・Step 4-b（候補131件）・Step 6 の機械の照合（不合格0件・警告1件 REFERENCE_ONLY は1回目と同じ文。他の場所を指して済ませる書き方ではないので乖離に含めない）
(f) 起こしてほしい担当の書き出し先：
- Step 5-1 の1本目：指示文 .imt-meta/tmp/outputs/audit_request_5-1_8-1r2_1.md → .imt-meta/tmp/outputs/audit_5-1_8-1r2_result_1.json
- Step 5-1 の2本目：指示文 .imt-meta/tmp/outputs/audit_request_5-1_8-1r2_2.md → .imt-meta/tmp/outputs/audit_5-1_8-1r2_result_2.json
- Step 6-b（Explore・opus・ブラウザは使わせない。本体が起こす）：指示文 .imt-meta/tmp/outputs/audit_request_6-b_8-1r2_1.md → .imt-meta/tmp/outputs/audit_6b_8-1r2_result_1.json
(g) 中間ファイル（すべて作業フォルダの .imt-meta/tmp/ 以下）：
- spec_8-1r2.json／audit_items_8-1r2.json（候補131件）／outputs/audit_step6_8-1r2.json
- packs/knowledge_商品開発_08.md／knowledge_レポートガイド.md／knowledge_規制コスト.md／knowledge_製造サイド連携.md／knowledge_商品開発.md
- Step 5-2 の材料：成果物／outputs/ch8_data.json・ch7_data.json／前の章の成果物（成果物/商品開発編_第1章〜第7章*.html）／第8章2（読むだけ）
- 1回目の記録：.imt-meta/audit/商品開発_08_1_2026-12-01_round1.json
(h) 担当として動いている時は、自分で担当を起こさず、起こしてほしい担当を本体に返す
(i) 前提：見込み客に直接聞く調べを行わない／利用者が決める所を Claude に任せている。要件を合わせる案は利用者が「枕で進める」と決めた（統合-001）。第8章が判定を委ねているナレッジ＝規制コスト・製造サイド連携・商品開発編の全体。R16・R17・R19・R20 の売り方・届け方の要件は、章のナレッジが決めた書き方（直さない）

## 追記（5-2・5-3 の担当を起こした後）
- 5-1 の処理は済み（両方が残した51・1本目だけ1・2本目だけ7・合わせて59・落とした72）。.imt-meta/tmp/audit_kept_8-1r2.json
- 5-2：指示文 .imt-meta/tmp/outputs/audit_request_5-2_8-1r2_1.md → .imt-meta/tmp/outputs/audit_5-2_8-1r2_result_1.json（59件・1本）
- 5-3：指示文 .imt-meta/tmp/outputs/audit_request_5-3_8-1r2_1.md → .imt-meta/tmp/outputs/audit_5-3_8-1r2_result_1.json
- 続き：Step 5.5（verify_citations.py）→ Step 7 → Step 8 → Step 9 (b) → Step 6-b の結果の処理（audit_6b_8-1r2_result_1.json → audit_kousei_mitame_8-1r2.json）→ Step 10
- Step 6-b の結果の処理は済み：audit_kousei_mitame_8-1r2.json（返す指摘11件・ナレッジが決めているため外した3件）。残りは 5-2・5-3 の結果の処理→Step 5.5→7→8→9(b)→10
