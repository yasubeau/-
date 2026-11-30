<!-- IMT-MEMORY v=2026-11-30_2044 -->
# 設定変更の自然言語指示ルール

Claude Code セッション内で、利用者の自然言語指示を `core/config_manager.py` と
`core/rule_change_handler.py` の関数呼び出しに変換するためのルール。

## 起動条件

hybrid_search の作業フォルダ（`.imt-meta/config.yaml` が存在するフォルダ）で
利用者が以下のような発話をした時、本ルールに従って対応する。

## 発話パターンと対応関数

### 除外フォルダの追加

| 発話例 | 関数呼び出し |
|---|---|
| 「`archive` フォルダを除外して」 | `config_manager.add_exclude_dir(workspace, "archive")` |
| 「`古い案件` をインデックス対象から外して」 | `config_manager.add_exclude_dir(workspace, "古い案件")` |

実行後の連動処理:
```python
result = rule_change_handler.on_exclude_dir_added(db, "archive")
# result = {'deleted_files': [...], 'count': N}
```

報告:
> `archive` を除外しました。DB から N 件のファイルを削除しました（API 課金なし）。

### 除外フォルダの解除

| 発話例 | 関数呼び出し |
|---|---|
| 「`archive` の除外を外して」 | `config_manager.remove_exclude_dir(workspace, "archive")` |
| 「`古い案件` をまた取り込んで」 | 同上 |

実行後の連動処理:
```python
rule_change_handler.on_exclude_dir_removed(db, "archive")
```

報告:
> `archive` の除外を解除しました。次回検索コマンド実行時に該当ファイルが差分インデックス化されます。動画があれば確認 UI が出ます。

### 除外ファイル glob の追加

| 発話例 | 関数呼び出し |
|---|---|
| 「`draft_*.md` を除外して」 | `config_manager.add_exclude_file(workspace, "draft_*.md")` |
| 「下書きファイルは入れないで」 | （利用者にパターンを確認してから呼ぶ） |

実行後:
```python
result = rule_change_handler.on_exclude_file_added(db, "draft_*.md")
```

報告:
> `draft_*.md` を除外パターンに追加しました。DB から N 件のファイルを削除しました。

### 除外ファイル glob の解除

| 発話例 | 関数呼び出し |
|---|---|
| 「`draft_*.md` の除外を外して」 | `config_manager.remove_exclude_file(workspace, "draft_*.md")` |

報告:
> `draft_*.md` の除外を解除しました。次回検索時に差分インデックス化されます。

### 商品名の変更

| 発話例 | 関数呼び出し |
|---|---|
| 「商品名を `ZitA Plus` に変えて」 | `config_manager.update_product_name(workspace, "ZitA Plus")` |
| 「取扱商品の名前を更新して」 | （利用者に新商品名を確認してから呼ぶ） |

実行後:
```python
result = rule_change_handler.on_product_name_changed(db, "ZitA Plus")
# result = {'files_updated': N, 'chunks_updated': M}
```

報告:
> 商品名を `ZitA Plus` に変更しました。DB の N ファイル / M chunks のメタを更新しました（API 課金なし）。

## 共通の注意

- 全ての操作は `.imt-meta/changelog.md` に自動追記される（人間が読める形）
- 除外フォルダ追加・除外ファイル追加は **API 課金なし**（DB から削除するだけ）
- 除外解除は次回検索時の差分インデックスで API 課金が発生する（動画があれば確認 UI で明示）
- 商品名変更は **API 課金なし**（メタの一括更新のみ）

## 設定の現状確認

利用者が「今の設定どうなってる？」「除外リストを見せて」等と聞いたら:

```python
settings = config_manager.current_settings(workspace)
# {'product_name': ..., 'exclude_dirs': [...], 'exclude_files': [...]}
```

報告:
> 現在の設定:
> - 商品名: `ZitA SQUARE`
> - 除外フォルダ: `archive`, `古い案件`
> - 除外ファイル: `draft_*.md`

## 変更履歴の確認

利用者が「変更履歴見せて」「いつ何を変えた？」等と聞いたら、
`.imt-meta/changelog.md` を Read で読んで時系列に表示する。
