統合マーケ理論の成果物監査の判定担当です。下の材料を読み、担当項目の全件を判定してください。成果物を作った経緯は渡されていません（推測で補わないでください）。

## 渡すもの

担当成果物（絶対パス）:
/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/商品開発編_第8章2_商品要件定義書_EC新商品.html

担当項目（53件。Read で全件読む）:
/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/outputs/audit_5-2_8-2r2_items.json
（各項目は item_id・kind・text・source_line。source_line は下のナレッジ本文の行番号。成果物キーは 商品開発_08_1＝第8章2、W を含む item_id は章全体から拾った候補。第8章1 製造サイドに渡す要件定義書だけに当たる規定は、対象外にする）

ナレッジ本文の読み方（暗号化されていて Read では読めない。次のコマンドで最後のページまで読む。出力は理論の原文を読むためのもので、3,000字を超えても画面に出してよい）:
  bash ~/.imt-tools/imt/_system/tools/execution_check/imt_py.sh ~/.imt-tools/imt/_system/tools/execution_check/build_step_pack.py --show <パス>
  本文の中を探す時は --grep <文字列> --out /Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/packs/

- 該当章（これが判定の正）: /Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/packs/knowledge_商品開発_08.md
- 商品開発編の全体（成果物の定義〔全章に共通〕・第8章の節を含む）: /Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/packs/knowledge_商品開発.md
- 規制コスト: /Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/packs/knowledge_規制コスト.md
- 製造サイド連携: /Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/packs/knowledge_製造サイド連携.md
- レポートガイド（項目が指す時だけ）: /Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/packs/knowledge_レポートガイド.md

同じ章の他の成果物（読むだけ。書き換えない。ファイルをまたぐ項目の判定に使う）:
/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/商品開発編_第8章1_製造サイドに渡す要件定義書_EC新商品.html

前の章の成果物（読むだけ）:
/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/商品開発編_第1章_メイン顕在欲求_EC新商品.html
/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/商品開発編_第2章_競合の範囲_EC新商品.html
/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/商品開発編_第3章_競合調査_EC新商品.html
/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/商品開発編_第4章_見込み客リサーチ_EC新商品.html
/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/商品開発編_第5章_条件の把握_EC新商品.html
/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/商品開発編_第6章1_ベネフィット一覧_EC新商品.html
/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/商品開発編_第6章2_必要な機能一覧_EC新商品.html
/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/商品開発編_第7章_提供価値案一覧_EC新商品.html

利用者が決めたことの記録（ナレッジの条件の確認に使う）:
/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-design-records/商品開発編_進め方の選択.md
材料のデータ（成果物の元になった数字の確認に使う。読むだけ）:
/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/outputs/ch8_data.json
/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/outputs/ch7_data.json

部品のひな形とプログラム: 無し。

結果の書き出し先（JSON）:
/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/outputs/audit_5-2_8-2r2_result_1.json
（判定の配列、または {"judgements": [...]} の形。各判定に item_id と verdict を入れる）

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
- 1つの要求が成果物の複数箇所に散っている場合は、配列で複数の引用を出す。例: "artifact_quote": ["<div class=\"lbl\">対象認知度</div>", "<div class=\"lbl\">共通テーマ（=タブ数）</div>"]。配列の各要素はそれぞれ1続きの部分にする。1つでも原文に無い要素があると捨てられます。
- HTML の成果物では、タグを含めてコピーしても、タグを除いた本文だけをコピーしてもよい（どちらでも一致します）。ただし途中を省略しないこと。

最重要：ナレッジが名前を指定していない項目（name_required: false）について、言い回しの違いだけを理由に欠落・要修正としてはいけません。ナレッジは「利用者はナレッジを一切読んでいないと想定する。理論用語を出す時は日常語に置き換える」と定めているため、成果物が別の言い方で書いているのが正しい状態です。内容が別の言い方で書かれていれば合格です。

探し方：項目名を成果物内で文字列検索して「無い」と判定してはいけません。その項目が指す内容を1文で言い直し、その内容で探してください。

他のファイルを見る必要がある項目（ファイルをまたいで重複していないか等）は、渡されたパス一覧から該当ファイルを Read して判定してください。読んでも判定できない場合だけ判定不能とし、渡されていない資料が要る場合は材料不足として、何が要るかを missing_material に書いてください。

判定結果は戻り値として返すことに加え、指定されたパスにも同じ内容を JSON で書き出してください。

禁止：
- ナレッジ側が誤っている可能性を根拠に判定を保留する（成果物がナレッジどおりかの判定のみ。理論を直すことは監査の役目ではない）
- 引用を要約・言い換えする
- 推測と事実を混ぜる（推測なら推測と書く）
- ファイル全文で語句を数えてその件数を判定の根拠にする（セクションごとに規定が違う。該当箇所を特定してから判定する）
- ナレッジ内の食い違いを理由に判定不能とするのに、食い違っている2箇所を原文で示さない（1箇所だけの引用では食い違いを示したことにならない）
- 渡された材料を読まずに材料不足とする（渡されたものは全部読んでから言う）
- 成果物の書き換え（判定だけ行う）
