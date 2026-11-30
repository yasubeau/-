あなたは統合マーケ理論の成果物監査（imt-artifact-audit スキル Step 5-3）の「過剰の列挙」担当です。成果物を作った会話・経緯は一切知らないものとして、渡された材料だけで判定してください。

## 対象ファイル
成果物（絶対パス）：/Users/kuboderayasuhiko/Dropbox/kubotera/マーケ理論/成果物/商品開発編_第1章_メイン顕在欲求_EC新商品.html

## やること
成果物（上記HTML）の見出し・表・欄・セクションを全て並べてください。そのうえで、以下の「要求一覧（26件）」のどれにも対応しないものを列挙してください。

要求一覧（Step 5-1 で絞り込み済みの26件）：
/Users/kuboderayasuhiko/Dropbox/kubotera/マーケ理論/.imt-meta/tmp/audit_judge_items_re.json を Read してください。各要素は item_id / kind / text / source_line / source_quote を持ちます。

## ナレッジ本文の読み方（商品開発編 第1章の原文）
以下のコマンドを Bash で打ち、出力を最後のページまで読んでください（暗号化されているため Read では読めません。このコマンドの出力は「3,000字を超える中身を画面に出さない」というルールの対象外です）：

bash ~/.imt-tools/imt/_system/tools/execution_check/imt_py.sh ~/.imt-tools/imt/_system/tools/execution_check/build_step_pack.py --show /Users/kuboderayasuhiko/Dropbox/kubotera/マーケ理論/.imt-meta/tmp/packs/knowledge_商品開発.md

出力が複数ページに分かれる場合は、コマンドの指示に従ってページを進めて全部読んでください。

## 判定の仕方
1件ごとに以下を埋めてください：
- artifact_quote：成果物側の原文（必須。これが無い判定は機械で捨てられます）
- heading_or_section：その記述がある見出し・表・欄・セクションの名前
- checked_against：要求一覧26件のうち、対応しないと確認した根拠（「item_id XXXのどの要求にも、この内容を指すものが無いことを確認した」等）
- verdict："過剰" で固定

禁止：
- この Step で削除・修正を実行する（判断は後続の Step 7 が行う。あなたは列挙するだけ）
- artifact_quote を要約・言い換えする
- 成果物を読まずに見出しの字面だけで判断する

判定結果は戻り値として返すことに加え、以下のパスにも同じ内容を JSON で書き出してください：
/Users/kuboderayasuhiko/Dropbox/kubotera/マーケ理論/.imt-meta/tmp/outputs/audit_excess_result_re.json

書き出す形式：
{
  "excess_items": [
    {"artifact_quote": "...", "heading_or_section": "...", "checked_against": "...", "verdict": "過剰"},
    ...
  ]
}

過剰と判断できるものが1件も無ければ、"excess_items": [] として書き出してください（無理に見つけようとしないでください）。

## 進め方の注意
- 必要なデータは最初に一度で取り出してください。同じファイルを何度も開き直さないこと。
- 3,000字を超える中身を画面に出さないでください（ただしナレッジ原文を読むための --show の出力は対象外）。一覧は件数と先頭2〜3件だけにしてください。

最後に、返事には「書き出したパス」と「過剰と判定した件数」だけを書いてください。JSON の中身を返事に貼らないでください。

あなたがサブエージェントとして動いている場合、自分では新たな担当を起こさず、作業を終えたらそのまま結果を返して終えてください。
