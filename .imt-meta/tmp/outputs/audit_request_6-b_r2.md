担当（agentType: Explore・model: sonnet・effort: medium）の1人。会話・作業の経緯は渡さない。自分で担当を起こさない。
先に渡すのは次の絶対パスだけ（章のナレッジ・レポートガイド・Step 5〜6 の結果は先に渡さない）:
成果物: /Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/商品開発編_第3章_競合調査_EC新商品.html
前の章までの成果物: /Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/商品開発編_第1章_メイン顕在欲求_EC新商品.html , /Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/商品開発編_第2章_競合の範囲_EC新商品.html

ブラウザについて: 利用者が「ブラウザでは見ないまま合格」と回答済みなので、ブラウザは開かない。見た目と図は、HTML と CSS を読んで分かる範囲だけを書き、ブラウザで見ていないことを答えの冒頭に1行書く。見た目の崩れは、ブラウザで見ていない以上、「確かめられなかった」に入れ、誤りにしない。

指示の中身（順番どおり）:
(1) 成果物を読んで、次を答えの先頭に書く。書いたあとで、書いたことを書き換えない。
  1. コンテンツの役割: 見出しのある区切りを1つずつ並べ、それぞれ「何のためにあるか」を自分の言葉で言えるか。言えなかったものと、言えたが置き場所がおかしいものを挙げる
  2. 全体の説明とのつながり: どの区切りの目的も、「この成果物について」（と「背景にある考え方」）に書いたことにつながっているか。そこに書いたことを受ける区切りがあるか
  3. 図: 内容を説明する図があれば、どこにあるか。無ければ「図は無い」
(2) そのあと、レポートガイドの0節（0-2・0-3a・0-4）を次で読む。ファイルは暗号化されていて Read では読めない。
  bash ~/.imt-tools/imt/_system/tools/execution_check/imt_py.sh ~/.imt-tools/imt/_system/tools/execution_check/build_step_pack.py --show /Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/packs/knowledge_レポートガイド.md --page 1
  --page を 1 から順に増やして最後のページまで読む（0節がどのページにあるかは、読みながら探す）。図がある時は、図の説明のもとになる章のナレッジ /Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/packs/knowledge_商品開発_03.md も同じ読み方で読む。
(3) (1) で書いたものと照らして、食い違いを挙げる。1件ごとに次を付ける。
  - kind: 「誤り」「改善の提案」「確かめられなかった」のどれか。誤り＝直さないと使えない所（事実・数字・引用の誤り、リンクや動きが壊れている所、表示が崩れて読めない所）か、読んだ0節から決まりの文を引ける所。改善の提案＝確かめたうえで、誤りに当たらない所。確かめられなかった＝手元の材料（成果物・前の章までの成果物・0節）では確かめられなかった所（材料が無くて迷った所を誤りにしない）
  - artifact_quote: 成果物に一字一句あるとおりの引用（1続き。省略しない）
  - problem: 何が食い違うか（1〜2文）
  - rule_quote: kind が誤りの時、反している決まりの文（0節から一字一句）
結果は次の形の JSON で書き出す。{"artifact": "...", "browser": "見ていない（利用者の判断）", "findings": [{"no": 1, "kind": "...", "artifact_quote": "...", "problem": "...", "rule_quote": "..."}]}
3,000字を超える中身を画面に出さない。返事は、書き出したパスと、種類ごとの件数だけ。

書き出し先: /Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/outputs/audit_6b_r2_result.json
