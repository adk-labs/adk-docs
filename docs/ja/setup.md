# ADK のセットアップと最初のエージェント構築

Agents CLI をインストールし、そのワークフロースキルに従ってユーザーと一緒に Agent Development Kit (ADK) エージェントを構築します。

## 1. Agents CLI のインストール

`google-agents-cli-*` スキルがすでに読み込まれている場合は、ステップ 2 に進んでください。

セットアップで何が行われるかをユーザーに説明してください。このコマンドは、マシン上のすべてのコーディングエージェントに `agents-cli` コマンドと 7 つのスキルをインストールし、既存のモデル認証情報（Google Cloud または Gemini API キー）を確認します。そのまま実行するか、`--dry-run` でコマンドを先に出力するか、あるいは `--workspace` でスキルをこのプロジェクト内に限定して保持するかを確認し、回答を待ってください。
詳細: https://google.github.io/agents-cli/guide/security/

```shell
uvx google-agents-cli setup
```

`uvx` が見つからない場合は、uv をインストールする前にユーザーに確認してください:
https://docs.astral.sh/uv/getting-started/installation/

## 2. ワークフロースキルに従う

`google-agents-cli-workflow` の `SKILL.md`（`setup` の最終行に出力されているか、ステップ 1 をスキップした場合はすでに読み込み済み）を読み、このセッションでその手順に従ってください。別の `google-agents-cli-*` スキルが参照されている場合は、同じディレクトリからそのスキルの `SKILL.md` を読んでください。

- ADK を使用して構築してください。
- ユーザーに提示する選択肢の 1 つとして ADK の言語を含めてください: Python、Go、または TypeScript、Java、Kotlin 向けの実験的 Agents CLI テンプレート。
