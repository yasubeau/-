# 監査の再開メモ（imt-artifact-audit）

(a) この手順書の場所：
- `/Users/kuboderayasuhiko/Dropbox/kubotera/マーケ理論/.claude/skills/imt-artifact-audit/SKILL.md`
- `~/.imt-tools/imt/_system/skills/imt-artifact-audit/SKILL.md`
（最初にこのファイルを Read で全文読む）

(b) 対象の章番号と章キー：商品開発編 第2章（競合の範囲を定義する）／章キー `商品開発_02`

(c) 成果物の絶対パスの一覧：
- `/Users/kuboderayasuhiko/Dropbox/kubotera/マーケ理論/成果物/商品開発編_第2章_競合の範囲_EC新商品.html`

(d) 作業フォルダの絶対パス：`/Users/kuboderayasuhiko/Dropbox/kubotera/マーケ理論`

(e) 続きの Step の番号：**Step 9（再監査）の再実行中**。前回（1巡目）で残っていた3件（過剰1件・レポートガイド80字超の警告1件・Step 6-b の指摘2件）のうち、過剰1件と80字超の警告1件は Step 7→Step 8 で成果物に反映済み（下記(g)）。Step 6-b の指摘2件は、材料の要る書き直し（構成・見た目）のため、成果物を作った側（起こした本体）への返却対象として `audit_kousei_mitame_02_1.json` に書き出し済み（未反映・未解決）。

SKILL.md の Step 9 は「Step 4・Step 5・Step 5.5・Step 6（Step 6-b 含む）・Step 6.7 をすべて再実行する（一部の Step だけの再実行は不可）」と定めているため、Step 8 の反映後、この全体の再実行に入っている。

**Step 9 再実行の進捗：**
- Step 4（要求項目の機械列挙）：再実行済み → `.imt-meta/tmp/outputs/audit_spec_02_2.json`（成果物14件＋章全体37件＝51件。1巡目と同じ件数で、知識側は変わっていないことを確認済み）
- Step 4-b（候補一覧の作成）：再実行済み → `.imt-meta/tmp/audit_items_02_2.json`（51件）
- Step 5-1（絞り込み・2本）：**未実行（ここから担当が必要）**
- Step 5-2（判定）：未実行（Step 5-1 の結果待ち）
- Step 5-3（過剰の列挙）：未実行（Step 5-1/5-2 と並行可）
- Step 5.5（引用の機械検証）：未実行（Step 5-2/5-3 の結果待ち。機械ステップなので担当不要）
- Step 6（レポートガイド準拠・機械部分）：再実行済み → 失敗0件・警告1件（「同じカテゴリの商品6件：…」86字の列挙文。6個の商品名を削ると意味が落ちるため、乖離としては数えない判断をした。再確認は Step 9 の中でもう一度行う）
- Step 6-b（前提を持たない担当が読む・ブラウザで見る）：**未実行（ここから担当が必要）**。1巡目の指摘2件は `audit_kousei_mitame_02_1.json` に保存済みで、まだ成果物を作った側に返していない（本体への返却が先）
- Step 6.7（成果物の日本語監査）：Step 6.7(d) のとおり処理済み。`imt_nihongo_check.py --changed` で、今回の Step 8 の反映前後を比較し、新たに変わった文2件（838行目の分割）だけを検出。Agent ツールを自分で起こせない制約下にあったため、この2文は本体（このメモの読み手）が自分で軽く確認し「本人がかけた」扱いとした（読み直して不自然な言い回しは無いと判断）。正式な5担当による軽い日本語監査が必要と判断される場合は、下記(f)の追加担当として依頼してよい

(f) 起こしてほしい担当の書き出し先の一覧（Step 5-1 を2本、並列で起こす）：
- `/Users/kuboderayasuhiko/Dropbox/kubotera/マーケ理論/.imt-meta/tmp/outputs/audit_request_5-1_02_2_a.md` の全文を渡す → 結果 `/Users/kuboderayasuhiko/Dropbox/kubotera/マーケ理論/.imt-meta/tmp/outputs/audit_narrow_02_2_a.json`
- `/Users/kuboderayasuhiko/Dropbox/kubotera/マーケ理論/.imt-meta/tmp/outputs/audit_request_5-1_02_2_b.md` の全文を渡す → 結果 `/Users/kuboderayasuhiko/Dropbox/kubotera/マーケ理論/.imt-meta/tmp/outputs/audit_narrow_02_2_b.json`
（担当種類：general-purpose・model: sonnet。「あなた自身が作業し、別の担当を起こさないでください」を添える）

2本が揃ったら：
1. `prepare_audit_items.py --payload .imt-meta/tmp/audit_items_02_2.json --received <各結果>` で件数照合
2. `prepare_audit_items.py --payload .imt-meta/tmp/audit_items_02_2.json --merge <a> <b> --out .imt-meta/tmp/audit_kept_02_2.json` で和集合
3. Step 5-2（判定）の担当を、残った件数に応じて起こす（SKILL.md Step 5-2 の指示文をそのまま使う。レポートガイドパス・同章の他成果物パス一覧・該当章ナレッジの読み方を添える）
4. Step 5-3（過剰の列挙）の担当も1本起こす（SKILL.md Step 5-3 のとおり）
5. 結果が揃ったら Step 5.5（verify_citations.py）→ Step 6-b（前提を持たない担当。下記(f-2)参照）→ Step 7（分類）→（差分があれば Step 8）→ Step 10 へ

(f-2) Step 6-b 用の担当も1本必要（まだ指示文ファイルは作っていない。続行時に SKILL.md Step 6-b の指示に従って新規作成し、成果物の絶対パスと前章成果物の絶対パスだけを渡す。章のナレッジ・レポートガイド・会話の経緯は渡さない）

(g) ここまでに書き出した中間ファイルの一覧：
- `/Users/kuboderayasuhiko/Dropbox/kubotera/マーケ理論/.imt-meta/tmp/packs/knowledge_商品開発.md`（Step 3(a) ナレッジ本文・取得済み）
- `/Users/kuboderayasuhiko/Dropbox/kubotera/マーケ理論/.imt-meta/tmp/packs/knowledge_レポートガイド.md`（Step 3(c) レポートガイド・取得済み）
- 1巡目の判定・検証一式（`audit_judge_02_1.json`・`audit_excess_02_1.json`・`audit_verified_02_1.json`・`audit_guide_02_1.json`・`audit_6b_result_02_1.json`）：1巡目の記録として保持。Step 9 ではこれらを再利用せず全部やり直す
- `/Users/kuboderayasuhiko/Dropbox/kubotera/マーケ理論/.imt-meta/tmp/outputs/audit_step8_fixes_02_1.json`（Step 8 で適用した a_fixes 1件・b_deletions 1件。`artifact_audit.js apply-fixes` で機械適用済み・failed 0件）
- `/Users/kuboderayasuhiko/Dropbox/kubotera/マーケ理論/.imt-meta/tmp/outputs/audit_kousei_mitame_02_1.json`（Step 6-b の1巡目の指摘2件。成果物を作った側への返却待ち・未反映）
- `/Users/kuboderayasuhiko/Dropbox/kubotera/マーケ理論/.imt-meta/tmp/outputs/audit_guide_02_2.json`（Step 8 直後の check_report_guide.py 再実行結果。失敗0件・警告1件〔乖離扱いしない判断済み〕）
- `/Users/kuboderayasuhiko/Dropbox/kubotera/マーケ理論/.imt-meta/tmp/outputs/audit_spec_02_2.json`（Step 9 の Step 4 再実行結果・51件）
- `/Users/kuboderayasuhiko/Dropbox/kubotera/マーケ理論/.imt-meta/tmp/audit_items_02_2.json`（Step 9 の Step 4-b 再実行結果・51件）
- `/Users/kuboderayasuhiko/Dropbox/kubotera/マーケ理論/.imt-meta/tmp/nihongo/light.tsv`・`heavy.tsv`（1巡目の Step 6.7。指摘32件・2人以上7件・1人だけ25件。light.tsv の7件＋本体判断の内容修正3件は成果物に反映済み＝「反映済み」。これらは Step 9 の Step 6.7 では再チェック対象ではない。Step 6.7(d) で検出した新規変更2文〔838行目の分割〕は上記(e)のとおり処理済み）
- `/Users/kuboderayasuhiko/Dropbox/kubotera/マーケ理論/.imt-meta/tmp/nihongo/商品開発編_第2章_競合の範囲_EC新商品.html.before_step8.html`（Step 8 適用前の写し。`--changed` の比較に使用済み。今後は今の成果物の写しに置き換えてよい）
- `audit_runlog.py --start` は1巡目で実行済み（`.imt-meta/audit/runlog.jsonl`）。Step 9 の再実行が完了した段階で Step 10 前にもう一度 `--check` を通すこと
- 注意：`.imt-meta/tmp/outputs/` 内の `audit_narrow_A*.json`・`audit_judge_result*.json`・`audit_excess_result*.json`・`step6_result*.json`・`audit_step6b_result*.json`・`audit_step6b_judgements_re.json`・`nihongo_tanto*.tsv`、`.imt-meta/tmp/nihongo/` 内の `before_step6.7.html`・`商品開発編_第1章_メイン顕在欲求_EC新商品.html.読む文.txt` 等は**商品開発編 第1章の監査の残骸**であり、第2章の監査とは無関係。参照しないこと

(h) 担当として動いている時は、自分で担当を起こさず、起こしてほしい担当を本体に返すこと。

## 未解決事項（Step 10 で必ず報告に反映すること）
1. Step 6-b の指摘2件（重複1件・図と文章の不一致1件）は、材料の要る書き直し（構成・見た目）のため、成果物を作った側に返す（`audit_kousei_mitame_02_1.json`）。この成果物は本体が同じセッションで生成したものという前提のため、「修正せず利用者に知らせる」ではなく「成果物を作った側（本体）が修正し、もう一度このスキルを呼ぶ」扱いとする。これが残っている間は「監査PASS」ではなく「監査完了」として報告する
2. Step 9 の全体再実行（Step 4〜Step 6.7）が完了するまで、最終の Step 10 報告は出せない
