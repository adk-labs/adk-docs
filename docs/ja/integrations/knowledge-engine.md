---
catalog_title: Knowledge Engine
catalog_description: ナレッジ エンジンを使用してプライベート データの取得を実行する
catalog_icon: /integrations/assets/agent-platform.svg
catalog_tags: ["data","google"]
---


# ADK 用のナレッジ エンジン ツール

<div class="language-support-tag">
  <span class="lst-supported">ADKでサポート</span><span class="lst-python">Python v0.1.0</span><span class="lst-java">Java v0.2.0</span><span class="lst-kotlin">Kotlin v0.7.0</span>
</div>

`vertex_ai_rag_retrieval` ツールを使用すると、エージェントは Knowledge Engine を使用してプライベートデータを取得できます。

Knowledge Engine でグラウンディング（Grounding）を使用する場合は、事前に RAG コーパスを準備する必要があります。設定方法については [Knowledge Engine ページ](https://cloud.google.com/vertex-ai/generative-ai/docs/rag-engine/rag-quickstart) を参照してください。

!!! warning "警告: エージェントごとの単一ツール制限"

    このツールは、エージェントインスタンス内で**単独でのみ**（他のツールと併用不可）使用できます。
    この制限と回避策の詳細については、
    [ADK ツールの制限事項](/ja/tools/limitations/)を参照してください。

=== "Python"

    ```py
    --8<-- "examples/python/snippets/tools/built-in-tools/rag_engine.py"
    ```

=== "Java"

    ```java
    --8<-- "examples/java/snippets/src/main/java/tools/RagEngineAgent.java:full_code"
    ```

=== "Kotlin"

    ```kotlin
    --8<-- "examples/kotlin/snippets/integrations/RagEngine.kt:full_code"
    ```
