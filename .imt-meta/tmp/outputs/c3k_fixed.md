# 商品開発編 第3章 競合調査（土を使わない植物）直した所

対象：/Users/yasuhikokubotera/Library/CloudStorage/Dropbox/kubotera/yasubeau-repo/成果物/商品開発編_第3章_競合調査_土を使わない植物.html

F1・F2・F3 は、直す前のファイルですでに置き換え後の文になっていたため、変えていない。

## F4（選択肢13 の表の出典の列）
- 前：`<td>同上（ベストアンサー・2023/5/21）</td>`
- 後：`<td>Yahoo!知恵袋 q10280256410（ベストアンサー・2023/5/21）</td>`

## F5（選択肢3・選択肢11 の「商品ごとの提供内容・訴求・価格・売っている場所」の表に絞り込みを置いた）
applyFilters は、押した select から一番近い .table-container を探し、その中の最初の table の行だけを絞る作り。選択肢の表はそれぞれ別の .table-container なので、そのまま効く。data-filter-key="place" と各行の data-place を対応させた。

選択肢3（ハイドロカルチャーで植えた観葉植物）
- 前：`<div class="toolbar-left"></div>`、各行の tr に data 属性なし
- 後：`<div class="toolbar-left"><span class="filter-group"><label for="flt-p3">売っている場所</label><select id="flt-p3" data-filter-key="place" onchange="applyFilters(this)"><option value="" data-label="すべて">すべて（5件）</option><option value="amazon" data-label="Amazon">Amazon（4件）</option><option value="both" data-label="楽天・Amazon">楽天・Amazon（1件）</option></select></span></div>`
- 各行：売っている場所が「Amazon」の4行に `data-place="amazon"`、「楽天・Amazon」の1行（タノシミドリ パキラ）に `data-place="both"`

選択肢11（小さな植物を閉じた器で育てるもの）
- 前：`<div class="toolbar-left"></div>`、各行の tr に data 属性なし
- 後：`<div class="toolbar-left"><span class="filter-group"><label for="flt-p11">売っている場所</label><select id="flt-p11" data-filter-key="place" onchange="applyFilters(this)"><option value="" data-label="すべて">すべて（5件）</option><option value="amazon" data-label="Amazon">Amazon（4件）</option><option value="both" data-label="Amazon・楽天">Amazon・楽天（1件）</option></select></span></div>`
- 各行：売っている場所が「Amazon」の4行に `data-place="amazon"`、「Amazon・楽天」の1行（苔庵介る 作成キット）に `data-place="both"`

## F6（選択肢ごとの強い所・弱い所の読み取り 14か所）
- 前：`<div class="interpretation-comment"><p><span class="badge badge-caution">Claude が決めた・変えられます</span> <span class="badge badge-neutral">実際の見込み客では未確認</span></p>`
- 後：`<div class="interpretation-comment"><p><span class="badge badge-caution">Claude が決めた・変えられます</span></p>`
- 14か所すべて。サマリーと見渡しの先頭の2か所は残した

## F7（選択肢6・9・11 の「読めなかったページ」3か所）
- 前：`<li>Amazon のレビュー一覧：レビューごとの星の数を取り出せなかった</li>`
- 後：（削除）

## id1（サマリー）
- 前：手入れまで任せられるレンタル（12）は、エリアが東京とその周りに限られ、家庭で使った人の声は見つからなかった
- 後：手入れまで任せられるレンタル（12）は、エリアは東京とその周りが中心で、家庭で使った人の声は見つからなかった

## id2（CSS の .hero::before）
- 前：`content: '02';`
- 後：`content: '03';`

## id3（サマリーの確定事項の囲みの見出し）
- 前：`<h4>ここで分かったこと</h4>`
- 後：`<h4>ここで確定したこと</h4>`

## id8（サマリー）
- 前：造花には「作り物感」の不満が、調べた4商品すべてに出ている
- 後：造花には「作り物感」の不満が、声を集めた4商品すべてに出ている

## id9（選択肢2 の出典の折りたたみ）
根拠は材料 ch3_A.md の「配送と出荷の不満」の行（terraplanter.com の見えた20件のうち11件）にあった。材料の調べた日は 2026-12-03。材料に terraplanter.com の Trustpilot の URL は無かったので、URL は足していない。弱い所の文はそのまま残した。
- 前：`<li>Trustpilot（tevaplanter.com）：https://ca.trustpilot.com/review/tevaplanter.com</li><li>The Gadgeteer：…`
- 後：`<li>Trustpilot（tevaplanter.com）：https://ca.trustpilot.com/review/tevaplanter.com</li><li>Trustpilot（terraplanter.com）：2026-12-03 に見えた20件（「届かない・届くのが遅い」だけの不満11件は、この20件から数えた）</li><li>The Gadgeteer：…`

## 確かめたこと
- 開いたタグと閉じたタグの対応：食い違い0件
- 本文（style・script の外）のアスタリスク：0件

## 本体が足した直し（F4 の残り3か所）
- 「The Gadgeteer の使用記事（同上）・2024/7/5」→「The Gadgeteer の使用記事（作り手から無料で提供された品）・2024/7/5」
- 「同上・日付なし」→「公式サイトの「お客様の声」を紹介した比較サイト・日付なし」
- 「同上」→「Yahoo!知恵袋 q10280256410・2023/5/20」
