# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行： `Plan: 36 to add, 0 to change, 0 to destroy.`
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

- STEP 4 の apply の最後の行： `Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`： E3PLD1L9MPJGIJ
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）： `HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-07T07:01:20.587000+00:00 Using model: us.amazon.nova-lite-v1:0
2026-12-07T07:01:21.578000+00:00 Bedrock response: usage: inputTokens=18, outputTokens=92, totalTokens=110, stopReason=end_turn
2026-12-07T07:01:21.589000+00:00 REPORT RequestId: 3f22abcc-26a8-4a25-b843-6e34eca18164
Duration: 2839.98 ms
Billed Duration: 3125 ms
Memory Size: 128 MB
Max Memory Used: 90 MB
Init Duration: 284.04 ms
```

- 気づき・疑問：Terraformを使用することで、複数のAWSサービスを一括して構築できた。また、認証されていないAPIへのアクセスがHTTP 401で拒否されることを確認できた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：配布されたチャットアプリをAWSにデプロイし、認証、AIの応答、未認証アクセスの拒否、CloudWatchによるログの取得を確認した。
- 基礎の記録（動作・公開範囲・構成・月額試算）：

  1. 動作

     Cognitoによるログイン後、人工知能について質問し、
     Bedrockから回答が返ることを確認した。
     2026年12月7日16時01分（日本時間）に実行した。
     使用モデルは us.amazon.nova-lite-v1:0 である。
     入力18トークン、出力92トークン、合計110トークンだった。
     Lambdaの処理時間は2839.98 ms、課金対象時間は3125 ms、
     最大メモリ使用量は90 MBだった。

  2. 公開範囲

     CloudFrontを通じてログイン画面にアクセスできる。
     S3の直接的なパブリックアクセスは遮断されている。
     Cognitoに事前登録されたユーザーのみがログインでき、
     一般ユーザーによる自由な新規登録は許可されていない。
     API GatewayではCognitoによる認証が必要であり、
     認証情報なしのPOSTリクエストはHTTP 401で拒否された。

  3. 構成

     terraform state listで以下のリソースを確認した。

     - CloudFront：フロントエンドの配信
     - S3：HTML、CSS、JavaScriptの保存
     - Cognito：ユーザー認証
     - API Gateway：APIの受付と認証
     - Lambda：チャット処理とBedrockの呼び出し
     - Bedrock：AIによる回答生成
     - IAM：サービス間のアクセス権限管理
     - CloudWatch Logs：実行ログと処理時間の記録

  4. 月額試算

     100人が1日10回、月20日利用すると仮定する。
     月間質問数は20,000回となる。

     Nova Liteの参考単価を100万トークン当たり
     入力0.06 USD、出力0.24 USDとする。

     入力費用：20,000 × 18 × 0.06 / 1,000,000
     = 0.0216 USD

     出力費用：20,000 × 92 × 0.24 / 1,000,000
     = 0.4416 USD

     合計：0.4632 USD/月

     1 USD = 150円と仮定すると、約69.5円/月となる。

     これは今回の短い質問1回の実測値に基づく
     Bedrockの推論費用のみの試算である。
     会話履歴や質問の長さによって費用は変動する。
     Lambda、API Gateway、CloudFront、S3、
     Cognito、CloudWatch Logsなどの費用は別途発生し得る。
     無料利用枠や税金は考慮していない。

     料金確認先：https://aws.amazon.com/bedrock/pricing/
     参考単価：https://instances.usage.ai/ai/nova-lite

- AI ツールを使った箇所と、自分で確かめた範囲：ChatGPTを使用してAWSの設定手順、エラーの原因調査、実行コマンド、費用の試算、回答の整理を行った。自分でTerraformを実行し、ブラウザでのログイン、AIの応答、未認証APIのHTTP 401、CloudWatchのログおよびリソース一覧を確認した。
- 気づき・疑問：AIアプリの公開では、AIの回答精度だけでなく、認証やアクセス権限、処理時間、利用量、費用を管理することが重要だと感じた。実際の運用では会話履歴の増加による費用の変化や、利用者が増えた場合の処理性能も確認したい。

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

- 片付けの状況：済（2026年12月7日）
- `terraform destroy` の最後の行： `Apply complete! Resources: 0 added, 0 changed, 36 destroyed.`
  保存済みの削除計画をterraform applyで適用した。
  terraform state listで管理中のリソースがないことを確認した。
- state 用のバケットの削除： バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。
  Versions: 8件、DeleteMarkers: 4件を削除した。
