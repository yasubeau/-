<!-- IMT-MEMORY v=2026-12-01_1824 -->
# 動画チャンク化ルール

hybrid_search が動画ファイル（MP4 / MOV / WebM / M4V / アニメGIF）を扱う際のチャンク化規約。実装は `core/chunker/video.py`。

## チャンク三層構造

| chunk_type | 単位 | 何を表す | embedding |
|---|---|---|---|
| `video_scene` | 1 シーン（カット間） | 動画内の意味的単位の細粒度 | シーンクリップを Gemini Embedding 2 マルチモーダルで直接ベクトル化 |
| `video_full` | 動画 1 本 | 動画全体の粗粒度 | 動画ファイルを Gemini Embedding 2 マルチモーダルで直接ベクトル化 |
| `video_transcript` | 発話・字幕の1セグメント | 動画の発話・字幕・焼き付け字幕・画面テキスト | テキストを Gemini Embedding 2 でベクトル化 |

三層は同じ意味空間に乗るため、検索結果に並列で出てくる。シーン軸で深掘りしたい場面、動画全体の雰囲気で当てたい場面、発話の単語・フレーズでピンポイントに探したい場面のすべてに対応する。

`video_transcript` は他の二層が苦手な「言葉での検索」（顧客の発言・字幕の単語）を補完する。インタビュー動画・解説動画では特に有効。

## シーン分割

- PySceneDetect の `ContentDetector(threshold=27.0)` で視覚カット境界を検出
- 検出された境界の前後がそれぞれ 1 シーン
- マージは行わない（似たシーンは検索結果でそのまま重複してヒットしてよい。取捨は検索結果側で）
- カット検出ゼロ（ループ動画・固定カメラ）→ 動画全体を 1 シーンとして扱う
- シーンクリップは ffmpeg で `-c:v libx264 -preset veryfast -crf 28 -c:a aac` で再エンコードして切り出す（キーフレーム制約を回避し境界を正確に切る）
- 1 シーンが Gemini の動画 embedding 上限 120 秒を超える場合は均等分割する

## 動画全体チャンク

- 動画 1 本まるごとを `video_full` 1 チャンクとして embedding
- 尺が 120 秒以下の場合のみ生成（超過時は ConstraintEvent でスキップ。シーンチャンクで救済）
- 100 MB 以下なら `inline_data` 経由で embedding（**唯一の正規ルート**）

## GIF の扱い

- 複数フレームを持つアニメ GIF → 動画扱い（`chunker/__init__.py` で `_is_animated_gif()` 判定後、`video.py` で MP4 に変換してから embedding）
- 1 フレームのみの静止 GIF → 画像扱い（既存の `chunker/image.py` を使う）

## 100MB 超動画の扱い（自動圧縮）

100MB 超を検出した動画は、`video.py` が ffmpeg で自動圧縮して 100MB 以下に収め、inline_data 経路で取り込む。

- 圧縮版は **`{元ファイル名のステム}.compressed.mp4`** で元動画と同じフォルダに保存（永続化）
- 圧縮版の存在が再検出されたら再圧縮せず既存の圧縮版を使う（冪等）
- `*.compressed.mp4` は `sync.py` の SYSTEM_EXCLUDE_FILE_PATTERNS で独立スキャン対象外（元動画の処理経路に内包）
- 圧縮パラメータ: H.264 CRF 28（1次）→ 100MB超のままなら CRF 32（2次）。解像度・フレームレートは維持
- 1次/2次でも 100MB 超の場合は ConstraintEvent(skip) で当該動画をスキップし、完了報告で利用者に「元動画のサイズを小さくしてください」と依頼
- ffmpeg が未インストールの場合は ConstraintEvent(skip) を返す（initial setup フローで brew install を案内）

**Why this design:**
- 既存利用者（Apple同梱Python / 新規 Google AI Studio アカウント）で「数分〜数十分の待ち時間」が発生する経路を排除
- 圧縮の所要時間は数十秒〜数分で予測可能
- ffmpeg はシーン検出（scenedetect）の既存依存なので追加導入なし

**Note**: コード上は embedder 側に 100MB 超用のフォールバック実装が残っている。これは利用者が独自に 100MB 超ファイルを処理したい場合のセーフティネットであり、hybrid_search の正規フローでは使わない。

## 文字起こしチャンク（video_transcript）

### 入力ソースの優先順位

1. **外部字幕ファイル**（動画と同じディレクトリ・同名の `.srt` / `.vtt`）→ そのままパースして使用（コストゼロ・最高精度）
2. **動画内字幕トラック**（埋め込み字幕）→ ffprobe で検出 → ffmpeg で SRT に抽出してパース（コストゼロ）
3. **Gemini マルチモーダル文字起こし**（config の `generation.transcribe_model` で `generateContent`。既定 `gemini-flash-latest`）→ 音声・焼き付け字幕・画面テキストを一括抽出

優先順位の上から順に試し、得られたソースを採用する。1〜3が全て無い場合は ConstraintEvent(skip) で自動スキップ。

### 自動スキップ条件

音声トラックなし＋外部字幕なし＋動画内字幕トラックなし、の3つすべてが該当する場合は文字起こしをスキップ。

注意: 焼き付け字幕（動画内の画面に焼き込まれたテロップ）の有無は事前判定できないため、上記の自動スキップに該当する動画は焼き付け字幕も諦める設計。コスト管理上、無音動画に対する Gemini 呼び出しは行わない。

### チャンク粒度

- 基本: 入力ソース由来の単位（発話単位 / 字幕1行）を尊重
- 上限: 60秒 または 日本語約500文字。超過時は文区切り（句点・読点・改行）で再分割
- 下限: 3秒未満 or 10文字未満は隣接単位と結合
- 隣接単位の結合条件: 同話者かつ間隔 ≤ 2秒、結合後が上限を超えない
- 長すぎる発話: 文区切り（句点・読点）で再分割。文字数比で時間を按分

### メタデータ

`video_transcript` チャンクの `meta_json` に以下を記録:

| キー | 内容 |
|------|------|
| `path` | 動画ファイルパス |
| `transcript_index` / `transcript_total` | セグメント番号 / 総数 |
| `start_sec` / `end_sec` / `duration_s` | 発話・字幕の時間範囲（秒） |
| `speaker` | 話者ラベル（識別できれば。インタビュアー / 話者A 等） |
| `source_types` | 由来の種別の配列。`external_subtitle` / `internal_subtitle_track` / `gemini_audio` / `gemini_burnt_in_subtitle` / `gemini_screen_text` |
| `transcript_source` | ファイル単位のソース種別。`external_subtitle` / `internal_subtitle_track` / `gemini_multimodal` |
| `transcript_text` | 発話・字幕本文（speaker プレフィックスなし） |

### テキストヘッダー

`video_transcript` の `text` フィールドは以下の形式:

```
[動画文字起こし] {ファイル名} ({start_sec:.2f}-{end_sec:.2f}s)
{speaker_prefix}{text_body}
```

speaker が識別できた場合は `話者ラベル: ` をプレフィックスとして付与。

### 既存 video_full / video_scene との棲み分け

- `video_full` / `video_scene` はマルチモーダル埋め込みで **視覚的内容** の検索に強い
- `video_transcript` はテキスト埋め込みで **発話・字幕の単語・フレーズ** のピンポイント検索に強い
- 検索結果には3種別が同列で並ぶ（チャンク種別フィルタで絞り込み可能）
- 同じ動画から複数チャンクがヒットする場合、呼び出し側で動画ファイルパスベースでユニーク化する

### コスト

- 外部字幕・内部字幕ソース: ベクトル化のテキスト課金のみ（微小）
- Gemini マルチモーダル経由: Flash 系で1時間動画あたり約 $0.10〜0.30 + ベクトル化のテキスト課金
- 月固定費なし。動画追加時の従量課金のみ

### ConstraintEvent（video_transcript 関連）

| kind | 発火条件 |
|---|---|
| skip | 音声・外部字幕・内部字幕すべてなしのため文字起こしスキップ |
| partial_failure | GeminiTranscriber 初期化失敗 / Gemini 呼び出し失敗 |
| partial_failure | セグメントは取得できたがチャンク化結果が空 |
| skip | ソースからセグメント取得結果が空（発話・テキストなし動画） |

## text ヘッダーの3軸文脈

シーンチャンク・動画全体チャンクとも、text フィールドに以下の形式で文脈を埋め込む（sync 層の `_build_context_header()` がさらに前置きヘッダーを足す）:

```
[動画シーン] {ファイル名} | シーン {N}/{M} ({start_s}-{end_s}s, {duration_s}秒)
[動画全体] {ファイル名} | {duration_s}秒, {size_mb}MB
```

ファイル名は人間の知覚単位を表す情報のため text に必ず含める。

## ConstraintEvent（暗黙制約の明示）

video.py が発火する制約イベント:

| kind | 発火条件 |
|---|---|
| skip | ファイル不存在 / メタ取得失敗 / GIF→MP4 変換失敗 / 尺取得失敗 |
| skip | 動画全体が 120 秒超で `video_full` を生成できなかった（シーンチャンクは生成済み） |
| skip | 静止 GIF を渡された場合（画像チャンカーへ任せる） |
| partial_failure | 一部シーンのクリップ生成・読み込み失敗（他シーンは生成済み） |

これらは sync の `SyncReport.constraints` に集まり、最終サマリでユーザーに明示される。

## シーンチャンクだけでカバーできない限界

`video_full` が欠落するケース（100MB超で Files API のプロビジョニング未完了 / 120秒超で `video_full` 不生成）では、以下の検索ユースケースが弱くなる。検索結果を解釈する際は注意する。

| 弱くなるユースケース | 理由 | 対処 |
|---|---|---|
| 動画全体の構成・流れ（起承転結等）の問い | 各シーンは部分意味しか持たず、シーン単独では「結」「全体の意図」を捕捉しにくい | 同一動画から複数シーンを束ねて解釈する（メタの `path` 列で同一動画のシーンをグループ化） |
| 動画全体の印象・雰囲気の問い | 個別シーンの集約と全体印象は別物。シーンの平均で全体印象を再構成するのはノイズが乗りやすい | シーン1（オープニング）とシーン M（ラスト）の text/meta を優先的に確認し、全体印象は人間が統合判断する |
| 動画間の比較（A動画とB動画はどちらが訴求力ある？） | `video_full` 同士のベクトル比較が一番フェアだが、欠落していると同条件比較ができない | 各動画の全シーン平均で代用するか、内容理解は Gemini で動画自体を再分析する |
| シーン数の多い動画の検索結果ノイズ | 同一動画から多数のシーンがヒットして結果リストを占有する | 検索結果側で `path` ごとに重複排除する（呼び出し側の責務） |

カット検出ゼロ（ループ動画・固定カメラ）の動画では、シーンチャンク = 動画全体なので `video_full` 欠落の実害はない。本当に限界が表面化するのは「カット切替が多く、かつ動画全体が 100MB 超または 120 秒超」のケースだけ。ある案件の成果物フォルダでは該当が数本程度。

## 依存

- `scenedetect[opencv]` >= 0.6.0（requirements.txt で管理）
- `ffmpeg` / `ffprobe`（システム前提。macOS は `brew install ffmpeg`）

## 関連ファイル

- 実装: `_system/tools/hybrid_search/core/chunker/video.py`
- Gemini 文字起こしクライアント: `_system/tools/hybrid_search/core/transcriber.py`
- Files API 経路: `_system/tools/hybrid_search/core/embedder.py` の `_embed_via_files_api()`
- ルーティング: `_system/tools/hybrid_search/core/chunker/__init__.py`
