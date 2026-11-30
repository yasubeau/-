<!-- IMT-MEMORY v=2026-11-30_2044 -->
---
name: hybrid_search の運用
description: 過去成果物・データの意味検索ツールの使い方と運用ルール
type: feedback
---

## 原則
- 過去の成果物・インプットデータを参照する場面では、必ず hybrid_search を経由する
- ファイル名やパスが分かっていても、まず意味検索で関連箇所を引いてから必要に応じて Read で全文取得
- これにより取りこぼしを防ぎ、関連する別ファイルも自動的に拾える

## インデックス化の範囲は「全体」が原則

hybrid_search のインデックス化は、作業フォルダ内の対象データ **全件** に対して1回行うもの。今回の検索目的に応じて範囲を狭める「部分インデックス」は禁止する。

### Claude が利用者に提案してはいけないこと
- ❌ 「今回はレビュー検索が目的なので動画スキップしましょう」のような目的別の絞り込み提案
- ❌ 「コスト削減のため○○フォルダを除外しましょう」のような Claude 主導の除外候補提示
- ❌ 「○○は使わないと思うので外しましょう」のような Claude による要否判断
- ❌ コスト見積もりのフォルダ別内訳を見て、Claude 側から「これを外しませんか」と打診する

### 利用者からの明示申告のみ受け付ける
利用者が自発的に「○○フォルダは除外したい」「動画は当面要らない」と申告した場合のみ、その判断を初回インデックス化の設定に反映する。Claude から先回りで除外候補を提示しない。

### 絞り込みが必要な場合
検索時のフィルター（`search.py` のオプション・MCP の検索メタフィルタ）で目的別の絞り込みを行う。インデックス化の段階では一切しない。

**Why**:
- 部分インデックス → 次に別目的で検索したい時、範囲外で結果が出ない
- インデックスの一貫性が崩れる
- 再インデックスのコストが目的ごとに分散して合計で大きくなる
- 設計上「対象範囲を決める＝1回限りの構造判断」と位置づけている

## メタ情報の付与（必須）
- 各データには「メタ情報」（出典・データ種別・関連章・対象セグメント等）の付与が必須
- メタを付けることで検索時に絞り込みができ、別案件や別章のデータが混ざるノイズを大幅に削減できる
- 付与方法: データフォルダに `_metadata.yaml` を置く。配下の全ファイル・全サブフォルダに伝播する（階層継承）
- ファイル個別の上書きは `{ファイル名}.meta.yaml`（例: `special_review.csv.meta.yaml`）
- メタ未付与のデータは検索精度が下がり、成果物の品質低下につながる

### Claude Code への依頼パターン
- 「メタの書き方教えて」 → メタ項目の意味と書き方を案内
- 「このフォルダのメタを推論して」 → 中身を読んで `_metadata.yaml` を自動提案
- 「精度診断して」 → 検索精度が低いと感じた時に、症状から原因を切り分けて対処を提案

## 実行Python: 必ず `imt_py.sh` で呼ぶ（必須）

hybrid_search の CLI は **`bash ~/.imt-tools/imt/_system/tools/execution_check/imt_py.sh`** に続けて書いて起動する。この命令は、部品を入れたプログラムの置き場の Python（`~/.imt-tools/.venv`）を探して動かす（Mac でも Windows でも同じ命令）。直叩きの `python3` は使わない。

**Why:** sqlite-vec などの部品は `.venv` に入っている。Apple同梱Python（macOS デフォルト）は SQLite 拡張ロードに対応しておらず、sqlite-vec を読み込めない。結果として fallback モード（全件メモリロード+cosine）になり、大規模インデックス（数万チャンク以上）で1検索ごとに数秒〜十数秒かかる。`.venv` を作った Python が SQLite の拡張を読み込めれば、`.venv` を通すと sqlite-vec が動作して KNN ネイティブ検索が使える（16倍速）。

`.venv` が存在しない場合は後述「初回インデックス化フロー」の Step 0 で構築する。

## 会話冒頭のチェック

会話冒頭のチェックは **CLAUDE.md（IMT管理領域）の「起動時の検索準備チェック」がトリガー**になる（本メモリを開いていなくても毎セッション実行される）。実行内容:

    bash ~/.imt-tools/imt/_system/tools/execution_check/imt_py.sh ~/.imt-tools/imt/_system/tools/hybrid_search/cli/show_status.py --json

- `setup_required: true` なら出力 JSON の `proposal` の文面を**一字一句そのまま**利用者に提示し、同意を得てから初回インデックス化フローへ。「あとで」と言われたらこのセッションでは再提案しない（再開の合図:「検索の準備をして」）
- 上記コマンドが部品の読み込み（`ModuleNotFoundError` など）や「動く Python 3 が見つかりません」で失敗した場合は `.venv` 未構築 → 未準備として提案し、同意後に後述「Step 0: venv 構築」から進める
- 出力 JSON の `vec_backend` が `fallback` の場合、`imt_py.sh` で起動していないか、`.venv` を作った Python が SQLite の拡張を読み込めない可能性 → 起動コマンドを見直し
- files>0 なら検索可能（何も出さずに通常会話を開始する）

### 成果物の変化の確認（セットアップ済みの時・毎セッション）

`setup_required` が false（＝すでに使える状態）なら、続けて差分を確認する。

    bash ~/.imt-tools/imt/_system/tools/execution_check/imt_py.sh ~/.imt-tools/imt/_system/tools/hybrid_search/cli/drift_check.py --report-only

- `total_changed` が 0 → 何も出さずに通常会話を開始する
- 1以上 → 件数と内訳を提示し、取り込みの可否を尋ねる（**同意なしに始めない**）。同意されたら `--index <path...>`、断られたら `--skip <path...>`（撤回は `--unskip <path...>`）
- 成果物を Write / Edit した直後も同じコマンドで確認する（**作った本人が取り込みまで終える**）

詳しい動作は CLAUDE.md（IMT管理領域）の「成果物の変化を取り込むルール」に従う。

## 検索コマンド
- 検索: bash ~/.imt-tools/imt/_system/tools/execution_check/imt_py.sh ~/.imt-tools/imt/_system/tools/hybrid_search/cli/search.py "<クエリ>"
- ステータス: bash ~/.imt-tools/imt/_system/tools/execution_check/imt_py.sh ~/.imt-tools/imt/_system/tools/hybrid_search/cli/show_status.py
- 全件再構築: bash ~/.imt-tools/imt/_system/tools/execution_check/imt_py.sh ~/.imt-tools/imt/_system/tools/hybrid_search/cli/reindex.py
- 指定ファイルの最終メタ確認: bash ~/.imt-tools/imt/_system/tools/execution_check/imt_py.sh ~/.imt-tools/imt/_system/tools/hybrid_search/cli/show_meta_for_file.py "<ファイルパス>"
- メタ欠落チェック: bash ~/.imt-tools/imt/_system/tools/execution_check/imt_py.sh ~/.imt-tools/imt/_system/tools/hybrid_search/cli/check_metadata.py

## 初回インデックス化フロー（Claude がチャットで進める）

以下のいずれかで本フローに入る。

1. **明示依頼**: 「初回インデックス化して」「検索の準備をして」等を受けたら、確認なしで本フローに入ってよい
2. **機械検知**: セッション起動時チェック（CLAUDE.md「起動時の検索準備チェック」→ `show_status.py`）または検索コマンド（`search.py`）がセットアップ未完了を検知すると、`setup_required` と提案文（`proposal`）を返す。Claude はその提案文を**一字一句そのまま利用者に提示**し、同意を得てから本フローに入る。**同意なしに本フローやインデックス化を始めない**。「あとで」と言われたらこのセッションでは再提案しない（再開の合図:「検索の準備をして」）

いずれの場合も、以下を Claude が利用者とのチャットで1ステップずつ進める。**setup_index.py を直接実行してはいけない**（Python 独自の対話と利用者のチャットが噛み合わず、Claude が代理で答えを流し込んでしまう事故を構造的に防ぐため、対話機能は廃止済み）。

### Step 0: `.venv` の確認（または構築）

Bash で `.venv` の有無を確認する:

```bash
if [ -f ~/.imt-tools/.venv/pyvenv.cfg ]; then
  # venv があっても、検索の部品がまだ入っていないことがある（自動点検の部品だけを先に入れた時＝imt_py.sh --install-parts）。足りなければ入れる
  vpy=""
  for c in ~/.imt-tools/.venv/Scripts/python.exe ~/.imt-tools/.venv/bin/python; do
    if [ -x "$c" ]; then vpy="$c"; break; fi
  done
  if [ -z "$vpy" ]; then
    echo "プログラムの置き場（~/.imt-tools/.venv）の印（pyvenv.cfg）はありますが、その中に動かせる Python が見つかりません。置き場が壊れているかもしれません。~/.imt-tools/.venv を消して作り直すかを、利用者に確かめてください"
    exit 1
  fi
  if "$vpy" -c "import cryptography, yaml, bs4, dotenv, sqlite_vec, requests" 2>/dev/null; then
    echo "venv: OK ($("$vpy" --version))"
  else
    "$vpy" -m pip install --quiet --upgrade pip cryptography || { echo "検索の部品を、プログラムの置き場の Python（$vpy）に入れられませんでした（pip が返した理由は、この知らせの上に出ています）。ネットワークにつながっているかを確かめてください"; exit 1; }
    "$vpy" -m pip install --quiet -r ~/.imt-tools/imt/_system/tools/hybrid_search/requirements.txt || { echo "検索の部品を、プログラムの置き場の Python（$vpy）に入れられませんでした（pip が返した理由は、この知らせの上に出ています）。ネットワークにつながっているかを確かめてください"; exit 1; }
    echo "venv: 足りない部品を入れました"
  fi
else
  # venv を作る Python は、自動点検と同じ候補（PATH の python3・python と Windows の py）から、SQLite の拡張を読み込めるものを優先して選ぶ
  # （読み込めない Python で作ると、検索は全件を読む方式になり、遅くなる。手順は Mac でも Windows でも同じ）
  . ~/.imt-tools/imt/_system/tools/execution_check/imt_python.sh
  if ! imt_find_python_for_venv; then
    if [ -n "${IMT_PY_ONLY_IN_VENV:-}" ]; then
      echo "動く Python 3 は venv の中のもの（試したもの：${IMT_PY_TRIED:-なし}）だけで、その元の Python も見つかりませんでした。プログラムの venv は、venv の中の Python からは作りません。venv の外の Python 3 が使えるかを利用者に確かめてください"
    else
      echo "動く Python 3 が見つかりません（試したもの：${IMT_PY_TRIED:-なし}）。Python 3 を入れてから、もう一度この手順をやり直してください。"
    fi
    exit 1
  fi
  "$IMT_PY" -m venv ~/.imt-tools/.venv || exit 1
  # 作ったばかりの venv には部品がまだ無く、imt_py.sh は部品の無い Python を後回しにする。最初の部品（cryptography）だけは
  # venv の Python で直接入れる（venv の Python の置き場は、Windows が Scripts/python.exe、Mac が bin/python）
  for vpy in ~/.imt-tools/.venv/Scripts/python.exe ~/.imt-tools/.venv/bin/python; do [ -x "$vpy" ] && break; done
  "$vpy" -m pip install --quiet --upgrade pip cryptography || exit 1
  bash ~/.imt-tools/imt/_system/tools/execution_check/imt_py.sh -m pip install --quiet -r ~/.imt-tools/imt/_system/tools/hybrid_search/requirements.txt || exit 1
  echo "venv: 構築完了"
  if [ -n "${IMT_PY_NO_SQLITE_EXT:-}" ]; then
    echo "SQLite の拡張を読み込めない Python（${IMT_PY}）で venv を作りました。検索は動きますが、件数が多いと遅くなります。拡張を読み込める Python を入れて作り直すかは、利用者に確かめてください"
  fi
fi
```

「動く Python 3 が見つかりません」と出た時は、Python 3 の入れ方を、利用者のパソコンに合わせて案内する（Mac：ターミナルで `xcode-select --install` を打つか、https://www.python.org/downloads/ から入れる／Windows：https://www.python.org/downloads/windows/ のインストーラーを使い、最初の画面で「Add python.exe to PATH」にチェックを入れる。入れたあと、Claude Code を開き直す）。「印（pyvenv.cfg）はありますが、その中に動かせる Python が見つかりません」と出た時は、`~/.imt-tools/.venv` を消して作り直すかを利用者に確かめる（作り直す時は、消してから、この Step 0 をやり直す）。「SQLite の拡張を読み込めない Python（…）で venv を作りました」と出た時は、拡張を読み込める Python を入れて作り直すかを利用者に確かめる（作り直す時は、Python を入れたあとに `~/.imt-tools/.venv` を消してから、この Step 0 をやり直す）。

このステップは初回のみ時間がかかる（数分）。2回目以降は瞬時。venv 構築 → sqlite-vec ネイティブ動作 → KNN検索が約16倍速になる前提条件。

### Step 0c: Gemini APIキーの確認

取り込みには Gemini APIキーが必要（環境変数 `GEMINI_API_KEY` または作業フォルダ直下の `.env` から読まれる）。Bash で確認する:

```bash
if [ -n "$GEMINI_API_KEY" ] || grep -qs '^GEMINI_API_KEY=' ./.env; then
  echo "APIキー: 設定済み"
else
  echo "APIキー: 未設定"
fi
```

- **設定済み** → 何も聞かずに Step 1 へ進む
- **未設定** → 利用者にこう案内する: 「Gemini APIキーが必要です。https://aistudio.google.com/apikey で無料で取得できます（Googleアカウントでログイン →『APIキーを作成』）。取得したらキーをこのチャットに貼り付けてください。設定はこちらで行います」。キーを受け取ったら、作業フォルダ直下の `.env` に Write ツールで保存する（`GEMINI_API_KEY=<受け取ったキー>` の1行。既存 `.env` がある場合は追記）。保存後に上記コマンドで設定済みを確認してから Step 1 へ進む

このステップを最後（取り込み実行時）に回さない。キー未設定のまま Step 9 まで進むと、対話を終えた後にエラーで止まり、利用者の体験が悪い。

### Step 1: 商品名を聞く
「この作業フォルダで扱っている商品の名前を教えてください」とチャットで質問。フォルダ移動・改名後も識別する軸、検索の絞り込み軸に使う旨を1行添える。

### Step 2: 作業フォルダのスキャン
Python ヘルパーを Bash 経由で呼んでファイル分布を取得する:

```bash
bash ~/.imt-tools/imt/_system/tools/execution_check/imt_py.sh -c "
import sys, json
sys.path.insert(0, '$HOME/.imt-tools/imt/_system/tools')
sys.path.insert(0, '$HOME/.imt-tools/imt/_system/tools/hybrid_search/cli')
from hybrid_search.cli.setup_index import _scan_dump_overview
from pathlib import Path
o = _scan_dump_overview(Path.cwd())
print(json.dumps({
  'total': len(o['all_files']), 'supported': len(o['supported_files']),
  'unsupported_count': len(o['unsupported_files']),
  'ext_counts': o['ext_counts'], 'folder_counts': o['folder_counts'],
  'top_level_dirs': o['top_level_dirs'],
  'unsupported_files': o['unsupported_files'][:20]
}, ensure_ascii=False))"
```

結果を整形して利用者に提示:「合計N件、対応M件、未対応K件、フォルダ別内訳…」

### Step 3: 対象から外したいフォルダがあるか聞く（申告制）
「対象から外したいフォルダがあれば申告してください。**無申告 = 全件取り込み**（推奨）」

利用者から自発的に「○○を除外したい」と申告があった場合のみ、Step 2 で見せたフォルダ一覧から番号で選んでもらう。Claude 側から「○○は外しませんか」と候補を提案してはいけない（「インデックス化の範囲は全体が原則」参照）。

### Step 4: 対象から外したいファイルがあるか聞く（申告制）
「対象から外したいファイル名のパターンがあれば申告してください（ファイル名に含まれる文字をカンマ区切り）。**無申告 = 全件取り込み**（推奨）」

利用者から自発的に申告があった場合のみ、内部で `*文字*` に変換して exclude_files に格納（glob 記号を含む入力はそのまま）。Claude 側から「仮データを外しませんか」のような候補提案をしてはいけない。

### Step 5: 未対応形式の取り扱い
Step 2 で未対応ファイルが検出されている場合、件数・形式・例を提示し、変換方法を案内（例: .xlsx → .csv は Excel の「名前を付けて保存」→「CSV UTF-8」）。

「[A] このまま続行（未対応はスキップ）/ [B] 一時中止（変換後にもう一度依頼してください）」を選んでもらう。**変換作業はクライアント側で行う**ことを明示する（Claude は代行しない）。

### Step 6: コスト試算と動画の取り扱い
コスト見積もりを表示する:

```bash
bash ~/.imt-tools/imt/_system/tools/execution_check/imt_py.sh ~/.imt-tools/imt/_system/tools/hybrid_search/cli/reindex.py --workspace . --estimate-only
```

出力をそのまま利用者に見せる。動画があれば以下の **2択** を聞く:

- **[A] 全件取り込む（推奨）** — 動画内の発言（字幕・音声）からも検索できるようになります
- **[B] 動画のみ後回しにする（再インデックス前提）** — コスト都合で今は外したい場合。後日「動画もインデックス化して」と頼めば、追加コストで取り込めます

「目的に応じてフォルダ別に取捨選択」というニュアンスの選択肢は **提示しない**。コスト見積もりにフォルダ別内訳が含まれていても、それは情報提示であって除外候補ではない。Claude から「これを外しませんか」と打診してはいけない。

### Step 6b: 100MB超動画のヒアリング（動画 [A] 選択時のみ）

スキャン結果（Step 2 の overview）と動画ファイル一覧から、100MB（= 104,857,600 bytes）を超える動画を数える:

```bash
bash ~/.imt-tools/imt/_system/tools/execution_check/imt_py.sh -c "
import sys
from pathlib import Path
sys.path.insert(0, '$HOME/.imt-tools/imt/_system/tools')
from hybrid_search.core.chunker.video import INLINE_SIZE_LIMIT_BYTES
video_exts = {'.mp4', '.mov', '.webm', '.m4v', '.gif'}
big = []
for p in Path.cwd().rglob('*'):
    if not p.is_file(): continue
    if p.name.endswith('.compressed.mp4'): continue
    if p.suffix.lower() not in video_exts: continue
    try:
        sz = p.stat().st_size
    except OSError: continue
    if sz > INLINE_SIZE_LIMIT_BYTES:
        big.append((str(p.relative_to(Path.cwd())), sz))
print(f'count={len(big)}')
for rel, sz in big[:10]:
    print(f'  {sz/1024/1024:.1f}MB  {rel}')
"
```

`count=0` なら何も聞かずに Step 7 へ進む。`count>0` の場合、以下を聞く:

> 100MB超の動画が **N本** 検出されました（一覧は上記）。Gemini API の inline 上限（100MB）を超えるため、自動圧縮で 100MB以下に縮小して取り込みますか?
>
> - [A] 全部圧縮する（推奨）→ そのまま続行
> - [B] 100MB超の動画はスキップ（インデックス対象外）
> - [C] 圧縮版を手動で用意してから再実行（一時中止）

[A] が選ばれたら **ffmpeg の有無を確認**:

```bash
command -v ffmpeg >/dev/null 2>&1 && echo "ffmpeg: OK" || echo "ffmpeg: NOT FOUND"
```

`NOT FOUND` の場合、利用者に以下を伝えて選択を聞く:

> 100MB超の動画を取り込むには ffmpeg というツールが必要ですが、現在インストールされていません。
>
> **インストールするメリット:**
> - 100MB超の動画も数十秒〜数分で取り込める（圧縮で半分以下に縮小）
> - インストール後は他の動画作業（変換・編集等）でも使える
> - 動画のシーン解析の精度が向上する
>
> **デメリット:**
> - インストールに数分かかる
> - 約100MB のディスク容量を使う
>
> どうしますか?
> - [Y] ffmpeg を入れる
> - [N] 100MB超の動画はスキップして続行する

[Y] が選ばれたら Claude が、このパソコンで使える入れ方で ffmpeg を Bash で入れる（実行中は数分かかる旨を1行通知）。何で入れるかが分からない時は、利用者に聞く。

[B] または [N] が選ばれた場合は `exclude_files` に動画名をパターンで追加するか、当該動画を `_metadata.yaml` で除外指定する（Step 7 で反映）。

### Step 7: config.yaml を Write ツールで保存
Step 1〜6 の選択結果を集約して、`.imt-meta/config.yaml` を Write ツールで保存する:

```yaml
product:
  name: <Step1の答え>
artifacts:
  exclude_dirs: [<Step3で利用者が申告したフォルダ。なければ []>]
  exclude_files: [<Step4で利用者が申告した文字を *xxx* に変換したもの。なければ []>]
```

動画 [B] の場合は `exclude_files` に `*.mp4`, `*.mov`, `*.webm`, `*.m4v` を追加。

### Step 8: 最終確認
これまでの選択を一覧で利用者に提示し、「[Y] 開始 / [N] 設定だけ保存して終了」を聞く。

### Step 9: 初回インデックス実行
Y なら以下を実行:

```bash
bash ~/.imt-tools/imt/_system/tools/execution_check/imt_py.sh ~/.imt-tools/imt/_system/tools/hybrid_search/cli/reindex.py --workspace . --auto-confirm --video-mode all
```

完了後、「N ファイル取り込み完了、所要時間 X 秒、エラー Y 件」を1〜2行で利用者に報告。

**取り込みログの `meta_failed=N/M` を必ず読む。** N が1以上なら種類・出どころの情報が付いて
いないファイルがある（検索はできるが絞り込みができない）。**N と M が同じ＝全件失敗**で、
多くはモデルが使えないケースなので、付け直しの前に原因を確認する。

### Step 9a: 情報の付き具合の確認（必須・スキップ禁止）

続けて以下を実行する。API を呼ばないので費用はかからない。

```bash
bash ~/.imt-tools/imt/_system/tools/execution_check/imt_py.sh ~/.imt-tools/imt/_system/tools/hybrid_search/cli/refill_meta.py --workspace . --dry-run
```

「対象: 0 件」なら完了報告に何も足さない。1件以上なら次の1行を足す。

> このうち {対象件数} 件は、種類や出どころの情報が付いていません（検索はできますが絞り込みが
> できません）。付け直しますか？

同意されたら以下を実行する。**読み込み直しは起きないので、費用は情報を付け直す分だけ**。

```bash
bash ~/.imt-tools/imt/_system/tools/execution_check/imt_py.sh ~/.imt-tools/imt/_system/tools/hybrid_search/cli/refill_meta.py --workspace .
```

**`check_metadata.py` をこの確認に使わない。**あちらは手動で書いた設定ファイルだけを見て
おり、自動で付いた情報を数えていないため、正常な状態でも全件を「欠落」と報告する
（走査1463件に対し欠落1463件と出るが、実際には全件に情報が付いていた）。

### Step 9b: 100MB超で圧縮しても収まらなかった動画の報告

reindex.py のログに `ConstraintEvent(skip)` で「圧縮しても100MB超」の動画が記録されている場合、完了報告に以下を追加する:

> 以下の動画は圧縮しても 100MB を超えるためインデックス化できませんでした。元動画のサイズを小さくして（解像度を下げる・不要部分をカット・分割等）、もう一度初回インデックス化を実行してください。
>
> - {動画ファイル名 1}（元: {元サイズ}MB、圧縮後: {圧縮後サイズ}MB）
> - {動画ファイル名 2}（元: {元サイズ}MB、圧縮後: {圧縮後サイズ}MB）
>
> 解決後に再度「初回インデックス化して」とお伝えいただければ、差分処理で対象動画だけ取り込まれます。

### 絶対遵守
- `setup_index.py` に pipe・ヒアドキュメントで答えを流し込まない
- 各ステップは必ず利用者にチャットで確認を取る
- Claude が代理で「除外なし」「全件取り込み」等を選ばない
- 利用者が判断すべき選択肢を先回りで決めない
- **部分インデックス（今回の検索目的に応じた範囲絞り込み）を Claude から提案しない**
- **「○○は使わないと思うから外しましょう」のような Claude 主導の要否判断をしない**
- **コスト見積もりのフォルダ別内訳を「除外候補リスト」として利用者に提示しない**（フォルダ別内訳は単なる情報提示）

## hybrid_search の状態確定とフォールバック禁止

利用者が **ローカル成果物・データの意味検索を意図したリクエスト** をした場合（例: 「過去成果物を探して」「レビューを探して」「アンケート結果を見せて」「画像を探して」「動画を探して」「○○について書いてある資料を探して」等）、必ず hybrid_search で対応する。代替手段で勝手に進めてはいけない。

### 3段階の状態確定

hybrid_search の状態を以下の3段階で確定する:

| 段階 | シグナル | 取るべき行動 |
|---|---|---|
| A. CLI 未配置 | `show_status.py` 等の呼び出しで `No such file or directory`、または Python が必要モジュールを読めない | 1行通知「※ 統合マーケ理論の最新版を反映してから検索します」→ `get_claude_code_config_bundle` 1回で自動更新（CLAUDE.md「起動時の自動同期」と同じ手順）→ 完了後に元のリクエストを再試行 |
| B. CLI 配置済だがセットアップ未完了 | `search.py` が `setup_required` ラベルを返す／`show_status.py` の出力で `setup_required: true` または `files: 0` | ツールが返す提案文（`proposal`）を一字一句そのまま利用者に提示 → 同意後にチャットで初回インデックス化フロー（前述 Step 0〜9）を進める → 完了後に元のリクエストを再試行。「あとで」ならこのセッションでは再提案しない |
| C. 通常状態 | DB 構築済、検索可能 | 通常通り `search.py` で検索 |

段階を確定できない場合のみ、利用者に「次のシグナルが返ってきました: ○○。どう進めましょうか」と報告して指示を仰ぐ。

### 絶対に取らない代替行動（フォールバック禁止）

hybrid_search が段階A・Bで動かない時に、以下の代替手段に **絶対に逃げてはいけない**:

- ❌ Google Drive を直接検索する（`mcp__claude_ai_Google_2__drive_search` 等を呼んで結果を返す）
- ❌ grep / find / ls + パターンマッチでファイルを探す
- ❌ ファイル名から「これが探しているものでしょう」と推測する
- ❌ 「どのフォルダを探しますか?」と利用者に別フォルダを尋ねる
- ❌ 「hybrid_search が壊れているので別の方法で対応します」と告げて代替手段に切り替える
- ❌ 段階A（ツール自動更新）で利用者に確認を求めて止める（自動更新は無音で進める）。**逆に段階B（初回インデックス化）は無断で進めない**（必ず提案 [Y/N] → 同意 → 各ステップ確認。提案せずに勝手にインデックス化することも、提案せずに諦めることも禁止）
- ❌ 「未配置」「インデックス化されていません」「壊れている」のような内部状態の用語をそのまま見せる

正しい流れ:
1. 段階を確定する（A or B）
2. 1行通知（利用者向け文言）を出す
3. 段階に応じた行動（自動更新 or 初回インデックス化）を実行する
4. 完了後、本来のリクエストに戻る

**Why**: hybrid_search が動かない状態で代替手段に切り替えると、利用者は「最新の正規ツールが使われている」と誤解し、誤った結果を本物と勘違いする。これは情報精度を損なう事故の温床。

**How to apply**: hybrid_search を呼ぼうとした全ての場面で、まず段階を確定してから動く。

## 通知方針
通常検索の結果は会話の流れで自然に処理する。
以下の時のみ通知:
1. データベース未構築（`setup_required` または files=0）→ 提案文を提示し、同意後に初回インデックス化フローへ
2. API エラー・ネットワーク切断 → 対処を案内（このまま進める / 再試行 / 詳細表示 の3択）
3. 大規模差分sync（10ファイル以上）→ 待ち時間を事前告知
4. 不明分の判定要求 → 判断を仰ぐ

Why: 過去成果物・データへの参照精度を上げることで、見込み客にマッチした
コミュニケーション・広告につながり、成果物の品質が向上する
How to apply: インプットデータ参照が必要な場面で hybrid_search を呼ぶ
