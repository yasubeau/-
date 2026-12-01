# Step 6.7 指示文（成果物の日本語監査・軽い日本語監査・全体の監査の2回目・変わった文だけ・40担当・並列）

担当の種類は Explore、model は sonnet。会話の経緯は渡さない。

各担当に渡す依頼文は、次の形（{}を割り当て表の値に差し替える）。

```
/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/outputs/audit_6.7_03_r2_common.md を最初に Read で読み、その指示のとおりに動いてください。
あなたは担当{番号}。受け持つ範囲は、変わった文のファイルの {始め}行目から{終わり}行目まで。
書き出し先: /Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/outputs/audit_6.7_r2_result_{番号}-{範囲番号}.md
```

担当番号の見方（スキル imt-nihongo 手順0 の表のとおり）: 1=読む人として頭から最後まで通して読む／2=誰に向けた文か・1つの単位に1つのこと／3=一つひとつの言葉・言葉と言葉の結びつき／4=くり返し・同じ物の呼び方や書き方のゆれ／5=矛盾・数字の意味・主語や範囲の抜け・説明なしの専門語・文と図。

## 割り当て表（担当 1〜5 × 範囲 1〜8。範囲は変わった文のファイルの行番号）

| 範囲番号 | 始め | 終わり |
|---|---|---|
| 1 | 1 | 131 |
| 2 | 132 | 185 |
| 3 | 186 | 267 |
| 4 | 268 | 337 |
| 5 | 338 | 405 |
| 6 | 406 | 493 |
| 7 | 494 | 579 |
| 8 | 580 | 681 |

書き出し先の名前: audit_6.7_r2_result_{担当番号}-{範囲番号}.md（5 × 8 = 40本）。

結果がそろったら、次で文ごとにまとめる（--reading に変わった文のファイルを付ける）。

```
bash ~/.imt-tools/imt/_system/tools/execution_check/imt_py.sh ~/.imt-tools/imt/_system/tools/execution_check/imt_nihongo_check.py --overlap <成果物> 担当1-範囲1=<返事のファイル> … --reading <変わった文のファイル> --out /Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/nihongo/r2
```
