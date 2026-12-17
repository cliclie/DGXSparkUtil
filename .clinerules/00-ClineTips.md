# Cline Tips

Clineで作業を行うときの所作

> **★最重要**: `run_commands` が `✖ Invalid input` を返したら、**書き方では直らない**。
> 2026-12-17 の実測で、教訓にかつて記載した **argv 形式 `{"command":..,"args":[..]}` は現行ビルドの
> ツールスキーマにキーが存在せず原理的に不可**（`commands: string[]` のみ受理 / `minItems: 1` /
> `additionalProperties: false`）と確定した。`commands` 配列の内容を変えて数回試し、
> だめなら**即チャットを作り直す**（他ツールは生きているので状態は失わない）。
> 詳細は下記の「★★」節。

## コマンドは30秒でエラーになる

-- 長いコマンドを実行するとき、sleepで遅延させるがsleepの時間は30秒未満にすること。

-- **タイムアウトすると実行中コマンドのプロセスツリーが強制終了される**。`nohup ... &` だけでは
   防げず、同じコマンド文字列内で待機（`sleep 28; curl ...` など）して30秒を超えると、
   デタッチしたつもりだった起動中の長時間プロセスまで巻き込んで殺される
   （ログが途中行で途切れ、失敗メッセージすら残らないので原因が分かりにくい）。
   起動に数分かかるもの（Strata のモデルロード等）は
   `setsid nohup <cmd> > /tmp/x.log 2>&1 < /dev/null &` でセッションを分離して**起動コマンドは即返し**、
   完了待ちの sleep は入れず、状態だけ別コマンドで20秒未満ごとに poll する。

-- 30秒以内に確実に返すには `timeout 25 <cmd>` で明示的に切る手もある（stop.sh 等の短時間確認に有効）。

## 6回同じコマンドを実行するとエラーになる

-- 同じコマンドを6回実行する前にpwd等の影響がないコマンドを空実行するか、clineが成功と判定するコマンドを実行すること。

## run_commands は「書き方」で回避できる

-- 引数のゲート（zod）が厳格で、`commands` は**文字列の配列**しか通らない。要素をオブジェクトにすると
   キー名を問わず `{"error":"✖ Invalid input"}` で呼び出し全体が死ぬ
   （例 `{"commands":[{"cmd":"git status"}]}`、`{"commands":[{"exec":"ls"}]}`）。
   上流に `cmd` 1 キーだけ通す PR cline/cline#13438 があるが、未マージ・人間レビュー 0・
   main 側が先に同じ `schemas.ts` を変更済み（#15089）で rebase 必要。当てにしないこと。
-- 送り方のルール:
   - NG: `{"commands":[{"cmd":"..."}]}` / `{"commands":[{"command":"..."}]}` / 文字列とオブジェクトの混在
   - **NG: `{"command":"node","args":["-v"]}`** — 旧記載の「トップレベル argv 形式」は、現行ビルドの
     スキーマに `command` / `args` キーが存在しないため必ず弾かれる（2026-12-17 実測で 3 形とも全滅）
   - OK: `{"commands":["git status","git --no-pager log"]}`（1 個でも必ず配列にする）
-- キー名を発明しない。`commands` / `files` / `queries` / `requests` など定義名どおりを使う
   （欠くと `✖ Invalid input: expected array, received undefined → at requests` のように
   zod がフィールドパス付きで弾く。なお `run_commands` で argv 形式を送った場合は理由付きにならず
   素の `✖ Invalid input` だけが出る）。
-- 同じコマンドが成功したり失敗したり混在する場合は、書き方の問題ではなく次項のセッション破損が原因。
   **書き方では直らない**（2026-12-17 実測では `true` すら通らなかった）。次項の対処 2＝セッション再開へ進む。

## ★★ run_commands が `✖ Invalid input` になったら（2026-12-17 実測で全面改訂）

**旧記載の「argv 形式へ切り替えて復旧」は無効になった。** 2026-11-07 にセッション再開なしで
復旧したという記載は現行ビルドで再現せず、2026-12-17 の実測で原因が確定した（下記「現行の受理形式」）。

### 症状（変更なし）
- `commands` 配列形式の呼び出しが、`echo ok` のような自明コマンドを含め **全滅**して `✖ Invalid input` を返す
- 同一セッション内で通るときと失敗するときがある**間欠**パターンもある
- `editor` / `read_files` / `search_codebase` / `fetch_web_content` / `ask_question` は終始正常に動く
  （＝ツール基盤の破損ではなく、`run_commands` の引数ゲートだけが壊れる）

### 現行の受理形式はこれ 1 種類だけ
```
{"commands": ["<文字列>", "<文字列>"]}
```
- `commands` は**文字列の配列**のみ（`minItems: 1`）
- `additionalProperties: false` なので **`command` / `args` / `cmd` / `exec` はスキーマに存在しない**
  ＝余計なキーを添付すると additionalProperties 拒否、`commands` が消えると required 違反で、
  いずれも理由付きではなく素の `✖ Invalid input` になる
- 旧記載の「入力全体を `{"command":"node","args":["-v"]}` の形にする」は**送らないこと**（時間の無駄）

### 実測（2026-12-17・10 パターン全滅／同一セッション内で他ツールは全て成功）
- `commands` 配列: `echo probe` / `echo retry-probe` / `echo probe2` / `pwd`+`ls` / `true` /
  `bash /tmp/probe.sh`（本体は `editor` で作成）/ `bash`+`/tmp/probe.sh`
- argv 形式: `echo`+`["probe"]` / `timeout`+`["24","bash","/tmp/probe.sh"]` / `bash`+`["/tmp/probe.sh"]`
- 結論: **`true` すら弾かれる**。内容依存ではなくセッション側の破損。旧記載の手順 1〜3 は全滅

### 対処（この順で・時間を使わない）
1. `commands` 配列のまま**別の自明コマンド**で **1〜2 回だけ**試す（例 `{"commands":["pwd"]}`）。
   間欠破損ならここで戻る。**同一コマンドの連発は「6 回でエラー」の対象になるので 2 回まで**。
2. 戻らなければ**即新しいチャットでセッションを作り直す**（唯一の確実な復旧）。
3. 壊れている間は、読み取り・ドキュメント編集・Web 照会（`read_files` / `editor` /
   `fetch_web_content`）に進めてしまう。作業を止めない。
4. 状態変更（コミット・ビルド・デプロイ・モデル起動）の途中だった場合は、推測で「完了した」と
   報告しない。実行できた範囲と残りを切り分けて提示し、代行を依頼するのは 2 を試した**後**。

### 書き方の補足（2026-12-17 実測で改訂）
- `commands` は**文字列の配列**のみ。要素をオブジェクトにするとキー名問わず呼び出し全体が死ぬ
- 同一コマンドの連発も避けると無難（`--` を含む長い単一文字列が最も弾かれやすい）
- 裏起動は `commands` の文字列そのままに書く:
  `{"commands":["setsid nohup <cmd> > /tmp/x.log 2>&1 < /dev/null & echo PID=$!"]}`（30 秒ルールは維持）
  ※ 旧記載の `{"command":"bash","args":["-lc","..."]}` は**不可**（`command` / `args` がスキーマに無い）

### 状態変更（コミット・ビルド・デプロイ）の途中で壊れたら
- 対処 1（別自明コマンドで 1〜2 回）まで。**戻らなければ即セッション再開**が最短で、
  書き方の試行に時間を払わない。利用者に代行を頼むのはセッション再開もできない時の最終手段
- いずれにせよ推測で「完了した」と報告しない。実行できた範囲と残りを切り分けて提示する

### 予防（2026-12-17 見直し）
- `Start-Process` 等で起こした dev サーバー / preview / puppeteer(Chrome) を残したまま長時間作業しない。
  検証したら必ず kill してプロセスを積まないこと
- 上流バグ cline/cline#10506 は依然 not_planned でクローズ済み＝修正パッチは期待できない。
  **書き方の回避策は残っていない**（argv 形式は現行スキーマで不可と確認）。壊れたら即セッション再開を
  標準手順にする

## ★ 同一コール内の複数コマンドは「並列実行」される（2026-12-17 実測）

`run_commands` の `commands` 配列の要素は**同時立つ並列プロセス**である（逐次ではない）。
よって **計測・起動・状態変更を 1 コールに 2 つ以上入れてはいけない**。

- 実測（basalt A/B）: `srvbench.sh 7 8096 …` を 1 コールに 2 本入れたところ、bench 2 系統が同時に走り
  `delta=15/16`（`!! 想定外＝他所からのリクエストが混入`）と **decode 1,122 → 489〜852 T/s の偽低下**（約 −40%）が出た。
  単独実行に戻すと同一条件で 1,084 / 1,094 に復し、混入は消えた
- **読み取り専用**（`ls` / `grep` / `wc` / `cat` / `git status`）は並列で問題ない。むしろ優先して並列にする
- **相互依存があるコマンド**（`stop` → `ln -sfn` → `start`、ビルド → 検証）は必ず**別々のコール**に分け、
  前の結果を確認してから次を出す。1 文字列内で `&&` / `;` でつなげば 1 プロセスで逐次実行される
- 同じ理由で、**1 コール内で起動と poll を併せて出すのも不可**（起動が確立する前に poll される）。poll は別のコールで

## ★ `pkill -f` を含むスクリプトと同一コマンドにプロセス名を入れると自己キックする（2026-12-17 実測）

- 実測: `PORT=8096 ./stop.sh; ln -sfn basalt-v0.7.2-linux-x64 …; basalt --version` を 1 文字列にまとめると、
  `stop.sh` 内の `pkill -f "$BASALT_HOME/bin/basalt"` が**自分の `bash -c` cmdline**（末尾の `basalt --version`）にマッチして
  呼び出し全体が `Command terminated by signal SIGTERM` で死んだ。**`ln -sfn` は走らず symlink は旧版のまま**で、
  その後「新版で起動した」つもりで測定を続ける事故につながった（health の版確認で発覚）
- 対処: **停止系は単独コマンド**。切替え・版確認・後続処理は別のコールに分ける
  （`~/llm/basalt-kit/stop.sh`・`exllama3/tabbyapi/stop.sh` など `pkill -f` を掃除に使うスクリプトすべてに共通）
- 停止後は**状態を実測で確認してから次に進む**（`readlink -f current`／`nvidia-smi` の used／`/health` の版・loaded）

## ★ `editor` の `old_text` を狭く取ると旧実装が残骸として残り、Python では「二重定義」が両方走る（2026-12-17 実測）

- 事象: docstring だけ差し替える編集で `new_text` に import 以降も含めた結果、**同じファイルに旧 `def main()` と `if __name__ == "__main__": main()` が残った**。
  Python はモジュールを上から実行するため **新版 → 旧版へ再定義 → 旧版でもう 1 周**し、**単一プロセスが想定倍数のリクエストを送った**（longpp.py で 6 本）
- **誤診の罠**: この余計な 3 本は「旧版の print 形式（新しい引数を無視）」で出るため、**外部プロセスの混入にそっくりに見える**。
  実際に本件では「ユーザー側の実運用」「Cline の実行基盤によるコマンド二重実行」と**二度誤診**し、VS Code セッションを再起動しても消えなかった
  （決着の鍵は `ss -tnp state established '( dport = :PORT )'` で **client PID が 1 個しかない**ことを確認したこと → `grep -c 'def main'` へつながった）
- **手順**: 実行系スクリプトを `editor` で編集したら、コミット前に必ず
  1. `grep -c 'def 関数名'` と `grep -n '__main__'` で重複を確認
  2. **副作用の総数**（サーバー側 `/metrics` のリクエスト増分、生成ファイル数など）が意図どおりか実測
  3. `python3 -m py_compile` は**重複定義を検出できない**（通るので過信しない）
- 「外部のせい」にする前に、**自分の編集でファイルが二重定義になっていないか**を先に疑う

# LLM Thinking & Output Constraints
- **Do not output loose markdown formatting inside `<thinking>` tags.** Never use triple backticks (```) or unclosed symbols inside the thinking block, as it may break the parser or cause a token timeout.
- **Ensure to close the `</thinking>` tag promptly.** Keep the inner thought process concise and actionable. Do not wander or repeat the same logical loops infinitely.
- **Do not write full code snippets inside `<thinking>`.** Only outline the logic. Actual code modifications must be deferred to the text outside or inside specific tool calls.
- **Avoid over-thinking on simple tasks.** If the next step is obvious, immediately close the `</thinking>` block and execute the appropriate tool or respond to the user.
- **Strictly enforce structured outputs.** If you need to reason in Japanese, do so cleanly, but ensure that all XML-like tags (e.g., `<thinking>`, `</thinking>`) remain perfectly intact in raw English syntax without any modifications or trailing text.
