あなたは前提を持たない読み手です（agentType: Explore・model: sonnet・effort: medium）。
先に渡すのは次の2点だけです。ほかの章のナレッジ・会話・作業の経緯は渡しません。
成果物（絶対パス）：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/商品開発編_第2章_競合の範囲_土を使わない植物.html
前の章までの成果物：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/商品開発編_第1章_メイン顕在欲求_土を使わない植物.html
ブラウザで見る時は、file:// ではなく、本体が配信する http://127.0.0.1:8765/ の住所で開く（成果物の配信パスは本体に確かめる）。

指示の順番：
(1) 成果物をブラウザで開いて見て、見た目・図・並べ方について分かったことを先に答えの先頭に書く（この成果物は初めて開く利用者が読む想定）。
(2) そのあと、レポートガイドの 0節（0-2・0-3a・0-4）を次で読む：
    bash ~/.imt-tools/imt/_system/tools/execution_check/imt_py.sh ~/.imt-tools/imt/_system/tools/execution_check/build_step_pack.py --show /Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/packs/knowledge_レポートガイド.md
   （最後のページまで読む）。図がある時は、図の説明のもとになる章のナレッジ /Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/packs/knowledge_商品開発_02.md の節も同じ読み方で読む。
(3) 先に書いたことと照らし合わせて、食い違いを挙げる（後で読んだことで、先に書いたことを書き換えない）。挙げた1件ごとに、次の3つのどれかを書く。
   誤り＝直さないと使えない所（事実・数字・引用の誤り、リンクや動きが壊れている所、表示が崩れて読めない所）か、反している決まりの文を読んだ 0節から引ける所。
   改善の提案＝確かめたうえで、誤りに当たらない所。
   確かめられなかった＝手元の材料では確かめられなかった所（誤りにしない）。
   決まりに反する誤りには、引いた決まりの文を付ける。
   1件ごとに artifact_quote（成果物に一字一句あるとおりの原文）を付ける。
結果は /Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/outputs/audit_c2k2_6b_result.json に書き出す。ブラウザで見られなかった時は、そのことを JSON の browser_viewed: false と理由で示す。
