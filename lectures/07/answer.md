# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
- `Plan: 36 to add, 0 to change, 0 to destroy.`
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

- STEP 4 の apply の最後の行：
- `Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`EUU2HLHMH0ED1`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：
- `HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：
```text
ログイン前の API 呼び出しでは認証エラーとなり Lambda は呼ばれなかったため、該当するログはありません。
```

- 気づき・疑問：
- 画面のログイン用招待メールと仮パスワードの確認までは、ブラウザで継続する必要があった。
- 今回の学び：AWS にアプリをデプロイするには、画面のビルドだけでなく、S3、CloudFront、Cognito、API Gateway、Lambda、IAM、Bedrock の構成をTerraformでまとめて管理することが重要だと分かった。planを保存して内容を確認してからapplyに渡すことで、意図したリソースだけを追加できる点も理解できた。また、ログイン前にAPIへ直接アクセスするとCognitoの認証で401になり、Lambdaは呼ばれないことから、認証の失敗とアプリケーション処理の失敗を切り分けられるようになった。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：実装まで
- やったこと：演習のデプロイまで完了し、実装課題を進めます。
- 基礎の記録：演習で完了した初回デプロイ・公開範囲・構成・月額試算は、実装課題を提出するうえでこれ以上進めません。
- AI ツールを使った箇所と、自分で確かめた範囲：
- 気づき・疑問：

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：未着手
- plan の差分（最後の行と、変わるリソース）：未着手
- 変更の前後の結果（同じ質問での違い）：未着手
- 戻し方と、戻した結果：未着手

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：後で行う（予定の時期：2026/12/11　　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
