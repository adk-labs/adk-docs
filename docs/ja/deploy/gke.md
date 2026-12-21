# Google Kubernetes Engine (GKE) へのデプロイ

<div class="language-support-tag">
  <span class="lst-supported">ADKでサポート</span>
  <span class="lst-python">Python</span>
  <span class="lst-go">Go</span>
</div>

[GKE](https://cloud.google.com/gke)は、Google CloudのマネージドKubernetesサービスです。Kubernetesを使用して、コンテナ化されたアプリケーションをデプロイおよび管理できます。

エージェントをデプロイするには、GKE上で実行されているKubernetesクラスタが必要です。Google Cloudコンソールまたは`gcloud`コマンドラインツールを使用してクラスタを作成できます。

次の例では、シンプルなエージェントをGKEにデプロイする方法を示します。Pythonエージェントは、LLMとして`Gemini Flash`を使用するFastAPIアプリケーションです。Goエージェントは、最小限のコンテナ内でADKランチャーと静的リンクされたバイナリを使用します。環境変数`GOOGLE_GENAI_USE_ENTERPRISE`を使用して、LLMプロバイダーとしてGoogle CloudまたはAI Studioを使用できます。

## 環境変数

[セットアップとインストール](../get-started/installation.md)ガイドで説明されているように、環境変数を設定してください。また、`kubectl`コマンドラインツールもインストールする必要があります。インストール手順は[Google Kubernetes Engineドキュメント](https://cloud.google.com/kubernetes-engine/docs/how-to/cluster-access-for-kubectl)に記載されています。

```bash
export GOOGLE_CLOUD_PROJECT=your-project-id # あなたのGCPプロジェクトID
export GOOGLE_CLOUD_LOCATION=us-central1 # または希望のロケーション
export GOOGLE_GENAI_USE_ENTERPRISE=true # Agent Platformを使用する場合はtrueに設定
export GOOGLE_CLOUD_PROJECT_NUMBER=$(gcloud projects describe --format json $GOOGLE_CLOUD_PROJECT | jq -r ".projectNumber")
```

`jq`がインストールされていない場合は、次のコマンドを使用してプロジェクト番号を取得できます。

```bash
gcloud projects describe $GOOGLE_CLOUD_PROJECT
```

そして、出力からプロジェクト番号をコピーします。

```bash
export GOOGLE_CLOUD_PROJECT_NUMBER=YOUR_PROJECT_NUMBER
```

## APIと権限の有効化

Google Cloudで認証されていることを確認してください（`gcloud auth login`および`gcloud config set project <your-project-id>`）。

プロジェクトで必要なAPIを有効にします。これは`gcloud`コマンドラインツールを使用して行うことができます。

```bash
gcloud services enable \
    container.googleapis.com \
    artifactregistry.googleapis.com \
    cloudbuild.googleapis.com \
    aiplatform.googleapis.com
```

`gcloud builds submit`コマンドで必要とされる、デフォルトのコンピュートエンジンサービスアカウントに必要なロールを付与します。

```bash
ROLES_TO_ASSIGN=(
    "roles/artifactregistry.writer"
    "roles/storage.objectViewer"
    "roles/logging.viewer"
    "roles/logging.logWriter"
)

for ROLE in "${ROLES_TO_ASSIGN[@]}"; do
    gcloud projects add-iam-policy-binding "${GOOGLE_CLOUD_PROJECT}" \
        --member="serviceAccount:${GOOGLE_CLOUD_PROJECT_NUMBER}-compute@developer.gserviceaccount.com" \
        --role="${ROLE}"
done
```

## デプロイペイロード {#payload}

ADKエージェントワークフローをGoogle Cloud GKEにデプロイすると、以下のコンテンツがサービスにアップロードされます。

- ADKエージェントのコード
- ADKエージェントのコードで宣言されているすべての依存関係
- エージェントが使用するADK APIサーバーのコードバージョン

`adk deploy gke`コマンドの`--with_ui`オプションのようなデプロイ設定で指定しない限り、デフォルトのデプロイにはADK Webユーザーインターフェースライブラリは含まれ*ません*。

## デプロイオプション

エージェントをGKEにデプロイするには、**Kubernetesマニフェストを使用して手動でデプロイ**するか、**`adk deploy gke`コマンドを使用して自動でデプロイ**するかのいずれかの方法があります。ご自身のワークフローに最適なアプローチを選択してください。

## オプション1： gcloudとkubectlを使用した手動デプロイ {#option-1-manual-deployment-using-gcloud-and-kubectl}

### GKEクラスタの作成

`gcloud`コマンドラインツールを使用してGKEクラスタを作成できます。この例では、`us-central1`リージョンに`adk-cluster`という名前のAutopilotクラスタを作成します。

!!! note "GKE Standardクラスタを作成する場合"

    [Workload Identity](https://cloud.google.com/kubernetes-engine/docs/how-to/workload-identity)が有効になっていることを確認してください。Workload Identityは、AutoPilotクラスタではデフォルトで有効になっています。

```bash
gcloud container clusters create-auto adk-cluster \
    --location=$GOOGLE_CLOUD_LOCATION \
    --project=$GOOGLE_CLOUD_PROJECT
```

クラスタを作成した後、`kubectl`を使用して接続する必要があります。このコマンドは、`kubectl`が新しいクラスタの認証情報を使用するように設定します。

```bash
gcloud container clusters get-credentials adk-cluster \
    --location=$GOOGLE_CLOUD_LOCATION \
    --project=$GOOGLE_CLOUD_PROJECT
```

### エージェントの作成

[LLMエージェント](../agents/llm-agents.md)ページで定義されている`capital_agent`の例を参照します。

=== "Python"

    プロジェクトファイルを次のように構成してください。

    ```txt
    your-project-directory/
    ├── capital_agent/
    │   ├── __init__.py
    │   └── agent.py       # エージェントコード
    ├── main.py            # FastAPIアプリケーションのエントリーポイント
    ├── requirements.txt   # Pythonの依存関係
    └── Dockerfile         # コンテナのビルド手順
    ```

=== "Go"

    プロジェクトファイルを次のように構成してください。

    ```txt
    your-project-directory/
    ├── main.go       # エージェントコードとランチャーのエントリーポイント
    ├── go.mod        # Goモジュール定義
    ├── go.sum        # Goモジュールチェックサム
    └── Dockerfile    # コンテナのビルド手順
    ```

### コードファイル

=== "Python"

    `your-project-directory/`のルートに以下のファイル（`main.py`, `requirements.txt`, `Dockerfile`, `capital_agent/agent.py`, `capital_agent/__init__.py`）を作成します。

    1. `capital_agent`ディレクトリ内にあるCapital Agentの例です。

        ```python title="capital_agent/agent.py"
        from google.adk.agents import LlmAgent

        # ツール関数を定義
        def get_capital_city(country: str) -> str:
          """指定された国の首都を取得します。"""
          # 実際のロジックに置き換えてください（例：API呼び出し、データベース検索）
          capitals = {"france": "Paris", "japan": "Tokyo", "canada": "Ottawa"}
          return capitals.get(country.lower(), f"Sorry, I don't know the capital of {country}.")

        # エージェントにツールを追加
        capital_agent = LlmAgent(
            model="gemini-flash-latest",
            name="capital_agent", # エージェントの名前
            description="Answers user questions about the capital city of a given country.",
            instruction="""You are an agent that provides the capital city of a country... (previous instruction text)""",
            tools=[get_capital_city] # 関数を直接提供
        )

        # ADKがroot_agentインスタンスを検出します
        root_agent = capital_agent
        ```

        ディレクトリをPythonパッケージとしてマークします。

        ```python title="capital_agent/__init__.py"

        from . import agent
        ```

    2. このファイルは、ADKの`get_fast_api_app()`を使用してFastAPIアプリケーションを設定します。

        ```python title="main.py"
        import os

        import uvicorn
        from fastapi import FastAPI
        from google.adk.cli.fast_api import get_fast_api_app

        # main.pyが配置されているディレクトリを取得
        AGENT_DIR = os.path.dirname(os.path.abspath(__file__))
        # セッションサービスURIの例（例：SQLite）
        # 注: DatabaseSessionService は非同期ドライバーを必要とするため、'sqlite' ではなく 'sqlite+aiosqlite' を使用してください
        SESSION_SERVICE_URI = "sqlite+aiosqlite:///./sessions.db"
        # CORSで許可されるオリジンの例
        ALLOWED_ORIGINS = ["http://localhost", "http://localhost:8080", "*"]
        # Webインターフェースを提供する場合はweb=True、そうでない場合はFalseに設定
        SERVE_WEB_INTERFACE = True

        # FastAPIアプリインスタンスを取得する関数を呼び出す
        # エージェントディレクトリ名（'capital_agent'）がエージェントフォルダと一致することを確認
        app: FastAPI = get_fast_api_app(
            agents_dir=AGENT_DIR,
            session_service_uri=SESSION_SERVICE_URI,
            allow_origins=ALLOWED_ORIGINS,
            web=SERVE_WEB_INTERFACE,
        )

        if __name__ == "__main__":
            # Cloud Runから提供されるPORT環境変数を使用し、デフォルトは8080
            uvicorn.run(app, host="0.0.0.0", port=int(os.environ.get("PORT", 8080)))
        ```

        *注：`agent_dir`を`main.py`があるディレクトリに指定し、Cloud Runとの互換性のために`os.environ.get("PORT", 8080)`を使用します。*

    3. 必要なPythonパッケージをリストアップします。

        ```txt title="requirements.txt"
        google-adk
        # エージェントが必要とするその他の依存関係を追加
        ```

    4. コンテナイメージを定義します。

        ```dockerfile title="Dockerfile"
        FROM python:3.13-slim
        WORKDIR /app

        COPY requirements.txt .
        RUN pip install --no-cache-dir -r requirements.txt

        RUN adduser --disabled-password --gecos "" myuser && \
            chown -R myuser:myuser /app

        COPY . .

        USER myuser

        ENV PATH="/home/myuser/.local/bin:$PATH"

        CMD ["sh", "-c", "uvicorn main:app --host 0.0.0.0 --port $PORT"]
        ```

=== "Go"

    `your-project-directory/`のルートに以下のファイルを作成します。

    1. エージェントを定義し、ADK ランチャーを組み込みます。ランチャーは REST API サーバーと Web インターフェースを起動する `web`、`api`、`webui` サブコマンドを処理します。

        ```go title="main.go"
        package main

        import (
            "context"
            "fmt"
            "log"
            "os"
            "strings"

            "google.golang.org/adk/v2/agent"
            "google.golang.org/adk/v2/agent/llmagent"
            "google.golang.org/adk/v2/cmd/launcher"
            "google.golang.org/adk/v2/cmd/launcher/full"
            "google.golang.org/adk/v2/model/gemini"
            "google.golang.org/adk/v2/tool"
            "google.golang.org/adk/v2/tool/functiontool"
            "google.golang.org/genai"
        )

        type getCapitalCityArgs struct {
            Country string `json:"country" jsonschema:"The country to look up."`
        }

        func getCapitalCity(_ agent.Context, args getCapitalCityArgs) (string, error) {
            capitals := map[string]string{
                "france":  "Paris",
                "japan":   "Tokyo",
                "canada":  "Ottawa",
            }
            capital, ok := capitals[strings.ToLower(args.Country)]
            if !ok {
                return "", fmt.Errorf("capital not found for %s", args.Country)
            }
            return capital, nil
        }

        func main() {
            ctx := context.Background()

            model, err := gemini.NewModel(ctx, "gemini-flash-latest", &genai.ClientConfig{
                APIKey: os.Getenv("GOOGLE_API_KEY"),
            })
            if err != nil {
                log.Fatalf("Failed to create model: %v", err)
            }

            capitalTool, err := functiontool.New(
                functiontool.Config{
                    Name:        "get_capital_city",
                    Description: "Retrieves the capital city for a given country.",
                },
                getCapitalCity,
            )
            if err != nil {
                log.Fatalf("Failed to create tool: %v", err)
            }

            capitalAgent, err := llmagent.New(llmagent.Config{
                Name:        "capital_agent",
                Model:       model,
                Description: "Answers questions about capital cities.",
                Instruction: "You are an agent that provides the capital city of a country.",
                Tools:       []tool.Tool{capitalTool},
            })
            if err != nil {
                log.Fatalf("Failed to create agent: %v", err)
            }

            config := &launcher.Config{
                AgentLoader: agent.NewSingleLoader(capitalAgent),
            }

            l := full.NewLauncher()
            if err = l.Execute(ctx, config, os.Args[1:]); err != nil {
                log.Fatalf("Run failed: %v\n\n%s", err, l.CommandLineSyntax())
            }
        }
        ```

        AI Studio の代わりに Google Cloud を使用する場合は、`genai.ClientConfig` で Google Cloud バックエンドを設定します。

        ```go
        model, err := gemini.NewModel(ctx, "gemini-flash-latest", &genai.ClientConfig{
            Backend:  genai.BackendVertexAI,
            Project:  os.Getenv("GOOGLE_CLOUD_PROJECT"),
            Location: os.Getenv("GOOGLE_CLOUD_LOCATION"),
        })
        ```

    2. コンテナイメージを定義します。Go は自己完結型の静的バイナリにコンパイルされるため、ランタイムの依存関係やパッケージマネージャーを含まない最小限の distroless ベースイメージを使用できます。

        ```dockerfile title="Dockerfile"
        # Stage 1: Build the Go binary
        FROM golang:1.26 AS builder
        WORKDIR /app

        COPY go.mod go.sum ./
        RUN go mod download

        COPY . .
        # Compile a statically linked Linux/amd64 binary
        RUN CGO_ENABLED=0 GOOS=linux GOARCH=amd64 \
            go build -ldflags="-s -w" -o capital_agent .

        # Stage 2: Copy the binary into a minimal runtime image
        FROM gcr.io/distroless/static-debian12
        COPY --from=builder /app/capital_agent /app/capital_agent
        EXPOSE 8080

        # Start the API server and web UI
        CMD ["/app/capital_agent", "web", "-host", "0.0.0.0", "-port", "8080", "api", "webui"]
        ```

!!! note
    `-host 0.0.0.0` フラグを指定すると、Kubernetes Service から到達できるようサーバーがすべてのネットワークインターフェースでリッスンします。ADK Go v2.5.0 以降では、Web ランチャーはデフォルトで `127.0.0.1` のみでリッスンします。ADK Go v2.0.0〜v2.4.0 ではデフォルトですべてのインターフェースでリッスンし、`-host` フラグを受け付けないため、これらのバージョンを使用する場合はこのフラグを削除してください。

    **セキュリティ:** `webui` サブランチャーによって提供される ADK Web インターフェースは開発用であり、公開本番エンドポイントでの使用は意図されていません。

### コンテナイメージのビルド {#build-the-container-image}

コンテナイメージを保存するために、Google Artifact Registryリポジトリを作成する必要があります。これは`gcloud`コマンドラインツールを使用して行うことができます。

```bash
gcloud artifacts repositories create adk-repo \
    --repository-format=docker \
    --location=$GOOGLE_CLOUD_LOCATION \
    --description="ADK repository"
```

コンテナイメージをビルドして Artifact Registry にプッシュします。

=== "Python"

    Cloud Build を使用してソースディレクトリから直接イメージをビルドしてプッシュします。

    ```bash
    gcloud builds submit \
        --tag $GOOGLE_CLOUD_LOCATION-docker.pkg.dev/$GOOGLE_CLOUD_PROJECT/adk-repo/adk-agent:latest \
        --project=$GOOGLE_CLOUD_PROJECT \
        .
    ```

=== "Go"

    マルチステージ `Dockerfile` のビルダーステージ内でコンパイルが行われるため、ローカルに Go ツールチェーンがなくても Cloud Build を使用できます。

    ```bash
    gcloud builds submit \
        --tag $GOOGLE_CLOUD_LOCATION-docker.pkg.dev/$GOOGLE_CLOUD_PROJECT/adk-repo/adk-agent:latest \
        --project=$GOOGLE_CLOUD_PROJECT \
        .
    ```

    すでに Go がインストールされている場合は、ローカルでバイナリをクロスコンパイルし、マルチステージ `Dockerfile` を使わずにより小さなイメージをビルドすることもできます。

    ```bash
    # linux/amd64 向けにクロスコンパイル
    CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -ldflags="-s -w" -o capital_agent .

    # イメージのビルドとプッシュ
    docker build -t $GOOGLE_CLOUD_LOCATION-docker.pkg.dev/$GOOGLE_CLOUD_PROJECT/adk-repo/adk-agent:latest .
    docker push $GOOGLE_CLOUD_LOCATION-docker.pkg.dev/$GOOGLE_CLOUD_PROJECT/adk-repo/adk-agent:latest
    ```

イメージがビルドされ、Artifact Registryにプッシュされたことを確認します。

```bash
gcloud artifacts docker images list \
  $GOOGLE_CLOUD_LOCATION-docker.pkg.dev/$GOOGLE_CLOUD_PROJECT/adk-repo \
  --project=$GOOGLE_CLOUD_PROJECT
```

### Google Cloud 用 Kubernetes サービスアカウントの設定 {#configure-kubernetes-service-account-for-google-cloud}

エージェントがGoogle Cloudを使用する場合、必要な権限を持つKubernetesサービスアカウントを作成する必要があります。この例では、`adk-agent-sa`という名前のサービスアカウントを作成し、`Agent Platform User`ロールにバインドします。

!!! note "AI Studioを使用する場合はスキップ可能"

    AI Studioを使用してAPIキーでモデルにアクセスしている場合は、この手順をスキップできます。

```bash
kubectl create serviceaccount adk-agent-sa
```

```bash
gcloud projects add-iam-policy-binding projects/${GOOGLE_CLOUD_PROJECT} \
    --role=roles/aiplatform.user \
    --member=principal://iam.googleapis.com/projects/${GOOGLE_CLOUD_PROJECT_NUMBER}/locations/global/workloadIdentityPools/${GOOGLE_CLOUD_PROJECT}.svc.id.goog/subject/ns/default/sa/adk-agent-sa \
    --condition=None
```

### Kubernetesマニフェストファイルの作成

プロジェクトディレクトリに`deployment.yaml`という名前のKubernetesデプロイメントマニフェストファイルを作成します。このファイルは、GKE上でアプリケーションをどのようにデプロイするかを定義します。

```yaml title="deployment.yaml"
cat <<  EOF > deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: adk-agent
spec:
  replicas: 1
  selector:
    matchLabels:
      app: adk-agent
  template:
    metadata:
      labels:
        app: adk-agent
    spec:
      serviceAccount: adk-agent-sa
      containers:
      - name: adk-agent
        imagePullPolicy: Always
        image: $GOOGLE_CLOUD_LOCATION-docker.pkg.dev/$GOOGLE_CLOUD_PROJECT/adk-repo/adk-agent:latest
        resources:
          limits:
            memory: "128Mi"
            cpu: "500m"
            ephemeral-storage: "128Mi"
          requests:
            memory: "128Mi"
            cpu: "500m"
            ephemeral-storage: "128Mi"
        ports:
        - containerPort: 8080
        env:
          - name: PORT
            value: "8080"
          - name: GOOGLE_CLOUD_PROJECT
            value: $GOOGLE_CLOUD_PROJECT
          - name: GOOGLE_CLOUD_LOCATION
            value: $GOOGLE_CLOUD_LOCATION
          - name: GOOGLE_GENAI_USE_ENTERPRISE
            value: "$GOOGLE_GENAI_USE_ENTERPRISE"
          # AI Studioを使用する場合は、GOOGLE_GENAI_USE_ENTERPRISEをfalseに設定し、以下を設定します：
          # - name: GOOGLE_API_KEY
          #   value: $GOOGLE_API_KEY
          # エージェントが必要とするその他の環境変数を追加
---
apiVersion: v1
kind: Service
metadata:
  name: adk-agent
spec:
  type: LoadBalancer
  ports:
    - port: 80
      targetPort: 8080
  selector:
    app: adk-agent
EOF
```

### アプリケーションのデプロイ

`kubectl`コマンドラインツールを使用してアプリケーションをデプロイします。このコマンドは、デプロイメントとサービスのマニフェストファイルをGKEクラスタに適用します。

```bash
kubectl apply -f deployment.yaml
```

数分後、以下を使用してデプロイのステータスを確認できます。

```bash
kubectl get pods -l=app=adk-agent
```

このコマンドは、デプロイに関連するポッドを一覧表示します。`Running`ステータスのポッドが表示されるはずです。

ポッドが実行されたら、以下を使用してサービスのステータスを確認できます。

```bash
kubectl get service adk-agent
```

出力に`External IP`が表示された場合、サービスはインターネットからアクセス可能です。外部IPが割り当てられるまで数分かかることがあります。

以下のコマンドを使用して、サービスの外部IPアドレスを取得できます。

```bash
kubectl get svc adk-agent -o=jsonpath='{.status.loadBalancer.ingress[0].ip}'
```

## オプション2： `adk deploy gke`を使用した自動デプロイ

!!! note "Pythonのみ"

    `adk deploy gke`コマンドはPythonでのみ使用できます。Goには同等のCLIコマンドはありません。Goエージェントは、[オプション1](#option-1-manual-deployment-using-gcloud-and-kubectl)で説明されている手動の手順でデプロイする必要があります。

ADKは、GKEデプロイを効率化するためのCLIコマンドを提供しています。これにより、手動でのイメージビルド、Kubernetesマニフェストの作成、Artifact Registryへのプッシュが不要になります。

#### 前提条件

開始する前に、以下が設定されていることを確認してください。

1.  **実行中のGKEクラスタ：** Google Cloud上にアクティブなKubernetesクラスタが必要です。

2.  **必要なCLI：**
    *   **`gcloud` CLI：** Google Cloud CLIがインストールされ、認証され、対象のプロジェクトを使用するように設定されている必要があります。`gcloud auth login`と`gcloud config set project [YOUR_PROJECT_ID]`を実行してください。
    *   **kubectl：** アプリケーションをクラスタにデプロイするために、Kubernetes CLIがインストールされている必要があります。

3.  **有効化されたGoogle Cloud API：** Google Cloudプロジェクトで以下のAPIが有効になっていることを確認してください。
    *   Kubernetes Engine API (`container.googleapis.com`)
    *   Cloud Build API (`cloudbuild.googleapis.com`)
    *   Container Registry API (`containerregistry.googleapis.com`)

4.  **必要なIAM権限：** コマンドを実行するユーザーまたはCompute Engineのデフォルトサービスアカウントには、少なくとも以下のロールが必要です。

   *   **Kubernetes Engineデベロッパー** (`roles/container.developer`): GKEクラスタと対話するため。

   *   **ストレージオブジェクト閲覧者** (`roles/storage.objectViewer`): Cloud Buildが、gcloud builds submitによってアップロードされるCloud Storageバケットからソースコードをダウンロードできるようにするため。

   *   **Artifact Registry Create on Push書き込み担当者** (`roles/artifactregistry.createOnPushWriter`): Cloud BuildがビルドしたコンテナイメージをArtifact Registryにプッシュできるようにするため。このロールは、最初のプッシュ時に必要に応じてArtifact Registry内に特別なgcr.ioリポジトリをオンザフライで作成することも許可します。

   *   **ログ書き込み担当者** (`roles/logging.logWriter`): Cloud BuildがビルドログをCloud Loggingに書き込めるようにするため。

### Google Cloud の Workload Identity 設定 {#configure-workload-identity-for-google-cloud}

エージェントがGoogle Cloudを使用する場合、クラスタで実行されるワークロードにはGemini platform APIを呼び出す権限が必要です。手動パスとは異なり、`adk deploy gke`は`default`ネームスペースの `default` Kubernetesサービスアカウントを使用するマニフェストを生成します。エージェントがGeminiなどのモデルにアクセスできるように、Workload Identityを介してそのサービスアカウントに`Agent Platform User`ロールを付与します。

!!! tip "AI Studioを使用する場合はスキップ可能"

    AI Studioを使用し、APIキーでモデルにアクセスする場合は、この手順をスキップできます。

```bash
gcloud projects add-iam-policy-binding projects/${GOOGLE_CLOUD_PROJECT} \
    --role=roles/aiplatform.user \
    --member=principal://iam.googleapis.com/projects/${GOOGLE_CLOUD_PROJECT_NUMBER}/locations/global/workloadIdentityPools/${GOOGLE_CLOUD_PROJECT}.svc.id.goog/subject/ns/default/sa/default \
    --condition=None
```

Google Cloudプロジェクトを使用している場合にこの手順をスキップすると、エージェントのPodは正常に起動しますが、デプロイを確認する際にモデルへのリクエストが`403 PERMISSION_DENIED`エラーで失敗します。

### `deploy gke` コマンド

このコマンドは、エージェントへのパスと、対象のGKEクラスタを指定するパラメータを受け取ります。

#### 構文

```bash
adk deploy gke [OPTIONS] AGENT_PATH
```

### 引数とオプション

| 引数           | 説明                                                          | 必須 |
| -------------- | ------------------------------------------------------------- | ---- |
| AGENT_PATH     | エージェントのルートディレクトリへのローカルファイルパス。    | はい |
| --project      | GKEクラスタが配置されているGoogle CloudプロジェクトID。          | はい |
| --cluster_name | GKEクラスタの名前。                                           | はい |
| --region       | クラスタのGoogle Cloudリージョン（例：us-central1）。         | はい |
| --service_type | 作成するKubernetesサービスの種類。`ClusterIP`（デフォルト）または`LoadBalancer`を指定できます。 | いいえ |
| --with_ui      | エージェントのバックエンドAPIと付随するフロントエンドユーザーインターフェースの両方をデプロイします。 | いいえ |
| --log_level    | デプロイプロセスのロギングレベルを設定します。オプション：debug, info, warning, error, critical。 | いいえ |

### 動作の仕組み
`adk deploy gke`コマンドを実行すると、ADKは以下のステップを自動的に実行します。

- コンテナ化：エージェントのソースコードからDockerコンテナイメージをビルドします。

- イメージのプッシュ：コンテナイメージにタグを付け、プロジェクトのArtifact Registryにプッシュします。

- マニフェストの生成：必要なKubernetesマニフェストファイル（`Deployment`と`Service`）を動的に生成します。

- クラスタへのデプロイ：これらのマニフェストを指定されたGKEクラスタに適用し、以下の処理をトリガーします。

`Deployment`は、GKEに対してArtifact Registryからコンテナイメージをプルし、1つ以上のポッドで実行するように指示します。

`Service`は、エージェントのための安定したネットワークエンドポイントを作成します。デフォルトはクラスタ内からのみアクセスできる`ClusterIP`サービスです。公開IPアドレスでエージェントをインターネットに公開するには、`--service_type=LoadBalancer`を指定する必要があります。

### 使用例
以下は、`~/agents/multi_tool_agent/`にあるエージェントを`test`という名前のGKEクラスタにデプロイする実践的な例です。

```bash
adk deploy gke \
    --project myproject \
    --cluster_name test \
    --region us-central1 \
    --with_ui \
    --log_level info \
    ~/agents/multi_tool_agent/
```

### デプロイの確認
`adk deploy gke`を使用した場合は、`kubectl`でデプロイを確認します。

1. ポッドの確認：エージェントのポッドが`Running`状態であることを確認します。

```bash
kubectl get pods
```
デフォルトの名前空間に`adk-default-service-name-xxxx-xxxx ... 1/1 Running`のような出力が表示されるはずです。

2. 外部IPの検索：エージェントのサービスの公開IPアドレスを取得します。

```bash
kubectl get service
```

デフォルトでは、サービスのタイプは`ClusterIP`で、`EXTERNAL-IP`は`<none>`です。

```bash
NAME                       TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)   AGE
adk-default-service-name   ClusterIP   10.12.1.2       <none>        80/TCP    2m
```

エージェントをテストするには、ポートフォワーディングを使用できます。

```bash
kubectl port-forward svc/adk-default-service-name 8080:80
```

その後、`http://localhost:8080`でエージェントにアクセスできます。

`--service_type=LoadBalancer`でデプロイした場合、外部IPが割り当てられるまで数分かかることがあります。
`EXTERNAL-IP`が利用可能になったら、そのアドレスにアクセスしてエージェントと対話できます。
![alt text](../assets/agent-gke-deployment.png)

## エージェントのテスト

エージェントがGKEにデプロイされたら、デプロイされたUI（有効な場合）を介して、または`curl`のようなツールを使用してAPIエンドポイントと直接対話できます。デプロイ後に提供されるサービスURLが必要です。

=== "UIテスト"

    ### UIテスト

    UIを有効にしてエージェントをデプロイした場合：

    WebブラウザーでKubernetesのサービスURLにアクセスするだけでエージェントをテストできます。

    ADK dev UIを使用すると、ブラウザーで直接エージェントと対話し、セッションを管理し、実行の詳細を表示できます。

    エージェントが意図したとおりに動作していることを確認するには、次のようにします。

    1. ドロップダウンメニューからエージェントを選択します。
    2. メッセージを入力し、エージェントから期待される応答を受け取ることを確認します。

    予期しない動作が発生した場合は、以下を使用してエージェントのポッドログを確認してください。

    ```bash
    kubectl logs -l app=adk-agent
    ```

=== "APIテスト (curl)"

    ### APIテスト (curl)

    `curl`のようなツールを使用して、エージェントのAPIエンドポイントと対話できます。これは、プログラムによる対話や、UIなしでデプロイした場合に便利です。

    #### アプリケーションURLの設定

    デプロイされたGKEサービスの外部IPアドレスをアプリケーションURLとして設定します。

    ```bash
    export APP_URL=$(kubectl get service adk-agent -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
    ```

    !!! note "Go: API パスプレフィックス"
        Go ADK サーバーはデフォルトですべての REST エンドポイントを `/api` パスプレフィックス配下で提供します。Go デプロイメントをテストする場合は、以下の例の各パスの先頭に `/api` を付けてください。たとえば次のようになります。

        | Python | Go |
        |---|---|
        | `$APP_URL/list-apps` | `$APP_URL/api/list-apps` |
        | `$APP_URL/apps/…` | `$APP_URL/api/apps/…` |
        | `$APP_URL/run_sse` | `$APP_URL/api/run_sse` |

        このプレフィックスは、起動時に `api` サブコマンドの `-path_prefix` フラグで変更できます。たとえば、`CMD ["/app/capital_agent", "web", "-host", "0.0.0.0", "-port", "8080", "api", "-path_prefix", ""]` を指定するとプレフィックスが完全に削除されます。

    #### 利用可能なアプリの一覧表示

    デプロイされたアプリケーション名を確認します。

    ```bash
    curl -X GET $APP_URL/list-apps
    ```

    *(必要に応じて、この出力に基づいて後続のコマンドの`app_name`を調整してください。デフォルトは多くの場合、エージェントのディレクトリ名、例：`capital_agent`です)*。

    #### セッションの作成または更新

    特定のユーザーとセッションの状態を初期化または更新します。`capital_agent`を実際のアプリ名に置き換えてください（異なる場合）。`user_123`と`session_abc`の値は例の識別子であり、希望のユーザーIDとセッションIDに置き換えることができます。

    ```bash
    curl -X POST \
        $APP_URL/apps/capital_agent/users/user_123/sessions/session_abc \
        -H "Content-Type: application/json" \
        -d '{"preferred_language": "English", "visit_count": 5}'
    ```

    #### エージェントの実行

    エージェントにプロンプトを送信します。`capital_agent`をアプリ名に置き換え、必要に応じてユーザー/セッションIDとプロンプトを調整してください。

    !!! note "Go: JSON フィールド名は camelCase です"
        Python ADK REST API は JSON リクエストボディで `snake_case` のフィールド名（例: `app_name`、`user_id`、`new_message`）を使用します。Go ADK REST API は `camelCase`（例: `appName`、`userId`、`newMessage`）を使用するため、デプロイ先の言語に合った形式を使用してください。

    === "Python"

        ```bash
        curl -X POST $APP_URL/run_sse \
            -H "Content-Type: application/json" \
            -d '{
            "app_name": "capital_agent",
            "user_id": "user_123",
            "session_id": "session_abc",
            "new_message": {
                "role": "user",
                "parts": [{
                "text": "What is the capital of Canada?"
                }]
            },
            "streaming": false
            }'
        ```

    === "Go"

        ```bash
        curl -X POST $APP_URL/api/run_sse \
            -H "Content-Type: application/json" \
            -d '{
            "appName": "capital_agent",
            "userId": "user_123",
            "sessionId": "session_abc",
            "newMessage": {
                "role": "user",
                "parts": [{
                "text": "What is the capital of Canada?"
                }]
            },
            "streaming": false
            }'
        ```

    * Server-Sent Events (SSE) を受信したい場合は、`"streaming": true`に設定します。
    * レスポンスには、最終的な回答を含むエージェントの実行イベントが含まれます。

## トラブルシューティング

以下は、エージェントをGKEにデプロイする際に遭遇する可能性のある一般的な問題です。

### Gemini モデルの 403 Permission Denied

これは通常、KubernetesサービスアカウントがGemini platform APIにアクセスするために必要な権限を持っていないことを意味します。[Google Cloud 用 Kubernetes サービスアカウントの設定](#configure-kubernetes-service-account-for-google-cloud)セクションで説明されているように、サービスアカウントを作成し、`Agent Platform User`ロールにバインドしたことを確認してください。`adk deploy gke`でデプロイした場合は、[Google Cloud の Workload Identity 設定](#configure-workload-identity-for-google-cloud)セクションの説明に従って、代わりに`default`サービスアカウントをバインドしてください。AI Studioを使用している場合は、デプロイメントマニフェストに`GOOGLE_API_KEY`環境変数を設定し、それが有効であることを確認してください。

### 404またはNot Foundレスポンス

これは通常、リクエストにエラーがあることを意味します。問題を診断するためにアプリケーションのログを確認してください。

```bash
export POD_NAME=$(kubectl get pod -l app=adk-agent -o jsonpath='{.items[0].metadata.name}')
kubectl logs $POD_NAME
```

### 読み取り専用データベースへの書き込み試行

!!! note "Pythonのみ"
    このエラーは、セッションストレージとしてSQLiteを使用するPythonデプロイメントに適用されます。Goデプロイメントはデフォルトでインメモリセッションサービスを使用するため、この問題の影響を受けません。

UIでセッションIDが作成されず、エージェントがどのメッセージにも応答しないことがあります。これは通常、SQLiteデータベースが読み取り専用であることが原因です。エージェントをローカルで実行した後にコンテナイメージを作成すると、SQLiteデータベースがコンテナにコピーされることで、この問題が発生する可能性があります。その結果、データベースはコンテナ内で読み取り専用になります。

```bash
sqlalchemy.exc.OperationalError: (sqlite3.OperationalError) attempt to write a readonly database
[SQL: UPDATE app_states SET state=?, update_time=CURRENT_TIMESTAMP WHERE app_states.app_name = ?]
```

この問題を解決するには、以下のいずれかの方法があります。

コンテナイメージをビルドする前に、ローカルマシンからSQLiteデータベースファイルを削除します。これにより、コンテナが起動したときに新しいSQLiteデータベースが作成されます。

```bash
rm -f sessions.db
```

または（推奨）、プロジェクトディレクトリに`.dockerignore`ファイルを追加して、SQLiteデータベースがコンテナイメージにコピーされないように除外します。

```txt title=".dockerignore"
sessions.db
```

コンテナイメージをビルドし、アプリケーションを再度デプロイします。

### ログストリーミング権限の不足 `ERROR: (gcloud.builds.submit)`

このエラーは、ビルドログをストリーミングするための十分な権限がない場合、またはVPC-SCセキュリティポリシーがデフォルトのログバケットへのアクセスを制限している場合に発生する可能性があります。

ビルドの進行状況を確認するには、エラーメッセージに表示されているリンクをたどるか、Google CloudコンソールのCloud Buildページに移動してください。

[コンテナイメージのビルド](#build-the-container-image)セクションのコマンドを使用して、イメージがビルドされ、Artifact Registryにプッシュされたことを確認することもできます。

### Live API でサポートされていない Gemini モデル

デプロイされたエージェントにADK Dev UIを使用している場合、テキストベースのチャットは機能しますが、音声（例：マイクボタンのクリック）は失敗します。ポッドログに、モデルが「live apiでサポートされていない」ことを示す`websockets.exceptions.ConnectionClosedError`が表示されることがあります。

このエラーは、エージェントがGemini Live APIをサポートしていないモデル（例の`gemini-flash-latest`など）で構成されているために発生します。Live APIは、オーディオとビデオのリアルタイム双方向ストリーミングに必要です。

## クリーンアップ

GKEクラスタと関連するすべてのリソースを削除するには、以下を実行します。

```bash
gcloud container clusters delete adk-cluster \
    --location=$GOOGLE_CLOUD_LOCATION \
    --project=$GOOGLE_CLOUD_PROJECT
```

Artifact Registryリポジトリを削除するには、以下を実行します。

```bash
gcloud artifacts repositories delete adk-repo \
    --location=$GOOGLE_CLOUD_LOCATION \
    --project=$GOOGLE_CLOUD_PROJECT
```

不要になった場合は、プロジェクトを削除することもできます。これにより、GKEクラスタ、Artifact Registryリポジトリ、その他作成したすべてのリソースを含む、プロジェクトに関連するすべてのリソースが削除されます。

```bash
gcloud projects delete $GOOGLE_CLOUD_PROJECT
```
