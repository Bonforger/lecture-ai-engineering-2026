# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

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
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::801829805030:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }

  


```text

```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`："EW00ZAYPEJOE8"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：2026-12-05T13:30:12.870000+00:00 2026/12/05/[$LATEST]04e5e08e99b04f2792c55314adbc8e94 Using model: us.amazon.nova-lite-v1:0
2026-12-05T13:30:16.608000+00:00 2026/12/05/[$LATEST]04e5e08e99b04f2792c55314adbc8e94 Bedrock response: {"output": {"message": {"content": [{"text": "そうですね、天気の良い日は気持ちがいいですよね！日差しが心地よくて、外に出かけたくなります。今日のような天気は、散歩やピクニック、スポーツなど、様々な活動に最適です。何か特別な計画はありますか？"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 9, "outputTokens": 61, "totalTokens": 70, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T13:30:16.611000+00:00 2026/12/05/[$LATEST]04e5e08e99b04f2792c55314adbc8e94 REPORT RequestId: 8fd9e11a-3ada-4eb5-9d32-049a7ba0162b Duration: 5677.19 ms    Billed Duration: 6090 ms        Memory Size: 128 MB     Max Memory Used: 92 MB       Init Duration: 412.04 ms
2026-12-05T13:31:37.329000+00:00 2026/12/05/[$LATEST]04e5e08e99b04f2792c55314adbc8e94 Using model: us.amazon.nova-lite-v1:0
2026-12-05T13:31:39.956000+00:00 2026/12/05/[$LATEST]04e5e08e99b04f2792c55314adbc8e94 Bedrock response: {"output": {"message": {"content": [{"text": "フルマラソンに向けてのトレーニングは、徐々に距離を伸ばしていくことが大切です。3か月後にフルマラソンを完走するためには、徐々に距離を増やしていくことが重要です。一般的なフルマラソンのトレーニング計画では、最終段階で以下のような距離設定が推奨されています：\n\n1. **15週間前**：週に40-50kmを目標に、徐々に距離を伸ばしていく。\n2. **12週間前**：週に50-60kmを目標に、長距離のジョグを週に1回含める。\n3. **8週間前**：週に60-70kmを目標に、週に1回は15-20kmのロングランを行う。\n4. **4週間前**：週に70-80kmを目標に、週に1回は20-25kmのロングランを行う。\n\nフルマラソン本番の2週間前は、距離を少し落として体力を維持し、本番に備えます。また、体調や体重、疲労度によって調整することも大切です。\n\nフルマラソンに向けてのトレーニング計画は、あくまでも目安です。自分の体調に合わせて適宜調整してください。怪我を防ぐためにも、ウォームアップとクールダウンをしっかり行い、ストレッチも忘れずに行いましょう。頑張ってください！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 112, "outputTokens": 339, "totalTokens": 451, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T13:31:39.959000+00:00 2026/12/05/[$LATEST]04e5e08e99b04f2792c55314adbc8e94 REPORT RequestId: 8bc67a1c-8e66-4d16-b644-3928e72d3843 Duration: 2634.72 ms    Billed Duration: 2635 ms        Memory Size: 128 MB     Max Memory Used: 92 MB

```text

```

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 
- やったこと：まずは演習通りに動かしてみた。
- 基礎の記録（動作・公開範囲・構成・月額試算。）：
動作：1回目は入力9／出力61トークン、実行時間約5.68秒、2回目は入力112／出力339トークン、約2.63秒。公開範囲：画面はCloudFrontで配信される。ログインできるのは allowed_emails に登録したアドレスだけ。認証情報なしでAPIを呼ぶことはできない。
構成：画面配信＝CloudFront、画面ファイル保存＝S3、認証＝Cognito、API入口＝API Gateway、アプリ処理＝Lambda、回答生成＝Bedrock、ログ＝CloudWatch Logs
月額試算：20,000 × (9 × 0.15 + 61 × 1.25) ÷ 1,000,000 =1.55 i.55ドル
- AI ツールを使った箇所と、自分で確かめた範囲：
- 気づき・疑問：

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
