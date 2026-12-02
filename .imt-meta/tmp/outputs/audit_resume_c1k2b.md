imt-artifact-audit を「全体の監査の2回目」として、担当（続きの Step）から再開してください。

(a) 手順書：最初に Read で全文読む（ファイルが長いので、Read は offset 482 以降も続けて読む。allow_large を使う）
  /Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.claude/skills/imt-artifact-audit/SKILL.md
(b) 章：商品開発編 第1章（章キー 商品開発_01）。全体の監査の2回目。中間ファイルの名前は c1k2
(c) 成果物：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/商品開発編_第1章_メイン顕在欲求_土を使わない植物.html
(d) 作業フォルダ：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo
(e) 続きの Step：Step 5-2 の結果の回収 → Step 5-3 の結果の回収 → Step 5.5（判定をまとめて verify_citations.py）→ Step 7。Step 5-1・Step 6・Step 6-b は済み（audit_kept.json は68件。audit_c1k2_kousei_mitame.json 書き出し済み）
(f) 起こしてほしい担当の書き出し先（2本並列）：
  - 5-2：指示 .imt-meta/tmp/outputs/audit_request_c1k2_5-2_1.md → .imt-meta/tmp/outputs/audit_c1k2_52_result_1.json
  - 5-3：指示 .imt-meta/tmp/outputs/audit_request_c1k2_5-3_1.md → .imt-meta/tmp/outputs/audit_c1k2_53_result_1.json
(g) 中間ファイル：.imt-meta/tmp/audit_items.json／.imt-meta/tmp/audit_kept.json（68件）／.imt-meta/tmp/c1k2_guide.json（Step 6。不合格0・警告 SENTENCE_TOO_LONG は乖離に含めない）／.imt-meta/tmp/outputs/audit_c1k2_kousei_mitame.json（Step 6-b。8件）／ナレッジ .imt-meta/tmp/packs/knowledge_商品開発_01.md・knowledge_レポートガイド.md
(h) 担当として動いている時は、自分で担当を起こさず、起こしてほしい担当を本体に返す
(i) 利用者の指示：Step 6.7（日本語監査）は行わない（完了の1行に「日本語監査は行っていません」）。Step 1.5 は対象外。Step 8 で直す所が出たらファイルを書き換えず、直す箇所と直し方の一覧を本体に返す
