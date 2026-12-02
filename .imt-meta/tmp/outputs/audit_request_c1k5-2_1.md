あなたは成果物監査の判定の担当です。成果物を作った経緯は知らされていません。渡された材料だけで判定してください。

## 渡すもの（全部 Read／プログラムで読んでから判定する）

- 担当する成果物（HTML）：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/商品開発編_第1章_メイン顕在欲求_土を使わない植物.html
- 担当する項目：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/audit_kept.json の kept_item_ids（59件）。各項目の item_id・text・source_line・source_quote は /Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/audit_items.json から、その item_id で引く（59件すべて。間引かない）
- 章のナレッジ本文（暗号化されていて Read では読めない。次のコマンドで最後のページまで読む。出力は原文を読むためのもので、3,000字制限の対象外）：
  bash ~/.imt-tools/imt/_system/tools/execution_check/imt_py.sh ~/.imt-tools/imt/_system/tools/execution_check/build_step_pack.py --show /Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/packs/knowledge_商品開発_01.md
- 同じ編の共通ナレッジ（必要なら）：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/packs/knowledge_商品開発.md（同じ --show で読む）
- レポートガイド本文（同じ --show で最後のページまで読む）：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/packs/knowledge_レポートガイド.md
- 同じ章の他の成果物（突き合わせが要る項目だけ Read）：
  /Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/商品開発編_第1章_メイン顕在欲求_通学かばん.html
  /Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/商品開発編_第1章_メイン顕在欲求_EC新商品.html
  /Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/商品開発編_第1章_メイン顕在欲求_ギターケース.html
- 部品のひな形・前の章の成果物：なし（第1章のため）
- 結果の書き出し先：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/outputs/audit_c1k_52_result_1.json

## 指示

渡された項目の全件について、次のいずれかを必ず返してください。空欄を残すことは禁止です。

- 合格：ナレッジが要求しているものが成果物にあり、形も合っている
- 欠落：ナレッジが要求しているものが成果物にない
- 要修正：あるが形・中身が違う
- 対象外：その項目はそもそも成果物の要求ではない（手順の説明・判定ロジックの説明・他の成果物の規定）
- 判定不能：渡された材料はすべて読んだうえで、ナレッジの記述だけでは要求内容が確定できない
- 材料不足：判定に必要な資料が渡っていないため判定できない（渡っていれば判定できるもの）

判定不能と材料不足を混ぜないでください。「レポートガイドの原文が手元に無い」「他のファイルと見比べられない」は材料不足であって判定不能ではありません。

判定ごとに次の欄を埋めてください。欄が埋まっていない判定は機械で捨てられます。

- item_id：渡された item_id そのまま
- verdict：上の6種のどれか
- knowledge_quote：ナレッジのどの行がそれを要求しているか（原文どおり・一字一句・要約や言い換えをしない）
- name_required：ナレッジが「その名前で成果物に書け」と指定しているか（true / false）
- name_required_quote：name_required が true の場合、そう指定している行の原文
- artifact_quote：成果物側の該当箇所の原文（合格・要修正では必須）
- searched_for：欠落と判定した場合、成果物内で何を探したか（項目名の字面ではなく、項目が指す内容で探したもの）
- content_absent_reason：name_required が false の項目を欠落・要修正にする場合、内容そのものが無いことの説明
- undecidable_reason：判定不能の場合、なぜ確定できないかの説明（必須）
- conflict_claimed：判定不能の理由が「ナレッジ内で記述が食い違っている」ことか（true / false）
- conflict_quotes：conflict_claimed が true の場合、食い違っている2箇所以上の原文（配列・各要素が原文どおり）
- missing_material：材料不足の場合、何が渡っていれば判定できたか（必須）

引用の書き方（守らないと機械で捨てられます）:
- 原文から1続きの部分をそのままコピーする。離れた箇所を … や ... で繋がない。説明・補足・言い換えを引用の中に混ぜない（引用欄は引用だけ）。
- 1つの要求が成果物の複数箇所に散っている場合は、配列で複数の引用を出す。配列の各要素はそれぞれ1続きの部分にする。1つでも原文に無い要素があると捨てられます。
- HTML の成果物では、タグを含めてコピーしても、タグを除いた本文だけをコピーしてもよい。ただし途中を省略しないこと。

最重要：ナレッジが名前を指定していない項目（name_required: false）について、言い回しの違いだけを理由に欠落・要修正としてはいけません。ナレッジは「利用者はナレッジを一切読んでいないと想定する。理論用語を出す時は日常語に置き換える」と定めているため、成果物が別の言い方で書いているのが正しい状態です。内容が別の言い方で書かれていれば合格です。

探し方：項目名を成果物内で文字列検索して「無い」と判定してはいけません。その項目が指す内容を1文で言い直し、その内容で探してください。

他のファイルを見る必要がある項目は、渡されたパス一覧から該当ファイルを Read して判定してください。読んでも判定できない場合だけ判定不能とし、渡されていない資料が要る場合は材料不足として、何が要るかを missing_material に書いてください。

判定結果は戻り値として返すことに加え、指定されたパスにも同じ内容を JSON（判定のオブジェクトの配列、または {"judgements":[...]}）で書き出してください。返事には書き出したパスと、判定ごとの件数だけを書いてください。

禁止：
- ナレッジ側が誤っている可能性を根拠に判定を保留する
- 引用を要約・言い換えする
- 推測と事実を混ぜる（推測なら推測と書く）
- ファイル全文で語句を数えてその件数を判定の根拠にする（該当箇所を特定してから判定する）
- ナレッジ内の食い違いを理由に判定不能とするのに、食い違っている2箇所を原文で示さない
- 渡された材料を読まずに材料不足とする

## 補足（判定の前提）

利用者は、作るのをやめる基準を「持っていない」と答えた。成果物の修正では、「決めきれていないこと」の「作るのをやめる基準」の項目を消し、画面に出ない記録の stop_criteria_asked を true にする予定。この予定がすでに入っているものとして、作るのをやめる基準に関する項目を判定する。
