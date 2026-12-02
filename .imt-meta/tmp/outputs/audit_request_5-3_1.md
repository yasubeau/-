成果物の見出し・表・欄・セクションを並べ、ナレッジの要求のどれにも対応しないもの（過剰）を列挙してください。

成果物：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/商品開発編_第3章_競合調査_土を使わない植物.html
照らす要求の一覧：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/c3k_items.json の全候補（63件。Read で読む）
ナレッジ本文・レポートガイド本文・前の章の成果物は、5-2 の依頼文（/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/outputs/audit_request_5-2_1.md）に書いたものと同じ。ナレッジとガイドは、暗号化されていて Read で読めないので、bash ~/.imt-tools/imt/_system/tools/execution_check/imt_py.sh ~/.imt-tools/imt/_system/tools/execution_check/build_step_pack.py --show <パス> で最後のページまで読む。
結果の書き出し先：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/outputs/c3k_5-3_1.json

やり方：
- 成果物の見出し・表・欄・セクションを上から全部並べる。それぞれについて、ナレッジ（章・編・レポートガイド）のどの行がそれを要求しているかを探す。レポートガイドが決めている部品（サマリー・この成果物について・決めきれていないこと・活用先・インプットデータ・サイドパネルなど）は要求に当たる
- 要求のどれにも対応しないものだけを挙げる。1件ごとに artifact_quote（成果物の原文を一字一句、離れた箇所を … で繋がずに1続きで）と、探した範囲を書く。verdict は「過剰」
- 削除や修正はしない。判断しない
- 項目名の字面の検索で「対応が無い」としない。内容で探す。言い回しが違うだけで対応しているものは挙げない
- ナレッジの食い違いを理由にしない
- 結果は {"judgements":[{"item_id":"over-1","verdict":"過剰","artifact_quote":"...","searched_for":"..."}, ...]} の形の JSON でパスに書き出す。返事には、書き出したパスと件数だけを書く（中身を貼らない）
