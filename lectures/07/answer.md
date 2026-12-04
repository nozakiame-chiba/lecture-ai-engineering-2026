# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行： Plan: 36 to add, 0 to change, 0 to destroy.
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
- STEP 4 の `cloudfront_distribution_id`：cloudfront_distribution_id = "E1TCKVBIQET3Y4"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：
```text
2026-12-04T12:36:54.459000+00:00 2026/12/04/[$LATEST]38f3ece2101d4ae084c8dd3a53e77501 Using model: us.amazon.nova-lite-v1:0
2026-12-04T12:36:55.855000+00:00 2026/12/04/[$LATEST]38f3ece2101d4ae084c8dd3a53e77501 Bedrock response: {"output": {"message": {"content": [{"text": "はい、どんな質問でも結構です。例えば、技術的な質問、日常生活のアドバイス、趣味に関する話題、歴史や文化についてなど、様々なトピックについて質問することができます。知りたいことや気になっていることがあれば、遠慮せずに質問してみてください。できる限りお答えします。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 9, "outputTokens": 71, "totalTokens": 80, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-04T12:36:55.859000+00:00 2026/12/04/[$LATEST]38f3ece2101d4ae084c8dd3a53e77501 REPORT RequestId: d865e4b4-ad04-4c43-a941-ade7ee9a0cb1  Duration: 3223.20 ms    Billed Duration: 3575 ms        Memory Size: 128 MB     Max Memory Used: 90 MB        Init Duration: 351.22 ms
2026-12-04T12:37:18.392000+00:00 2026/12/04/[$LATEST]38f3ece2101d4ae084c8dd3a53e77501 Using model: us.amazon.nova-lite-v1:0
2026-12-04T12:37:21.003000+00:00 2026/12/04/[$LATEST]38f3ece2101d4ae084c8dd3a53e77501 Bedrock response: {"output": {"message": {"content": [{"text": "宿題を円滑に進行させるためのヒントをいくつか紹介します。これらは一般的なアドバイスですが、あなたに合わせて調整してみてください。\n\n1. **計画を立てる**: どの課題から始めるか、いつまでに完了させるかを決めます。スケジュールを作成して、各タスクの期限を設定しましょう。\n\n2. **優先順位をつける**: 最も重要なタスクや期限の近いタスクから始めることで、焦りやストレスを減らすことができます。\n\n3. **環境を整える**: 宿題をする場所は、できるだけ静かで、気が散るものが少ない場所を選びましょう。必要に応じて、必要な本や資料をすべて手元に置いておくと良いです。\n\n4. **集中力を保つ**: 1時間程度集中して作業し、その後に短い休憩を取るという方法が効果的です（ポモドーロ・テクニックなど）。\n\n5. **小さなステップに分ける**: 大きな課題を小さな部分に分けて取り組むことで、達成感を得やすくなります。\n\n6. **質問する**: わからないことがある場合は、すぐに教師や友人に質問しましょう。わからないことを放置すると、後で時間がかかる可能性があります。\n\n7. **健康を維持する**: 十分な睡眠を取り、適度な運動をし、バランスの取れた食事を摂ることで、集中力と生産性を高めることができます。\n\n8. **モチベーションを保つ**: 小さな成功を積み重ねることで、モチベーションを維持しましょう。また、好きな音楽を聴いたり、好きなスナックを食べたりするなど、小さなご褒美を設定するのも良いでしょう。\n\nこれらのヒントを試してみて、あなたに合った方法を見つけてください。宿題を効率的に進められるよう、応援しています！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 95, "outputTokens": 421, "totalTokens": 516, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-04T12:37:21.019000+00:00 2026/12/04/[$LATEST]38f3ece2101d4ae084c8dd3a53e77501 REPORT RequestId: afb11e96-3bf7-4a25-9803-6ae90f774c14  Duration: 2626.87 ms    Billed Duration: 2627 ms        Memory Size: 128 MB     Max Memory Used: 90 MB
```

- 気づき・疑問：Terraformを用いることで、AWS上に構築する複数のリソースをコードで一元管理し、変更計画を事前に確認できる点が有用だと感じた。また、認証、APIの受付、アプリケーションの処理、LLMの推論、ログの記録がそれぞれ独立したサービスで構成されていることを理解した。認証なしでAPIにアクセスすると401エラーが返され、アクセス制御が機能していることも確認できた。実際のサービス運用では、利用者数の増加に伴う負荷や費用をどのように監視・制御するのか疑問に感じた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：実装 
- やったこと：基礎課題では、Terraformを用いてAmazon Bedrockを利用したチャットアプリをAWS上にデプロイし、認証、回答生成、ログの記録を確認した。また、ログのトークン数をもとに月額の推論費用を試算した。実装課題では、simplechat/lambda/index.py の最大出力トークン数（maxTokens）を512から64に変更した。TerraformのplanでLambdaのみが更新されることを確認し、applyによる再デプロイを行った。変更前後で同じ質問を送信し、CloudWatch Logsから出力トークン数、実行時間、生成終了理由、回答内容を比較した。その後、設定を512に戻して再デプロイし、正常に復元されたことを確認した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
動作
2026年12月4日21時36分および21時37分（日本時間）にチャットアプリを利用し、us.amazon.nova-lite-v1:0による回答生成を確認した。
1回目入力トークン数9　出力トークン数71　実行時間（ms）3223.20　最大メモリ使用量（MB）90
2回目入力トークン数95　出力トークン数421　実行時間（ms）2626.87　最大メモリ使用量（MB）90

公開範囲
画面自体はURLを知っていれば閲覧できるが、チャット機能を利用できるのは、あらかじめ登録されたメールアドレスで認証された利用者に限られる。新規サインアップは無効化されている。認証なしでAPIにアクセスしたところ、HTTP/2 401が返されることを確認した。

構成
CloudFront：画面の配信（aws_cloudfront_distribution.website）
S3：画面ファイルの保存（aws_s3_bucket.website）
Cognito：利用者の認証（aws_cognito_user_pool.chatbot）
API Gateway：APIの入口（aws_api_gateway_rest_api.chatbot）
Lambda：アプリの処理（aws_lambda_function.chat）
Bedrock：LLMによる回答生成
IAM：Bedrockの呼び出し権限（aws_iam_role_policy.chat_lambda_bedrock）
CloudWatch Logs：ログの保存（aws_cloudwatch_log_group.chat_lambda）

月額試算
利用者100人が1日10回、月20日利用すると仮定し、月間質問数を20,000回とした。
今回のログ2件から、1回当たりの平均入力トークン数を52、平均出力トークン数を246とした。
Amazon Nova Liteの単価は、100万入力トークン当たり0.06ドル、100万出力トークン当たり0.24ドルである。
20,000 × (52 × 0.06 / 1,000,000 + 246 × 0.24 / 1,000,000) = 1.2432ドル/月
したがって、月額の推論費用は約1.24ドルと試算された。無料利用枠は考慮していない。また、Lambda、API Gateway、CloudFront、S3、CloudWatch Logs等の料金は別途発生する。今回の試算は2回の観測結果に基づくため、実際の費用は利用方法や会話履歴の長さによって変動する。

- AI ツールを使った箇所と、自分で確かめた範囲：
ChatGPTを用いて、ログの解釈、Terraformのリソースと各サービスの対応関係の整理、推論費用の試算を行い、その後に自身で内容を確認した。AWSへのデプロイ、チャットアプリの動作、認証なしでのAPIアクセスの結果、Lambdaのログについては、自分で実行して確認した。

- 気づき・疑問：会話を継続すると、それまでの会話履歴も入力に含まれるため、入力トークン数が増加することが分かった。長時間の会話では履歴の保持方法が推論費用に影響すると考えられた。また、Terraformを用いることで、適用前に作成されるリソースや設定内容を確認できる点が有用だと感じた。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：simplechat/lambda/index.py の maxTokens を512から64に変更した。最大出力トークン数の制限が回答内容や実行時間に与える影響を確認するためである。
- plan の差分（最後の行と、変わるリソース）：Plan: 0 to add, 1 to change, 0 to destroy. であった。変更対象は aws_lambda_function.chat のみであり、source_code_hash が変更された。update in-placeによる更新であり、リソースの追加や削除はなかった。applyによるLambdaの更新は7秒で完了し、Apply complete! Resources: 0 added, 1 changed, 0 destroyed. と表示された。
- 変更の前後の結果（同じ質問での違い）：「生成AIを医学教育で活用するメリットを10個挙げ、それぞれ具体的に説明してください。」という同じ質問で比較した。出力トークン数は512から64に減少（87.5%減少）し、Lambdaの実行時間は5698.06 msから3058.99 msに短縮（46.3%短縮）された。最大メモリ使用量は90 MBで変化しなかった。生成終了理由はともに max_tokens であった。変更前は8項目目の途中まで回答されたが、変更後は1項目目の途中で回答が終了した。実行時間と回答の完全性にはトレードオフがあると考えられた。ただし、入力トークン数も547から1091に増加しており、会話履歴等の影響を考慮する必要がある。
- 戻し方と、戻した結果：maxTokens を64から512に戻し、Terraformで再デプロイした。同じ質問を送信した結果、出力トークン数は512、Lambdaの実行時間は6295.01 ms、最大メモリ使用量は90 MBであった。回答は再び8項目目の途中まで生成され、元の設定に戻ったことを確認した。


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
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-[Account No.]-us-east-1 を削除しました。
