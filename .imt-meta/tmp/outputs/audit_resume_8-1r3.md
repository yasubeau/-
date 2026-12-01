# 監査の続き（変わった所だけを確かめる回・8-1r3）

(a) 手順書：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.claude/skills/imt-artifact-audit/SKILL.md と ~/.imt-tools/imt/_system/skills/imt-artifact-audit/SKILL.md（同じ中身。最初に Read で全文読む。Step 9 (c)・Step 7・Step 9.5・Step 10 が続きに関わる）
(b) 章：商品開発編 第8章（章キー 商品開発_08。成果物キー 商品開発_08_1）。中間ファイルの名前には「8-1r3」を入れる。理論の版 2026-12-01_1831
(c) 成果物：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/商品開発編_第8章1_製造サイドに渡す要件定義書_EC新商品.html（読むのは製造サイド）
(d) 作業フォルダ：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo
(e) 続きの Step：Step 9 (c) の 1 のうち、dropped 6件の Step 5-2 の判定のやり直し → Step 5.5（verify_citations.py）→ Step 7（乖離があれば）→ Step 9.5 は第8章2 の確認が終わるまで行わない → Step 10（audit_runlog.py --check の前に、Step 2 の --start は打たない）
(f) 起こしてほしい担当：audit_request_5-2_8-1r3_1.md → /Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/outputs/judge_8-1r3_5-2.json
(g) ここまでの中間ファイル（すべて .imt-meta/tmp/outputs/ の下）：verify_r3.json（Step 9 (c) の1の検証。kept 36・dropped 6）／items_8-1r3_5-2.json（dropped 6件）／guide_r3.json（Step 6 の機械照合：不合格0・警告1）／knowledge は .imt-meta/tmp/packs/ に商品開発_08・レポートガイド・規制コスト・製造サイド連携・商品開発を取得済み
(h) 担当として動いている時は、自分で担当を起こさず、起こしてほしい担当を本体に返す

## 決まっていること
- 日本語監査（Step 6.7）は行わない（利用者の判断）。最終報告に「日本語の点検はまだ（利用者の判断）」と添える
- ブラウザでの見た目は「見ないまま合格」（利用者の判断）。報告に「ブラウザでは見ていません〔利用者の判断で合格〕」
- guide_r3.json の警告1件（REFERENCE_ONLY：R14「説明書など、商品に付けるもの」の括弧）は、本文を読んで、参照のみの記述ではなく、何を指すかを書いた説明なので、乖離に含めない（判断済み）
- 判定のやり直しが全件合格なら、乖離ゼロ。unresolved は空。Step 10 の1行は「監査PASS（…日本語の点検はまだ〔利用者の判断〕・ブラウザでは見ていません〔利用者の判断で合格〕）」
