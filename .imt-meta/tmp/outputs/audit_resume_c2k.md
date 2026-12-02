imt-artifact-audit を続けてください（担当として動く時は、自分で担当を起こさず、起こしてほしい担当を本体に返す。ブラウザで見る担当には file:// ではなく本体が配信する http://127.0.0.1:8765/ の住所を使う）。
(a) 手順書：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.claude/skills/imt-artifact-audit/SKILL.md と ~/.imt-tools/imt/_system/skills/imt-artifact-audit/SKILL.md（最初に Read で全文読む。長いので offset で最後まで）
(b) 商品開発編 第2章・章キー 商品開発_02。中間ファイルの名前に c2k を付ける。日本語監査 Step 6.7 は利用者の指示で行わない。Step 1.5 は対象外。Step 8 で直す所が出たら、ファイルを書き換えず直す箇所と直し方の一覧を本体に返す
(c) 成果物：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/商品開発編_第2章_競合の範囲_土を使わない植物.html（前の章：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/商品開発編_第1章_メイン顕在欲求_土を使わない植物.html）
(d) 作業フォルダ：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo
(e) 続きの Step：5.5（5-2 と 5-3 の結果の回収と引用の機械検証）→ Step 6-b の結果の処理（verify_citations.py --artifact-only、audit_kousei_mitame を c2k で書き出し）→ Step 7（分類）→ Step 8 は直す箇所の一覧を返す
(f) 完了した担当の書き出し先（起こしてもらう担当）：
  .imt-meta/tmp/outputs/audit_c2k_52_result_1.json（指示文 audit_request_c2k_5-2_1.md）
  .imt-meta/tmp/outputs/audit_c2k_53_result_1.json（指示文 audit_request_c2k_5-3_1.md）
  .imt-meta/tmp/outputs/audit_c2k_6b_result.json（指示文 audit_request_c2k_6-b_1.md。Explore・ブラウザで見る）
(g) 済んだ中間ファイル：.imt-meta/tmp/c2k_spec.json、c2k_audit_items.json、c2k_audit_kept.json（Step 5-1 の和集合・残した25件）、c2k_guide.json（Step 6 機械照合：不合格0・警告1〔SENTENCE_TOO_LONG 1件〕）。5-1 の結果：audit_c2k_5-1_1.json・audit_c2k_5-1_2.json（照合は一致）。取り込み済みナレッジ：.imt-meta/tmp/packs/knowledge_商品開発_02.md、knowledge_商品開発.md、knowledge_レポートガイド.md（読むには build_step_pack.py --show）
(h) 担当として動いている時は、自分で担当を起こさず、起こしてほしい担当を本体に返す
(i) 本体からの補足：材料は .imt-meta/tmp/outputs/deep_soilless_ceramic.md、記録は .imt-design-records/商品開発編_進め方の選択_本格ギア.md（進め方の選択は「見込み客に直接聞く調べは行わない」「利用者が決める所を Claude に任せる」。調べる範囲は Claude が決めて印を付けた）
