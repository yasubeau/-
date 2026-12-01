【担当の種類】imt-tanto（sonnet・effort medium）。Step 5-2 の判定。23件で100件以下なので1本。

作業フォルダ：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo
担当成果物：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/商品開発編_第5章_条件の把握_EC新商品.html
判定する項目：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/audit_kept.json の kept_item_ids（23件）。各項目の item_id・text・source_line・source_quote は /Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/audit_items.json の items から、item_id で引く。23件すべてを判定する。

材料（暗号化されているので Read ではなく次で読む。最後のページまで読む）：
  bash ~/.imt-tools/imt/_system/tools/execution_check/imt_py.sh ~/.imt-tools/imt/_system/tools/execution_check/build_step_pack.py --show <パス> [--page N]
- 章のナレッジ（判定の正）：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/packs/knowledge_商品開発_05.md
- 商品開発編の共通ナレッジ（成果物の定義）：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/packs/knowledge_商品開発.md（5ページ）
- 構築編 第7章（条件の分類の定義。第5章が委譲している。15ページ）：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/packs/knowledge_構築_07.md
- レポートガイド：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/packs/knowledge_レポートガイド.md
- 条件の元データ（成果物の中身の元）：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/outputs/ch5_conditions.json
- 前の章の成果物：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/商品開発編_第1章_メイン顕在欲求_EC新商品.html／商品開発編_第2章_競合の範囲_EC新商品.html／商品開発編_第3章_競合調査_EC新商品.html／商品開発編_第4章_見込み客リサーチ_EC新商品.html（同じ /成果物/ フォルダ）
- 同じ章の他の成果物：無い（成果物は1つ）。部品のひな形：無い

結果の書き出し先：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/outputs/audit_5-2_r2ch5_result_1.json

指示：SKILL.md（/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.claude/skills/imt-artifact-audit/SKILL.md）の「Step 5-2: 判定」の中の、「指示（このまま、プロンプトに入れる）」の囲みを、そのまま守る（Read で読む。囲みは「渡された項目の全件について…」から「…渡されたものは全部読んでから言う）」まで）。結果は戻り値と、上の書き出し先の JSON（判定の配列。各要素に item_id・verdict と、囲みが決めた欄）の両方で返す。

注意：この成果物の「Claude が決めた」条件の認知度・分類・買不買の妥当性は、本体が構築編 第7章で確かめ済みなので、判定の対象にするのは、渡した23件に書かれた要求だけ。
