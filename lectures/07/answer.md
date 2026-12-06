# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：`Plan: 36 to add, 0 to change, 0 to destroy.`
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
  # aws_lambda_function.chat will be created
  + resource "aws_lambda_function" "chat" {
      + architectures                  = (known after apply)
      + arn                            = (known after apply)
      + code_sha256                    = (known after apply)
      + filename                       = "./.build/chat_lambda.zip"
      + function_name                  = "simplechat-chat"
      + handler                        = "index.lambda_handler"
      + id                             = (known after apply)
      + invoke_arn                     = (known after apply)
      + last_modified                  = (known after apply)
      + memory_size                    = 128
      + package_type                   = "Zip"
      + publish                        = false
      + qualified_arn                  = (known after apply)
      + qualified_invoke_arn           = (known after apply)
      + region                         = "us-east-1"
      + reserved_concurrent_executions = -1
      + response_streaming_invoke_arn  = (known after apply)
      + role                           = (known after apply)
      + runtime                        = "python3.14"
      + signing_job_arn                = (known after apply)
      + signing_profile_version_arn    = (known after apply)
      + skip_destroy                   = false
      + source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
      + source_code_size               = (known after apply)
      + tags_all                       = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + timeout                        = 30
      + version                        = (known after apply)

      + environment {
          + variables = {
              + "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`E2UDB3Z1JZ54G1`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-05T12:04:35.705000+00:00 2026/12/05/[$LATEST]da773f717f5c4eef8df5ca66096c4375 Using model: us.amazon.nova-lite-v1:0
2026-12-05T12:04:38.611000+00:00 2026/12/05/[$LATEST]da773f717f5c4eef8df5ca66096c4375 Bedrock response: {"output": {"message": {"content": [{"text": "Terraform とは、インフラストラクチャをコードとして管理・展開するためのツールです。…（回答の本文は省略）…"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 3, "outputTokens": 442, "totalTokens": 445, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T12:04:38.626000+00:00 2026/12/05/[$LATEST]da773f717f5c4eef8df5ca66096c4375 REPORT RequestId: cffb1d3d-ec1b-4fc0-912a-5b1ce6337434 Duration: 4740.43 ms     Billed Duration: 5105 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 363.89 ms
```

- 気づき・疑問：
  - plan は 36 個すべてが add で、change・destroy は 0 だった。初回なので既存のものを壊さないことを、apply の前に数字で確かめられた。Lambda のブロックでは、モデル ID が環境変数 `MODEL_ID` で渡されることと、メモリ 128 MB・タイムアウト 30 秒が読み取れた
  - 最初の plan は `AWS account ID not allowed` で止まった。`allowed_account_ids` が、ログイン中のアカウントと合っていなかった。違うアカウントに誤って作らないための確認が、apply の前に働いた
  - ログに `Switching to the shared Bedrock role` は出ておらず、自分のアカウントの Bedrock で回答していた
  - ログインできるまでに時間がかかった。招待メールの仮パスワードから新しいパスワードに変える流れでつまずき、最後は `aws cognito-idp admin-set-user-password` でパスワードを設定した。サインアップを閉じているので、利用者がつまずいたときは管理者が対応することになる
  - 疑問：入力トークンが 3 しかなかった。この Lambda はシステムプロンプトを付けず、質問だけを送っているからだと思う。指示を足すと、その分が毎回の入力に加わる

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：発展2（2-1 まで）
- やったこと：演習の STEP 5 まで終え、ログ・Terraform の定義・`terraform state list`・Bedrock の単価から、動作・公開範囲・構成・月額試算を記録した
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - **動作**：2026-12-05 21:04（日本時間）に「Terraform とは？」と質問した
    - モデル：`us.amazon.nova-lite-v1:0`（共有ロールへの切り替えはなし）
    - トークン数：入力 3、出力 442（合計 445）
    - 実行時間：Duration 4,740 ms、Billed Duration 5,105 ms（コールドスタートで Init Duration 364 ms を含む）。メモリは 128 MB のうち 90 MB を使った
    - ログの時刻では、`Using model:` から `Bedrock response:` まで約 2.9 秒かかっており、実行時間の大半は Bedrock の応答待ちだった
  - **公開範囲**
    - 画面の URL（CloudFront）：誰でも開ける。ただし S3 のバケットはパブリックアクセスをすべてブロックしていて、CloudFront（Origin Access Control）経由でしか読めない。HTTP は HTTPS にリダイレクトされる
    - API（API Gateway の `POST /chat`）：Cognito のオーソライザーが付いていて、ログインして得たトークンがないと呼べない。ログインせずに curl で呼ぶと `HTTP/2 401` が返った
    - サインアップ：`allow_admin_create_user_only = true` なので、利用者が自分で登録することはできない。`allowed_emails` に書いたアドレスのユーザーだけが、Terraform で作られる
    - ログインしないとできないこと：チャットで質問すること（＝ Lambda と Bedrock を動かすこと）。ログインしていない人は、画面のファイルを読めるだけで、推論の料金を発生させられない
  - **構成**（`terraform state list` のリソースとの対応）

    | 役割 | リソース |
    |---|---|
    | 画面の配信（CDN） | `aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website` |
    | 画面ファイルの保存 | `aws_s3_bucket.website`、`aws_s3_bucket_policy.website`、`aws_s3_bucket_public_access_block.website`、`aws_s3_bucket_cors_configuration.website`、`aws_s3_object.index_html`・`config_js`・`frontend[...]` |
    | 利用者の認証 | `aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]` |
    | API の入口 | `aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_resource.chat`、`aws_api_gateway_method.chat_post`、`aws_api_gateway_integration.chat_post`、`aws_api_gateway_authorizer.cognito`、`aws_api_gateway_deployment.chatbot`、`aws_api_gateway_stage.prod`、CORS 用の `aws_api_gateway_method.options[...]` など |
    | アプリの処理 | `aws_lambda_function.chat`、`aws_lambda_permission.api_gateway`、`aws_iam_role.chat_lambda`、`aws_iam_role_policy_attachment.chat_lambda_basic` |
    | 回答の生成 | Bedrock 自体は Terraform で作らない。呼び出す権限が `aws_iam_role_policy.chat_lambda_bedrock`、モデル ID が Lambda の環境変数 `MODEL_ID` |
    | ログ | `aws_cloudwatch_log_group.chat_lambda` |

  - **月額試算**
    - 単価（Amazon Nova Lite、US East (N. Virginia)、オンデマンド。AWS Price List API で確認）：入力 $0.00006 / 1K トークン、出力 $0.00024 / 1K トークン
    - 前提：利用者 100 人 × 1 日 10 回 × 20 日 = 月 20,000 回
    - ① 今回のログのとおり（入力 3・出力 442）：20,000 ×（3 × 0.00006 ＋ 442 × 0.00024）/ 1,000 ≒ **$2.13 / 月**
    - ② 会話を続けて、それまでの会話が入力に入る場合（平均入力 1,000・出力 442 と仮定）：20,000 ×（1,000 × 0.00006 ＋ 442 × 0.00024）/ 1,000 ≒ **$3.32 / 月**
    - 出力の単価が入力の 4 倍で、今回は出力が多いので、推論の料金はほぼ出力で決まる。会話が長くなると、入力の分が増えていく
    - Lambda・API Gateway・CloudFront・S3・CloudWatch Logs の料金は、この試算に含めていない（無料利用枠を引く前の金額は別に確かめる）
- AI ツールを使った箇所と、自分で確かめた範囲：
  - AI（Claude Code）：手順の整理、エラーの原因の説明（tfvars にコマンドを貼ってしまった件、`allowed_account_ids` の不一致、ログインできない件）、構成の表と月額試算の下書き
  - 自分で確かめた範囲：plan・apply・curl・ログの出力、ブラウザでログインして回答が返ること、構成の表を `terraform state list` と見比べたこと
- 気づき・疑問：
  - 36 個のリソースを、1 つのコマンドで作って、1 つのコマンドで消せる。手で作ると、消し忘れたリソースに料金がかかり続けそうだと思った
  - 公開範囲を決めているのは、Cognito のサインアップ禁止と、API Gateway のオーソライザーの 2 か所だった。画面は誰でも開けても、推論は許可した人しか動かせない
  - 疑問：月 20,000 回でも推論は数ドルだった。使いすぎへの備え（Budgets のアラートや、API Gateway の流量制限）は、どのくらいの規模から入れるべきか

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：`terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` から `us.amazon.nova-micro-v1:0` に変えた。より安く速いモデルにすると、回答の質がどのくらい変わるかを確かめたかった
- plan の差分（最後の行と、変わるリソース）：
  - 変えるときの plan は、apply 前に `Plan: 0 to add, 1 to change, 0 to destroy.` で、`aws_lambda_function.chat` の環境変数 `MODEL_ID` が lite → micro に変わるだけなのを確かめた（`day7.tfplan` は戻すときの plan で上書きしたので、下には戻すときの plan を貼る）
  - IAM のポリシーや Lambda のコードは変わらず、関数を作り直す（replace）こともなかった
- 変更の前後の結果（同じ質問での違い）：同じ「Terraform とは？」を送った

  | | Nova Lite（前） | Nova Micro（後） |
  |---|---|---|
  | 回答の内容 | IaC のツールとして、特徴を 7 つ挙げて説明した | 同じく IaC のツールとして説明したが、「ハルトファイル」「ハシコアファイル（.tfファイル）」「ハードコードによる構成定義」など、存在しない言葉や不正確な言い方が混じった |
  | トークン（入力 / 出力） | 3 / 442 | 2 / 512 |
  | Bedrock の応答待ち（ログの時刻の差） | 約 2.9 秒 | 約 2.4 秒 |
  | Lambda の Duration | 4,740 ms（コールドスタート。Init 364 ms は別） | 2,407 ms |
  | 1 回あたりの推論の料金 | 約 $0.000106 | 約 $0.000072 |
  | 月 20,000 回の推論の料金 | 約 $2.13 | 約 $1.44 |

  - Nova Micro の単価：入力 $0.000035 / 1K トークン、出力 $0.00014 / 1K トークン（AWS Price List API で確認）
  - 出力は 70 トークン増えたが、単価が安いので、料金は約 3 分の 2 になった
  - 回答はもっともらしく見えるが、用語がでたらめな箇所があった。料金と速さだけを見て切り替えると、質が下がったことに気づけない。1 問だけの比較なので、切り替えるなら決まった質問のセットで評価してから判断したい（第4回の評価の考え方）
- 戻し方と、戻した結果：
  - `terraform.tfvars` は Git に入っていないので、`git restore` では戻せない。`model_id` を手で `us.amazon.nova-lite-v1:0` に書き戻して、plan を作った
  - 戻すときの plan（`terraform show ... | sed` の結果から抜き出し）：

    ```text
      # aws_lambda_function.chat will be updated in-place
      ~ resource "aws_lambda_function" "chat" {
          ~ environment {
              ~ variables = {
                  ~ "MODEL_ID"                = "us.amazon.nova-micro-v1:0" -> "us.amazon.nova-lite-v1:0"
    Plan: 0 to add, 1 to change, 0 to destroy.
      ~ model_id                   = "us.amazon.nova-micro-v1:0" -> "us.amazon.nova-lite-v1:0"
    ```

  - 戻した結果：`Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`。`terraform output model_id` も `us.amazon.nova-lite-v1:0` に戻り、戻したあとに送った質問のログは `Using model: us.amazon.nova-lite-v1:0` だった（12:19 の質問は micro、12:23 の質問は lite で、ログの実行環境の ID も変わっていた）
  - 変えるのも戻すのも、tfvars の 1 行を書き換えて plan → apply するだけで、それぞれ 1 分かからなかった

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：Gemini API（`generativelanguage.googleapis.com`）の `gemini-3.5-flash-lite`。第1回から使っている API キーと無料枠をそのまま使えるため
- API の仕様（認証・リクエストとレスポンスの形）：
  - 呼び出し先：`POST https://generativelanguage.googleapis.com/v1beta/models/gemini-3.5-flash-lite:generateContent`
  - 認証：ヘッダー `x-goog-api-key`（Bedrock は Lambda の実行ロール＝ IAM だった）
  - リクエスト：`contents` の配列。役割は `user` と `model`（Bedrock の `assistant` にあたる）、本文は `parts: [{"text": ...}]`。生成の設定は `generationConfig`（`maxOutputTokens`・`temperature`・`topP`）
  - レスポンス：回答は `candidates[0].content.parts[].text`、終わった理由は `candidates[0].finishReason`、トークン数は `usageMetadata`
  - Lambda には `index.py` だけをアップロードしているので、`google-genai` は使わず、標準ライブラリの `urllib.request` で呼んだ。画面とやりとりする履歴は `assistant` のままにして、Gemini に送るときだけ `model` に変えた
- API キーの渡し方：
  - `aws secretsmanager create-secret --name simplechat/gemini-api-key --secret-string "$GEMINI_API_KEY"` で、Terraform を通さずに保存した（Terraform の変数で渡すと、`sensitive = true` でも state に平文で残るため）
  - `lambda.tf` では、`data "aws_secretsmanager_secret"` で ARN だけを読み、このシークレット 1 つにだけ `secretsmanager:GetSecretValue` を許可するポリシー（`aws_iam_role_policy.chat_lambda_gemini_secret`）を足して、環境変数 `GEMINI_API_KEY_SECRET_ARN` に ARN を渡した
  - `index.py` では、最初の 1 回だけ Secrets Manager からキーを読み、グローバル変数に入れておく
  - plan：`Plan: 1 to add, 1 to change, 0 to destroy.`（ポリシーの追加と、`aws_lambda_function.chat` の `source_code_hash`・`GEMINI_API_KEY_SECRET_ARN`・`MODEL_ID` の更新）。apply：`Apply complete! Resources: 1 added, 1 changed, 0 destroyed.`
- 観測した失敗と、その原因・修正の根拠：
  - **① 回答が文の途中で切れる（`parts` の分割）**：Codespaces から curl で「桃太郎の話を3行で教えて」を送り、`parts[0].text` だけを見ると「…犬・猿・キジを仲間にして」で終わっていた。出力は 78 トークンあり、1 文にしては多い。`parts` を全部表示すると、回答は 2 つの `parts` に分かれていて、2 つ目には `thoughtSignature` が付いていた（`finishReason` は `STOP`）。問題文の表どおり `parts[0]` だけを読むと、正常に終わった回答でも途中で切れる。`index.py` では、すべての `parts` の `text` をつなげて回答にした
  - **② 出力の上限で切れる（`MAX_TOKENS`）**：Lambda から「Terraform とは？」を送ると、回答が「具体的なコードのイメージ（例：AWSの」で切れた。ログの `finishReason` は `MAX_TOKENS`、`candidatesTokenCount` は 508 で、`maxOutputTokens: 512` に達していた。Nova Lite は同じ設定・同じ質問で 442 トークンで終わったが、Gemini は見出しやコード例まで書こうとして長くなった。接続先を変えると、同じ上限でも回答の長さが変わる。直すなら `maxOutputTokens` を上げるか、短く答えるよう指示する。今回は記録だけにした
  - 回答が空のとき（安全性のブロックなど）は、`finishReason` をログに出して 500 を返すようにした。HTTP のエラー（429 など）は、ステータスコードと本文の先頭だけをログに出す（キーはログに出さない）
- 動作の結果（Lambda のログなど）：

```text
2026-12-05T12:28:06.854000+00:00 2026/12/05/[$LATEST]7aae77bb1d24487ba30dd32a91f923c2 Using model: gemini-3.5-flash-lite
2026-12-05T12:28:12.944000+00:00 2026/12/05/[$LATEST]7aae77bb1d24487ba30dd32a91f923c2 Gemini response: {"candidates": [{"content": {"parts": [{"text": "**Terraform（テラフォーム）**とは、HashiCorp社が開発した、…（回答の本文は省略）…### 具体的なコードのイメージ（例：AWSの", "thoughtSignature": "…（省略）…"}], "role": "model"}, "finishReason": "MAX_TOKENS", "index": 0}], "usageMetadata": {"promptTokenCount": 4, "candidatesTokenCount": 508, "totalTokenCount": 512, "promptTokensDetails": [{"modality": "TEXT", "tokenCount": 4}], "serviceTier": "standard"}, "modelVersion": "gemini-3.5-flash-lite", "responseId": "VwMUa7myJtWEytMPoaj1gQs"}
2026-12-05T12:28:12.955000+00:00 2026/12/05/[$LATEST]7aae77bb1d24487ba30dd32a91f923c2 REPORT RequestId: 37d201c0-b409-49d2-a721-f86c58a5a8bb Duration: 7779.38 ms     Billed Duration: 8092 ms        Memory Size: 128 MB     Max Memory Used: 92 MB  Init Duration: 311.99 ms
```

  - 画面に回答が返った。`Using model:` から `Gemini response:` まで約 6.1 秒（初回なので Secrets Manager からキーを読む分を含む）。Nova Lite の約 2.9 秒より遅かった
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：
  - `git restore simplechat/lambda/index.py simplechat/terraform/lambda.tf` でコードを戻し、`terraform.tfvars` の `model_id` を手で `us.amazon.nova-lite-v1:0` に書き戻した
  - apply：`Apply complete! Resources: 0 added, 1 changed, 1 destroyed.`（destroy は発展1 で足したポリシー `gemini-secret-read` だけ）
  - 戻したあとの質問のログ：`2026-12-05T12:32:45.076000+00:00 … Using model: us.amazon.nova-lite-v1:0`
  - Secrets Manager のシークレット `simplechat/gemini-api-key` は Terraform の管理外なので、残っている。片付けのときに削除する

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
  - エラー：Green のエラー（`Error` の行・500）が 0 件
  - 応答時間：Green の `Duration` が Blue の 2 倍を超えない（`Init Duration` のあるコールドスタートの行は除く）
  - 回答の中身：質問に沿っていて、存在しない用語を作っていない（実装で Micro が「ハルトファイル」などを出したため）
  - 件数：Green が 3 件未満なら、30 回の呼び出しをもう一度行う
- 2-1 Green の変更：`terraform.tfvars` の `model_id` を `us.amazon.nova-micro-v1:0` に変える（1 か所だけ）
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
  - エイリアス化：`Plan: 3 to add, 3 to change, 2 to destroy.`（エイリアス `live` の作成、API Gateway のデプロイと Lambda の呼び出し許可の置き換え、`chat_post` の `uri`・ステージ・Lambda の `publish` の変更）。適用後、`chat_lambda_latest_version` は `"1"`、`get-alias` で `live` → `1`、`RoutingConfig` は `null`。画面から質問して回答が返ることを確かめた
  - カナリア：最初は `terraform.tfvars` の末尾に改行がなく、追記した `stable_version = "1"` が直前のコメント行（`# model_id = "gemini..."`）につながってコメント扱いになった。`stable_version` が `null` のまま `canary_weight = 0.1` になり、`lambda_alias.tf` の precondition で plan が止まった（エラーの plan は適用していない）。行を直したあとの plan：`Plan: 0 to add, 2 to change, 0 to destroy.`（Lambda の `MODEL_ID` lite→micro と新しいバージョン、エイリアスの `routing_config`）。apply：`Apply complete! Resources: 0 added, 2 changed, 0 destroyed.`。新しいバージョンは `"2"`、`get-alias` は `live` → `1`、`AdditionalVersionWeights` `{"2": 0.1}`
  - 切り替え：`stable_version = "2"`・`canary_weight = 0` にした plan：`Plan: 0 to add, 1 to change, 0 to destroy.`（`aws_lambda_alias.live` の `function_version = "1" -> "2"`、`routing_config` の削除）。apply：`Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`。`get-alias` は `live` → `2`・`RoutingConfig` は `null`、30 回の呼び出しはすべて `2`（`30 2`）
  - 切り戻し：`stable_version = "1"` に戻した plan：`Plan: 0 to add, 1 to change, 0 to destroy.`。apply：`Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`。`get-alias` は `live` → `1`
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
  - `live` を 30 回呼んだ `ExecutedVersion`：`26 1`・`4 2`（Green 13%）
  - ログ（`Using model:` の行）：`[1]` は `us.amazon.nova-lite-v1:0`、`[2]` は `us.amazon.nova-micro-v1:0`。どちらもエラーの行は 0 件

    | | Blue（1・lite） | Green（2・micro） |
    |---|---|---|
    | 呼び出し回数（ExecutedVersion） | 26 | 4 |
    | エラー | 0 | 0 |
    | コールドスタート（Init あり）の Duration | 2,793 ms（Init 358 ms） | 2,754 ms（Init 352 ms） |
    | それ以外の Duration（ログに出た件数） | 22 件・平均 659 ms・中央値 580 ms（469〜1,169 ms） | 3 件・平均 493 ms・中央値 410 ms（367〜701 ms） |
    | `Hello` への回答 | 「How can I assist you today? … science, technology …」と話題の例を並べる長めの回答 | 「How can I assist you today? Whether you have a question … I'm here to help.」と短い回答 |

  - ログに出た `REPORT` は 27 件で、呼び出しの 30 件より 3 件少ない（`aws logs tail` を呼び出しの直後に実行したため、最後の数件がまだ届いていなかったと考えている）。Blue の件数が減るだけで、判断は変わらない
- 2-1 切り替えたか、切り戻したか、その理由：
  - 切り替えた。Green は 4 件（3 件以上）で、エラーは 0 件、コールドスタートを除いた応答時間の中央値は 410 ms で Blue（580 ms）の 2 倍を超えず、回答は質問に沿っていたため、決めておいた基準をすべて満たした
  - ただし確かめた質問は `Hello` だけで、実装で Micro が存在しない用語を作ったような専門的な質問は試していない。基準を満たしても、試した入力の範囲でしか言えない
  - そのあと、手順 6 のとおり切り戻した（Green に問題が見つかったからではなく、切り戻しの練習として）
- 2-1 切り戻しにかかった時間：
  - plan から apply の完了まで 29.2 秒（`time` の `real 0m29.161s`）。古いバージョン 1 が残っているので、作り直さずにエイリアスの向き先を変えるだけで戻せた
  - 1 回目は `terraform plan | grep -E '^Plan:'` の結果で apply に進む形にしたが、plan の出力に色の制御文字が付いていて `^Plan:` に一致せず、`grep` が失敗して apply が実行されなかった（16.8 秒は plan だけの時間）。`-no-color` を付けてやり直した。急いで戻す手順ほど、事前に一度通しておく必要がある
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
  - `aws lambda update-alias --function-name simplechat-chat --name live --function-version 2` は 1.7 秒で終わった（Terraform の切り戻しは 29.2 秒）
  - 直後の plan：`~ function_version = "2" -> "1"`、`Plan: 0 to add, 1 to change, 0 to destroy.`。コードは `1` を指すべきと考えているので、このままだと次に誰かが別の目的で apply したとき、CLI で変えた向き先が黙って `1` に戻される
  - コード（`1`）にそろえた。今回、正しい状態として決めていたのは手順 6 で切り戻した `1` で、CLI の操作はずれを起こすための演習だったため。apply：`Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`、`live` → `1`、続く `terraform plan -detailed-exitcode` は `exit=0`（ずれなし）
  - 実際の障害で CLI で急いで戻した場合は逆で、CLI で戻した状態が人の決めた正しい状態なので、すぐに `stable_version` を実物に合わせて書き換えてコミットする。そうしないと、次の apply で問題のあるバージョンに戻ってしまう。CLI は速い応急処置で、コードに反映するまでが切り戻しだと考えた
- 2-2 使った AI と、指示（貼り付け）：
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済 / 後で行う（予定の時期：　　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
