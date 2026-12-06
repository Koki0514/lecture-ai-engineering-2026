# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：36 to add, 0 to change, 0 to destroy.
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
- STEP 4 の `cloudfront_distribution_id`："E358Y8UV8N3CEQ"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-04T09:16:21.731000+00:00 2026/12/04/[$LATEST]ffcb7d436f8d44caa64d9551096a9899 Using model: us.amazon.nova-lite-v1:0
2026-12-04T09:16:22.592000+00:00 2026/12/04/[$LATEST]ffcb7d436f8d44caa64d9551096a9899 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなことをお手伝いできますか？何か質問や話したいことがありましたら、遠慮なくお知らせください。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 6, "outputTokens": 30, "totalTokens": 36, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-04T09:16:22.610000+00:00 2026/12/04/[$LATEST]ffcb7d436f8d44caa64d9551096a9899 REPORT RequestId: 92554c07-6caf-47ba-a7d5-38cd821a9089       Duration: 2683.93 ms    Billed Duration: 3034 ms  Memory Size: 128 MB      Max Memory Used: 90 MB  Init Duration: 349.88 ms
2026-12-04T09:16:32.814000+00:00 2026/12/04/[$LATEST]ffcb7d436f8d44caa64d9551096a9899 Using model: us.amazon.nova-lite-v1:0
2026-12-04T09:16:33.848000+00:00 2026/12/04/[$LATEST]ffcb7d436f8d44caa64d9551096a9899 Bedrock response: {"output": {"message": {"content": [{"text": "申し訳ありませんが、リアルタイムの天気情報を提供することはできません。天気については、お住まいの地域の天気予報をチェックするか、天気予報アプリやウェブサイトをご利用ください。\n\n例えば、日本の場合、ウェザーニュースやtenki.jp、気象庁のウェブサイトなどで最新の天気情報を得ることができます。また、スマートフォンの天気アプリも便利です。\n\nもし、具体的な地域や日付の天気について知りたい場合は、その情報も教えていただければ、一般的な天気の傾向などをお話しすることは可能です。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 49, "outputTokens": 128, "totalTokens": 177, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-04T09:16:33.851000+00:00 2026/12/04/[$LATEST]ffcb7d436f8d44caa64d9551096a9899 REPORT RequestId: e4dde18a-5400-40e3-81f9-1826be13639e       Duration: 1037.17 ms    Billed Duration: 1038 ms  Memory Size: 128 MB      Max Memory Used: 90 MB
```

- 気づき・疑問：
  - 気づき1（IaC による安全なデプロイ）：`terraform plan -out=day7.tfplan` で作成リソース数（36件）や Lambda の設定（`runtime = "python3.14"`、`timeout = 30`、環境変数 `MODEL_ID` など）を事前に確認し、その計画ファイルだけを `apply` する手順により、意図しない削除や設定ミスを防ぎながら複数サービス（CloudFront / S3 / Cognito / API Gateway / Lambda / Bedrock / CloudWatch Logs）を一括構築できる点を実感した。
  - 気づき2（API Gateway での認証と保護）：未認証の `curl` に対して `HTTP/2 401` が返った。API Gateway 側で Cognito トークンを検証して弾く構成になっているため、不正リクエストでバックエンドの Lambda や Bedrock が無駄に呼び出されない設計になっていると分かった。
  - 気づき3（会話履歴によるトークン数の増加）：ログを比較すると、1回目の質問は `inputTokens: 6, outputTokens: 30` だったのに対し、2回目の質問では `inputTokens: 49, outputTokens: 128` に増加していた。過去の会話履歴（`conversationHistory`）が毎回入力に含まれるため、ターン数が増えるほど入力トークン数と推論コストが積み上がることを数値で確認できた。
  

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：発展2
- やったこと：
  - `terraform plan` で差分がないこと（`No changes.`）と、`terraform state list` で全36リソースの構成を確認した。
  - 公開 URL からログインして質問を送り、CloudWatch Logs で動作を確認したうえで、`us.amazon.nova-lite-v1:0` の単価と利用量から月額費用を試算した。

- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：
    - 時刻：`2026-12-06T10:09:56Z`（RequestId：`60eaaba0-14b2-4561-b8ce-508be45b1030`）
    - モデル：`us.amazon.nova-lite-v1:0`
    - トークン数：入力 `13` / 出力 `25`（計 `38`）
    - 実行時間・メモリ：`Duration: 2368.18 ms`（`Billed: 2626 ms`、`Init: 257.33 ms`）、`Max Memory Used: 90 MB / 128 MB`
  - 公開範囲：
    - 画面 URL（CloudFront）は知っていれば開けるが、サインアップは無効で `allowed_emails` 登録者のみログイン可能（S3 の直接公開はブロック済み）。
    - API は Cognito で認証しており、未ログイン時は `401` で拒否されチャットや API 呼び出しはできない。
  - 構成（全36リソースの主な対応）：
    - 画面配信（CloudFront）：`aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website`
    - 画面保存（S3）：`aws_s3_bucket.website`、`aws_s3_object.index_html` / `config_js` / `frontend` 等
    - 認証（Cognito）：`aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]`
    - API 入口（API Gateway）：`aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_authorizer.cognito`、`aws_api_gateway_stage.prod` 等
    - アプリ処理・権限（Lambda / IAM）：`aws_lambda_function.chat`、`aws_iam_role.chat_lambda`、`aws_iam_role_policy.chat_lambda_bedrock`
    - ログ（CloudWatch Logs）：`aws_cloudwatch_log_group.chat_lambda`（別途 state 用 S3 バケット1つ）
  - 月額試算（無料利用枠控除前）：
    - 前提：利用者 100 人 × 1 日 10 回 × 20 日 ＝ 月 20,000 回
    - モデル単価：Amazon Nova Lite（`us-east-1`・Standard 従量料金）入力 `$0.06` / 出力 `$0.24`（100万トークンあたり・無料枠なし）
    - 推論の月額：
      - 1ターン目実測（入力13 / 出力25 tokens）：`20,000 × (13 × $0.06 + 25 × $0.24) / 100万` ＝ `$0.1356`（約 `$0.14 / 月`）
      - 履歴あり実測（演習2回目・入力49 / 出力128 tokens）：`20,000 × (49 × $0.06 + 128 × $0.24) / 100万` ＝ `$0.6732`（約 `$0.67 / 月`）
    - その他サービス（無料枠控除前の概算と無料枠条件）：
      - Lambda（128MB・実測 2.626 秒）：約 `$0.11 / 月`（常時無料枠：月100万回・40万GB-秒）
      - API Gateway（REST API）：約 `$0.07 / 月`（12か月無料枠：月100万回）
      - CloudFront / S3 / Cognito / CloudWatch Logs：数セント〜数十セント未満（CloudFront 月1TB転送、Cognito 月10,000 MAU、CloudWatch 取込5GB等が常時無料）
    - 合計（無料枠控除前）：約 `$0.32 〜 $0.85 / 月` ＋ 微小な配信・ログ費

- AI ツールを使った箇所と、自分で確かめた範囲：
  - AI ツール：リソースと役割の対応整理、単価の整理・月額試算の計算、文章の簡潔化。
  - 自分で確認：`terraform plan` / `state list` / `output` / `aws logs tail` の実行、画面でのログインと質問送信、ログ数値および計算結果の確認。

- 気づき・疑問：
  - シンプルなアプリでも CORS や権限設定を含めると36個のリソースが連携して動いていることが分かった。
  - Nova Lite なら月2万回でも推論費は `$1` 未満だが、会話履歴が増えると入力トークンが積み上がる（1回目 `13` → 2回目 `49`）ため、履歴の制御とモデル単価の把握がコスト管理の要になる。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
  `simplechat/terraform/terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` からより軽量な `us.amazon.nova-micro-v1:0` に変更した（同じ Nova シリーズで権限やコードの変更が不要なため、最小差分でモデル切替の動作を比較する目的）。
- plan の差分（最後の行と、変わるリソース）：
  - 最後の行：`Plan: 0 to add, 1 to change, 0 to destroy.`
  - 変わるリソース：`aws_lambda_function.chat`（`update in-place`）。環境変数 `MODEL_ID` のみ `"us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"` に更新（あわせて出力 `model_id` も更新）。
- 変更の前後の結果（同じ質問での違い）：
  - 変更前（`nova-lite`）：回答「クラウドとは、インターネットを通じて共有されるリソースやサービスを利用できるシステムのことを指します。」／入力 `13`・出力 `25` tokens／`Duration: 2368.18 ms`（ログ上の推論時間 約 `0.81 秒`）
  - 変更後（`nova-micro`）：回答「クラウドは、インターネットを通じて遠隔地で共有・利用できる計算リソースを提供するサービスです。」／入力 `13`・出力 `28` tokens／`Duration: 2517.69 ms`（ログ上の推論時間 約 `0.74 秒`）
  - 違い：ログの `Using model:` が切り替わり、同じ入力に対して表現の異なる簡潔な回答が返った。環境変数更新に伴うコールドスタートで全体の実行時間は微増したが、推論自体の時間はわずかに短縮された。
- 戻し方と、戻した結果：
  `terraform.tfvars` は Git 管理外のため手動で `model_id = "us.amazon.nova-lite-v1:0"` に戻し、`terraform plan -out=day7.tfplan` で `MODEL_ID` のみが元に戻る差分を確認してから `terraform apply day7.tfplan` を実行。`Apply complete! Resources: 0 added, 1 changed, 0 destroyed.` で元のモデルに戻った。

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
  Gemini API（`POST https://generativelanguage.googleapis.com/v1beta/models/gemini-3.5-flash-lite:generateContent`）、モデル `gemini-3.5-flash-lite`
- API の仕様（認証・リクエストとレスポンスの形）：
  - 認証：HTTP ヘッダー `x-goog-api-key` に API キーを指定（Python 標準ライブラリの `urllib.request` で呼び出し）。
  - リクエスト：`contents`（`role` は `user` / `model`、本文は `parts: [{"text": ...}]`）と `generationConfig`（`maxOutputTokens`、`temperature`、`topP`）。画面とのやり取りは `assistant` のままにし、送信時のみ `model` に変換。
  - レスポンス：回答本文は `candidates[0].content.parts[0].text`、トークン数は `usageMetadata` から取得。
- API キーの渡し方：
  AWS CLI で AWS Secrets Manager（`simplechat/gemini-api-key`）に直接保存し、Terraform では `data "aws_secretsmanager_secret"` で ARN のみ参照して Lambda に `secretsmanager:GetSecretValue` 権限と環境変数 `GEMINI_API_KEY_SECRET_ARN` を付与（コード・Git・state に平文を残さない）。Lambda 内では `boto3` で取得しグローバル変数に保持して再利用。
- 観測した失敗と、その原因・修正の根拠：
  実装前に `curl` で最小 1 リクエストを送り、認証ヘッダー・JSON 構造（`contents`/`parts`）・応答形式（`candidates`/`usageMetadata`）を確認してから書き換えたため、デプロイ後の失敗（4xx/5xx）は発生せず初回で疎通した。
- 動作の結果（Lambda のログなど）：
  - 時刻：`2026-12-06T12:32:27Z`（RequestId：`a9071cc5-8183-4918-9ecf-16a93c30be79`）
  - 質問「桃太郎の話を3行で教えて」に対し正常に応答（`finishReason: "STOP"`、`modelVersion: "gemini-3.5-flash-lite"`）
  - トークン数：入力 `9` / 出力 `38`（計 `47`）
  - 実行時間・メモリ：`Duration: 3166.57 ms`（`Billed: 3485 ms`、`Init: 317.45 ms`）、`Max Memory Used: 91 MB / 128 MB`
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：
  `index.py`・`lambda.tf` を `git restore` で戻し、`terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` に戻して適用。
  - plan の最後の行：`Plan: 0 to add, 1 to change, 1 to destroy.`
  - ログの `Using model:`：`Using model: us.amazon.nova-lite-v1:0`

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
  - エラー（5xx／例外）が 0 件であること
  - コールドスタートを除いた応答時間（`Duration`）が Blue の 2 倍を超えないこと
  - 回答が質問に沿っており、途中で切れていないこと（`stopReason` が `end_turn`）
  - 30 回呼び出して Green が 3 件未満なら、追加で 30 回呼び出して判断すること
- 2-1 Green の変更：
  - `terraform.tfvars` の `model_id` を `"us.amazon.nova-lite-v1:0"`（バージョン `1`）から `"us.amazon.nova-micro-v1:0"`（バージョン `2`）へ変更し、`canary_weight = 0.1` で 10% トラフィックを配信。
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
  - エイリアス化：`Plan: 3 to add, 3 to change, 2 to destroy.`
  - カナリア（10% 配信）：`Plan: 0 to add, 2 to change, 0 to destroy.`
  - 切り替え（100%）：`Plan: 0 to add, 1 to change, 0 to destroy.`
  - 切り戻し（バージョン `1` へ）：`Plan: 0 to add, 1 to change, 0 to destroy.`
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
  - 回数：30 回呼び出しでバージョン `1`（Blue）が 25 回、バージョン `2`（Green）が 5 回。
  - ログの違い：`[1]` は `us.amazon.nova-lite-v1:0`、`[2]` は `us.amazon.nova-micro-v1:0` を使用。どちらもエラー 0 件・すべて `stopReason: "end_turn"`。コールドスタート（初回 `Init Duration` あり）を除いた `Duration` は、`[1]` が `453.66〜900.70 ms`、`[2]` が `368.61〜438.44 ms` で Green の方が高速だった。
- 2-1 切り替えたか、切り戻したか、その理由：
  - 事前に決めた基準（エラー 0 件、応答時間が Blue の 2 倍以内、正常完了、サンプル数 3 件以上）をすべて満たしたため、まずバージョン `2` へ全量切り替え（30 回すべて `2` を確認）し、その後手順どおりバージョン `1` へ切り戻した。
- 2-1 切り戻しにかかった時間：
  - `real 0m13.365s`（`user 0m4.222s`、`sys 0m1.022s`）
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
  - `aws lambda update-alias` でエイリアスを直接バージョン `2` に変更した後に `terraform plan` を実行すると、`aws_lambda_alias.live` に `~ function_version = "2" -> "1"` の差分（`Plan: 0 to add, 1 to change, 0 to destroy.`）が検出された。
  - 緊急復旧後は IaC（コード）を唯一の情報源として一致させるべきであり、今回は検証用の手動変更だったため `terraform apply` を実行して実物をコード側のバージョン `"1"` にそろえた。
- 2-2 使った AI と、指示（貼り付け）：
  - 使った AI：GitHub Copilot（Agent モード、`Copilot Fusion (gpt-6-luna)`、自動承認オフ）
  - 指示：
    ```text
    ターミナルで AWS CLI や Terraform を実行する際は、同じコマンド内で `AWS_PROFILE=lecture-practical-ai-engineering` を指定して実行してください。
    simplechat の Lambda を、エイリアス live の重み付けで Blue/Green に切り替える作業を手伝ってください。
    作業するディレクトリは simplechat/terraform です。手順は lectures/07/problem.md の「2-1」と同じです。
    なお、現在の stable_version は "1" で、最新のバージョン番号は "2" まで発行済みです（今回新しく発行されるバージョンは "3" になります）。

    Green の変更：simplechat/lambda/index.py の maxTokens を 512 から 16 に変更する（わざと小さくして、回答が途中で切れる Green にする）
    判断の基準：
    - エラー（5xx / 例外）が 0 件であること
    - コールドスタートを除いた応答時間（Duration）が Blue の 2 倍を超えないこと
    - 回答が途中で切れていないこと（ログの stopReason が max_tokens ではなく end_turn であること）
    - Green の呼び出しが 3 件未満なら追加で 30 回呼び出して判断すること

    次のルールを必ず守ってください。
    - 次の 3 か所では作業を止めて報告し、私が「承認」または指示を書くまで先に進まない
      1. Green を出す terraform apply の前（実行先アカウントの確認、plan の件数、変わるリソース、削除・置き換えの有無を報告する）
      2. カナリアの確認のあと（バージョンごとの回数・エラー・応答時間・stopReason を表にし、切り替えか切り戻しかを理由とともに提案する）
      3. 切り替え（または切り戻し）の terraform apply の前（plan の内容を報告する）
    - terraform apply には、私が承認した plan のファイルだけを渡す。-auto-approve は使わない
    - terraform destroy、terraform state のコマンド、force-unlock、AWS の手動設定変更はしない
    - 変更してよいファイルは simplechat/terraform/terraform.tfvars と simplechat/lambda/index.py だけ
    - アカウント ID・メールアドレス・トークンを報告に書かない
    - 分からないこと、想定と違うことがあれば、推測で進めずに止めて質問する
    ```
- 2-2 ① デプロイの報告と、自分の判断：
  - AI の報告：`simplechat/lambda/index.py` の `maxTokens` を `16` に変更し、`terraform.tfvars` を `stable_version = "1"`、`canary_weight = 0.1` に更新。`Plan: 0 to add, 2 to change, 0 to destroy.`（削除・置き換えなし、機密情報の記載なし）。
  - 自分の判断：変更対象ファイルと plan の差分が指定範囲内であり、破壊的変更がないため適用を承認した。
- 2-2 ② カナリアの状況の報告と、自分の判断：
  - AI の報告：30 回呼び出しで Blue（バージョン `1`）27 回、Green（バージョン `3`）3 回。5xx／例外 0 件、コールドスタート除外の平均応答時間は Blue `666.50 ms`（最大 `1559.06 ms`、26 件）・Green `403.74 ms`（最大 `425.16 ms`、2 件）で 2 倍以内だが、Green 3 件すべて `stopReason` が `max_tokens` で回答が途中で切れているため切り戻しを提案。
  - 自分の判断：`stopReason: max_tokens` により基準を満たさないという分析が妥当なため、切り戻し用 `plan` の作成を承認した。
- 2-2 ③ 切り替えの報告と、自分の判断：
  - AI の報告：切り戻し用 plan（`/tmp/simplechat-rollback.tfplan`）を作成し、`Plan: 0 to add, 1 to change, 0 to destroy`（`aws_lambda_alias.live` の 10% ルーティング削除のみ、削除・置き換えなし）であることを報告。
  - 自分の判断：承認した plan ファイルのみを使うルールが守られ、バージョン `1` への 100% 切り戻しのみだったため適用を承認し、完了を確認した。
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：
  - AI の誤りと対応：カナリア集計時、AWS CLI の成功応答（タブ区切り出力）をスクリプトが誤解析し「30 回すべて CLI エラー」と誤判定したが、推測で進めず作業を停止して読み取り専用の調査許可を求めた。許可後に CloudWatch Logs と照合して集計を修正し、以降はルールどおり完了した。
  - 2-1 との違い：2-1 では自分でコマンド実行・集計・基準照合を行ったのに対し、2-2 では実行と集計を AI に任せ、人間は事前ルールの設計・承認ポイントでの差分確認・`stopReason` などの検証観点のレビューに集中できた。

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済
- `terraform destroy` の最後の行：`Destroy complete! Resources: 37 destroyed.`
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-<ACCOUNT_ID> を削除しました。`
