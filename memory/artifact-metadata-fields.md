<!-- IMT-MEMORY v=2026-12-01_1824 -->
# hybrid_search メタデータ項目定義（8項目）

hybrid_search は、ローカルの成果物・データ（章別成果物・レビュー・アンケート・インタビュー逐語録・商品写真・動画・広告クリエイティブ・売上データ等）を意味検索するツールです。検索精度を上げるため、各データに **メタデータ** を付与します。

## 設計の基本姿勢

- **理論起点**: 検索ニーズは利用者の頭の中ではなく、理論ドキュメントの各章のインプット要件にある
- **AI 推定の鉄則**: 自由文字列を生成させない。閉鎖列挙 or 案件成果物の値リストから選ばせる
- **案件コンテキスト必須**: 商品名・商品カテゴリ・現在日付・閉鎖列挙・値リストを必ずプロンプトに含める
- **最小構成**: 8項目に絞る。半年点検で使用状況を可視化し、0件使用項目は廃止候補

## 8項目の定義

| # | 項目 | 単一/配列 | 値の源泉 | 推定方法 |
|---|---|---|---|---|
| 1 | product_name | 単一 | config.yaml の `product.name` | 決定論（推定なし） |
| 2 | data_type | 単一 | 理論側の閉鎖列挙 | 推定モデルが選択肢から1つ選ぶ |
| 3 | source | 単一 | 理論側の閉鎖列挙 | 推定モデルが選択肢から1つ選ぶ |
| 4 | groups | 配列 | 第3章成果物の確定グループ一覧（動的取得） | 推定モデルが値リストから選ぶ |
| 5 | awareness | 単一 | 1〜5（理論定義の固定値） | アンケート/インタビュー時のみ AI が選ぶ |
| 6 | competitor_names | 配列 | 第3章成果物の競合選択肢比較表（動的取得） | 推定モデルが値リストから選ぶ |
| 7 | chapter | 単一 | 構築15 / 商品開発8 / 改善5 / 仕入2 | 推定モデルが選択肢から選ぶ |
| 8 | collected_at | 単一 | ファイル名 / mtime | パターンマッチ（AI 不使用） |

## 閉鎖列挙の定義場所

`_system/tools/hybrid_search/config/closed_vocabularies.yaml` に定義。値を増やしたい場合は本ファイルを修正してから再インデックスする。

## 動的値リストの取得経路

`_system/tools/hybrid_search/core/vocabulary_loader.py` が DB から第3章成果物（`data_type='章別成果物' AND chapter='3'`）を引いて、テキストから値を抽出する。第3章成果物がない初期段階は空リストになり、groups / competitor_names は未確定扱い。

## 推定失敗時の挙動

- 推定モデルの呼び出しが失敗 → メタなしでインデックスに乗せる。最終サマリに `meta_failed=N/M` として件数を出す。
  失敗分は `cli/refill_meta.py` で後から付け直せる（再ベクトル化なし）
- モデル自体が使えない（提供終了・名前違い）→ **その場で中断する**（全件走り切ってから気づく形を防ぐ）。
  挙動は config の `generation.on_model_unavailable`（`stop` 既定 / `warn`）
- AI が閉鎖列挙にない値を返した → null として扱う（厳格チェック）
- 第3章成果物がない → groups / competitor_names は空配列。後で第3章成果物が追加されたらバックフィルコマンドで再推定

## 旧16項目との対応

旧16項目から削除・統合された項目:

| 旧項目 | 扱い | 理由 |
|---|---|---|
| usable | 削除 | インデックス対象判定（別軸）に統合 |
| target_segment | groups に統合 | 名称重複 |
| use_case_tag | 削除 | 画像・動画用途。使用頻度低、半年点検で再評価 |
| campaign_name | 削除 | 理論側で検索軸として登場しない |
| language | 削除 | 仕入編2Bのみで使用、主流とは無縁 |
| channel | source に統合 | 出典に集約 |
| region | 削除 | 仕入編2Bのみで使用 |
| outcome | 削除 | マーケター判断由来で AI 推定不可 |
| version | 削除 | 検索軸として登場しない |
| period | collected_at に統合 | 時間情報の一本化 |
| collected_at | そのまま | 時間情報の代表値 |

## 検索フィルタとの対応

検索コマンド（`search.py`）のフィルタ:
- `--product-name`: product_name で絞り込み（通常は1案件1商品なので暗黙適用）
- `--data-type`: data_type で絞り込み
- `--source`: source / `--exclude-source`: source 否定
- `--target-segment`: groups（旧 target_segment）で配列包含チェック
- `--chapter`: chapter で絞り込み
- `--collected-from` / `--collected-to`: collected_at で範囲フィルタ
- `--include-unusable`: 廃止（usable 項目自体が削除）
