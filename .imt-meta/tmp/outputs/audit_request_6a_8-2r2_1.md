【担当の種類】imt-tanto（model: sonnet・effort: medium）。全体の監査の2回目の Step 6 の「準拠確認の担当が読んで判断する項目」。成果物を作った経緯は渡さない。Step 5-1 の2本・6-b と並行して起こしてよい。

お願い：レポートガイド A-0-2「成果物監査が読んで判断する項目」の表のうち、「誰が読むか」が準拠確認の担当の6行（セクションの中身／定義集と前提の置き場所／導入文の中身／サマリーの数値／引用の適切さ／活用先の宛先）を、ガイド本文と成果物を読んで突き合わせ、差分を挙げてください。

渡すもの
- 成果物（Read で読める）：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/商品開発編_第8章2_商品要件定義書_EC新商品.html
- 章のナレッジ（暗号化。次で最後のページまで読む）：bash ~/.imt-tools/imt/_system/tools/execution_check/imt_py.sh ~/.imt-tools/imt/_system/tools/execution_check/build_step_pack.py --show /Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/packs/knowledge_商品開発_08.md （--page 2 以降もあれば読む）。この成果物は第8章2 の分で、第8章1（製造サイドに渡す要件定義書）だけに当たる規定は対象にしない
- 章のナレッジが指す他の本文（同じ --show。必要な所だけ --grep <文字列> --out /Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/packs/ で探してよい）：.../packs/knowledge_商品開発.md ／ knowledge_規制コスト.md ／ knowledge_製造サイド連携.md
- レポートガイド（暗号化。同じ --show で --page 1 から最後のページまで。A-0-2 は4ページ目、A-I-2〜A-II-2・A-III-3・A-I-4 は該当ページ。--grep で探せる）：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/packs/knowledge_レポートガイド.md
- 前の章の成果物（参考。Read で読める）：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/ の 商品開発編_第1章〜第7章 の各 html
- 材料のデータ（サマリーの数値と集計元を突き合わせる時に使う）：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/outputs/ch8_data.json ／ ch7_data.json ／ ch6_data.json ／ ch5_conditions.json

守ること
- ガイドと章のナレッジが食い違う所は、章のナレッジに従う（ガイド 0-1）。章のナレッジが載せる・置く・その形にすると決めているとおりの所は、差分に挙げない（ぶつかった2つの文を note に書き、kind を「章のナレッジ優先」にして別に挙げる）
- サマリーの数値は、数える範囲が違う数（サマリーの件数と表の行数など）は比べない
- 差分は1件ごとに artifact_quote（成果物に一字一句あるとおり・1続き）と rule_quote（ガイドまたは章のナレッジの決まりの文。原文どおり・1続き）を付ける
- 見た目（ブラウザで見ること）は見ない。成果物の中身（文・表・構造）だけを読む
- 成果物を直さない。中身のクオリティ（文言の良し悪し・戦略判断）は挙げない

結果の書き出し先（JSON）：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/outputs/audit_6a_8-2r2_result_1.json
形：{"findings":[{"row":"セクションの中身|定義集と前提の置き場所|導入文の中身|サマリーの数値|引用の適切さ|活用先の宛先","kind":"差分|章のナレッジ優先","artifact_quote":"...","rule_quote":"...","note":"..."}]}（0件でも書き出す）。返事には、書き出したパスと件数だけを書く。
