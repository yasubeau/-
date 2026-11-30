<!-- IMT-MEMORY v=2026-11-30_1526 -->
---
name: 保存先判断ルール
description: ユーザー固有ルール・ナレッジの保存先判断基準。CLAUDE.mdとmemory/の使い分け、配信領域の保護
type: feedback
---

## 保存先の判断基準

### CLAUDE.md（IMT-MANAGED マーカーより外側）
- ユーザー独自の前書き・追記は `IMT-MANAGED-END` マーカーより後ろに書く
- マーカー内（`IMT-MANAGED-START` ～ `IMT-MANAGED-END`）はさくらどームが MCP 経由で自動配信する領域
- 詳細な手順・ルールをマーカー外（ユーザー領域）に書かない

### memory/（プロジェクトメモリ）
- ルールの詳細、ナレッジ、基準、手順はすべてここ
- 必要な時にルーティングで読み込む
- ユーザー独自のメモリは `memory/local/` 配下に配置（さくらどームは絶対に触らない）

### 配信領域の保護
- CLAUDE.md の `IMT-MANAGED-START` ～ `IMT-MANAGED-END` マーカー内（MCP 配信領域、SI 本体＋ローカルルール）にユーザー固有の内容を絶対に書き込まない
- 配信時はマーカー内が自動上書きされるため、ユーザー追記は消える
- ユーザー追記は必ず `IMT-MANAGED-END` の後ろに書く
- `memory/local/` 配下も同様にユーザー領域、配信時は触られない

### 迷ったらユーザーに確認
- 保存先が不明確な場合は、必ずユーザーに確認してから保存する

Why: CLAUDE.md は常にコンテキストに載るため、膨らむほど毎回のトークンコストが増える。配信領域の自動上書きでユーザー追記が消えると設定が失われる
How to apply: 新しいルールを追加する際、CLAUDE.md にはルーティング行だけ追加し、詳細は memory/ に書く。ユーザー独自のルールは `memory/local/` か CLAUDE.md の `IMT-MANAGED-END` 後に書く
