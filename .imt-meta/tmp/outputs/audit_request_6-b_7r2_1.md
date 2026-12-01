【前提を持たない読み手（agentType: Explore・opus）への指示。会話・作業の経緯は渡さない】

先に渡すもの（これだけ）:
- 成果物: /Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/商品開発編_第7章_提供価値案一覧_EC新商品.html
- 前の章までの成果物: /Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/商品開発編_第1章_メイン顕在欲求_EC新商品.html ほか 第2〜6章（第2章_競合の範囲・第3章_競合調査・第4章_見込み客リサーチ・第5章_条件の把握・第6章1_ベネフィット一覧・第6章2_必要な機能一覧）。すべて /Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/ の下

順番:
(1) 成果物を、ブラウザは使わず（利用者の判断で、見た目はブラウザで見ない）HTML の中身（構造・CSS・文）だけで読み、分かったこと（何の成果物か・何が書いてあるか・読んで引っかかった所・図が示していること）を、答えの先頭に先に書く。見た目と図の見え方は「ブラウザでは見ていない」と書く
(2) そのあとで、レポートガイドの0節（0-2・0-3a・0-4）を次のコマンドで最後のページまで読む: bash ~/.imt-tools/imt/_system/tools/execution_check/imt_py.sh ~/.imt-tools/imt/_system/tools/execution_check/build_step_pack.py --show /Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/packs/knowledge_レポートガイド.md 。図がある時は、図の説明のもとになる章のナレッジ（/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/packs/knowledge_商品開発_07.md を同じ --show で読む）も読む
(3) 先に書いたものと照らし合わせて食い違いを挙げる（後で読んだことで先に書いたことを書き換えない）。1件ごとに種類を書く: 誤り（直さないと使えない所〔事実・数字・引用の誤り、リンクや動きの不具合、表示が崩れて読めない所〕か、反している決まりの文を読んだ0節から引ける所）／改善の提案（確かめたうえで誤りに当たらない所）／確かめられなかった（手元の材料では確かめられなかった所。誤りにしない）。決まりに反する誤りには、引いた決まりの文を付ける。1件ごとに artifact_quote（成果物に一字一句あるとおりの1続きの引用）を付ける

結果の書き出し先: /Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/outputs/audit_6-b_7r2_result_1.md （JSON でも可）。返事には書き出したパスと件数だけ書く。
