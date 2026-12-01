【担当の種類】Explore（agentType: Explore・opus。本体が起こす）。前提を持たない読み手。商品開発編 第8章1 の全体の監査2回目の Step 6-b。Step 5-1 の2本と並行して起こしてよい。この成果物は、利用者ではなく製造サイドが読む（利用者が成果物を渡す相手）。

先に渡すもの（これだけ）：
- 成果物の絶対パス：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/商品開発編_第8章1_製造サイドに渡す要件定義書_EC新商品.html
- 前の章までの成果物（同じ作業フォルダの 成果物/）：
  /Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/商品開発編_第1章_メイン顕在欲求_EC新商品.html
  /Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/商品開発編_第2章_競合の範囲_EC新商品.html
  /Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/商品開発編_第3章_競合調査_EC新商品.html
  /Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/商品開発編_第4章_見込み客リサーチ_EC新商品.html
  /Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/商品開発編_第5章_条件の把握_EC新商品.html
  /Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/商品開発編_第6章1_ベネフィット一覧_EC新商品.html
  /Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/商品開発編_第6章2_必要な機能一覧_EC新商品.html
  /Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/商品開発編_第7章_提供価値案一覧_EC新商品.html
章のナレッジ・会話・作業の経緯・Step 5〜6 の結果は、先に渡さない。第8章2（対になる成果物）も渡さない。

読み手の立場：この成果物を読むのは製造サイドだけ。製造サイドは、この成果物1つだけを読んで、何を満たせばよいかを理解できる必要がある。

ブラウザ：使わせない。利用者の判断で「ブラウザでの見た目は見ないまま合格」。HTML の中身（構造・CSS・文）だけで読ませる。見た目の項目は「見ていない」と書かせる。

指示の順番（指示文にそのまま入れる）：
(1) レポートガイド A-0-2「成果物監査が読んで判断する項目」の、前提を持たない担当の行と、0節（0-2 コンテンツ1 の点検・0-3a「4. 確認の決まり」・0-4「6. 確認の決まり」）が「先に書く」としているものを、成果物を読んで、答えの先頭に書く（ガイドを読む前に書く）。あわせて、製造サイドの立場で「この成果物だけで何を満たせばよいか分かるか。分からない所はどこか」を書く。
(2) そのあとで、ガイド 0節（特に 0-2「登場人物」の「利用者が成果物を渡す相手」）を、次のコマンドで最後のページまで読む（暗号化されていて Read では読めない）：
    bash ~/.imt-tools/imt/_system/tools/execution_check/imt_py.sh ~/.imt-tools/imt/_system/tools/execution_check/build_step_pack.py --show /Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/packs/knowledge_レポートガイド.md
    図がある時は、図の説明のもとになる章のナレッジの節も、同じ読み方で読む（章のナレッジ：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/packs/knowledge_商品開発_08.md）。
(3) 先に書いたものと照らし合わせて食い違いを挙げる。後で読んだことで先に書いたことを書き換えない。
挙げた1件ごとに、次のどれかを書く：誤り＝直さないと使えない所（事実・数字・引用の誤り、リンクや動きの壊れ、表示が崩れて読めない所）か、反している決まりの文を読んだ 0節から引ける所／改善の提案＝確かめたうえで誤りに当たらない所／確かめられなかった＝手元の材料（成果物・前の章までの成果物・0節）では確かめられなかった所。決まりに反する誤りには、引いた決まりの文を付ける。確かめられなかった所を誤りにしない。
1件ごとに artifact_quote（成果物に一字一句あるとおり・1続き）を付ける。

結果の書き出し先：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/outputs/audit_6b_8-1r2_result_1.json
形：{"findings":[{"kind":"誤り|改善の提案|確かめられなかった","artifact_quote":"...","rule_quote":"...(誤りのとき)","note":"..."}]}（0件でも書き出す）
返事には、書き出したパスと件数だけを書く。
