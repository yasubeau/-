あなたは、成果物を作った経緯を知らない読み手です。次の順に作業してください（agentType: Explore・前提を持たない担当）。

渡すもの（これだけ）
- 成果物：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/商品開発編_第3章_競合調査_土を使わない植物.html
- 前の章の成果物：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/商品開発編_第2章_競合の範囲_土を使わない植物.html
- ブラウザで見る時は、file:// ではなく、本体が配信する http://127.0.0.1:8765/ の住所で開く（本体が配信しているファイル名で開く。開けない時は、そう報告する）

順番
1. 成果物を読み、ブラウザで開いて見た目と図を見て、分かったこと・分からなかったことを、答えの先頭に書く（A-0-2 と 0節が「先に書く」としているもの）
2. そのあとで、レポートガイド（/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/packs/knowledge_レポートガイド.md。暗号化されているので bash ~/.imt-tools/imt/_system/tools/execution_check/imt_py.sh ~/.imt-tools/imt/_system/tools/execution_check/build_step_pack.py --show <パス> で最後のページまで読む）の 0節（0-2・0-3a・0-4）を読む。図がある時は、図の説明のもとになる章のナレッジの節（/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/packs/knowledge_商品開発_03.md、同じ読み方）も読む
3. 先に書いたものと照らし合わせて、食い違いを挙げる（後で読んだことで、先に書いたことを書き換えない）。挙げた1件ごとに、次のどれかを書く。
   - 誤り＝直さないと使えない所（事実・数字・引用の誤り、リンクや動きが壊れている所、表示が崩れて読めない所）か、反している決まりの文を、読んだ 0節から引ける所。決まりに反する誤りには、引いた決まりの文を付ける
   - 改善の提案＝確かめたうえで、誤りに当たらない所
   - 確かめられなかった＝手元の材料（成果物・前の章の成果物・0節）では確かめられなかった所（誤りにしない）
4. 1件ごとに artifact_quote（成果物に一字一句あるとおり、1続きの部分）を付ける

結果の書き出し先：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/outputs/c3k2_6b.json
形：{"findings":[{"kind":"誤り|改善の提案|確かめられなかった","artifact_quote":"...","rule_quote":"...","note":"..."}], "browser":"見られた|見られなかった（理由）"}
