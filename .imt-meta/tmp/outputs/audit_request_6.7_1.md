# Step 6.7 軽い日本語監査（見方5つ×範囲3つ＝15担当）起動指示

対象成果物：/Users/kuboderayasuhiko/Dropbox/kubotera/マーケ理論/成果物/商品開発編_第1章_メイン顕在欲求_EC新商品.html
読む文のファイル（HTML なのでこちらを「文書」として読む）：/Users/kuboderayasuhiko/Dropbox/kubotera/マーケ理論/.imt-meta/tmp/nihongo/商品開発編_第1章_メイン顕在欲求_EC新商品.html.読む文.txt
判定の正のファイル：~/.imt-tools/imt/_system/tools/execution_check/ai_phrasing_rules.md
読む人の辞書（直さないもの・分け方の1）：/Users/kuboderayasuhiko/Dropbox/kubotera/マーケ理論/.imt-meta/tmp/nihongo/dictionary.md（商品開発編第1章は先頭章のため空＝理論の言葉以外に縛られるものは無い）

担当は agentType: Explore（CLAUDE.md を読み込まない種類）・model: sonnet で、15人を1メッセージで並列起動する（imt-nihongo 手順0の2 のとおり）。

## 全担当共通の指示テンプレート（{担当番号}{始め}{終わり}{見方}{周}{ステップ}{出力先} を下表の行で埋めて渡す）

```
このスキル（/imt-nihongo）と判定の正のファイル（~/.imt-tools/imt/_system/tools/execution_check/ai_phrasing_rules.md）を読み、
手順0の表の担当{担当番号}の見方（{見方}）を、文書の{始め}行目から{終わり}行目まで（受け持つ範囲）、1行も飛ばさずに当てはめてください。

この文書は HTML なので、--split が書き出した読む文のファイル
（/Users/kuboderayasuhiko/Dropbox/kubotera/マーケ理論/.imt-meta/tmp/nihongo/商品開発編_第1章_メイン顕在欲求_EC新商品.html.読む文.txt）
を「文書」として読んでください。tsv に書く行番号には、読む文のファイルの各行の頭にある文書の行番号を使ってください。

受け持つ周：{周}　当てるステップ：{ステップ}

範囲の外の行は、前後のつながり・くり返し・呼び方のゆれ・食い違いの相手を見るために読んでよいですが、
挙げるのは範囲の中の行だけにしてください。目についた所だけを選ばず、受け持ちの見方を範囲の全部の行に当てはめてください。
ほかの担当の見方は挙げなくてよいです。

読み手は、この成果物を作らせた利用者本人です。統合マーケ理論のナレッジ（構築編・商品開発編の中身）は読んでおらず、
この成果物を初めて開く人として読んでください。

直さないもの（指摘してもよいが、直す案は出さないでください）：
- 読む人の辞書の言葉（/Users/kuboderayasuhiko/Dropbox/kubotera/マーケ理論/.imt-meta/tmp/nihongo/dictionary.md に列挙。今回は空です）
- この成果物の決まった見出し（8つの区切り＝サマリー／この成果物について／背景にある考え方／メイン顕在欲求／サンプル商品の機能から広げたベネフィット／抜き出した顕在欲求の候補と検証／活用先／インプットデータ）と、各区切りの中の固定された項目名・列名・ID（B-xxx 等）・並べ方
- 引用した原文（商品ページ・レビューの引用部分）・数字・固有名詞（商品名・ブランド名等）

読んでよいのは、このスキル（imt-nihongo）・判定の正のファイル・上記の文書・check.py の出力だけです。ほかのファイル（章のナレッジ・会話の経緯等）は開かないでください。

直すべき所を、返事の最後に次の形の tsv の囲みで書いてください。1件1行で
『行番号<TAB>ステップ番号<TAB>元の言い方（文書にあるとおり一字一句）<TAB>直した形<TAB>理由（1文）』
行番号は1件に1つ（範囲で書かない。2つの行が関わる指摘は、行ごとに1件ずつ書く）。
引用・商品名・数字・固有名詞・読む人の辞書の言葉・決まった見出しや項目名は直さないでください。
文書そのものは直さないでください（Edit しないでください）。

tsv の内容は、返事の最後に書くことに加え、{出力先} にも Write でそのまま書き出してください（担当の返事が本体に戻らないことがあるため）。
```

## 15担当の割り当て表

範囲の行の対応（読む文の行番号）：
- 範囲1＝読む文 1〜106行（文書 6〜971行）
- 範囲2＝読む文 107〜248行（文書 975〜1281行）
- 範囲3＝読む文 249〜354行（文書 1281〜1656行）

| 担当番号 | 見方 | 受け持つ周 | ステップ | 範囲 | 始め | 終わり | 出力先 |
|---|---|---|---|---|---|---|---|
| 1 | 読む人として、頭から最後まで通して読む | 周を分けずに通して読み、引っかかった所を判定する | 1〜6 | 範囲1 | 1 | 106 | .imt-meta/tmp/outputs/nihongo_tanto1_han1.tsv |
| 1 | 同上 | 同上 | 1〜6 | 範囲2 | 107 | 248 | .imt-meta/tmp/outputs/nihongo_tanto1_han2.tsv |
| 1 | 同上 | 同上 | 1〜6 | 範囲3 | 249 | 354 | .imt-meta/tmp/outputs/nihongo_tanto1_han3.tsv |
| 2 | 誰に向けた文か・1つの単位に1つのこと | 1周目・2周目、本文の全部の文 | 1・2 | 範囲1 | 1 | 106 | .imt-meta/tmp/outputs/nihongo_tanto2_han1.tsv |
| 2 | 同上 | 同上 | 1・2 | 範囲2 | 107 | 248 | .imt-meta/tmp/outputs/nihongo_tanto2_han2.tsv |
| 2 | 同上 | 同上 | 1・2 | 範囲3 | 249 | 354 | .imt-meta/tmp/outputs/nihongo_tanto2_han3.tsv |
| 3 | 一つひとつの言葉・言葉と言葉の結びつき | 3周目・5周目 | 3・4 | 範囲1 | 1 | 106 | .imt-meta/tmp/outputs/nihongo_tanto3_han1.tsv |
| 3 | 同上 | 同上 | 3・4 | 範囲2 | 107 | 248 | .imt-meta/tmp/outputs/nihongo_tanto3_han2.tsv |
| 3 | 同上 | 同上 | 3・4 | 範囲3 | 249 | 354 | .imt-meta/tmp/outputs/nihongo_tanto3_han3.tsv |
| 4 | くり返し・同じ物の呼び方や書き方のゆれ | 4周目のうちこの2つ（5周目の言葉の一覧も使う） | 5 | 範囲1 | 1 | 106 | .imt-meta/tmp/outputs/nihongo_tanto4_han1.tsv |
| 4 | 同上 | 同上 | 5 | 範囲2 | 107 | 248 | .imt-meta/tmp/outputs/nihongo_tanto4_han2.tsv |
| 4 | 同上 | 同上 | 5 | 範囲3 | 249 | 354 | .imt-meta/tmp/outputs/nihongo_tanto4_han3.tsv |
| 5 | 矛盾・数字の意味・主語や範囲の抜け・説明なしの専門語・文と図 | 4周目のうちこの4つと図 | 5・6 | 範囲1 | 1 | 106 | .imt-meta/tmp/outputs/nihongo_tanto5_han1.tsv |
| 5 | 同上 | 同上 | 5・6 | 範囲2 | 107 | 248 | .imt-meta/tmp/outputs/nihongo_tanto5_han2.tsv |
| 5 | 同上 | 同上 | 5・6 | 範囲3 | 249 | 354 | .imt-meta/tmp/outputs/nihongo_tanto5_han3.tsv |

出力先はすべて `/Users/kuboderayasuhiko/Dropbox/kubotera/マーケ理論/` を先頭に補って絶対パスにする。

## 15人が終わったあとの手順（本体が実行）

1. 15個の tsv ファイルがそろっているか確認する（無い場合は Agent の output_file から回収するか、その担当だけ起動し直す）
2. 次を実行して重なりを集計する（`担当N-範囲R=<出力先パス>` を15個分、空白区切りで並べる）：

```bash
bash ~/.imt-tools/imt/_system/tools/execution_check/imt_py.sh ~/.imt-tools/imt/_system/tools/execution_check/imt_nihongo_check.py \
  --overlap "/Users/kuboderayasuhiko/Dropbox/kubotera/マーケ理論/成果物/商品開発編_第1章_メイン顕在欲求_EC新商品.html" \
  担当1-範囲1=<...> 担当1-範囲2=<...> 担当1-範囲3=<...> \
  担当2-範囲1=<...> 担当2-範囲2=<...> 担当2-範囲3=<...> \
  担当3-範囲1=<...> 担当3-範囲2=<...> 担当3-範囲3=<...> \
  担当4-範囲1=<...> 担当4-範囲2=<...> 担当4-範囲3=<...> \
  担当5-範囲1=<...> 担当5-範囲2=<...> 担当5-範囲3=<...> \
  --out /Users/kuboderayasuhiko/Dropbox/kubotera/マーケ理論/.imt-meta/tmp/nihongo
```

3. 出力される `light.tsv`（2人以上が挙げた文）の指摘を、imt-nihongo 手順0の4 のとおりに取り入れるか決める（固有名詞・引用・数字・決まった見出しや項目名は直さない）
4. 取り入れる修正が多い場合は、範囲ごとに「直す担当」（model: opus）を立てて直させる。少ない場合は本体が直接 Edit する
5. 直したら、本文の言い回しの変更が見出し・項目名に残っていないか検索して揃える
6. 完了したら、この監査フロー（imt-artifact-audit）の Step 7 に進む（Step 6.7 の指摘は Step 7 の表の最終行「成果物の日本語監査の書き直し」として扱い、分類A＝その書き直しの文に書き換える、として処理する）
7. Step 10 の内部記録に、軽い日本語監査をかけたこと・指摘が挙がった文の数・直した文の数・取り入れなかった主な理由・1人だけが挙げて直さなかった文の数を残す
