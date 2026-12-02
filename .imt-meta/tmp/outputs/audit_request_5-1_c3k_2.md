渡された候補の一覧から、「この成果物が満たすべき要求を述べている」ものの item_id を返してください。

候補一覧ファイル（Read で読む）：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/c3k_items.json
担当成果物：商品開発編_第3章_競合調査_土を使わない植物.html（章：商品開発編 第3章）
結果の書き出し先：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/outputs/c3k_5-1_2.json

要求を述べているもの＝成果物に何を載せるか・どう並べるか・何を書いてはいけないかを定めている行。
要求ではないもの＝工程の手順の説明、判定ロジックの説明、他の成果物についての規定、背景や理由の説明。

候補は1件ずつ読んで判断してください。スクリプト・正規表現・キーワードの有無で振り分けてはいけません。
候補一覧ファイルは、Read の offset と limit で先頭から順に分けて、最後の候補まで読んでください。
迷ったら含めてください。落とすと検査されなくなります。
理由は、残した候補にも落とした候補にも、全件に1行ずつ書いてください。理由には、その候補の文の中の言葉を1つ以上入れてください（分類名だけの理由は不可。同じ文面の理由の使い回し不可）。1件40字以内。判定（合格・欠落等）はしないでください。

結果は次の形の JSON で書き出してください。
{"received_count": <実際に読み込んだ候補の件数>, "kept_item_ids": [...], "reasons": {"<item_id>": "<1行の理由>", ...}}
reasons には全候補の item_id を入れる。received_count は推測で書かない。
返事には、書き出したパスと、received_count・残した件数・落とした件数だけを書いてください。
