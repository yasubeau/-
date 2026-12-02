imt-artifact-audit を「全体の監査の2回目」として、担当（続きの Step）から再開してください。

(a) 手順書：最初に Read で全文読む
  /Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.claude/skills/imt-artifact-audit/SKILL.md
  ~/.imt-tools/imt/_system/skills/imt-artifact-audit/SKILL.md
(b) 章：商品開発編 第1章（章キー 商品開発_01）。全体の監査の2回目。中間ファイルの名前は c1k2
(c) 成果物：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/商品開発編_第1章_メイン顕在欲求_土を使わない植物.html
(d) 作業フォルダ：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo
(e) 続きの Step：Step 5-1 の2本の結果の回収（prepare_audit_items.py --payload/--received → --merge → audit_kept.json）→ Step 5-2 → 5-3 → 5.5 → Step 7。Step 6-b の結果は audit_c1k2_6b_result.json から、verify_citations.py --artifact-only にかけ、audit_kousei_mitame.json に書き出す
(f) 起こしてほしい担当の書き出し先（第1陣・3本並列）：
  - 5-1 1本目：指示 audit_request_c1k2_5-1_1.md → .imt-meta/tmp/outputs/audit_c1k2_51_result_1.json
  - 5-1 2本目：指示 audit_request_c1k2_5-1_2.md → .imt-meta/tmp/outputs/audit_c1k2_51_result_2.json
  - 6-b（agentType Explore）：指示 audit_request_c1k2_6-b_1.md → .imt-meta/tmp/outputs/audit_c1k2_6b_result.json
(g) 中間ファイル：.imt-meta/tmp/c1k2_spec.json（Step 4）／.imt-meta/tmp/audit_items.json（候補120件。成果物22・章全体98。--artifact は 商品開発_01_1）／.imt-meta/tmp/c1k2_guide.json（Step 6 の機械照合。不合格0・警告1件 SENTENCE_TOO_LONG）／ナレッジ .imt-meta/tmp/packs/knowledge_商品開発_01.md・knowledge_レポートガイド.md（今回取り直した）
(h) 担当として動いている時は、自分で担当を起こさず、起こしてほしい担当を本体に返す。ブラウザで見る担当には file:// ではなく本体が配信する http://127.0.0.1:8765/ の住所を使う
(i) 利用者の指示：Step 6.7（日本語監査）は行わない（完了の1行に「日本語監査は行っていません」）。Step 1.5 は対象外。Step 8 で直す所が出たらファイルを書き換えず、直す箇所と直し方の一覧を本体に返す
