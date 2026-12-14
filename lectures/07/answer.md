# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：`Plan: 36 to add, 0 to change, 0 to destroy.`
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

~~~text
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
~~~

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`E16K6UE96I5DYV`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

~~~text
2026-12-07T08:14:19.855000+00:00 2026/12/07/[$LATEST]98ae69dbe67d42f6b49d5b0790cfad60 Using model: us.amazon.nova-lite-v1:0
2026-12-07T08:14:20.617000+00:00 2026/12/07/[$LATEST]98ae69dbe67d42f6b49d5b0790cfad60 Bedrock response: {"output": {"message": {"content": [{"text": "Hello! I'm doing well, thank you for asking. How can I assist you today? If you have any questions or need information on a particular topic, feel free to let me know."}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 6, "outputTokens": 41, "totalTokens": 47, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T08:14:20.636000+00:00 2026/12/07/[$LATEST]98ae69dbe67d42f6b49d5b0790cfad60 REPORT RequestId: 88cb7e50-8448-4689-a5e1-9ac692bfd592       Duration: 2535.41 ms       Billed Duration: 2873 ms        Memory Size: 128 MBMax Memory Used: 90 MB  Init Duration: 336.63 ms
2026-12-07T08:15:06.548000+00:00 2026/12/07/[$LATEST]98ae69dbe67d42f6b49d5b0790cfad60 Using model: us.amazon.nova-lite-v1:0
2026-12-07T08:15:09.207000+00:00 2026/12/07/[$LATEST]98ae69dbe67d42f6b49d5b0790cfad60 Bedrock response: （回答本文は長いため省略） "stopReason": "end_turn", "usage": {"inputTokens": 71, "outputTokens": 357, "totalTokens": 428, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T08:15:09.209000+00:00 2026/12/07/[$LATEST]98ae69dbe67d42f6b49d5b0790cfad60 REPORT RequestId: 40972a95-24e6-4874-a97b-6cac0d0978c0       Duration: 2660.68 ms       Billed Duration: 2661 ms        Memory Size: 128 MBMax Memory Used: 90 MB
~~~

- 気づき・疑問：仮パスワードでのログインが `Incorrect username or password.` で通らず、`aws cognito-idp admin-set-user-password` でパスワードを直接設定してログインした。設定するときは、パスワードの条件（8文字以上・英大文字・英小文字・数字）を満たさないと `InvalidPasswordException` になることも確かめた。また、自分のアカウントの Bedrock がそのまま使えたため、ログに `Switching to the shared Bedrock role` は出なかった。2回目の質問では、1回目の会話も入力に含まれるため、入力トークン数が 6 から 71 に増えていた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎・実装・発展1・発展2（2-1・2-2 まで）
- やったこと：Terraform で simplechat を自分の AWS アカウントにデプロイし、ログイン・回答・ログイン前の 401・Lambda のログを確かめた。ログのトークン数から、推論の月額を試算した。実装では、モデルを Nova Micro に変えて再デプロイし、同じ質問で回答を比べてから Nova Lite に戻した。発展1では、Lambda の LLM の呼び出し先を Bedrock から Gemini API に変え、API キーを Secrets Manager で渡して動作を確かめた。発展2（2-1）では、Lambda のバージョンとエイリアスで Nova Micro の版を 10% だけ流し、基準に照らして切り替えたあと、Terraform と AWS CLI の両方で切り戻した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：2026-12-07 08:14〜08:15（UTC）に 2 回質問した。モデルは `us.amazon.nova-lite-v1:0`。トークン数は 1 回目が入力 6・出力 41、2 回目が入力 71・出力 357。Lambda の実行時間は 1 回目 2535 ms（初回起動 336 ms を含む）、2 回目 2661 ms で、メモリは 128 MB のうち 90 MB を使った。
  - 公開範囲：画面の URL は誰でも開けるが、ログインできるのは `allowed_emails` に書いたアドレスだけで、画面からのサインアップはできない。API はログインで得たトークンが必要で、トークンなしで呼ぶと API Gateway が 401 を返す（Lambda は呼ばれない）。
  - 構成：画面の配信は CloudFront、画面ファイルの保存は S3、認証は Cognito、API の入口は API Gateway、処理は Lambda（`simplechat-chat`）、回答の生成は Bedrock（Nova Lite）、ログは CloudWatch Logs。このほかに、Terraform の state を保存する S3 バケットがある。
  - 月額試算（推論のみ）：
    - 前提：利用者 100 人 × 1 日 10 回 × 20 日 = 20,000 回/月。1 回あたり入力 40 トークン・出力 200 トークン（ログの 2 回の平均。会話が長くなると入力は増える）。
    - 単価：Amazon Nova Lite、入力 $0.06・出力 $0.24（100 万トークンあたり。講義資料の値。料金ページでも確認する）。
    - 計算：入力 20,000 × 40 = 80 万トークン → $0.048、出力 20,000 × 200 = 400 万トークン → $0.96、合計 約 $1.0/月。
    - Lambda・API Gateway・CloudFront・S3・CloudWatch Logs にも利用量に応じた料金がかかるが、この利用量では推論と同じか小さい程度と考えられる（無料利用枠を引く前の金額は未計算）。
- AI ツールを使った箇所と、自分で確かめた範囲：手順書（problem.md）の読み取り、実行するコマンドの案内、ログイン失敗時の対処の提案、answer.md の下書きに AI（Claude）を使った。コマンドの実行、plan の最後の行（作成のみ・36 件）の確認、実行先のアカウント ID の確認、画面でのログインと回答の確認、curl の 401 とログの確認は自分で行った。
- 気づき・疑問：作ったアプリを他の人に使ってもらうには、どこに置くかを選び、公開範囲を決め、公開後も運用と費用の管理を続ける必要があるとわかった。今回は apply の前に plan を読み、作成だけで削除がないことと、Lambda に許可される権限を確かめてから適用したので、何が作られるかを把握したうえで公開できた。推論の費用は想定より小さかったが、会話を続けると入力トークンが増えていくので、長い会話では費用が増える点に注意したい。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：`terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` から `us.amazon.nova-micro-v1:0` に変えた。より安いモデルに変えたとき、回答の質がどう変わるかを確かめるため。Nova Micro は Bedrock の利用権限の範囲内で、API の形（Converse）も同じため、コードは変えずに設定 1 か所で切り替えられる。
- plan の差分（最後の行と、変わるリソース）：`Plan: 0 to add, 1 to change, 0 to destroy.` 変わるのは `aws_lambda_function.chat` の環境変数 `MODEL_ID` だけで、apply の結果は `Apply complete! Resources: 0 added, 1 changed, 0 destroyed.` だった。
- 変更の前後の結果（同じ質問での違い）：「沖縄の県庁所在地の南にある行政区画は？」と、続けて追加の質問（「これだけ？」「ほかには？」）を送った。Nova Micro（08:22〜08:23 UTC）は、那覇市のすぐ南にある豊見城市・糸満市を挙げず、那覇市の北にある嘉手納町を「南に約30km」と答えるなど、誤りが多かった。Nova Lite（08:24〜08:25 UTC）は豊見城市・糸満市・南風原町・八重瀬町・与那原町を挙げ、Micro より正確だったが、八重瀬町の成り立ち（実際は東風平町と具志頭村の合併）や久米島の位置など、まだ誤りがあった。どちらのモデルも、地理の事実はそのまま信じず確かめる必要があると感じた。
- 戻し方と、戻した結果：`model_id` を `us.amazon.nova-lite-v1:0` に戻し、plan（`0 to add, 1 to change, 0 to destroy`）を確かめてから apply した。戻した後の質問で、Lambda のログに `Using model: us.amazon.nova-lite-v1:0` と出ることを確認した。また、apply のたびにログの実行環境の ID が変わっており、設定の変更後は新しい実行環境で動いていることがわかった。

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：Gemini API（`generateContent`）、モデルは `gemini-3.5-flash-lite`（`terraform.tfvars` の `model_id` で指定し、Lambda の環境変数 `MODEL_ID` で渡した）。
- API の仕様（認証・リクエストとレスポンスの形）：
  - 接続：`POST https://generativelanguage.googleapis.com/v1beta/models/<モデル>:generateContent`
  - 認証：ヘッダー `x-goog-api-key` に API キーを付ける（Bedrock は Lambda の実行ロール（IAM）で認証していた）。
  - 入力：会話は `contents` に入れ、役割は `user`・`model`、本文は `parts: [{"text": ...}]`。生成の設定は `generationConfig`（`maxOutputTokens` など）。画面とやりとりする履歴の役割 `assistant` は、Gemini に送るときだけ `model` に変えた。
  - 出力：回答は `candidates[0].content.parts[0].text`、トークン数は `usageMetadata`。
  - 先に Codespaces から `curl` で最小の 1 リクエストを送り、回答と `usageMetadata` が返ることを確かめてから、`index.py` に組み込んだ。HTTP の呼び出しは、追加のパッケージが要らない標準ライブラリの `urllib.request` で書いた。
- API キーの渡し方：Codespaces secret の `GEMINI_API_KEY` を、AWS CLI で Secrets Manager（`simplechat/gemini-api-key`）に保存した。Terraform では `data "aws_secretsmanager_secret"` でシークレットを名前から探し（キーの値は state に入らない）、Lambda の実行ロールにこのシークレットだけを読む `secretsmanager:GetSecretValue` の権限を追加し、環境変数でシークレットの ARN を渡した。`index.py` では、キーを 1 回だけ読んでグローバル変数に入れている。コード・Git・state にはキーを書いていない。
- 観測した失敗と、その原因・修正の根拠：
  - 1 回目の plan では、変わるのが `aws_lambda_function.chat` の `MODEL_ID` だけで、権限の追加がなかった。コードの変更（パッチ）が当たっていなかったためで、このまま apply すると、Bedrock を呼ぶコードに Gemini のモデル名を渡すことになり、回答が失敗する状態だった。`git diff --stat` でコードが変わっていないことを確かめ、変更を当て直してから plan をやり直し、`aws_iam_role_policy.chat_lambda_gemini_secret will be created` と `aws_lambda_function.chat will be updated in-place`（1 to add, 1 to change, 0 to destroy）になることを確かめてから apply した。plan で「変わるはずのものが変わっているか」を読む大切さを実感した。
  - apply 後に質問しても、Lambda のログに何も記録されなかった。ログの最後が apply 前の時刻だったことから、要求が Lambda まで届いていないと判断した。最初のログインから時間が経っていたため、画面からいったんサインアウトして再ログインすると、要求が Lambda に届き、回答が返った。トークンなしの要求は API Gateway で 401 になり Lambda は呼ばれないため、ログに何も残らないことと合っている。
- 動作の結果（Lambda のログなど）：「hola como estas」と送ると、スペイン語で回答が返った。

~~~text
2026-12-07T08:35:42.307000+00:00 2026/12/07/[$LATEST]2af5b637372840f09ba8e4c4ea8acc2d Using model: gemini-3.5-flash-lite
2026-12-07T08:35:43.537000+00:00 2026/12/07/[$LATEST]2af5b637372840f09ba8e4c4ea8acc2d Gemini usage: {"promptTokenCount": 4, "candidatesTokenCount": 27, "totalTokenCount": 31, "promptTokensDetails": [{"modality": "TEXT", "tokenCount": 4}], "serviceTier": "standard"}
~~~

- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：`git restore` で `index.py` と `lambda.tf` を元に戻し、`model_id` を `us.amazon.nova-lite-v1:0` に書き直した。plan は `Plan: 0 to add, 1 to change, 1 to destroy.`（Gemini の権限の削除と Lambda の更新）で、apply 後の `terraform plan` は `No changes.` になった。その後の呼び出しで、ログに `Using model: us.amazon.nova-lite-v1:0` と出ることを確かめた。

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：エラー（`Error` の行）が 0 件、応答時間（コールドスタートの回を除いた `Duration`）が Blue の 2 倍を超えない、回答が質問に沿っている。Green の件数が 3 件未満のときは、もう一度 30 回呼び出してから判断する。
- 2-1 Green の変更：`terraform.tfvars` の `model_id` を `us.amazon.nova-micro-v1:0` に変えた（1 か所だけ）。Blue はバージョン 1（Nova Lite）、Green はバージョン 2（Nova Micro）。
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
  - エイリアス化：`Plan: 3 to add, 3 to change, 2 to destroy.`（エイリアスの作成、API Gateway の呼び出し先とステージの更新、Lambda の `publish` の変更、API Gateway のデプロイと Lambda を呼ぶ許可の置き換え）
  - カナリア（`stable_version = "1"`、`canary_weight = 0.1`）：`Plan: 0 to add, 2 to change, 0 to destroy.`
  - 切り替え（`stable_version = "2"`、`canary_weight = 0`）：`Plan: 0 to add, 1 to change, 0 to destroy.`
  - 切り戻し（`stable_version = "1"`）：`function_version = "2" -> "1"`、`Plan: 0 to add, 1 to change, 0 to destroy.`
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：エイリアス `live` を 60 回呼び、ログで数えた。

| | Blue（v1, Nova Lite） | Green（v2, Nova Micro） |
|---|---|---|
| 回数（コールドスタートの回を除く） | 51 回 | 5 回（含めると 6 回、全体の約 10%） |
| エラー | 0 件 | 0 件 |
| 平均の応答時間 | 618 ms | 378 ms |

  1 回目の 30 回では Green が 2 回しかなく、基準どおり 30 回追加した。ログの `Using model:` の行で、v1 が `us.amazon.nova-lite-v1:0`、v2 が `us.amazon.nova-micro-v1:0` を使っていることを確かめた。なお、`aws lambda invoke --query ExecutedVersion` の集計では、バージョン 2 が答えた回が表示されず、ログの記録と数が合わなかった。そのため、回数はログ（ログストリーム名の `[1]`・`[2]`）で数えた。
- 2-1 切り替えたか、切り戻したか、その理由：基準（エラー 0 件、応答時間が Blue の 2 倍以内、件数 3 件以上）をすべて満たしたので、いったん全体を Green に切り替えた。ログで、切り替え後の 10 回がすべて v2 で動いたことを確かめた。そのあと、手順どおり切り戻しも試した。ただし、カナリアで送ったのは `Hello` だけで、回答の正確さは確かめられていない。実装のときに沖縄の地理を聞いた比較では Nova Micro のほうが誤りが多かったので、実際の運用なら、質問の内容を変えて回答の中身も比べてから判断すべきだと考える。
- 2-1 切り戻しにかかった時間：Terraform（plan と apply）で約 29.5 秒。古いバージョン 1 が残っているので、作り直さずに戻せた。戻した後の 10 回は、すべて v1 で動いた。
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：`aws lambda update-alias` でエイリアスを直接バージョン 2 に変えると、約 1.8 秒で終わった。その後の `terraform plan` では、実物とコードのずれとして `function_version = "2" -> "1"`（`0 to add, 1 to change, 0 to destroy`）が出た。コード（`stable_version = "1"`）に合わせて apply し、`No changes.` になることを確かめた。コードは plan で確かめた内容の記録であり、実物だけを変えたままにすると、次に誰かが apply したときに意図せず戻されてしまうため、コードにそろえた。緊急時に CLI で直接戻した場合も、あとで `terraform.tfvars` を実物に合わせて書き換え、plan が `No changes.` になるようにしておく必要がある。
- 2-2 使った AI と、指示（貼り付け）：Claude Code（クラウドのセッション）。AI が自分の環境で AWS CLI・Terraform を実行し、人は報告を読んで承認した。指示（要約）：「Green の変更は index.py の maxTokens を 512→16 にすること（model_id は Blue と同じ nova-lite に戻す）。判断の基準は、Green のエラーが 0 件、応答時間（コールドスタートを除く中央値）が Blue の 2 倍以下、stopReason が max_tokens でない（回答が途中で切れない）こと。Green が 3 件未満なら 30 回追加する。ルール：①デプロイ前・②カナリア確認後・③切り替え前で止めて報告し、承認まで進まない。apply には承認した plan ファイルだけを渡し、-auto-approve・destroy・state の操作・update-alias は使わない。変更は terraform.tfvars と index.py だけ。commit しない。アカウント ID・メールアドレスは報告に書かない。」
- 2-2 ① デプロイの報告と、自分の判断：AI の報告は「事前の plan は No changes。エイリアス live は v1（Nova Lite）。Green の変更は maxTokens の 1 行と tfvars（model_id を nova-lite、canary_weight = 0.1）。plan は `Plan: 0 to add, 2 to change, 0 to destroy.`（Lambda のコードと MODEL_ID の更新で新しいバージョンができる／エイリアスに routing_config を追加。function_version は "1" のまま）。削除・置き換えなし」。変わるリソースが想定どおりで削除もないため、承認した。適用後、Green はバージョン 3 になった。
- 2-2 ② カナリアの状況の報告と、自分の判断：AI は live を 30 回呼び、Green が 0 件だったため基準どおり 30 回追加した（計 60 回）。報告の表：v1（Blue）は 57 回（ログでは 55 回）・エラー 0・応答時間の中央値 530 ms・stopReason は end_turn 55/55・出力の中央値 50 トークン。v3（Green）は 3 回・エラー 0・中央値 423 ms・stopReason は max_tokens 3/3・出力 16 トークンで、回答は「Hello! How can I assist you today? If you have questions or need information」と途中で切れていた。AI の提案は「エラーと応答時間は基準を満たすが、回答が途中で切れており基準を満たさないため切り戻す」。②・③ は事前に「すべて承認」と伝えていたため、この段階では止めずに AI が切り戻しへ進んだ。あとで報告とログを読み、Green の回答が切れていることを確かめ、切り戻しの判断は正しいと判断した。
- 2-2 ③ 切り替えの報告と、自分の判断：切り戻しとして canary_weight を 0 にし、plan は `Plan: 0 to add, 1 to change, 0 to destroy.`（エイリアスから v3 への 10% の routing_config を消すだけ）。apply は約 6.3 秒。適用後、live の function_version は "1"・routing_config なし、10 回呼んですべて v1、plan は No changes になったことを確認し、完了とした。
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：(1) 人が ②・③ を一括で事前承認したため、人が報告を読む前に AI が適用まで進めた。課題の想定（各段階で人が判断する）から外れており、本来は ② で報告を読んでから承認すべきだった。(2) AI は ③ のあと、個別の承認なしに index.py を元に戻す apply も行った（新しいバージョン 4 ができたが、エイリアスは v1 のまま）。(3) AI の環境には terraform.tfvars がなく、AWS 上の実物から作り直した。そのとき、ファイルの権限（644 と 666）の違いでコードのハッシュが変わることを見つけて合わせ、事前の plan を No changes にしてから作業した。(4) ログを待つコマンドの書き方を誤って一度止めたことと、時間の計測に使ったコマンドがなく apply が一度実行されなかったことがあった（AWS への影響なし）。2-1 との違い：2-1 の自分の判断はエラー件数と応答時間だけで切り替えたが、2-2 では基準に stopReason を入れたため、AI はエラー 0 件でも回答の途中切れを見つけて切り戻しを提案した。また 2-1 と違い、ExecutedVersion にも Green（v3）が表示され、ログの集計とほぼ一致した。手を動かす量は大きく減ったが、何を確かめれば合格かを決めるのは人で、基準が足りないと AI は誤った提案をそのまま通してしまうと感じた。

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：後で行う（予定の時期：最終課題の終了後。発展1で Secrets Manager に保存したシークレットも、そのときに削除する）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
