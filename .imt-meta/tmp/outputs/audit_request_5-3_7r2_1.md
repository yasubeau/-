過剰の列挙をお願いします。

成果物側の見出し・表・欄・セクション・注記を全部並べ、章のナレッジ（商品開発編 第7章）のアウトプット節・画面の決まり・章全体の要求のどれにも対応しないものを列挙してください。1件ごとに artifact_quote（成果物側の原文。一字一句、1続きの部分）を必須にし、verdict は「過剰」とします。レポートガイドが定める部品（ヒーロー・サマリー・読み方ガイド・活用先・インプットデータ・目次と定義集など）は、ガイドの決まりに対応するので過剰ではありません。判断（削除・修正）はしないでください。

## 渡すもの

担当成果物（絶対パス）：
/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/商品開発編_第7章_提供価値案一覧_EC新商品.html

ナレッジ本文（商品開発編 第7章。暗号化されていて Read では読めない。次を打って最後のページまで読む）：
bash ~/.imt-tools/imt/_system/tools/execution_check/imt_py.sh ~/.imt-tools/imt/_system/tools/execution_check/build_step_pack.py --show /Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/packs/knowledge_商品開発_07.md

ナレッジが指す他の本文（同じ --show。必要な所だけ --grep で探してよい）：
/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/packs/knowledge_商品開発.md
/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/packs/knowledge_構築_08.md
/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/packs/knowledge_裏付け用意.md
/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/packs/knowledge_構築編共通.md

レポートガイド本文（暗号化。同じ --show で最後のページまで読む）：
/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/packs/knowledge_レポートガイド.md

要求の候補一覧（Step 4 の出力。Read で読める）：
/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/audit_items_7r2.json

前の章の成果物（参考。Read で読める）：
/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/商品開発編_第6章1_ベネフィット一覧_EC新商品.html
/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/商品開発編_第6章2_必要な機能一覧_EC新商品.html
材料のデータ：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/outputs/ch7_data.json と /Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/outputs/ch7_text.json

## 結果の書き出し

次の形の JSON で、次のパスに書き出してください（戻り値にも同じ内容を返す）。
/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/outputs/audit_5-3_7r2_result_1.json

{ "judgements": [ { "item_id": "OVER-001", "verdict": "過剰", "artifact_quote": "<成果物の原文>", "knowledge_quote": "", "note": "<対応する要求が見つからなかった理由。何を探したか>" }, ... ] }

過剰が0件なら judgements を空の配列にしてください。

禁止：この工程で成果物を直す・削除する／引用の要約・言い換え／推測と事実を混ぜる。
