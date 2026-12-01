【担当の種類】imt-tanto（model: sonnet・effort: medium）。商品開発編 第8章1 の全体の監査2回目の Step 5-1 の1本目。2本目は audit_request_5-1_8-1r2_2.md（同じ出題・別の担当）。互いの結果は見せない。成果物を作った経緯は渡さない。

作業フォルダ：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo
候補一覧ファイル（Read で読む。プロンプトに貼らない）：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/audit_items_8-1r2.json（候補131件。items に item_id・text・source_line・source_quote）
担当成果物：商品開発編_第8章1_製造サイドに渡す要件定義書_EC新商品.html
ナレッジの章名：商品開発編 第8章（担当成果物は 第8章1 製造サイドに渡す要件定義書）
結果の書き出し先：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/outputs/audit_5-1_8-1r2_result_1.json

指示（このまま）：

渡された候補の一覧から、「この成果物が満たすべき要求を述べている」ものの item_id を返してください。

要求を述べているもの＝成果物に何を載せるか・どう並べるか・何を書いてはいけないかを定めている行。
要求ではないもの＝工程の手順の説明、判定ロジックの説明、他の成果物についての規定、背景や理由の説明。

候補は1件ずつ読んで判断してください。スクリプト・正規表現・キーワードの有無で振り分けてはいけません。
この工程は、字面では要求かどうかが決まらない行を、読んで見つけるためにあります。

候補一覧ファイルは、Read の offset と limit で先頭から順に分けて、最後の候補まで読んでください。
一度に読める量を超えたからといって、残りを冒頭やキーワードで判断してはいけません。

迷ったら含めてください。落とすと検査されなくなります。含めすぎても次の工程で「対象外」として
処理されるだけで害はありません。

理由は、残した候補にも落とした候補にも、全件に1行ずつ書いてください。理由には、その候補の文の中の
言葉を1つ以上入れてください（「工程の手順の説明」のような分類の名前だけの理由は不可。同じ文面の理由を
いくつもの候補に使い回すと、プログラムが止めます）。1件40字以内。判定（合格・欠落等）はしないでください。

結果は次の形の JSON で、指定されたパスに書き出してください。

{
  "received_count": <候補一覧ファイルから読み込んだ件数>,
  "kept_item_ids": [...],
  "reasons": {"<item_id>": "<1行の理由>", ...}   ← 全候補の item_id を入れる
}

received_count は、あなたが実際に読み込んだ候補の件数をそのまま書いてください（推測で書かない）。
返事には、書き出したパスと、received_count・残した件数・落とした件数だけを書いてください
（JSON の中身を返事に貼らない）。
