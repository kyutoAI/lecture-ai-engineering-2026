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
      + source_code_hash               = "brxEawySDbKyPxuBaYHMWxOTTst568fAsfmeVyulcu0="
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
- STEP 4 の `cloudfront_distribution_id`：`E374JGCDJXKXI2`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-03T11:15:25.657000+00:00 2026/12/03/[$LATEST]d617bb36bf2a4664b35730dda1adc988 Using model: us.amazon.nova-lite-v1:0
2026-12-03T11:15:28.579000+00:00 2026/12/03/[$LATEST]d617bb36bf2a4664b35730dda1adc988 Bedrock response: {"output": {"message": {"content": [{"text": "在財務報表中，通常會提到三種主要的財務報表，這三種報表共同提供了公司財務狀況的全面概覽。這三種主要的財務報表通常被稱為「財務三票」，包括：\n\n1. **資產負債表（Balance Sheet）**：也稱為「財務狀況報告表」，它展示了公司在特定日期的資產、負債和股東權益。資產負債表遵循會計等式：\n   \\[\n   資產 = 負債 + 股東權益\n   \\]\n   資產負債表提供了公司的資金來源和資金運用的詳細資訊。\n\n2. **損益表（Income Statement）**：也稱為「綜合損益表」或「利損表」，它展示了公司在特定期間（例如一個會計年度或季度）的收入、費用和淨利潤。損益表的主要公式是：\n   \\[\n   淨利潤 = 營業收入 - 營業成本 - 營業費用 - 稅金\n   \\]\n   損益表反映了公司的盈利能力。\n\n3. **現金流量表（Cash Flow Statement）**：它展示了公司在特定期間內現金及現金等價物的流入和流出情況。現金流量表分為三個部分：\n   - 經營活動現金流量\n   - 投資活動現金流量\n   - 籌資活動現金流量\n   現金流量表幫助投資者和管理層了解公司的現金狀況和資金流動。\n\n這三種財務報表共同提供了公司在特定期間的財務表現、資金來源和資金運用情況，是分析和評估公司財務健康"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 5, "outputTokens": 512, "totalTokens": 517, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-03T11:15:28.582000+00:00 2026/12/03/[$LATEST]d617bb36bf2a4664b35730dda1adc988 REPORT RequestId: 26f27f77-6e55-475a-b003-5e4e8f41c7ee	Duration: 4890.45 ms	Billed Duration: 5312 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 420.91 ms
2026-12-03T11:15:50.927000+00:00 2026/12/03/[$LATEST]d617bb36bf2a4664b35730dda1adc988 Using model: us.amazon.nova-lite-v1:0
2026-12-03T11:15:54.088000+00:00 2026/12/03/[$LATEST]d617bb36bf2a4664b35730dda1adc988 Bedrock response: {"output": {"message": {"content": [{"text": "財務3票（貸借対照表、損益計算書、キャッシュフロー計算書）は、企業の財務状況と成績を示す重要な財務諸表です。これら3つの財務諸表は、相互に連動しており、企業の全体的な財務状況を把握するためには、3つの財務諸表を総合的に分析する必要があります。\n\n以下に、財務3票の連動構造について説明します。\n\n### 1. 貸借対照表（Balance Sheet）\n貸借対照表は、企業の財政状態を示す財務諸表です。資産、負債、株主資本の3つの項目から構成されています。\n\n**連動構造：**\n- **資産の変動と負債・株主資本：** 資産の増加は、負債や株主資本の増加、または利益の積み立てによって賄われる。\n- **負債とキャッシュフロー：** 負債の増減は、キャッシュフロー計算書の資金調達活動によるキャッシュフローに反映される。\n\n### 2. 損益計算書（Income Statement）\n損益計算書は、企業の収益と費用を示し、利益（または損失）を計算する財務諸表です。\n\n**連動構造：**\n- **損益と貸借対照表：** 損益計算書の利益は、当期の利益として貸借対照表の株主資本に反映される。\n- **営業活動によるキャッシュフロー：** 損益計算書の営業活動によるキャッシュフローは、キャッシュフロー計算書に反映される。\n\n### 3. キャッシュフロー計算書（Cash Flow Statement）\nキャッシュフロー計算書は、企業のキャッシュフローの状況を示す財務諸表です。営業活動、投資活動、資金調達活動によるキャッシュフローを示します。\n\n**連動構造：**\n- **営業活動と損益計算書：** 損益計算書の営業利益は、キャッシュフロー計算書の営業活動によるキャッシュフローに反映される。\n- **資"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 13, "outputTokens": 512, "totalTokens": 525, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-03T11:15:54.098000+00:00 2026/12/03/[$LATEST]d617bb36bf2a4664b35730dda1adc988 REPORT RequestId: 647ec5e8-de4e-4c48-a14f-661faedeae14	Duration: 3170.28 ms	Billed Duration: 3171 ms	Memory Size: 128 MB	Max Memory Used: 90 MB
```

- 気づき・疑問：未認証リクエストは API Gateway の Cognito Authorizer で 401 として弾かれ、裏の Lambda が起動しないことを実測で確認できた。また、Lambda の 1 回目（コールドスタート：`Init Duration: 420.91 ms`、合計 4,890.45 ms）と 2 回目（ウォームスタート：3,170.28 ms）の応答時間差、および既定の `maxTokens: 512` に達して `stopReason: max_tokens` で回答が途中終了する挙動をログから把握できた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：ローカル Mac に AWS CLI・Terraform を導入して AWS SSO で配布アカウントへログインし、state 保存用 S3 バケット作成、React 画面ビルド、`terraform plan` での作成対象・最小権限の確認、`terraform apply` による 36 リソースの初回デプロイ、公開 URL からのログイン・チャット応答確認、未認証 API の 401 確認、CloudWatch Logs の確認、および構成リソース整理と月額試算を実施した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - **動作**：
    - 1 回目（2026-12-03 11:15:25 UTC / 20:15:25 JST）：モデル `us.amazon.nova-lite-v1:0`、入力 5 トークン・出力 512 トークン（`stopReason: max_tokens`）、実行時間 4,890.45 ms（うち `Init Duration: 420.91 ms`）、最大メモリ使用量 90 MB / 128 MB。
    - 2 回目（2026-12-03 11:15:50 UTC / 20:15:50 JST）：モデル `us.amazon.nova-lite-v1:0`、入力 13 トークン・出力 512 トークン（`stopReason: max_tokens`）、実行時間 3,170.28 ms（ウォームスタート）、最大メモリ使用量 90 MB / 128 MB。
    - 共有 Bedrock への切り替えは発生せず、自身の AWS アカウント上の Bedrock が直接応答した。
  - **公開範囲**：
    - 画面の URL（CloudFront）：URL を知っていればログイン画面自体は誰でも表示できるが、S3 バケット本体はパブリックアクセスブロック＋OAC で直接参照できない。
    - サインアップ：Cognito のセルフサインアップは無効で、画面にも Create Account タブはなく、`terraform.tfvars` の `allowed_emails` に登録されたユーザー以外はアカウント作成・ログインできない。
    - API（API Gateway `/prod/chat`）：Cognito Authorizer で認証トークンを検証しており、未ログインで直接 POST すると `HTTP/2 401`（`Unauthorized`）が返り、Lambda 呼び出し・チャット利用はできない。
  - **構成**（`terraform state list` で確認した全 36 管理リソースの役割対応）：
    - 画面の配信（CDN）：`aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website`
    - 画面ファイルの保存：`aws_s3_bucket.website`、`aws_s3_bucket_public_access_block.website`、`aws_s3_bucket_cors_configuration.website`、`aws_s3_bucket_policy.website`、`aws_s3_object.index_html`、`aws_s3_object.config_js`、`aws_s3_object.frontend["assets/index-CcxwEGk7.css"]`、`aws_s3_object.frontend["assets/index-Y9S7VBKr.js"]`
    - 利用者の認証：`aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]`
    - API の入口：`aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_resource.chat`、`aws_api_gateway_authorizer.cognito`、`aws_api_gateway_method.chat_post`、`aws_api_gateway_integration.chat_post`、`aws_api_gateway_method.options["root"/"chat"]`、`aws_api_gateway_method_response.options["root"/"chat"]`、`aws_api_gateway_integration.options["root"/"chat"]`、`aws_api_gateway_integration_response.options["root"/"chat"]`、`aws_api_gateway_gateway_response.cors["DEFAULT_4XX"/"DEFAULT_5XX"]`、`aws_api_gateway_deployment.chatbot`、`aws_api_gateway_stage.prod`
    - アプリの処理・Bedrock 呼び出し権限：`aws_lambda_function.chat`、`aws_lambda_permission.api_gateway`、`aws_iam_role.chat_lambda`、`aws_iam_role_policy_attachment.chat_lambda_basic`、`aws_iam_role_policy.chat_lambda_bedrock`
    - ログ：`aws_cloudwatch_log_group.chat_lambda`
    - ※このほか、Terraform の state 保存用 S3 バケット（`simplechat-tfstate-<ACCOUNT_ID>-us-east-1`）を管理外で 1 つ作成。
  - **月額試算**（無料利用枠を引く前の推論月額。Amazon Bedrock `us-east-1` オンデマンド料金：`Amazon Nova Lite` 入力 \$0.00006 / 1,000 トークン、出力 \$0.00024 / 1,000 トークン）：
    - 前提（月間質問数）：利用者 100 人 × 1 日 10 回 × 20 営業日 = 20,000 回 / 月。
    - ケース A（実測の単発質問ベース：入力 13 トークン、出力 512 トークン）：
      - 入力：20,000 × 13 = 260,000 トークン × (\$0.00006 / 1,000) = \$0.0156
      - 出力：20,000 × 512 = 10,240,000 トークン × (\$0.00024 / 1,000) = \$2.4576
      - 推論月額合計：**\$2.47 / 月**（\$2.4732）
    - ケース B（会話履歴 `conversationHistory` が毎回の入力に積み上がる想定：入力 500 トークン、出力 512 トークン）：
      - 入力：20,000 × 500 = 10,000,000 トークン × (\$0.00006 / 1,000) = \$0.6000
      - 出力：20,000 × 512 = 10,240,000 トークン × (\$0.00024 / 1,000) = \$2.4576
      - 推論月額合計：**\$3.06 / 月**（\$3.0576）
    - 補足：上記は Bedrock の推論費用のみであり、実際には Lambda・API Gateway・CloudFront・S3・CloudWatch Logs にも利用量に応じた従量課金が発生する（無料利用枠の適用条件はサービスごとに別途確認が必要）。
- AI ツールを使った箇所と、自分で確かめた範囲：
  - AI ツール（Antigravity）を使った箇所：ローカル Mac への AWS CLI・Terraform 導入、state バケット作成・画面ビルド、`terraform.tfvars` 生成と `plan`/`apply` 実行、未認証 API の `curl` 確認、Lambda ログ取得、リソース一覧整理・月額試算の検算、解答ファイルの作成。
  - 自分で確かめた範囲：AWS SSO のブラウザ認証、変更計画（36 リソース作成・最小権限）の確認と適用承認、公開 URL へのブラウザアクセスと仮パスワードからの初回ログイン・パスワード変更、チャット画面での質問送信と応答の目視確認。
- 気づき・疑問：Terraform で 36 リソースを一括構築できる一方、変更計画で削除や置き換えがないこと・権限が最小限であることを適用前に読む手順が安全運用に不可欠だと分かった。また、推論コストの試算では出力単価が入力単価の 4 倍あるため、今回のように既定の 512 トークン上限まで毎回出力される場合は出力トークン数が月額の大半を占めることも確認できた。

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
- `terraform destroy` の最後の行：`Destroy complete! Resources: 36 destroyed.`
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`（macOS 標準の bash 環境ではスクリプト内の JMESPath クォート解釈でエラーになったため、AWS CLI 経由で全バージョン 13 件とバケットを削除し、S3・Lambda・CloudFront・API Gateway・Cognito の残存リソース 0 件を確認済み）
