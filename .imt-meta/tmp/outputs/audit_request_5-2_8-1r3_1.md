# 判定のやり直し（変わった所だけを確かめる回・6項目）

担当ファイル（成果物）：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/商品開発編_第8章1_製造サイドに渡す要件定義書_EC新商品.html

担当する項目：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/outputs/items_8-1r3_5-2.json
（6件。前の回に合格とした判定です。成果物の文が直されたため、前の回の artifact_quote が今の成果物に無くなりました。item_id・knowledge_quote・前の artifact_quote が入っています。前の artifact_quote は参考で、今の成果物から引き直してください）

ナレッジ本文（暗号化されていて Read では読めない。`bash ~/.imt-tools/imt/_system/tools/execution_check/imt_py.sh ~/.imt-tools/imt/_system/tools/execution_check/build_step_pack.py --show <パス>` で最後のページまで読む）：
- /Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/packs/knowledge_商品開発_08.md
- 参考：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/packs/knowledge_製造サイド連携.md ／ knowledge_規制コスト.md ／ knowledge_商品開発.md ／ knowledge_レポートガイド.md（同じフォルダ。同じ読み方）

同じ章の他の成果物：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/商品開発編_第8章2_商品要件定義書_EC新商品.html（読むだけ。書き換えない）

結果の書き出し先：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/outputs/judge_8-1r3_5-2.json（判定の JSON の配列。1項目1件）

## 指示

渡された項目の全件について、次のいずれかを必ず返してください。空欄を残すことは禁止です。

- 合格：ナレッジが要求しているものが成果物にあり、形も合っている
- 欠落：ナレッジが要求しているものが成果物にない
- 要修正：あるが形・中身が違う
- 対象外：その項目はそもそも成果物の要求ではない
- 判定不能：渡された材料はすべて読んだうえで、ナレッジの記述だけでは要求内容が確定できない
- 材料不足：判定に必要な資料が渡っていないため判定できない

判定ごとに次の欄を埋めてください（欄が埋まっていない判定は機械で捨てられます）。
knowledge_quote（原文どおり）／name_required（true/false）／name_required_quote（true の時）／artifact_quote（合格・要修正では必須。今の成果物に一字一句あるとおり。離れた箇所は配列で複数の引用にし、`…` で繋がない）／searched_for（欠落の時）／content_absent_reason／undecidable_reason／conflict_claimed／conflict_quotes／missing_material

最重要：name_required が false の項目を、言い回しの違いだけで欠落・要修正にしてはいけません。内容が別の言い方で書かれていれば合格です。項目名の字面ではなく、その項目が指す内容で探してください。

禁止：ナレッジ側が誤っている可能性を根拠に保留する／引用を要約・言い換えする／推測と事実を混ぜる／渡された材料を読まずに材料不足とする

注意（直された所）：W004・W087 は「提供価値は次の2つ」の「次の」が消えた文、W045・W047 は文言が変わった要件、W079・W084 は要件の見方の注記（「番号」「なぜ要るか」「—」の意味）が変わった所です。今の成果物の文で、ナレッジの要求を満たしているかを、改めて読んで判定してください。

返事には、書き出したパスと、判定の件数の内訳だけを書いてください（JSON の中身を貼らない）。
