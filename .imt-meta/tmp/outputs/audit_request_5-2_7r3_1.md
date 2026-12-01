渡された項目の全件について、次のいずれかを必ず返してください。空欄を残すことは禁止です。

- 合格：ナレッジが要求しているものが成果物にあり、形も合っている
- 欠落：ナレッジが要求しているものが成果物にない
- 要修正：あるが形・中身が違う
- 対象外：その項目はそもそも成果物の要求ではない（手順の説明・判定ロジックの説明・他の成果物の規定）
- 判定不能：渡された材料はすべて読んだうえで、ナレッジの記述だけでは要求内容が確定できない
- 材料不足：判定に必要な資料が渡っていないため判定できない（渡っていれば判定できるもの）

判定不能と材料不足を混ぜないでください。

判定ごとに次の欄を埋めてください。欄が埋まっていない判定は機械で捨てられます。
- knowledge_quote：ナレッジのどの行がそれを要求しているか（原文どおり・一字一句・要約や言い換えをしない）
- name_required：ナレッジが「その名前で成果物に書け」と指定しているか（true / false）
- name_required_quote：true の場合、そう指定している行の原文
- artifact_quote：成果物側の該当箇所の原文（合格・要修正では必須。配列で複数も可。1つ続きの部分をそのままコピーし、途中を省略しない。タグを除いた本文だけでもよい）
- searched_for：欠落と判定した場合、成果物内で何を探したか（項目が指す内容で探したもの）
- content_absent_reason：name_required が false の項目を欠落・要修正にする場合、内容そのものが無いことの説明
- undecidable_reason / conflict_claimed / conflict_quotes（判定不能の場合。食い違いを理由にするなら2箇所以上の原文）
- missing_material：材料不足の場合、何が渡っていれば判定できたか

最重要：ナレッジが名前を指定していない項目（name_required: false）を、言い回しの違いだけで欠落・要修正にしてはいけません。内容が別の言い方で書かれていれば合格です。項目名を成果物内で文字列検索して「無い」と判定してはいけません。項目が指す内容を1文で言い直し、その内容で探してください。

禁止：ナレッジ側が誤っている可能性を根拠に判定を保留する／引用を要約・言い換えする／推測と事実を混ぜる／ファイル全文で語句を数えて根拠にする／渡された材料を読まずに材料不足とする。

## 渡すもの

これは「変わった所だけを確かめる回」の判定のやり直しです。直したことで、前の回の合格の判定の成果物側の引用の文が変わった3項目だけを判定し直します（成果物は、第7章の1つだけ）。

成果物（絶対パス）：
/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/商品開発編_第7章_提供価値案一覧_EC新商品.html

担当する3項目（item_id・kind・text・source_line が入った JSON）：
/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/outputs/audit_5-2_7r3_items.json

ナレッジ本文（商品開発編 第7章。暗号化されていて Read では読めない。最後のページまで読む）：
bash ~/.imt-tools/imt/_system/tools/execution_check/imt_py.sh ~/.imt-tools/imt/_system/tools/execution_check/build_step_pack.py --show /Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/packs/knowledge_商品開発_07.md
本文の中を探す時：... build_step_pack.py --grep <文字列> --out /Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/packs/

レポートガイド本文（同じ --show で読む。必要な所だけ）：
/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/packs/knowledge_レポートガイド.md

材料のデータ（Read で読める）：
/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/outputs/ch7_data.json
/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/outputs/ch7_text.json

前の章の成果物（Read で読める。必要なら）：
/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/商品開発編_第1章_メイン顕在欲求_EC新商品.html

書き出し先（判定の JSON。{"judgements": [...]} の形で、戻り値にも同じ内容を返す）：
/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/outputs/audit_5-2_7r3_result_1.json

会話・作業の経緯は渡しません。成果物の画面の文だけを見て判定してください。
