# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 --># aws_lambda_function.chat will be created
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


- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：# aws_lambda_function.chat will be created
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

```text

```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：cloudfront_distribution_id = "E2MHZWLOSPZYWL"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：2026-12-13T11:37:43.922000+00:00 2026/12/13/[$LATEST]417bec536a8045b995901791aeb65fc3 Using model: us.amazon.nova-lite-v1:0
2026-12-13T11:37:45.001000+00:00 2026/12/13/[$LATEST]417bec536a8045b995901791aeb65fc3 Bedrock response: {"output": {"message": {"content": [{"text": "Hello! How are you today? If you have any questions, topics you'd like to discuss, or need assistance with something specific, just let me know. I'm here to help! Whether you're looking for information, advice, or just want to chat, feel free to share what's on your mind."}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 59, "outputTokens": 68, "totalTokens": 127, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-13T11:37:45.004000+00:00 2026/12/13/[$LATEST]417bec536a8045b995901791aeb65fc3 REPORT RequestId: 54aa8252-81c4-4d5b-b013-c277b946fff8    Duration: 2888.98 ms    Billed Duration: 3233 ms       Memory Size: 128 MB      Max Memory Used: 90 MB  Init Duration: 343.53 ms

```text

```

- 気づき・疑問：今回の演習を通して、Terraformを使うことで、AWSの複数のサービスをコードからまとめて構築できることが分かった。また、CloudFrontやLambda、Bedrockなどが連携することで、チャットアプリが動いていることを学んだ。
疑問に思ったことは、AIのモデルを変更すると、返答の内容だけでなく、処理時間やトークンの使用量もどのくらい変化するのかということだ。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
### 動作

SimpleChatに「Hello!」と送信したところ、AIから英語の返答が返ってきた。

Lambdaのログを確認した結果、次のことが分かった。

- 実行日時：2026年12月13日 11:37:43～11:37:45（UTC）
- 使用モデル：us.amazon.nova-lite-v1:0
- 入力トークン数：59
- 出力トークン数：68
- 合計トークン数：127
- 実行時間：約2.89秒
- 最大メモリ使用量：90MB

このことから、LambdaがBedrockのNova Liteを呼び出し、AIの回答を正常に生成できたことを確認した。
### 公開範囲

- 画面のURL：インターネットからアクセスでき、ログイン前でも画面を開くことができる。
- API：インターネットからリクエストできるが、Cognitoによる認証が必要である。ログインせずにAPIを呼び出すと、HTTP/2 401が返された。
- サインアップ・ログイン：設定で許可されたメールアドレスのみ利用できる。

ログイン前でもチャット画面は開けるが、認証されていない状態ではAPIを利用してAIに質問することはできない。
### 構成

- CloudFront：Web画面を利用者に配信する。
- S3：HTMLやJavaScriptなどの画面ファイルを保存する。
- Cognito：利用者のログイン認証を管理する。
- API Gateway：チャットAPIへのリクエストを受け付け、認証を行う。
- Lambda：利用者から受け取ったメッセージを処理し、Bedrockに問い合わせる。
- Bedrock：AIモデルを使って回答を生成する。
- CloudWatch Logs：Lambdaの実行ログを保存する。

これらのサービスが連携することで、利用者がログインしてチャットを送り、AIから回答を受け取れる仕組みになっている。
### 月額試算

使用モデル：us.amazon.nova-lite-v1:0

【利用量の仮定】
- 利用者：100人
- 1人あたり1日10回質問
- 月20日利用
- 月間質問数：100 × 10 × 20 = 20,000回

【1回あたりのトークン数】
- 入力：59トークン
- 出力：68トークン

【モデルの料金】
- 入力：100万トークンあたり0.06ドル
- 出力：100万トークンあたり0.24ドル

【計算】
20,000 ×（59 × 0.06 ÷ 1,000,000 ＋ 68 × 0.24 ÷ 1,000,000）
= 0.3972ドル

したがって、推論料金は月額約0.40ドルと試算した。

※今回のログで確認したトークン数が毎回同じだと仮定した概算である。会話履歴や質問内容によって実際のトークン数は変化する。また、この金額にはLambda、API Gateway、CloudFront、S3、CloudWatch Logsなどの料金は含まれていない。無料利用枠を差し引く前の推論料金である。
- AI ツールを使った箇所と、自分で確かめた範囲：
### AIツールを使った箇所と、自分で確かめた範囲
AIツールは、TerraformやAWSの各サービスの役割を理解すること、コマンドの実行方法を確認すること、answer.mdに記録する内容を整理することに使用した。また、Bedrockの推論料金の計算にも活用した。
自分で確かめた範囲は、TerraformによるAWS環境の構築、SimpleChatへのログインとメッセージ送信、APIの認証確認、Lambdaのログの取得、Terraformのリソース一覧の確認である。実際にAIから回答が返ることや、ログに記録されたトークン数と実行時間を確認した。
- 気づき・疑問：
### 気づき・疑問
今回の演習を通して、CloudFrontやS3、Cognito、API Gateway、Lambda、Bedrockなど、複数のAWSサービスが連携することでチャットアプリが動いていることが分かった。また、画面を開けることと、APIを利用できることは異なり、ログインによる認証が重要だと感じた。
疑問に思ったことは、AIモデルを変更すると、回答の内容だけでなく、トークンの使用量や処理時間、料金にもどのくらい違いが生まれるのかということだ。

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

- 片付けの状況：済 / 後で行う（予定の時期：　　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
