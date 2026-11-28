# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：`glossary_search_glossary`（第5回までのエージェントは `search_materials` の 1 個）
- STEP 2 の [tool call]：`glossary_search_glossary({'query': '3レベル'})`
- STEP 3 の [tool call]：
  - `fetch_fetch({'url': 'https://modelcontextprotocol.io/'})`
  - `glossary_search_glossary({'query': 'MCP'})`
- STEP 4 の [tool call]：
  - `aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'})`
  - `aws_aws___search_documentation({'search_phrase': 'Using versioning in S3 buckets', 'topics': ['general']})`
- 気づき・疑問：
  - 3 つのサーバーを足すと、ツールは 1 個から 7 個に増えた（glossary 1、fetch 1、aws 5）。どのサーバーも、エージェントのコードは変えず、設定ファイルに数行足しただけだった
  - `fetch_fetch` の説明文には、「もともとインターネットに接続できず断るよう言われていたが、このツールで接続できるようになった」という、モデルのふるまいを変えさせる一文があった。ツールの説明文は、そのままモデルへの指示になる。他人が作ったサーバーを足すときは、ツールの中身だけでなく、説明文も読む必要がある
  - STEP 3 では、URL の要約を頼んだだけなのに、モデルは用語集も検索して、回答の最後に「関連する回：第3回、第6回」を付けた。ツールが増えると、頼んでいないツールも呼ばれることがある
  - fetch は、ページを取得する前に `robots.txt` を確認していた（ログの `GET .../robots.txt`）。README にある既定の動作のとおりだった
  - STEP 4 では、1 回目の日本語の検索で S3 のスキルの紹介が返ってきた。モデルは英語の検索語に変えて、もう一度検索した。AWS のツールの説明文に「結果の本文から直接答える」と書いてあり、2 回目の結果からそのまま答えていた
  - ツール名は「サーバー名_ツール名」になる。AWS のツールは、サーバー側の名前が `aws___search_documentation` なので、`aws_aws___search_documentation` と `aws` が 2 回続く
  - 疑問：ツールが 7 個になると、入力トークンは STEP 2 の 715 から 1 万を超えた（STEP 3 は 10,298、STEP 4 は 11,153）。取得したページ本文の分もあるが、ツールの説明文だけでも長い（AWS の説明文には許可されるURLの一覧まである）。使わないツールの説明文にも、毎回トークンがかかる

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：発展（Claude Code）
- やったこと：
  - ふだん使っている Claude Code について、MCP サーバーの設定方法を公式ドキュメントで調べ、演習の `app/mcp_servers.json` と比べた
  - 調べた日：2026-11-25
  - 参照した公式ドキュメント
    - Connect Claude Code to tools via MCP：https://code.claude.com/docs/en/mcp
    - MCP クイックスタート：https://code.claude.com/docs/en/mcp-quickstart
  - あわせて、自分の Claude Code に実際に登録しているサーバーの書き方も確認した（値は見ず、サーバー名とキーだけ）
- 結果：

  | 調べること | Claude Code | 演習の `app/mcp_servers.json` |
  |---|---|---|
  | 設定を書く場所 | プロジェクト直下の `.mcp.json`、または `~/.claude.json`。`claude mcp add` などのコマンドでも登録できる | `app/mcp_servers.json` |
  | コマンドで起動する書き方 | `command`・`args`（必要なら `env`）。`type` は省略でき、省略すると stdio として扱われる。`"type": "stdio"` と明示してもよい。CLI は `claude mcp add <名前> -- <コマンド> <引数>` | `command`・`args` |
  | URL で接続する書き方 | `"type": "http"` と `"url"` の両方を書く。CLI は `claude mcp add --transport http <名前> <URL>`。SSE は非推奨。認証のヘッダーは `headers` に書く | `"url"` だけ |
  | 有効になる範囲 | 3 つのスコープがある。local（`~/.claude.json` のプロジェクトごとの欄。自分だけ・そのプロジェクトだけ）、project（`.mcp.json`。リポジトリに入れてチームで共有）、user（`~/.claude.json` の最上位。自分のすべてのプロジェクト） | このリポジトリのエージェントだけ |

  - いちばん大きな違いは、URL で接続するサーバーの書き方。Claude Code は `type` のない設定を stdio として読むので、演習の `"aws": {"url": "..."}` をそのまま書くと設定エラーになり、`has a "url" but no "type"` と警告してそのサーバーを読み飛ばす。`"type": "http"` を足す必要がある
  - 同じ名前のサーバーが複数のスコープにあるときは、local → project → user の順に優先し、設定を混ぜずに 1 つだけを使う
  - `.mcp.json`（project スコープ）のサーバーは、対話して使うときに、使う前に承認を求められる
  - 設定の中で `${VAR}` や `${VAR:-既定値}` と書くと、環境変数を展開できる。対象は `command`・`args`・`env`・`url`・`headers`
  - 自分の Claude Code に登録していたのは、user スコープの `context7` の 1 つだけだった。`"type": "stdio"` を明示し、`npx` で起動して、`env` で値を渡す形だった。URL で接続するサーバーは使っていなかった
- 気づき・疑問：
  - `mcpServers` の下に、サーバー名ごとに `command` と `args` を書く形は、演習と Claude Code で同じだった。演習の設定ファイルは、Claude Code などと同じ形式に合わせて作られていると分かった。ただし URL の書き方のように、細かいところはソフトウェアごとに違う。同じ形式だと思ってそのまま貼ると動かないことがある
  - Claude Code には、演習にはない「有効になる範囲」と「承認」の仕組みがあった。`.mcp.json` はリポジトリに入るので、他人のリポジトリを開いただけで、知らないサーバーが起動するおそれがある。それを防ぐのが承認だと思う。演習の補足「足す前に、信頼できるサーバーかを確認する」を、ソフトウェアの側でも仕組みにしている
  - API キーは `env` や `${VAR}` で渡し、設定ファイルに直接書かない作りになっている。チームで `.mcp.json` を共有しても、キーは共有されない
  - 疑問：公式ドキュメントでは、プラグインのツール名（`mcp__plugin_<プラグイン名>_<サーバー名>__<ツール名>`）は明記されていたが、ふつうのサーバーのツール名の付け方は、見つけられなかった。演習の `glossary_search_glossary` のような名前の付け方は、ソフトウェアごとに違うのか
