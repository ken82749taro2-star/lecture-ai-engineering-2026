# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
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
```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：EXJ3STERIKKUN
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T11:22:00.448000+00:00 2026/12/06/[$LATEST]b762dce6a1944131953ec8c07f1c45bf Using model: us.amazon.nova-lite-v1:0
2026-12-06T11:22:01.271000+00:00 2026/12/06/[$LATEST]b762dce6a1944131953ec8c07f1c45bf Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなことをお手伝いできるでしょうか？何か質問や話したいことがあれば、遠慮なく教えてくださいね。😊"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 6, "outputTokens": 31, "totalTokens": 37, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T11:22:01.289000+00:00 2026/12/06/[$LATEST]b762dce6a1944131953ec8c07f1c45bf REPORT RequestId: 85312607-46a1-48a0-8ad4-401cd7fe750d     Duration: 2869.23 ms    Billed Duration: 3178 ms        Memory Size: 128 MB     Max Memory Used: 90 MB   Init Duration: 308.31 ms
```

- 気づき・疑問：特になし

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：動作、公開範囲、構成、月額試算を考えた
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：

＜動作＞
時刻：2026-12-06T11:22:00.448000+00:00 日本時間（JST / UTC+9）で 2026年12月6日 20時22分00秒（午後8時22分

使ったモデル：us.amazon.nova-lite-v1:0、

トークン数："inputTokens": 6, "outputTokens": 31, "totalTokens": 37, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0、

実行時間：Duration: 2869.23 ms    Billed Duration: 3178 ms）

＜公開範囲＞
ログイン前にはメールアドレスとパスワードを入力する画面が出た。ログイン後はチャット画面が出た。ログインした人だけチャットが利用できる。

＜構成＞
Copilotに整理してもらった。

|役割|対応する AWS リソース|Terraform のリソース名|
|---|---|---|
|画面配信|CloudFront|`aws_cloudfront_distribution.website`|
|画面ファイル保存|S3|`aws_s3_bucket.website`、`aws_s3_object.frontend`、`aws_s3_object.index_html`、`aws_s3_object.config_js`|
|認証|Cognito|`aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`|
|API入口|API Gateway|`aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_stage.prod`、`aws_api_gateway_resource.chat`|
|アプリ処理|Lambda|`aws_lambda_function.chat`|
|Bedrock呼び出し権限|IAMロール・ポリシー|`aws_iam_role.chat_lambda`、`aws_iam_role_policy.chat_lambda_bedrock`|
|回答生成|Amazon Bedrock|Lambdaから`us.amazon.nova-lite-v1:0`を呼び出す。Bedrock自体はTerraformリソースではなく、外部サービスとして利用|
|ログ|CloudWatch Logs|`aws_cloudwatch_log_group.chat_lambda`|

＜月額試算＞
一カ月の質問数の仮定：10000回
入力トークン・出力トークン：6・31
モデル単価：0.03 USD/1M input tokens, 0.12 USD/1M output tokens

推論の月額：＝0.039 USD = 6.27円

- AI ツールを使った箇所と、自分で確かめた範囲：構成のところをCopilotに聞いて整理してもらった

- 気づき・疑問：推論月額が妥当なのかよくわからない

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
- 2-1 Green の変更：
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
- 2-1 切り替えたか、切り戻したか、その理由：
- 2-1 切り戻しにかかった時間：
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
- 2-2 使った AI と、指示（貼り付け）：
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済 
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-アカウントID-us-east-1 を削除しました。
