imt-artifact-audit を続けてください。これは「全体の監査の2回目」（商品開発編 第3章）の続きです。

(a) 手順書：最初に、/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.claude/skills/imt-artifact-audit/SKILL.md と ~/.imt-tools/imt/_system/skills/imt-artifact-audit/SKILL.md のどちらかを Read で全文（offset で最後まで）読む
(b) 章：商品開発編 第3章 競合調査（章キー 商品開発_03）。全体の監査の2回目。Step 1.5 は対象外。日本語監査 Step 6.7 は利用者の指示で行わない（完了の1行に「日本語監査は行っていません」と書く）。同じ章の別の商品（EC新商品）は比較材料にしない
(c) 成果物：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/商品開発編_第3章_競合調査_土を使わない植物.html（前の章：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/商品開発編_第2章_競合の範囲_土を使わない植物.html）
(d) 作業フォルダ：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo
(e) 続きの Step：Step 5-1 の結果の合わせ（件数照合・和集合）から。その後 Step 5-2、5-3、5.5、6-b、7〜10
(f) 起こしてほしい担当（Step 5-1）：
 - /Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/outputs/audit_request_5-1_c3k2_1.md → .../c3k2_5-1_1.json（model sonnet・effort medium・imt-tanto）
 - /Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/outputs/audit_request_5-1_c3k2_2.md → .../c3k2_5-1_2.json（同上。独立に）
 （Step 6-b・前提を持たない担当）：.../audit_request_6b_c3k2.md → .../c3k2_6b.json（Explore・sonnet・medium。ブラウザは http://127.0.0.1:8765/ の住所を使う）。この担当は Step 5-1 と並行して起こしてよい
(g) ここまでの中間ファイル（すべて /Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/ の下）：spec_c3k2.json（Step 4・候補63件）／audit_items.json（Step 4-b。成果物17件＋章全体46件）／guide_c3k2.json（Step 6 機械照合：不合格0・警告2〔文の長さ44件・見出しの括弧書き1件〕）／packs/knowledge_商品開発_03.md・knowledge_商品開発.md・knowledge_レポートガイド.md（Step 3 で取得済み。Step 1 のバージョン確認も済み、更新なし）。audit_runlog の --start は打ってある
(h) 担当として動いている時は、自分で担当を起こさず、起こしてほしい担当を本体に返す。ブラウザで見る担当には file:// ではなく本体が配信する http://127.0.0.1:8765/ の住所を使う。Step 8 で直す所が出たら、ファイルを書き換えず、直す箇所と直し方の一覧を本体に返す
