# 監査の再開依頼

(a) この手順書の場所：
- /Users/kuboderayasuhiko/Dropbox/kubotera/マーケ理論/.claude/skills/imt-artifact-audit/SKILL.md
- ~/.imt-tools/imt/_system/skills/imt-artifact-audit/SKILL.md
（最初にどちらかを Read で全文読む）

(b) 対象の章番号と章キー：商品開発編 第1章（顕在欲求を特定する）／章キー：商品開発_01

(c) 成果物の絶対パスの一覧：
- /Users/kuboderayasuhiko/Dropbox/kubotera/マーケ理論/成果物/商品開発編_第1章_メイン顕在欲求_EC新商品.html

(d) 作業フォルダの絶対パス：
/Users/kuboderayasuhiko/Dropbox/kubotera/マーケ理論

(e) 続きの Step の番号：**Step 9（再監査）の中の Step 5-2〜Step 6-b を実行中**。Step 6.7 は今回のループは実施不要と判定済み（理由は下記）。

これまでの経緯（Step 9 再監査）：
- Step 4・Step 4-b：前回と完全一致（差分なし）。候補 `.imt-meta/tmp/audit_items_re.json`（97件）
- Step 5-1（絞り込み2本）：完了。`audit_narrow_A_re.json`（受取97・残14）／`audit_narrow_B_re.json`（受取97・残26）
- Step 5-1 件数照合：両方一致（exit 0）
- Step 5-1 和集合：`.imt-meta/tmp/audit_kept_re.json`（両方残14・片方だけ12・合わせて26・落とした71）
- 判定用の項目ファイル `.imt-meta/tmp/audit_judge_items_re.json`（26件・item_id/kind/text/source_line/source_quote）を作成済み（audit_items_re.json から該当26件を抜き、各 source_line のナレッジ原文を `--grep` で取って source_quote を埋めた）
- **Step 6.7(d) の判定**：`imt_nihongo_check.py --changed .imt-meta/tmp/nihongo/before_step6.7.html <成果物>` を実行した結果、変わった文は12件（行870・882×2・942・956・962×2・997・1119・1208・1385・1477）。この12件の行番号は、1周目Step6.7で2人以上が挙げた light.tsv の10行（870・882・942・956・962・997・1119・1208・1385・1477）と完全に一致し、新しい行は無い。中身を照合した結果、全12件とも light.tsv の指摘に対する反映（本体が複数案を合成・言い換えて当てた結果、提案文と字面が完全一致しない箇所はあるが、指す指摘・内容は同じ）であることを確認した。SKILL.md Step 6.7(d)「並んだ文が無ければ、その回の Step 6.7 は行わない」の対象（新規に生じた変化が無い）と判断し、**今回のループでは Step 6.7 を実施しない**。

次にやること（本体が行う。3体を1メッセージで並列起動）：

1. 下記 (f) の3つの指示文ファイルの内容で、Agent（subagent_type: general-purpose, model: sonnet, effort: medium）を**1メッセージで3体並列起動**する
   - Step 5-2（判定・26件・1エージェント）
   - Step 5-3（過剰の列挙・1エージェント）
   - Step 6-b（前提を持たない担当・agentType: Explore）
2. 3本の結果がそろったら：
   a. Step 5.5（引用の機械検証）:
      ```bash
      bash ~/.imt-tools/imt/_system/tools/execution_check/imt_py.sh ~/.imt-tools/imt/_system/tools/execution_check/verify_citations.py \
        --judgements <Step5-2結果とStep5-3結果を1つのJSONにまとめたもの> \
        --knowledge /Users/kuboderayasuhiko/Dropbox/kubotera/マーケ理論/.imt-meta/tmp/packs/knowledge_商品開発.md \
        --artifact /Users/kuboderayasuhiko/Dropbox/kubotera/マーケ理論/成果物/商品開発編_第1章_メイン顕在欲求_EC新商品.html --json
      ```
      （Step 5-2 の judgements 配列と Step 5-3 の excess_items〔verdict:"過剰"〕を1つの judgements 配列にまとめて渡す）
   b. Step 6（レポートガイド機械照合）:
      ```bash
      bash ~/.imt-tools/imt/_system/tools/execution_check/imt_py.sh ~/.imt-tools/imt/_system/tools/execution_check/check_report_guide.py \
        --guide /Users/kuboderayasuhiko/Dropbox/kubotera/マーケ理論/.imt-meta/tmp/packs/knowledge_レポートガイド.md \
        --artifact /Users/kuboderayasuhiko/Dropbox/kubotera/マーケ理論/成果物/商品開発編_第1章_メイン顕在欲求_EC新商品.html \
        --workspace /Users/kuboderayasuhiko/Dropbox/kubotera/マーケ理論 --json
      ```
      **文の長さの警告が出ていないか必ず確認する**
   c. Step 6-b の `audit_step6b_result_re.json` の `findings` を、Step 6.7(c) と同じ機械検証（`verify_citations.py --artifact-only`）に通す
3. 乖離ゼロなら Step 7（分類）→（a_fixes・b_deletionsが有れば）Step 8（修正・サブエージェント）→ Step 9（この回のループ終了判定）→ Step 9.5（片付け）→ Step 10（完了報告）。乖離があれば Step 7→8 で直してから Step 9 の2周目に入る（Step 9.5の片付け前にもう一度 Step 4〜Step 6.7 を回す。Step 6.7 は、2周目で1〜3段目の修正が入った時だけ対象になる）
4. Step 10 の内部記録（`<作業フォルダ>/.imt-meta/audit/商品開発_01_{YYYY-MM-DD_HHmm}.json`）に、1周目の成果物の日本語監査の報告（軽い日本語監査・指摘が挙がった文41・2人以上10件〔直した〕・1人だけ31件〔直さなかった〕）と、今回Step 6.7を実施しなかった理由（上記）を残す

(f) 起こしてほしい担当の一覧（今すぐ起こす3体）：
- 指示文: `.imt-meta/tmp/outputs/audit_request_5-2_1_re.md` → 書き出し先: `.imt-meta/tmp/outputs/audit_judge_result_re.json`（model: sonnet, effort: medium, subagent_type: general-purpose）
- 指示文: `.imt-meta/tmp/outputs/audit_request_5-3_1_re.md` → 書き出し先: `.imt-meta/tmp/outputs/audit_excess_result_re.json`（model: sonnet, effort: medium, subagent_type: general-purpose）
- 指示文: `.imt-meta/tmp/outputs/audit_request_6-b_1_re.md` → 書き出し先: `.imt-meta/tmp/outputs/audit_step6b_result_re.json`（model: sonnet, effort: medium, subagent_type: Explore）

(g) ここまでに書き出した中間ファイルの一覧：
- `.imt-meta/tmp/packs/knowledge_商品開発.md`・`knowledge_レポートガイド.md`・`knowledge_理論.md`（1回目監査で取得済み。Step 9.5の片付けはまだ）
- `.imt-meta/tmp/spec_items.json`（1回目）／`.imt-meta/tmp/spec_items_re.json`（Step9再実行・前回と完全一致）
- `.imt-meta/tmp/audit_items.json`（1回目・97件）／`.imt-meta/tmp/audit_items_re.json`（Step9再実行・97件・完全一致）
- `.imt-meta/tmp/outputs/audit_narrow_A_re.json`（受取97・残14）／`audit_narrow_B_re.json`（受取97・残26）
- `.imt-meta/tmp/audit_kept_re.json`（和集合26件）
- `.imt-meta/tmp/audit_judge_items_re.json`（判定用26件・source_quote付与済み）
- `.imt-meta/tmp/outputs/audit_request_5-2_1_re.md`・`audit_request_5-3_1_re.md`・`audit_request_6-b_1_re.md`（今回起こす3体の指示文）
- 1回目の結果（比較用に保持）：`audit_judge_result.json`（合格7/欠落0/要修正0/対象外23/判定不能0/材料不足0）・`audit_excess_result.json`（過剰0件）・`step5_5_result.json`（kept30・dropped0）・`step6_result_2.json`（failures0・warnings0）・`audit_step6b_result.json`（findings0）
- `.imt-meta/tmp/nihongo/light.tsv`（1回目Step6.7・2人以上が挙げた文10件・成果物に反映済み）
- `.imt-meta/tmp/nihongo/heavy.tsv`（1回目Step6.7・指摘全41件の記録）
- `.imt-meta/tmp/nihongo/before_step6.7.html`（Step6.7直前の成果物の写し・今回の `--changed` 判定で使用。今回は書き換えなかったのでそのまま保持）
- `.imt-meta/tmp/nihongo/dictionary.md`（読む人の辞書・空）

(h) 担当として動いている時は、自分で担当を起こさず、起こしてほしい担当を本体に返す。
