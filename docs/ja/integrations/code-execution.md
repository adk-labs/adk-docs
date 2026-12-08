---
catalog_title: コード実行
catalog_description: Gemini モデルを使ってコード実行とデバッグを行います
catalog_icon: /integrations/assets/gemini-spark.svg
catalog_tags: ["code", "google"]
---

# ADK 向け Gemini API コード実行ツール

<div class="language-support-tag">
  <span class="lst-supported">ADKでサポート</span><span class="lst-python">Python v0.1.0</span><span class="lst-java">Java v0.2.0</span><span class="lst-kotlin">Kotlin v1.7.0</span>
</div>

Gemini API のコード実行機能を使うと、モデルは計算、データ操作、小規模スクリプトの実行などのタスクを実行できます。この機能は Gemini 2 以降のモデルで利用可能です。

!!! warning "警告: 1 エージェント 1 ツール制限"

    このツールは、1 つのエージェントインスタンス内で **単独でのみ（他のツールと併用不可）** 使用できます。
    この制限と回避策の詳細は
    [ADK ツールの制限事項](/ja/tools/limitations/#one-tool-one-agent)を参照してください。

## はじめに

次のコード例は、ADK エージェントにおけるこの機能の基本的な実装を示しています:

=== "Python"

    ```py
    --8<-- "examples/python/snippets/tools/built-in-tools/code_execution.py"
    ```

=== "Java"

    ```java
    --8<-- "examples/java/snippets/src/main/java/tools/CodeExecutionAgentApp.java:full_code"
    ```

=== "Kotlin"

    ```kotlin
    --8<-- "examples/kotlin/snippets/tools/built-in-tools/CodeExecutionAgentApp.kt:full_code"
    ```
