---
catalog_title: Computer Use
catalog_description: Gemini モデルを使ってコンピュータのユーザーインターフェースを操作します
catalog_icon: /integrations/assets/gemini-spark.svg
catalog_tags: ["google"]
---
# Gemini を使用した Computer Use ツールセット

<div class="language-support-tag">
  <span class="lst-supported">ADKでサポート</span><span class="lst-python">Python v1.17.0</span><span class="lst-java">Java v1.16.0</span><span class="lst-preview">プレビュー</span>
</div>

Computer Use（コンピュータ操作）ツールセットを使用すると、エージェントはブラウザーなどのコンピュータのユーザーインターフェースを操作してタスクを完了できます。Python サンプルでは、このツールは専用の Gemini モデルと [Playwright](https://playwright.dev/) テストツールを使用して Chromium ブラウザーを制御し、スクリーンショットの撮影、クリック、入力、ナビゲーションによって Web ページを操作します。

Computer Use モデルの詳細については、Gemini API の [Computer Use](https://ai.google.dev/gemini-api/docs/computer-use) または Google Cloud Vertex AI API の [Computer Use](https://cloud.google.com/vertex-ai/generative-ai/docs/computer-use) を参照してください。

!!! example "プレビューリリース"
    Computer Use モデルとツールはプレビューリリースです。詳細については、[リリースステージの説明](https://cloud.google.com/products#product-launch-stages)を参照してください。

## セットアップ

Computer Use ツールセットを使用するには、Playwright とその依存関係（Chromium を含む）をインストールする必要があります。

??? tip "推奨：Python仮想環境の作成とアクティブ化"

    Python仮想環境を作成します。

    ```shell
    python3 -m venv .venv
    ```

    Python仮想環境をアクティブ化します。

    === "Windows CMD"

        ```console
        .venv\Scripts\activate.bat
        ```

    === "Windows PowerShell"

        ```console
        .venv\Scripts\Activate.ps1
        ```

    === "MacOS / Linux"

        ```bash
        source .venv/bin/activate
        ```

Computer Use ツールセットに必要なソフトウェアライブラリをセットアップするには：

1.  Pythonの依存関係をインストールします。
    ```console
    pip install termcolor==3.1.0
    pip install playwright==1.52.0
    pip install browserbase==1.3.0
    pip install rich
    ```
2.  Chromiumブラウザーを含むPlaywrightの依存関係をインストールします。
    ```console
    playwright install-deps chromium
    playwright install chromium
    ```

## ツールの使用

エージェントにツールとして追加して、Computer Use ツールセットを使用します。ツールを設定する際は、エージェントがコンピュータを操作する方法を定義する `BaseComputer` の実装を提供します。Python では `BaseComputer` はクラスであり、Python の例では [computer_use](https://github.com/google/adk-python/blob/main/contributing/samples/multimodal/computer_use/playwright.py) サンプルプロジェクトの `playwright.py` にある `PlaywrightComputer` を使用します。Java では `BaseComputer` はインターフェース（`com.google.adk.tools.computeruse.BaseComputer`）であり、ブラウザーアクションに加えて `screenSize()`、`initialize()`、`close()`、`environment()` メソッドを直接実装します。

=== "Python"

    ```python
    from google.adk import Agent
    from google.adk.tools.computer_use.computer_use_toolset import ComputerUseToolset

    from .playwright import PlaywrightComputer

    root_agent = Agent(
        model='gemini-2.5-computer-use-preview-10-2025',
        name='hello_world_agent',
        description=(
            'computer use agent that can operate a browser on a computer to finish'
            ' user tasks'
        ),
        instruction='you are a computer use agent',
        tools=[
            ComputerUseToolset(computer=PlaywrightComputer(screen_size=(1280, 936)))
        ],
    )
    ```

=== "Java"

    ```java
    import com.google.adk.agents.BaseAgent;
    import com.google.adk.agents.LlmAgent;
    import com.google.adk.tools.computeruse.BaseComputer;
    import com.google.adk.tools.computeruse.ComputerUseToolset;

    // Provide your own BaseComputer implementation
    BaseComputer computer = new MyBrowserComputer(new int[] {1280, 936});

    BaseAgent rootAgent =
        LlmAgent.builder()
            .model("gemini-2.5-computer-use-preview-10-2025")
            .name("hello_world_agent")
            .description(
                "computer use agent that can operate a browser on a computer to finish"
                    + " user tasks")
            .instruction("you are a computer use agent")
            .tools(new ComputerUseToolset(computer))
            .build();
    ```

完全な Python コード例については、[computer_use](https://github.com/google/adk-python/tree/main/contributing/samples/multimodal/computer_use) エージェントサンプルプロジェクトを参照してください。
