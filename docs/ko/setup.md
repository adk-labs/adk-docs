# ADK 설정 및 첫 번째 에이전트 만들기

Agents CLI를 설치한 후, 해당 워크플로 스킬을 따라 사용자와 함께 Agent Development Kit (ADK) 에이전트를 구축합니다.

## 1. Agents CLI 설치

`google-agents-cli-*` 스킬이 이미 로드되어 있다면 2단계로 건너뛰세요.

사용자에게 설정(`setup`)이 수행하는 작업을 안내하세요. 이 명령은 머신의 모든 코딩 에이전트에 `agents-cli` 명령과 7개의 스킬을 설치하고, 기존 모델 자격 증명(Google Cloud 또는 Gemini API 키)이 있는지 확인합니다. 그대로 실행할지, `--dry-run`으로 명령을 먼저 출력할지, 또는 `--workspace`로 스킬을 현재 프로젝트 내에 유지할지 물어보고 답변을 기다리세요.
자세한 내용: https://google.github.io/agents-cli/guide/security/

```shell
uvx google-agents-cli setup
```

`uvx`가 없는 경우, uv를 설치하기 전에 먼저 사용자에게 확인하세요:
https://docs.astral.sh/uv/getting-started/installation/

## 2. 워크플로 스킬 따르기

`google-agents-cli-workflow` `SKILL.md`(`setup`의 마지막 줄에 출력되었거나, 1단계를 건너뛴 경우 이미 로드됨)를 읽고 이 세션에서 지침을 따르세요. 다른 `google-agents-cli-*` 스킬을 가리키는 경우, 같은 디렉터리에서 해당 스킬의 `SKILL.md`를 읽으세요.

- ADK로 빌드하세요.
- 사용자에게 묻는 선택지 중 하나로 ADK 언어를 포함하세요: Python, Go, 또는 TypeScript, Java, Kotlin용 실험적 Agents CLI 템플릿.
