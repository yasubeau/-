<!-- IMT-MEMORY v=2026-11-30_2044 -->
# メタデータ自動推定の運用ガイド

hybrid_search のメタ8項目は、**インデックス化と同時に AI で自動推定** される。
利用者は YAML を手書きしない（廃止）。

## 推定タイミング

- 新規ファイルがインデックスに乗る時
- 全件再インデックス（reindex.py）実行時
- バックフィルコマンド起動時（第3章成果物が後から追加されたケース）

## 推定の入力

`_system/tools/hybrid_search/core/meta_inferrer.py` が以下を推定モデルに渡す（モデル名は config の `generation.meta_inference_model`。既定 `gemini-flash-latest`）:

1. ファイルパス・親フォルダ
2. ファイル本文の抜粋（最大 4000 文字）
3. 商品名（config.yaml の product.name）
4. 現在日付
5. 閉鎖列挙（closed_vocabularies.yaml の data_type / source / awareness / chapter）
6. 動的値リスト（第3章成果物から取得した groups / competitor_names）

## 推定の出力

JSON 形式（response_mime_type=application/json 強制）:
```json
{
  "data_type": "...",
  "source": "...",
  "groups": [...],
  "awareness": "...",
  "competitor_names": [...],
  "chapter": "..."
}
```

閉鎖列挙にない値が返ってきた場合は **null として扱う**（validate 関数で厳格チェック）。

## 推定失敗時のフォールバック

- API エラー時: 2回までリトライ。最終的に失敗したらメタなしでインデックスに乗せる
- 閉鎖列挙ミス: 該当項目を null に置換
- 全項目 null: ファイルは検索結果には出るがフィルタが効かない（最終サマリで明示）

## ユーザー上書きの仕組み

「特定ファイルだけ手動でメタを上書きしたい」ニーズに備え、最小限の手動上書きを残す:

- `.imt-meta/<相対パス>/<filename>.meta.yaml` を作成すれば、その値が最優先
- フォルダ単位の `metadata.yaml` は廃止（自動推定で代替）
- 上書き値は再インデックスで AI 推定に潰されない

## バックフィル

第3章成果物が後から追加された時、既にインデックス済みのファイルの groups / competitor_names を再推定する:

```bash
bash ~/.imt-tools/imt/_system/tools/execution_check/imt_py.sh ~/.imt-tools/imt/_system/tools/hybrid_search/cli/reindex.py --workspace . --backfill-meta-only
```

（実装予定。当面は全件再インデックスで代替）

## コスト試算

`cost_estimator.py` が Flash 系の単価で見積もる:
- input: $0.30 / 1M tokens、1ファイル平均 1500 tokens
- output: $2.50 / 1M tokens、1ファイル平均 200 tokens

例: 400 ファイルなら約 35〜70円（円換算150）。実際の単価は `config/default.yaml` の `pricing` で調整可能。

## 推定精度の改善

- AI に渡す案件コンテキストを増やす（商品カテゴリ・季節性等）
- 閉鎖列挙に新値を追加（closed_vocabularies.yaml を編集 → 再インデックス）
- 第3章成果物を充実させる（groups / competitor_names の値リストを正確にする）

## 過去の失敗事例（参考）

- 「ゴミ箱」を商品名ではなく「捨てる場所」と解釈する暴走 → 案件コンテキストを必ず渡すことで防止
- 「自社EC（Shopify）」「自社EC(Shopify)」の表記揺れ → 閉鎖列挙からの選択強制で根絶
- 利用者が16項目を手書きしようとして10項目が0件使用 → 自動推定への切り替えで根本解決

## 関連ファイル

- 閉鎖列挙: `_system/tools/hybrid_search/config/closed_vocabularies.yaml`
- 推定モジュール: `_system/tools/hybrid_search/core/meta_inferrer.py`
- 動的値リスト: `_system/tools/hybrid_search/core/vocabulary_loader.py`
