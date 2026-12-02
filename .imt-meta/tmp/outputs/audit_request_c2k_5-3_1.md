あなたは成果物監査の過剰の列挙の担当です。成果物を作った経緯は知らされていません。

## 渡すもの

- 担当する成果物（HTML）：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/商品開発編_第2章_競合の範囲_土を使わない植物.html
- 章のナレッジ本文（暗号化されていて Read では読めない。次で最後のページまで読む。3,000字制限の対象外）：
  bash ~/.imt-tools/imt/_system/tools/execution_check/imt_py.sh ~/.imt-tools/imt/_system/tools/execution_check/build_step_pack.py --show /Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/packs/knowledge_商品開発_02.md
- 共通ナレッジ：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/packs/knowledge_商品開発.md（同じ --show）
- レポートガイド本文：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/packs/knowledge_レポートガイド.md（同じ --show）
- ナレッジ全体の検索：build_step_pack.py --grep <文字列> --out /Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/packs/
- Step 5-2 で判定する要求の一覧（c2k_audit_kept.json の25件。詳細は c2k_audit_items.json）：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/c2k_audit_kept.json
- 結果の書き出し先：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/.imt-meta/tmp/outputs/audit_c2k_53_result_1.json

## 指示

成果物側の見出し・表・欄・セクションを並べ、ナレッジ（章のナレッジ・共通ナレッジ・レポートガイド）の要求のどれにも対応しないものを列挙してください。対応するかは名前の字面でなく内容で見ます（ナレッジは理論用語を日常語に置き換えることを定めているため）。対応が無さそうなものは、ナレッジ全体を検索して根拠の有無を確かめてください。

1件ごとに次を書きます。
- verdict："過剰"
- artifact_quote：成果物側の原文（1続きの部分をそのままコピー。… で繋がない。HTML はタグ込みでもタグ抜きでもよいが、途中を省略しない）
- what：それが何か（1行）
- searched：ナレッジのどこを何で検索して根拠が無かったか

禁止：この工程で成果物を削除・修正すること。判断は後の工程が行います。

結果は指定パスに JSON 配列で書き出し、返事には書き出したパスと件数だけを書いてください。過剰が0件なら空配列を書き、そうと返事に書いてください。
