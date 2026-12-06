# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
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

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：E2KWC9EZD9L22B
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T05:32:12.407000+00:00 2026/12/06/[$LATEST]e8979af6339d404a83ba1dd6e5079d51 Using model: us.amazon.nova-lite-v1:0
2026-12-06T05:32:13.408000+00:00 2026/12/06/[$LATEST]e8979af6339d404a83ba1dd6e5079d51 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは。日本の首都は東京です。東京は日本政府の所在地であり、国の政治、経済、文化の中心地でもあります。また、東京は世界有数の大都市で、多様な文化や国際的な活動が盛んです。ご不明な点があれば、お気軽に聞いてくださいね。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 10, "outputTokens": 73, "totalTokens": 83, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T05:32:13.428000+00:00 2026/12/06/[$LATEST]e8979af6339d404a83ba1dd6e5079d51 REPORT RequestId: 8e2e0865-1604-4c82-ad39-09362603003b    Duration: 2859.65 ms    Billed Duration: 3238 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 377.75 ms

```

- 気づき・疑問：質問が短かったので、1回の入力は10トークン、出力は73トークンだった。会話を続けると入力が増えるので、月額の試算では、会話の長さを仮定する必要があると思った。plan の段階で、作られるものが36件すべて新規作成で、削除や置き換えがないことを確かめてから適用できた。疑問は、REPORT の行に Init Duration（約378ミリ秒）があり、最初の呼び出しだけ時間が加わるようだが、実際の利用でどれくらい影響するのか知りたい。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 / 実装
- やったこと：演習（STEP 1〜5）で、AWS にチャットアプリを Terraform でデプロイし、ログイン・質問・ログ・ログイン前の API を確かめた。基礎の記録として、公開範囲・構成・月額試算を調べた。実装として、使うモデルを 1 か所だけ変えて再デプロイし、同じ質問で前後を比べ、そのあと元に戻した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：画面からログインして質問を送ると、回答が返った。Lambda のログでは、使ったモデルは us.amazon.nova-lite-v1:0、入力 10 tokens・出力 73 tokens（合計 83）、実行時間は約 2.86 秒（Duration 2859.65 ms）だった（2026-12-06 05:32 UTC ごろ）。
  - 公開範囲：画面の URL は、シークレットウィンドウで開くとログイン画面（Email・Password・Sign in）が表示されるので、URL を知っていればログイン画面までは誰でも開ける。ログインできるのは、設定（allowed_emails）に書いた 1 つのアドレスだけ。画面の見える範囲に Create Account はなく、手順書でも画面からのサインアップはできない設定。ログインせずに API を直接呼ぶと、curl の結果は 401 だった。
  - 構成：画面の配信は CloudFront（aws_cloudfront_distribution.website）、画面ファイルの保存は S3（aws_s3_bucket.website と aws_s3_object）、認証は Cognito（aws_cognito_user_pool.chatbot ほか）、API の入口は API Gateway（aws_api_gateway_rest_api.chatbot、Cognito の認証つき）、アプリの処理は Lambda（aws_lambda_function.chat）、回答の生成は Bedrock（作るものではなく、呼び出す権限 aws_iam_role_policy.chat_lambda_bedrock と環境変数 MODEL_ID で指定）、ログは CloudWatch Logs（aws_cloudwatch_log_group.chat_lambda）。terraform state list で確かめた。
  - 月額試算（推論のみ）：1 か月 20,000 回（利用者 100 人 × 1 日 10 回 × 20 日と仮定）。1 回の入力 10・出力 73 tokens（STEP 5 のログの値）。単価は、入力 $0.06・出力 $0.24（100 万トークンあたり）。公式の料金ページは Nova 2 Lite の表記だけで、今回使う最初の版の Nova Lite は確認できなかったため、講義資料の単価を使った。計算は、入力 0.2 百万 × 0.06 ＋ 出力 1.46 百万 × 0.24 ＝ 約 $0.36 / 月。会話の履歴が入力に含まれると増える（講義資料の例の入力 2,000・出力 500 tokens なら、同じ 20,000 回で $4.80 / 月）。Lambda・API Gateway・CloudFront・S3・CloudWatch Logs の料金は含めていない。
- AI ツールを使った箇所と、自分で確かめた範囲：手順の進め方や、結果の読み方の案内に AI（Claude）を使った。コマンドの実行、ログインや質問、ログ・plan・apply の結果の確認は、自分の環境で行った。月額試算の単価は、公式ページで確認できなかったため、講義資料の値を使った。
- 気づき・疑問：公式の料金ページが Nova 2 Lite の表記になっていて、今使っている最初の版の Nova Lite の単価を確かめられなかった。古い版の単価は、どこで確認できるのか知りたい。会話を続けると入力が増えるので、月額は利用の仕方で大きく変わると思った。実装では、画面が会話の履歴を毎回 AI に送っていて、会話をクリアしないと入力が 10 tokens から 97 tokens に増え、「すでに答えた」という返事になることを、ログで確かめられた。同じ nova-lite・同じ質問でも、出力が 73 tokens のときと 148 tokens のときがあり、回答は毎回同じにならないと分かった。そのため、モデルを変えたときの出力の差が、モデルの違いによるものなのか、毎回のばらつきなのかは、1 回ずつの測定では分からない。実行時間も、起動直後かどうかで大きく変わるので、比べるときは条件をそろえる必要があると思った。terraform.tfvars は Git に入っていないので、git restore では戻らず、手で書き直す必要があった。疑問は、モデルの違いによる差を確かめるには、何回くらい測ればよいのか知りたい。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：simplechat/terraform/terraform.tfvars の model_id を、us.amazon.nova-lite-v1:0 から us.amazon.nova-micro-v1:0 に変えた（1 か所だけ）。理由は、1 か所の変更で、同じ質問への回答・トークン数・実行時間がどう変わるかを確かめるため。
- plan の差分（最後の行と、変わるリソース）：最後の行は `Plan: 0 to add, 1 to change, 0 to destroy.`。変わるリソースは aws_lambda_function.chat（`will be updated in-place`）で、環境変数 MODEL_ID が `us.amazon.nova-lite-v1:0` から `us.amazon.nova-micro-v1:0` に変わる。削除と置き換えはなかった。
- 変更の前後の結果（同じ質問での違い）：質問は「こんにちは。日本の首都はどこですか？」で、画面の「会話をクリア」で会話を空にしてから送った。変更前（nova-lite）は、入力 10・出力 73 tokens、Duration 2859.65 ms（起動直後で Init Duration 377.75 ms あり）。変更後（nova-micro）は、入力 10・出力 63 tokens、Duration 562.38 ms（起動済みの呼び出し）。回答の文章は、どちらも「日本の首都は東京」だが、文面は違った。変更後の 1 回目は、会話をクリアせずに同じ質問をしたため、会話の履歴が入力に含まれ、入力が 97 tokens に増え、「すでに答えた」という返事になった。実行時間の差には、起動直後かどうかの違いも含まれる。各条件 1 回ずつの測定なので、モデルの優劣は決められない。
- 戻し方と、戻した結果：terraform.tfvars は Git に入っていないので、git restore では戻らない。model_id を手で us.amazon.nova-lite-v1:0 に書き直し、terraform plan で `Plan: 0 to add, 1 to change, 0 to destroy.`（MODEL_ID が nova-micro から nova-lite に戻る）を確かめてから、terraform apply で適用した。画面から同じ質問をして、ログに `Using model: us.amazon.nova-lite-v1:0` と出たことで、元に戻ったことを確かめた。戻したあと、同じ nova-lite・同じ質問でも、出力は 148 tokens になり、回答の長さは前回（73 tokens）と違った。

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

- 片付けの状況：済 （S3・CloudFront・Lambda・API Gateway・Cognito・CloudWatch Logs に simplechat のものが残っていないことを、AWS CLI で確認した）
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。
