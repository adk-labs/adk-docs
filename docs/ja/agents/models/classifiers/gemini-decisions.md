# ADK で Gemini Decisions API を使用する

<div class="language-support-tag">
  <span class="lst-supported">ADKでサポート</span><span class="lst-python">Python v2.16.0</span><span class="lst-preview">実験的</span>
</div>

Agent Development Kit（ADK）で構築されたエージェントアプリケーションでは、サポートチケットを適切なチームにルーティングする、データを変更する前にツール呼び出しをチェックする、顧客リクエストの緊急度をスコアリングするなど、固定の結果セットから構造化された意思決定を行う必要がよくあります。こうしたチェックのために生成モデルへテキスト生成を指示する代わりに、専用の意思決定モデルを使用できます。

Gemini Decisions API 分類器を使用すると、エージェントは単一のリクエストで入力に関する 1 つ以上の型付き質問を評価し、出力トークンを生成せずに校正された（calibrated）確率を返すことができます。`BaseClassifier` インターフェースを実装しているため、直接呼び出したり、ワークフローの `ClassifierNode` で使用したり、ツールコールバック内で実行したりでき、周囲のコードを変更せずに他の分類器と入れ替えることができます。

!!! warning "分類器を唯一のセーフガードとして使用しないでください"

    確率的分類は信頼できるセキュリティ境界ではありません。破壊的な操作やセキュリティ上機密性の高い操作では、分類器のチェックと決定論的な認可制御またはユーザー確認を組み合わせてください。

!!! example "実験的機能"

    Gemini Decisions API 分類器機能は実験的リリースです。制限事項がある場合や、リリース間でインターフェースが変更される場合があり、本番環境での使用は推奨されません。

## はじめに

分類器を実行する前に、環境変数に Gemini API キーを設定します。

```bash
export GOOGLE_API_KEY="your-api-key"
```

`google-adk` 以外の追加パッケージをインストールする必要はありません。次の例のように、`GeminiDecisionsClassifier` のインスタンスを作成し、入力と型付き質問を `classify()` に渡します。

=== "Python"

    ```python
    import asyncio

    from google.adk.labs.classifiers import Choice
    from google.adk.labs.classifiers import ChoiceAnswer
    from google.adk.labs.classifiers import GeminiDecisionsClassifier
    from google.adk.labs.classifiers import RefusalAnswer


    async def main() -> None:
      classifier = GeminiDecisionsClassifier()

      response = await classifier.classify(
          input='I was charged twice for my subscription this month.',
          questions={
              'team': Choice(
                  instructions='Which team should handle this support ticket?',
                  criteria={
                      'billing': 'Invoices, refunds, or subscription charges',
                      'technical': 'Bugs, errors, outages, or API problems',
                  },
              ),
          },
      )

      answer = response.answers['team']
      if isinstance(answer, RefusalAnswer):
        print('The input was blocked; escalate for human review.')
      elif isinstance(answer, ChoiceAnswer):
        print(f'Choice: {answer.choice}')
        print(f'Probabilities: {answer.probabilities}')
        print(f'Confidence: {answer.confidence}')


    asyncio.run(main())
    ```

`questions` のキーは任意の名前であり、分類器は `response.answers` に同じ名前で結果を返します。`Choice` 質問の場合、`criteria` のキーがモデルが選択できるラベルになります。Decisions モデルは質問名を参照しないため、すべての質問に `instructions` が必須です。

## 質問の設計と回答の評価

`classify()` を呼び出すと、分類器は入力とすべての質問を単一のリクエストで `gemini-decision-1` モデルに送信し、返されたすべての回答を各質問スキーマに対して検証します。Decisions API は単一のリクエストですべての質問を評価し、生成テキストの代わりに校正された確率分布を返します。エージェントアプリケーションで分類器がどれだけ確実に動作するかは、適切な質問タイプの選択、安全性による拒否とエラーの処理、アーキテクチャ内での分類器の配置という 3 つの設計判断によって決まります。

### 適切な質問タイプを選択する

ADK Python では、`google.adk.labs.classifiers` に 3 つの型付き質問クラスが用意されています。アプリケーションが行う意思決定に一致するタイプを選択してください。

| 質問タイプ | 回答タイプ | 使用場面 | 主な回答フィールド |
| :--- | :--- | :--- | :--- |
| `Choice` | `ChoiceAnswer` | 相互に排他的な 2 つ以上のカテゴリから 1 つのラベルを選択する場合に使用します。 | `choice`（最も可能性の高いラベル）、`probabilities`（各ラベルとその確率のマップ）、`confidence` |
| `Binary` | `BinaryAnswer` | はい／いいえの命題が真である確率を推定する場合に使用します。 | `probability`（命題が真である確率、`0` から `1`）、`confidence` |
| `Score` | `ScoreAnswer` | `0` から始まる 2 つ以上の順序付きルーブリックレベル上で入力を評価する場合に使用します。 | `score`（確率加重期待レベル）、`probabilities`（整数レベルインデックスと確率のマップ）、`confidence` |

拒否以外のすべての回答（`ChoiceAnswer`、`BinaryAnswer`、`ScoreAnswer`）には、勝者となった結果の確率を表す `0` から `1` の `confidence` 値も含まれます。これは `Choice` では選択されたラベルの確率、`Score` では最も可能性の高いレベルの確率、`Binary` では `max(p, 1 - p)` です。`confidence` または `probability` のしきい値を使用して、自動的にアクションを実行するタイミングと、フォールバックまたは人間のレビュアーへエスカレーションするタイミングを決定してください。

質問を作成する際は、次のガイドラインに従ってください。

*   **すべての質問に明確な `instructions` を指定する:** 指示を任意にできる `google.adk.labs.classifiers` の他の分類器とは異なり、`GeminiDecisionsClassifier` はすべての質問で `instructions` を必須とし、いずれかの質問で省略された場合は `ValueError` を送出します。
*   **各基準を簡潔に記述する:** `Choice` の場合、各ラベルを適用条件の短い説明にマッピングするか、ラベル自体で意味が明確な場合は `None` を指定します。`Binary` の場合、任意の `criteria` フィールドを使用して真とみなす条件を定義します。`Score` の場合、`0` から始まるレベルごとの説明を順序付きリストとして渡します。
*   **必要に応じて構造化データを渡す:** `input` および質問の `instructions` や `criteria` はプレーンテキストまたは JSON オブジェクト／配列を受け取り、分類器はリクエスト送信前にこれらを JSON テキストとしてシリアライズします。

### 拒否とエラーを処理する

入力の安全フィルタによってリクエストがブロックされた場合、分類器は例外を送出する代わりにすべての質問に対して `RefusalAnswer` を返します。型固有のフィールドを読み取る前に `RefusalAnswer` かどうかを確認し、エージェントがフェイルクローズ（fail-closed）するか、フォールバックパスへリクエストをルーティングできるようにしてください。

=== "Python"

    ```python
    from google.adk.labs.classifiers import ChoiceAnswer
    from google.adk.labs.classifiers import RefusalAnswer

    answer = response.answers['team']
    if isinstance(answer, RefusalAnswer):
      # Input was blocked by safety filters; escalate instead of proceeding.
      route_to_human()
    elif (
        isinstance(answer, ChoiceAnswer)
        and answer.confidence is not None
        and answer.confidence >= 0.8
    ):
      route_to_team(answer.choice)
    else:
      # Low confidence; request manual triage.
      route_to_human()
    ```

無効な入力、API の失敗、またはレスポンスの不一致がある場合、`classify()` は信頼できない回答を返すのではなく例外を送出します。

*   **無効な入力または設定:** API キーが設定されていない、`questions` が空である、質問に `instructions` がない、あるいはマルチモーダル入力に未サポートのパートや MIME タイプのないメディアパートが含まれている場合、リクエストを送信する前に `ValueError` を送出します。
*   **API エラー:** Decisions API が入力ブロックコード以外の HTTP エラーを返した場合、`RuntimeError` を送出します。エラーメッセージには HTTP ステータスコードとレスポンスボディの先頭が含まれており、リクエストが API 制限を超えたかどうかを確認できます。
*   **レスポンスの不一致:** API が回答を省略した、誤った回答タイプを返した、未知のラベルを返した、または範囲外のスコアや確率を返した場合、`ValueError` を送出します。
*   **トランスポートエラーとリトライ:** `GeminiDecisionsClassifier` クラスには組み込みのリトライロジックがなく、`httpx` のネットワークエラーやタイムアウトエラーは `RuntimeError` ではなくそのまま伝播します。

### ワークフローまたはコールバックに分類器を配置する

アプリケーションコードで単独の意思決定が必要な場合は `GeminiDecisionsClassifier` を直接使用するか、`BaseClassifier` を受け取る ADK Python コンポーネントに渡します。

*   **ワークフローのルーティング:** `ClassifierNode` を使用すると、LLM を呼び出さずに `Choice` ラベルまたは `Binary` しきい値に基づいてグラフワークフローを分岐できます。
*   **ツール安全ゲート:** `before_tool_callback` から分類器を呼び出し、リスクの高いツール呼び出しが実行される前にブロックするか、ユーザー確認を要求します。

どちらのパターンも `BaseClassifier` に依存しているため、ルーティングやコールバックのコードを書き換えることなく、`LlmClassifier` などの他の分類器でプロトタイピングしたりフォールバックしたりできます。

## 高度な応用

以下のパターンでは、複数の質問をまとめて実行する方法、マルチモーダルコンテンツを分類する方法、グラフワークフローをルーティングする方法、リスクの高いツール呼び出しをゲーティングする方法、会話コンテキストを含める方法を説明します。

### 1 回のリクエストで複数の質問をする

1 回の `classify()` 呼び出しで `Choice`、`Score`、`Binary` の質問を組み合わせることができます。分類器は入力を 1 回だけ含めて単一の HTTP リクエストですべての質問をまとめて送信するため、質問ごとに往復通信を行う必要がありません。

=== "Python"

    ```python
    from google.adk.labs.classifiers import Binary
    from google.adk.labs.classifiers import Choice
    from google.adk.labs.classifiers import GeminiDecisionsClassifier
    from google.adk.labs.classifiers import Score

    classifier = GeminiDecisionsClassifier()


    async def triage_ticket(ticket_text: str):
      return await classifier.classify(
          input=ticket_text,
          questions={
              'team': Choice(
                  instructions='Which team should handle this ticket?',
                  criteria={
                      'billing': 'Charges and refunds',
                      'technical': 'Bugs and outages',
                  },
              ),
              'urgency': Score(
                  instructions='How urgent is this ticket?',
                  criteria=[
                      'Can wait',
                      'Needs an answer today',
                      'Production is down',
                  ],
              ),
              'angry': Binary(instructions='Is the customer angry?'),
          },
      )
    ```

### 画像、音声、動画、ドキュメントを分類する

テキストとあわせてマルチモーダルコンテンツを分類するには、`types.Content` オブジェクトを `input` として渡します。分類器はテキストパートをテキストブロックに変換し、`types.Part.from_bytes` で作成したインラインデータパートや `types.Part.from_uri` で作成したファイル URI パートを、MIME タイプのプレフィックスに基づいて `image`、`audio`、`video`、または `document` ブロックに変換します。thought パートは自動的にスキップされます。

=== "Python"

    ```python
    from google.adk.labs.classifiers import Binary
    from google.adk.labs.classifiers import GeminiDecisionsClassifier
    from google.genai import types

    classifier = GeminiDecisionsClassifier()


    async def check_return_photo(image_path: str):
      with open(image_path, 'rb') as f:
        image_bytes = f.read()

      return await classifier.classify(
          input=types.Content(
              role='user',
              parts=[
                  types.Part.from_text(
                      text='Customer photo for return request #8821.'
                  ),
                  types.Part.from_bytes(
                      data=image_bytes,
                      mime_type='image/jpeg',
                  ),
              ],
          ),
          questions={
              'damaged': Binary(
                  instructions=(
                      'Does the photo show physical damage to the device? '
                      'Ignore the packaging.'
                  ),
              ),
          },
      )
    ```

`mime_type` には常に実際のメディア形式を設定してください。分類器はインラインバイト列を Base64 エンコードし、ファイル URI としては Gemini Files API URI または公開／署名付き HTTPS URL を受け付けます。

### `ClassifierNode` でグラフワークフローをルーティングする

`Choice` または `Binary` の質問に基づいてグラフワークフローをルーティングするには、`GeminiDecisionsClassifier` を `ClassifierNode` に渡します。ノードは後続ノードが元のデータを受け取れるように入力を変更せずそのまま出力として渡し、オプションで `answer_key` の下に完全な回答をセッション状態へ保存します。分類器が `RefusalAnswer` を返した場合は `WorkflowDataError` を送出します。

=== "Python"

    ```python
    from google.adk import Agent
    from google.adk import Event
    from google.adk import Workflow
    from google.adk.labs.classifiers import Binary
    from google.adk.labs.classifiers import Choice
    from google.adk.labs.classifiers import ClassifierNode
    from google.adk.labs.classifiers import GeminiDecisionsClassifier

    classifier = GeminiDecisionsClassifier()

    triage = ClassifierNode(
        name='triage',
        classifier=classifier,
        question=Choice(
            instructions='Which team should handle this support ticket?',
            criteria={
                'billing': 'Invoices, refunds, or subscription charges',
                'technical': 'Bugs, errors, outages, or API problems',
            },
        ),
        answer_key='triage_answer',
    )

    is_urgent = ClassifierNode(
        name='is_urgent',
        classifier=classifier,
        question=Binary(
            instructions='Does this ticket report a production outage?',
        ),
        threshold=0.7,
        answer_key='urgency_answer',
    )

    billing_agent = Agent(
        name='billing_agent',
        instruction='Reply to this billing ticket.',
    )


    def page_oncall(node_input: str):
      yield Event(message=f'Paged the on-call engineer: {node_input}')


    def eng_queue(node_input: str):
      yield Event(message=f'Filed in the engineering queue: {node_input}')


    root_agent = Workflow(
        name='support_triage',
        edges=[
            ('START', triage),
            (triage, {'billing': billing_agent, 'technical': is_urgent}),
            (is_urgent, {True: page_oncall, False: eng_queue}),
        ],
    )
    ```

2 つの分類器ノードを連鎖させた実行可能な完全なワークフローについては、[`classifier_node` サンプル](https://github.com/google/adk-python/tree/main/contributing/samples/workflows/classifier_node)を参照してください。

### コールバックでリスクの高いツール呼び出しをゲーティングする

`before_tool_callback` 内で `GeminiDecisionsClassifier` を呼び出し、各ツール呼び出しが実行される前に評価できます。ツール名と引数を JSON オブジェクトとして渡し、分類器が `RefusalAnswer` を返した場合、またはリスク確率がしきい値以上の場合はフェイルクローズでブロックします。

=== "Python"

    ```python
    from typing import Any

    from google.adk.labs.classifiers import Binary
    from google.adk.labs.classifiers import BinaryAnswer
    from google.adk.labs.classifiers import GeminiDecisionsClassifier
    from google.adk.tools.base_tool import BaseTool
    from google.adk.tools.tool_context import ToolContext

    classifier = GeminiDecisionsClassifier()


    async def gate_risky_tools(
        tool: BaseTool,
        args: dict[str, Any],
        tool_context: ToolContext,
    ) -> dict[str, Any] | None:
      response = await classifier.classify(
          input={'tool': tool.name, 'args': args},
          questions={
              'risky': Binary(
                  instructions='Would this tool call delete or change data?',
              ),
          },
      )
      answer = response.answers['risky']
      if not isinstance(answer, BinaryAnswer) or answer.probability >= 0.5:
        return {
            'error': (
                f'The call to {tool.name} was blocked because it was classified '
                'as risky.'
            )
        }
      return None
    ```

ブロックされた入力では `BinaryAnswer` ではなく `RefusalAnswer` が返されるため、`not isinstance(answer, BinaryAnswer)` をチェックすることで拒否時にも呼び出しがブロックされます。Human-in-the-Loop（HITL）の確認にも対応した完全なコールバックについては、[`classifier_tool_gate` サンプル](https://github.com/google/adk-python/tree/main/contributing/samples/hitl/classifier_tool_gate)を参照してください。

### 以前の会話ターンを含める

分類器はステートレスであり、各 `classify()` 呼び出しに渡された `input` のみを参照します。進行中の会話のコンテキストでユーザーメッセージを分類するには、`{"role": ..., "text": ...}` オブジェクトのリストなど、関連する以前のターンを構造化 JSON として `input` に含めてください。Decisions API は `types.Content` オブジェクトのリストやツール呼び出しを含むパートを受け付けないため、これらを渡さないでください。

## 設定オプション

`GeminiDecisionsClassifier` は以下のフィールドを使用して設定します。

| オプション | 型 | デフォルト | 説明 |
| :--- | :--- | :--- | :--- |
| `model` | `str` | `'gemini-decision-1'` | Decisions モデルの識別子。 |
| `api_key` | `str \| None` | `None` | Gemini API キー。未設定の場合、呼び出しごとに `GOOGLE_API_KEY`、次に `GEMINI_API_KEY` を読み取ります。 |
| `base_url` | `str \| None` | `None` | API のベース URL。`http_client` が設定されている場合はそのベース URL、そうでなければ `https://generativelanguage.googleapis.com` がデフォルトになります。 |
| `timeout` | `float \| None` | `None` | 各リクエストの待機秒数。`http_client` のタイムアウト、または未設定の場合は `30.0` 秒がデフォルトになります。 |
| `http_client` | `httpx.AsyncClient \| None` | `None` | プロキシやカスタムトランスポートを設定したものなど、リクエスト送信用のカスタム `httpx.AsyncClient`。 |

以下の設定動作に留意してください。

*   **遅延 API キー参照と除外:** `api_key` を未設定にした場合、分類器は構築時ではなく `classify()` の呼び出しごとに `GOOGLE_API_KEY`、続いて `GEMINI_API_KEY` を確認するため、シークレットを読み込む前にエージェントをインスタンス化できます。分類器は `model_dump()` および `repr()` の出力から `api_key` を除外します。
*   **接続の再利用とカスタム `http_client`:** デフォルトでは、分類器はイベントループごとに 30 秒タイムアウトの `httpx.AsyncClient` を 1 つ再利用し、`GOOGLE_API_USE_CLIENT_CERTIFICATE=true` かつデフォルトのクライアント証明書ソースが利用可能な場合は `*.googleapis.com` ホストに対してクライアント証明書を提示します。プロキシ、カスタムトランスポート、または TLS 設定を構成するには、独自の `httpx.AsyncClient` を渡してください。分類器は渡されたクライアントをクローズしないため、アプリケーションの終了時にクローズしてください。分類器は `model_dump()` および `repr()` の出力から `http_client` を除外します。

=== "Python"

    ```python
    import httpx
    from google.adk.labs.classifiers import GeminiDecisionsClassifier

    client = httpx.AsyncClient(timeout=10.0)
    classifier = GeminiDecisionsClassifier(http_client=client)
    ```

## 制限事項

`GeminiDecisionsClassifier` には以下の制限事項が適用されます。

*   **Gemini Developer API 専用:** Decisions API は Gemini Developer API でのみ提供されており、Google Cloud Agent Platform では提供されていません。Gemini API キーを指定する必要があります。
*   **指示が必須:** すべての質問で `instructions` を指定する必要があります。`google.adk.labs.classifiers` の他の分類器では、指示は任意として扱われます。
*   **テキストのみの指示と基準:** 分類器は `input` でのみマルチモーダルコンテンツを受け付け、質問の `instructions` や `criteria` では受け付けません。
*   **サポート対象のメディア URI のみ:** メディアはインラインデータ、Gemini Files API URI、または公開／署名付き HTTPS URL として渡してください。Decisions API は Cloud Storage の `gs://` や YouTube URI をサポートしていません。
*   **API リクエスト制限:** Decisions API は、リクエストあたりの質問数、`Choice` あたりのオプション数または `Score` あたりのレベル数、質問名の文字数制限などのリクエスト制限を適用します。API 側でこれらの制限を適用および更新できるため、分類器は少なくとも 1 つの質問が存在することのみを検証し、API 制限エラーは `RuntimeError` として表面化します。
*   **しきい値には評価が必要:** Decisions API が返す確率は校正されていますが、最適なカットオフ値は質問や偽陽性・偽陰性のコストによって異なります。しきい値に依存する前に、評価データセットで検証してください。
*   **トレースおよび使用量メタデータなし:** 分類器は OpenTelemetry スパン、`adk web` トレース、トークン／使用量メタデータを出力せず、`GeminiDecisionsClassifier` では `ClassifierResponse.model_version` は `None` になります。

## 次のステップ

*   [ADK エージェント用の Google Gemini モデル](/ja/agents/models/google-gemini/): ADK で Gemini 認証と標準の生成モデルを設定します。
*   [グラフルート](/ja/graphs/routes/): ADK グラフワークフローで条件付きルーティングがどのように機能するかを学びます。
*   [コールバックの種類](/ja/callbacks/types-of-callbacks/): `before_tool_callback` やその他のライフサイクルフックを使用してエージェントの動作を制御します。
*   [アクションの確認](/ja/tools-custom/confirmation/): 機密性の高いツールを実行する前にユーザーの確認を要求します。
*   [ADK 向け分類器モデル](/ja/agents/models/classifiers/): エージェントで他の分類器モデルを試します。
