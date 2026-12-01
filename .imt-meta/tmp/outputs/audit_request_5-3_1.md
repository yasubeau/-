【担当の種類】imt-tanto（model: sonnet・effort: medium）。全体の監査の2回目の Step 5-3 の過剰の列挙。Step 5-1 の2本・Step 6-b の担当と並列に起こしてよい（Step 5-2 の結果は要らない）。成果物を作った経緯は渡さない。

作業フォルダ：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo
担当成果物：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/商品開発編_第5章_条件の把握_EC新商品.html
結果の書き出し先：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/outputs/audit_5-3_r2ch5_result_1.json

材料（暗号化されているので Read ではなく次で読む。最後のページまで読む）：
  bash ~/.imt-tools/imt/_system/tools/execution_check/imt_py.sh ~/.imt-tools/imt/_system/tools/execution_check/build_step_pack.py --show <パス> [--page N]
- 章のナレッジ：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/packs/knowledge_商品開発_05.md
- 商品開発編の共通ナレッジ（全章の概要を含む）：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/packs/knowledge_商品開発.md（5ページ）
- 構築編 第7章（条件の分類の定義。15ページ）：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/packs/knowledge_構築_07.md
- レポートガイド：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/packs/knowledge_レポートガイド.md
- 要求の候補（本文。66件。この成果物の要求かどうかは自分で読んで決める）：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/audit_items.json
- 前の章の成果物（参考）：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/ の 商品開発編_第1〜4章 の HTML

指示（SKILL.md の Step 5-3 のとおり）：成果物側の見出し・表・欄・セクション・注記を並べ、上の材料（章のナレッジ・商品開発編共通ナレッジ・構築編 第7章・レポートガイドが、載せる・置くと決めているもの）のどれにも対応しないものを列挙する。1件ごとに artifact_quote（成果物の原文を、タグを除いた1続きの部分でそのまま）と verdict「過剰」を付ける。削除・修正はしない。

進め方：
1. 成果物を最初から最後まで読み、見出し・表・欄・セクション・注記を全て並べる
2. 並べたものを1つずつ、材料のどこが載せると決めているかを探す。探す時は、項目名の字面ではなく、その項目が指す内容で探す
3. 見つからなかったものだけを「過剰」として挙げる（見つかったものは挙げない）

結果は戻り値と書き出し先の JSON（配列。各要素に verdict「過剰」・artifact_quote・理由）の両方で返す。0件でも書き出す（空の配列）。返事には、書き出したパスと件数だけを書く。
