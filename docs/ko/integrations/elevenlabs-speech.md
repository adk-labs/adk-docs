---
catalog_title: ElevenLabs Speech
catalog_description: 라이브 에이전트에서 실시간 음성-텍스트 변환(STT) 및 텍스트-음성 변환(TTS)을 스트리밍합니다
catalog_icon: /integrations/assets/elevenlabs.png
catalog_tags: ["connectors"]
---

# ADK용 ElevenLabs Speech 통합

<div class="language-support-tag">
  <span class="lst-supported">ADK에서 지원</span><span class="lst-python">Python v2.14.0</span><span class="lst-preview">실험적 기능</span>
</div>

Agent Development Kit(ADK)의 `ElevenLabsSTT` 및 `ElevenLabsTTS` 클래스는
캐스케이드(cascaded) 라이브 음성 에이전트를
[ElevenLabs](https://elevenlabs.io/) 음성 모델과 연결합니다.
[캐스케이드 라이브 아키텍처](/ko/live/architectures/cascade/)에서 `ElevenLabsSTT`는
수신된 클라이언트 오디오를 ElevenLabs Scribe v2 Realtime으로 스트리밍하여 음성 인식 및
음성 활동 감지(VAD)를 수행하고, `ElevenLabsTTS`는
모델의 텍스트 응답을 ElevenLabs 텍스트-음성 변환(TTS)으로 스트리밍하여 스트리밍 PCM
오디오를 생성합니다.

!!! example "실험적 기능"
    `ElevenLabsSTT` 및 `ElevenLabsTTS`를 포함한 ElevenLabs speech 통합은
    실험적 기능입니다. 향후 릴리스에서 API가 변경될 수 있으므로
    프로덕션 환경에서는 사용하지 마세요.

보이스 클로닝, 효과음 생성, 배치 전사(transcription) 등 ElevenLabs의 기능을
도구 기반으로 에이전트에 제공하려면 대신
[ADK용 ElevenLabs MCP(Model Context Protocol) 도구](/ko/integrations/elevenlabs/)
통합을 참고하세요.

## 사용 사례

- **모든 텍스트 모델과 결합하는 실시간 음성 에이전트**: ElevenLabs의 스트리밍
  음성 인식 및 합성을 ADK에서 지원하는 모든 텍스트 LLM과 결합하여, 기존의
  도구, 지침(instruction), 워크플로를 변경하지 않고 그대로 유지할 수 있습니다.
- **커스텀 음성 선택 및 다국어 음성 지원**:
  [ElevenLabs Voice Library](https://elevenlabs.io/app/voice-library)에서 원하는 음성을 선택하고
  합성 모델을 전환하여 지연 시간(latency), 음질, 지원 언어 범위 간의 균형을 맞출 수 있습니다.
- **실시간 자막 및 끼어들기(바지인, barge-in)**: 사용자가 말하는 동안
  실시간 부분 전사(partial transcript)를 내보내고, 사용자가 에이전트의 말을 끊고 끼어들면 진행 중인 합성을 취소합니다.
- **합성 전 텍스트 가드레일**: 커스텀 `LiveEgress` 변환으로 `ElevenLabsTTS`를
  래핑하여 오디오 합성이 시작되기 전에 스트리밍된 모델 텍스트를
  검사하거나 민감한 정보를 마스킹(redact)할 수 있습니다.

## 사전 준비 사항

- Python 3.11 이상 및 ADK v2.14.0 이상
- [ElevenLabs 계정](https://elevenlabs.io/app/sign-up) 및
  `ELEVENLABS_API_KEY` 환경 변수에 설정된
  [ElevenLabs API 키](https://elevenlabs.io/app/settings/api-keys)
- `CascadeLive` 추론기(reasoner) 역할을 하는 텍스트 LLM용 자격 증명
  (예: `GOOGLE_API_KEY`의 Gemini API 키 또는 Google Cloud 자격 증명).
  `CascadeLive`는 추론기에서 표준 텍스트 생성을 호출하므로 Gemini Live API
  액세스 권한이 필요하지 않습니다.

## 설치

`elevenlabs` 엑스트라(extra)를 포함하여 ADK를 설치합니다. 이를 통해 호환되는
`elevenlabs` SDK 버전 `>=2.22.1,<3`이 함께 설치됩니다.

```bash
pip install "google-adk[elevenlabs]"
```

에이전트를 실행하기 전에 ElevenLabs API 키를 내보냅니다.

```bash
export ELEVENLABS_API_KEY="YOUR_ELEVENLABS_API_KEY"
```

## 에이전트와 함께 사용하기

`ElevenLabsSTT`와 `ElevenLabsTTS`를 `CascadeLive`에 전달하고 이를 에이전트의
`model` 매개변수에 할당합니다. `adk web`으로 에이전트를 실행하고 ADK Web에서 오디오
버튼을 클릭하거나, [`Runner.run_live()`](/ko/live/sessions/#the-run_live-loop)를 사용하여
프로그래밍 방식으로 구동하세요.

함수 도구를 갖춘 캐스케이드 음성 에이전트를 정의합니다.

```python
from google.adk.agents import Agent
from google.adk.integrations.eleven_labs import ElevenLabsSTT, ElevenLabsTTS
from google.adk.live import CascadeLive
from google.genai import types


def convert_temperature(value: float, from_unit: str) -> str:
    """Convert a temperature between Celsius and Fahrenheit."""
    unit = from_unit.strip().lower()
    if unit in ("c", "celsius"):
        converted = value * 9 / 5 + 32
        return (
            f"{value:g} degrees Celsius is {converted:.1f} degrees Fahrenheit."
        )
    if unit in ("f", "fahrenheit"):
        converted = (value - 32) * 5 / 9
        return (
            f"{value:g} degrees Fahrenheit is {converted:.1f} degrees Celsius."
        )
    return f"I can convert Celsius and Fahrenheit, but not {from_unit}."


root_agent = Agent(
    name="elevenlabs_voice_agent",
    model=CascadeLive(
        model="gemini-flash-latest",
        stt=ElevenLabsSTT(),
        tts=ElevenLabsTTS(),
    ),
    instruction=(
        "You are a helpful voice assistant. Keep answers to one or two short "
        "sentences and end every sentence with punctuation. Write numbers, "
        "symbols, and abbreviations as spoken words."
    ),
    tools=[convert_temperature],
    generate_content_config=types.GenerateContentConfig(
        thinking_config=types.ThinkingConfig(
            thinking_level=types.ThinkingLevel.LOW
        ),
    ),
)
```

음성 지연 시간을 줄이고 더 깔끔한 합성을 얻으려면, `thinking_level`을 지원하는
모델을 사용할 때 `generate_content_config`에서 모델의 사고(thinking) 수준을 낮게 유지하고,
에이전트가 문장 끝에 마침표를 찍고 약어를 풀어서 말하도록 지침을 작성하세요.
동일한 에이전트는 `Runner.run_async()`를 통한 텍스트 전용 요청에서도 작동하며,
이 경우 음성 변환 단계를 건너뛰고 내부 텍스트 모델을 직접 호출합니다.

### 음성, 모델 및 VAD 설정 사용자 지정

`ElevenLabsSTT`와 `ElevenLabsTTS`에 키워드 인자를 전달하여 음성,
합성 모델, 출력 샘플레이트 또는 서버 측 VAD 민감도를 변경할 수 있습니다.

```python
from google.adk.agents import Agent
from google.adk.integrations.eleven_labs import ElevenLabsSTT, ElevenLabsTTS
from google.adk.live import CascadeLive

stt = ElevenLabsSTT(
    model_id="scribe_v2_realtime",
    language_code="en",
    vad_silence_threshold_secs=1.0,
    vad_threshold=0.5,
)

tts = ElevenLabsTTS(
    # Replace with any voice ID from the ElevenLabs Voice Library.
    voice_id="JBFqnCBsd6RMkjVDRZzb",
    model_id="eleven_flash_v2_5",
    sample_rate=24000,
)

root_agent = Agent(
    name="elevenlabs_voice_agent",
    model=CascadeLive(
        model="gemini-flash-latest",
        stt=stt,
        tts=tts,
    ),
    instruction=(
        "You are a helpful voice assistant. Keep answers to one or two short "
        "sentences and end every sentence with punctuation. Write numbers, "
        "symbols, and abbreviations as spoken words."
    ),
)
```

## 사용 가능한 변환 클래스

이 통합은 `google.adk.integrations.eleven_labs`에서 두 가지 스트림 변환 클래스를
내보냅니다.

| 클래스 | 기본 클래스 | 설명 |
| --- | --- | --- |
| `ElevenLabsSTT`{ style="white-space: nowrap" } | `LiveIngress`{ style="white-space: nowrap" } | 서버 측 VAD를 사용하여 WebSocket을 통해 16비트 모노 PCM 오디오(`audio/pcm` 또는 `audio/l16`)를 ElevenLabs Scribe v2 Realtime으로 스트리밍합니다. `UserSpeechStarted`, `PartialTranscript`, `UserTurnFinished` 이벤트를 발생시킵니다. |
| `ElevenLabsTTS`{ style="white-space: nowrap" } | `LiveEgress`{ style="white-space: nowrap" } | 스트리밍된 LLM 텍스트를 문장 단위로 분할하고 ElevenLabs 스트리밍 TTS를 통해 16비트 리틀 엔디안 원시(raw) PCM 오디오로 합성합니다. `AudioChunk` 및 `AgentSpokenOutput` 이벤트를 발생시키며, 운율의 연속성을 위해 이전 문장 텍스트를 전달하고, 끼어들기(barge-in)로 취소되면 합성을 중단합니다. |

## 구성

환경 변수로 자격 증명을 구성하고, 생성자 키워드 인자를 사용하여 인식 또는
합성 동작을 사용자 지정할 수 있습니다.

### 환경 변수

`api_key`를 직접 전달하지 않는 한 다음 환경 변수를 설정하세요.

| 변수 | 필수 여부 | 설명 |
| --- | --- | --- |
| `ELEVENLABS_API_KEY`{ style="white-space: nowrap" } | 필수 | `ElevenLabsSTT` 및 `ElevenLabsTTS`에서 사용하는 ElevenLabs API 키입니다. |

### `ElevenLabsSTT` 옵션

모든 매개변수는 키워드 전용(keyword-only)입니다.

| 옵션 | 타입 | 기본값 | 설명 |
| --- | --- | --- | --- |
| `model_id`{ style="white-space: nowrap" } | `str` | `"scribe_v2_realtime"`{ style="white-space: nowrap" } | 전사에 사용되는 ElevenLabs Scribe 실시간 모델 ID입니다. |
| `language_code`{ style="white-space: nowrap" } | `str \| None`{ style="white-space: nowrap" } | `None` | 선택 사항인 ISO-639-1 또는 ISO-639-3 언어 코드 힌트입니다. |
| `vad_silence_threshold_secs`{ style="white-space: nowrap" } | `float` | `0.8` | 서버 측 VAD가 사용자 턴을 커밋하고 종료하기 전까지의 무음 시간(초)입니다. 지원 범위: `0.3` ~ `3.0`. |
| `vad_threshold`{ style="white-space: nowrap" } | `float` | `0.4` | 음성 활동 감지 임계값입니다. 지원 범위: `0.1` ~ `0.9`. |
| `min_speech_duration_ms`{ style="white-space: nowrap" } | `int` | `100` | VAD 감지를 위한 최소 발화 지속 시간(밀리초)입니다. |
| `min_silence_duration_ms`{ style="white-space: nowrap" } | `int` | `100` | VAD 감지를 위한 최소 무음 지속 시간(밀리초)입니다. |
| `min_chunk_ms`{ style="white-space: nowrap" } | `int` | `100` | ElevenLabs로 청크를 전송하기 전에 버퍼링하는 최소 오디오 지속 시간(밀리초)입니다. |
| `flush_timeout_secs`{ style="white-space: nowrap" } | `float` | `3.0` | 입력 오디오 스트림을 닫은 후 최종 확정된 전사 결과를 기다리는 시간(초)입니다. |
| `api_key`{ style="white-space: nowrap" } | `str \| None`{ style="white-space: nowrap" } | `None` | 명시적인 ElevenLabs API 키 재정의 값입니다. 기본값은 `ELEVENLABS_API_KEY`입니다. |

`ElevenLabsSTT`에서 지원하는 입력 PCM 샘플레이트는 `8000`, `16000`,
`22050`, `24000`, `44100`, `48000` Hz입니다. `mime_type`에 `rate`
매개변수가 생략된 경우 `ElevenLabsSTT`는 기본값인 `16000` Hz를 사용합니다.

### `ElevenLabsTTS` 옵션

모든 매개변수는 키워드 전용(keyword-only)입니다.

| 옵션 | 타입 | 기본값 | 설명 |
| --- | --- | --- | --- |
| `voice_id`{ style="white-space: nowrap" } | `str` | `"JBFqnCBsd6RMkjVDRZzb"`{ style="white-space: nowrap" } | 합성에 사용할 ElevenLabs 음성 ID이며, 기본값은 "George" 음성입니다. [ElevenLabs Voice Library](https://elevenlabs.io/app/voice-library)에서 다양한 음성을 탐색할 수 있습니다. |
| `model_id`{ style="white-space: nowrap" } | `str` | `"eleven_flash_v2_5"`{ style="white-space: nowrap" } | ElevenLabs TTS 모델 ID입니다. 지원되는 다른 합성 모델은 [ElevenLabs 모델 개요](https://elevenlabs.io/docs/overview/models)를 참고하세요. |
| `sample_rate`{ style="white-space: nowrap" } | `int` | `24000` | 출력 PCM 샘플레이트(Hz)이며, MIME 타입 `audio/pcm;rate=<sample_rate>`로 방출됩니다. 지원 값: `8000`, `16000`, `22050`, `24000`, `32000`, `44100`, `48000`. |
| `max_sentence_chars`{ style="white-space: nowrap" } | `int` | `240` | 마지막 단어 경계에서 강제로 분할하기 전까지 버퍼링되는 최대 문자 수입니다(공백이 없는 경우 해당 한도에서 분할). 길이 기반 분할을 비활성화하려면 `0` 또는 음수로 설정하세요. |
| `api_key`{ style="white-space: nowrap" } | `str \| None`{ style="white-space: nowrap" } | `None` | 명시적인 ElevenLabs API 키 재정의 값입니다. 기본값은 `ELEVENLABS_API_KEY`입니다. |

## 제한 사항

- **무음 기반 턴 감지**: `ElevenLabsSTT` 어댑터는 서버 측
  VAD(`CommitStrategy.VAD`)를 사용합니다. 문장 중간에 긴 공백이 있으면 하나의 발화가
  두 개의 턴으로 분할될 수 있으며, 지속적인 배경 소음이 있으면 턴이 커밋되지 않을 수
  있습니다. 오디오 환경에 맞게 `vad_silence_threshold_secs`, `vad_threshold`,
  `min_speech_duration_ms`, `min_silence_duration_ms`를 조정하세요.
- **정규식 기반 문장 분할**: `ElevenLabsTTS` 어댑터는 다음 기준으로 텍스트를 분할합니다.
  라틴 문장 부호(`. `, `!`, `?`, `…`) 뒤에 선택적인 따옴표나 괄호 및 공백이 오는 경우,
  한중일(CJK) 종결 부호(`。`, `！`, `？`) 뒤에 선택적인 닫는 따옴표나 괄호가 오고 다음 문자가 도착한 경우,
  줄바꿈 문자, 또는 `max_sentence_chars`에 도달한 경우입니다. `Dr. Smith`와 같은 약어는
  조기 분할을 유발하며, 정규식에 포함되지 않은 문자 체계의 문장 부호는
  `max_sentence_chars` 분할로 폴백됩니다.
- **세그먼트별 STT 연결**: 오디오 세그먼트가 종료되면 Scribe WebSocket 세션이 닫히고,
  다음 오디오 프레임이 들어올 때 새 연결을 열기 때문에 마이크를 반복해서 껐다 켜면
  연결 설정 지연 시간이 추가됩니다.
- **캐스케이드 라이브 고려 사항**: 음향 반향 제거(AEC)나 동기식 도구 호출 중 발화 방지와 같은
  일반적인 캐스케이드 라이브 제한 사항은 [캐스케이드
  아키텍처](/ko/live/architectures/cascade/#considerations-and-limitations)를 참고하세요.

## 추가 리소스

- [캐스케이드 아키텍처 가이드](/ko/live/architectures/cascade/)
- [ADK용 ElevenLabs MCP 도구](/ko/integrations/elevenlabs/)
- [캐스케이드 라이브 샘플 (Python)](https://github.com/google/adk-python/tree/main/contributing/samples/live/cascade)
- [캐스케이드 ElevenLabs 샘플 README](https://github.com/google/adk-python/blob/main/contributing/samples/live/cascade/README_elevenlabs.md)
- [ElevenLabs 모델 개요](https://elevenlabs.io/docs/overview/models)
- [ElevenLabs Scribe Realtime 서버 측 스트리밍](https://elevenlabs.io/docs/eleven-api/guides/how-to/speech-to-text/realtime/server-side-streaming)
- [ElevenLabs 스트리밍 텍스트-음성 변환 API](https://elevenlabs.io/docs/api-reference/text-to-speech/stream)
- [PyPI의 google-adk](https://pypi.org/project/google-adk/)
