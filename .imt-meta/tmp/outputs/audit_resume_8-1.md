# 監査の再開（商品開発編 第8章1 製造サイドに渡す要件定義書・全体の監査の1回目・Step 6.7 は行わない〔利用者の判断。最終報告に「日本語の点検はまだ（利用者の判断）」〕・ブラウザは見ないまま合格〔利用者の判断〕）

(a) 手順書（最初に Read で全文読む。大きいので offset を変えて最後まで）：
- /Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.claude/skills/imt-artifact-audit/SKILL.md
- ~/.imt-tools/imt/_system/skills/imt-artifact-audit/SKILL.md
(b) 章：商品開発編 第8章（章キー 商品開発_08。成果物キー 商品開発_08_1）。中間ファイル・指示文・結果の名前には「8-1」を入れる（第8章2 の監査と名前がぶつからないように。audit_items.json・audit_kept.json は使わず audit_items_8-1.json・audit_kept_8-1.json）。理論の版：作り始め 2026-12-01_1831／取り寄せた本文 2026-12-01_1831（同じ）
(c) 成果物：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/商品開発編_第8章1_製造サイドに渡す要件定義書_EC新商品.html
    対になる成果物（参照のみ・書き換えない）：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/商品開発編_第8章2_商品要件定義書_EC新商品.html
(d) 作業フォルダ：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo
(e) 続きの Step：Step 5-1 の2本の結果の処理から。Step 5-1（件数の照合 prepare_audit_items.py --payload audit_items_8-1.json --received <各結果>・和集合 --merge … --out .imt-meta/tmp/audit_kept_8-1.json）→ Step 5-2（100件ごと・判定の担当 imt-tanto。渡す材料は下の (g)）→ Step 5-3（過剰の列挙）→ Step 5.5（verify_citations.py）→ Step 7 → Step 8 → Step 9（1回目。Step 6-b で作った側に返す指摘が出なければ、続けて全体の監査の2回目を行うが、本体が「全体の監査の2回目」として呼び直す形でよい）→ Step 10。Step 9.5 の片付けは、第8章2 の監査が終わるまで行わない。Step 6.7 は行わない
済んだもの：Step 1（SI・設定とも 2026-12-01_1831 で最新）・Step 1.5（対象外）・Step 2（audit_runlog.py --start 済み）・Step 3（本文の取り寄せ 済み）・Step 4・Step 4-b（候補131件＝成果物16＋章全体115）・Step 6 の機械の照合（不合格0件・警告1件 REFERENCE_ONLY。警告の文は要件の本文「合う高さと硬さを、店員などの判断によらず…」で、他の場所を指して済ませる書き方ではないので、乖離に含めない）
(f) 起こしてほしい担当の書き出し先：
- Step 5-1 の1本目：指示文 .imt-meta/tmp/outputs/audit_request_5-1_8-1_1.md → .imt-meta/tmp/outputs/audit_5-1_8-1_result_1.json
- Step 5-1 の2本目：指示文 .imt-meta/tmp/outputs/audit_request_5-1_8-1_2.md → .imt-meta/tmp/outputs/audit_5-1_8-1_result_2.json
- Step 6-b（Explore・opus・ブラウザは使わせない）：指示文 .imt-meta/tmp/outputs/audit_request_6-b_8-1_1.md → .imt-meta/tmp/outputs/audit_6b_8-1_result_1.json
(g) 中間ファイル（すべて作業フォルダの .imt-meta/tmp/ 以下）：
- spec_8-1.json（Step 4 の出力）／audit_items_8-1.json（候補131件）
- outputs/audit_step6_8-1.json（Step 6 の結果）
- packs/knowledge_商品開発_08.md（章のナレッジ）／packs/knowledge_レポートガイド.md／packs/knowledge_規制コスト.md／packs/knowledge_製造サイド連携.md／packs/knowledge_商品開発.md（商品開発編の冒頭の「成果物の定義（全章に共通）」）
- Step 5-2 の材料：成果物（上の (c)）／材料のデータ .imt-meta/tmp/outputs/ch8_data.json・ch7_data.json／前の章の成果物（成果物/商品開発編_第1章〜第7章*.html）／同じ章の他の成果物＝第8章2（読むだけ）
(h) 担当として動いている時は、自分で担当を起こさず、起こしてほしい担当を本体に返す
(i) 前提：見込み客に直接聞く調べを行わない／利用者が決める所を Claude に任せている。要件を合わせる案は利用者が「枕で進める」と決めた（統合-001）。第8章が判定を委ねているナレッジ＝規制コスト・製造サイド連携・商品開発編の全体（成果物の定義）


（続き・更新）Step 5-1 の処理は済み（件数の照合 一致・和集合 両方52＋2本目だけ13＝65件・落とした66件。audit_kept_8-1.json 作成済み）。6-b の結果ファイルは受領済み（誤り6・確かめられなかった4・改善の提案3）。
続きの Step：Step 5-2・5-3 の2本の結果を受け取ったあと、Step 5.5（判定JSONの束ね→verify_citations.py）から。
起こしてほしい担当：
- Step 5-2：指示文 .imt-meta/tmp/outputs/audit_request_5-2_8-1_1.md → .imt-meta/tmp/outputs/audit_5-2_8-1_result_1.json（imt-tanto・sonnet・medium・65件）
- Step 5-3：指示文 .imt-meta/tmp/outputs/audit_request_5-3_8-1_1.md → .imt-meta/tmp/outputs/audit_5-3_8-1_result_1.json（imt-tanto・sonnet・medium）
