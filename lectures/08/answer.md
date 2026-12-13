# 第8回 解答

## 演習

<!-- 終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1〜3 の判定（合格／不合格）：

  | STEP | run | 指示の指紋 | テスト | 合格率 | 出典付与率 | 判定 |
  |---|---|---|---|---|---|---|
  | 1 | そのまま | `b922c00126d0` | 37 件すべて成功 | 1.00 | 1.00 | 合格 |
  | 2 | 出典の指示なし | `f5b3ae3f5037` | 37 件すべて成功 | 0.00 | 0.00 | 不合格（終了コード 1） |
  | 3 | 元に戻した | `b922c00126d0` | 37 件すべて成功 | 1.00 | 1.00 | 合格（終了コード 0） |

- STEP 2 で不合格になった原因（run の比較とトレースから分かったこと）：
  - 原因は、指示から「根拠ごとに『第N回・PDF p.N』を付ける」の行を消したこと。
  - run の比較：答えを決める条件のうち、違ったのは `instructions_sha` だけだった。モデル・検索の索引・ツール・評価セットは同じだった。
  - トレース（第3回のループの質問）：`search_materials` の結果には `"lecture": 3` と `"page": 12` が入っていた。しかし、最後の回答には出典がなかった。ページ番号はモデルに届いていて、回答を書くところで落ちていた。
  - 3 件とも「検索」と「検索エラーなし」は ✓ で、「出典」と「根拠の回」が ✗ だった。「根拠の回」は出典から回を読み取るので、出典がないと一緒に落ちる。
- 気づき・疑問：
  - 指示を 1 行消しても、テストは 37 件すべて通った。テストだけでは、回答の品質が落ちたことに気づけない。
  - 最初は `sed` の条件が広すぎて、別の指示文の行まで消えた。`git diff` で気づいて戻し、1 行だけ消してやり直した。変更を 1 か所に絞らないと、原因を 1 つに決められない。
  - 出典の書き方には「p.18-20」や「p.51, 52」もあった。今のルールは出典の形と回だけを見るので、書かれたページを本当に検索で取得したかまでは分からない。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：発展
- やったこと：
  1. `lec08` に `.github/workflows/gate.yml`（配布の雛形と同じ内容）を置き、Actions の secret に `GEMINI_API_KEY` を登録した。
  2. `lec08-gate-test` ブランチで出典の指示を 1 行消し、`lec08` への [確認用の PR](https://github.com/YoshikiKanayama/lecture-ai-engineering-2026/pull/8) を出した。
  3. 同じブランチで `git revert` して push し、結果が変わることを確かめた。
- 結果：

  | | 指示の指紋 | 段階0 | 段階1 | PR の表示 |
  |---|---|---|---|---|
  | [1 行消したとき](https://github.com/YoshikiKanayama/lecture-ai-engineering-2026/actions/runs/49071214772) | `f5b3ae3f5037` | 合格（37 件成功、変わったもの：指示） | 不合格（合格率 0.00、3 件とも「出典」と「根拠の回」が ✗） | ✗ |
  | [元に戻したとき](https://github.com/YoshikiKanayama/lecture-ai-engineering-2026/actions/runs/49072362658) | `b922c00126d0` | 合格（37 件成功、変わったもの：なし） | 合格（合格率 1.00） | ✓ |

  - 指示の指紋も判定も、Codespaces で動かした STEP 2・3 と同じになった。
  - API キーは、実行の記録では `***` と表示され、中身は出ていなかった。
- 気づき・疑問：
  - ✗ が出ても、PR の画面には「Merging can be performed automatically」と出ていた。ブランチ保護を設定していないので、今のゲートは知らせるだけで、マージは止めない。
  - 変更する側がゲートを書き換えられないようにするには、次の設定が要ると考えた（調べただけで、設定はしていない）。
    - [ブランチ保護](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)で、このチェックの成功をマージの条件にする。管理者は既定で対象外なので、「Do not allow bypassing the above settings」も有効にする。
    - それだけでは、PR の中で `gate.yml` や評価セットを緩めて ✓ にできる。[CODEOWNERS](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners) で `.github/`・`app/gate.py`・`data/eval/` の持ち主を決め、持ち主の承認を必須にする。CODEOWNERS 自体も `.github/` に置いて守る。
  - 段階0は「指示が変わった」と知らせるが、良くなったか悪くなったかは段階1で回答を作るまで分からない。段階0で何も変わっていなければ段階1を省く、という使い方もできそう。
