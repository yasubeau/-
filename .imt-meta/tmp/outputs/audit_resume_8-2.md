統合マーケ理論の成果物監査（第8章2 商品要件定義書・全体の監査の1回目）の続きです。

(a) 手順書（最初に Read で全文読む）：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.claude/skills/imt-artifact-audit/SKILL.md と ~/.imt-tools/imt/_system/skills/imt-artifact-audit/SKILL.md
(b) 対象：商品開発編 第8章（章キー 商品開発_08。成果物キー 商品開発_08_1）の第8章2 商品要件定義書。理論の版：作り始め 2026-12-01_1831／取り寄せた本文 2026-12-01_1831（同じ）。第8章1 は別の担当が監査中（書き換えない。片付け Step 9.5 は第8章1 の監査が終わるまで行わない）
(c) 成果物：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/商品開発編_第8章2_商品要件定義書_EC新商品.html
(d) 作業フォルダ：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo
(e) 続きの Step：Step 5-2 の結果の回収 → Step 5-3（指示文は書いてあるが、5-2 の結果が書き出されてから起こす）→ Step 5.5 → Step 7 → Step 8 → Step 9 → Step 10。Step 1・2・3・4・4-b・5-1（回収・和集合）・6・6-b（機械検証）は済み
(f) 起こしてほしい担当と書き出し先（5-3 は 5-2 の結果ができてから）：
  - .imt-meta/tmp/outputs/audit_request_5-2_8-2_1.md → .imt-meta/tmp/outputs/audit_5-2_8-2_result_1.json（imt-tanto・sonnet・medium。項目は48件で100件以下なので1本）
  - .imt-meta/tmp/outputs/audit_request_5-3_8-2_1.md → .imt-meta/tmp/outputs/audit_5-3_8-2_result_1.json（imt-tanto・sonnet・medium）
(g) ここまでの中間ファイル（すべて <作業フォルダ>/.imt-meta/ の下）：
  - tmp/spec_8-2.json・tmp/audit_items_8-2.json（候補131件）
  - tmp/audit_kept_8-2.json（5-1 の和集合：両方42・1本目だけ3・2本目だけ3・合わせて48・落とした83）
  - tmp/outputs/audit_5-2_8-2_items.json（5-2 の担当項目48件）
  - tmp/outputs/guide_check_8-2.json（Step 6：不合格0件・警告2件は乖離としない）
  - tmp/outputs/audit_6b_8-2_result_1.json・audit_6b_8-2_for_verify.json・verify_6b_8-2.json（Step 6-b：11件すべて引用あり）
  - tmp/outputs/audit_kousei_mitame_8-2.json（6-b の指摘11件。作った側に返す）
  - tmp/packs/knowledge_商品開発_08.md・knowledge_商品開発.md・knowledge_規制コスト.md・knowledge_製造サイド連携.md・knowledge_レポートガイド.md
  - audit/runlog.jsonl（--start は記録済み。打ち直さない）
(h) 担当として動いている時は、自分で担当を起こさず、起こしてほしい担当を本体に返す。
(i) 利用者が決めたこと：Step 6.7 は行わない（最終報告に「日本語の点検はまだ（利用者の判断）」）。ブラウザでは見ないまま合格（Step 10 に「ブラウザでは見ていません〔利用者の判断で合格〕」）。中間ファイル・結果の名前には「8-2」を入れる。
(j) 前提：Step 5-2 の指示文を参照。6-b の指摘は作った側（本体）が作り方から直すので、成果物を Edit で直さず返す。
(k) 戻す時の報告：完了報告1行（Step 10 の形）を、本体に返す。
