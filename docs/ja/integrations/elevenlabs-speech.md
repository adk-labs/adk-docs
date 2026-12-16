---
catalog_title: ElevenLabs Speech
catalog_description: ライブエージェントでリアルタイムの音声認識（STT）と音声合成（TTS）をストリーミングします
catalog_icon: /integrations/assets/elevenlabs.png
catalog_tags: ["connectors"]
---

# ADK 向け ElevenLabs Speech 連携

<div class="language-support-tag">
  <span class="lst-supported">ADKでサポート</span><span class="lst-python">Python v2.14.0</span><span class="lst-preview">実験的機能</span>
</div>

Agent Development Kit（ADK）の `ElevenLabsSTT` クラスと `ElevenLabsTTS` クラスは、
カスケード型ライブ音声エージェントを
[ElevenLabs](https://elevenlabs.io/) 音声モデルに接続します。
[カスケード型ライブアーキテクチャ](/ja/live/architectures/cascade/)において、`ElevenLabsSTT` は
受信したクライアント音声を ElevenLabs Scribe v2 Realtime にストリーミングして音声認識と
音声区間検出（VAD）を実行し、`ElevenLabsTTS` はモデルのテキスト応答を
ElevenLabs 音声合成（TTS）へストリーミングして PCM 音声を生成します。

!!! example "実験的機能"
    `ElevenLabsSTT` および `ElevenLabsTTS` を含む ElevenLabs speech 連携は
    実験的機能です。今後のリリースで API が変更される可能性があるため、
    本番環境では使用しないでください。

ボイスクローン、効果音生成、バッチ文字起こし（transcription）などの ElevenLabs 機能への
ツールベースのアクセスをエージェントに付与する場合は、代わりに
[ADK 向け ElevenLabs Model Context Protocol（MCP）ツール](/ja/integrations/elevenlabs/)
連携を参照してください。

## ユースケース

- **任意のテキストモデルと組み合わせるリアルタイム音声エージェント**: ElevenLabs のストリーミング
  音声認識および音声合成を ADK がサポートする任意のテキスト LLM と組み合わせることで、
  既存のツール、指示（instruction）、ワークフローを変更せずに維持できます。
- **カスタム音声の選択と多言語音声**:
  [ElevenLabs Voice Library](https://elevenlabs.io/app/voice-library) から音声を選択し、
  合成モデルを切り替えることで、レイテンシ、品質、対応言語のバランスを調整できます。
- **ライブ字幕と割り込み（バージイン、barge-in）**: ユーザーが話している間に
  リアルタイムの部分的な文字起こし（partial transcript）を出力し、ユーザーがエージェントに割り込んだ場合は実行中の音声合成をキャンセルします。
- **合成前テキストガードレール**: カスタム `LiveEgress` 変換で `ElevenLabsTTS` を
  ラップし、音声合成が始まる前にストリーミングされたモデルテキストを
  検査またはマスキング（redact）できます。

## 前提条件

- Python 3.11 以降および ADK v2.14.0 以降
- [ElevenLabs アカウント](https://elevenlabs.io/app/sign-up)および
  `ELEVENLABS_API_KEY` 環境変数に設定された
  [ElevenLabs API キー](https://elevenlabs.io/app/settings/api-keys)
- `CascadeLive` の推論器（reasoner）として機能するテキスト LLM 用の認証情報
  （`GOOGLE_API_KEY` の Gemini API キーや Google Cloud 認証情報など）。
  `CascadeLive` は推論器上で標準のテキスト生成を呼び出すため、Gemini Live API への
  アクセス権限は不要です。

## インストール

`elevenlabs` エクストラを指定して ADK をインストールします。これにより、互換性のある
`elevenlabs` SDK バージョン `>=2.22.1,<3` がインストールされます。

```bash
pip install "google-adk[elevenlabs]"
```

エージェントを実行する前に ElevenLabs API キーをエクスポートします。

```bash
export ELEVENLABS_API_KEY="YOUR_ELEVENLABS_API_KEY"
```

## エージェントでの使用

`ElevenLabsSTT` と `ElevenLabsTTS` を `CascadeLive` に渡し、エージェントの
`model` パラメータに割り当てます。`adk web` でエージェントを実行して ADK Web のオーディオボタンをクリックするか、
[`Runner.run_live()`](/ja/live/sessions/#the-run_live-loop) を使用してプログラムから駆動します。

関数ツールを備えたカスケード型音声エージェントを定義します。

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

音声のレイテンシを低減し、より自然な音声合成を行うには、`thinking_level` をサポートする
モデルを使用している場合に `generate_content_config` でモデルの思考レベルを低く保ち、
文末に句読点を付けて略語を書き下すようエージェントに指示してください。
同じエージェントはテキストのみのリクエスト向けに `Runner.run_async()` でも動作し、
その場合は音声変換をバイパスして内部のテキストモデルを直接呼び出します。

### 音声、モデル、VAD 設定のカスタマイズ

`ElevenLabsSTT` と `ElevenLabsTTS` にキーワード引数を渡すことで、音声、
合成モデル、出力サンプルレート、サーバー側 VAD の感度を変更できます。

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

## 利用可能な変換クラス

この連携では、`google.adk.integrations.eleven_labs` から 2 つのストリーム変換クラスが
エクスポートされます。

| クラス | ベースクラス | 説明 |
| --- | --- | --- |
| `ElevenLabsSTT`{ style="white-space: nowrap" } | `LiveIngress`{ style="white-space: nowrap" } | サーバー側 VAD を使用して、WebSocket 経由で 16 ビットモノラル PCM 音声（`audio/pcm` または `audio/l16`）を ElevenLabs Scribe v2 Realtime にストリーミングします。`UserSpeechStarted`、`PartialTranscript`、`UserTurnFinished` イベントを発行します。 |
| `ElevenLabsTTS`{ style="white-space: nowrap" } | `LiveEgress`{ style="white-space: nowrap" } | ストリーミングされた LLM テキストを文単位に分割し、ElevenLabs ストリーミング TTS を介して生（raw）の 16 ビットリトルエンディアン PCM 音声を合成します。`AudioChunk` および `AgentSpokenOutput` イベントを発行し、韻律の連続性のために先行する文のテキストを渡し、割り込み（barge-in）でキャンセルされた場合は合成を停止します。 |

## 設定

環境変数で認証情報を設定し、コンストラクタのキーワード引数で認識または
合成の動作をカスタマイズします。

### 環境変数

`api_key` を直接渡さない限り、次の環境変数を設定してください。

| 変数 | 必須 | 説明 |
| --- | --- | --- |
| `ELEVENLABS_API_KEY`{ style="white-space: nowrap" } | 必須 | `ElevenLabsSTT` および `ElevenLabsTTS` が使用する ElevenLabs API キーです。 |

### `ElevenLabsSTT` オプション

すべてのパラメータはキーワード専用（keyword-only）です。

| オプション | 型 | デフォルト | 説明 |
| --- | --- | --- | --- |
| `model_id`{ style="white-space: nowrap" } | `str` | `"scribe_v2_realtime"`{ style="white-space: nowrap" } | 文字起こしに使用する ElevenLabs Scribe リアルタイムモデル ID です。 |
| `language_code`{ style="white-space: nowrap" } | `str \| None`{ style="white-space: nowrap" } | `None` | オプションの ISO-639-1 または ISO-639-3 言語コードヒントです。 |
| `vad_silence_threshold_secs`{ style="white-space: nowrap" } | `float` | `0.8` | サーバー側 VAD がユーザーターンを確定して終了するまでの無音秒数です。サポート範囲: `0.3` 〜 `3.0`。 |
| `vad_threshold`{ style="white-space: nowrap" } | `float` | `0.4` | 音声区間検出のしきい値です。サポート範囲: `0.1` 〜 `0.9`。 |
| `min_speech_duration_ms`{ style="white-space: nowrap" } | `int` | `100` | VAD 検出のための最小発話時間（ミリ秒）です。 |
| `min_silence_duration_ms`{ style="white-space: nowrap" } | `int` | `100` | VAD 検出のための最小無音時間（ミリ秒）です。 |
| `min_chunk_ms`{ style="white-space: nowrap" } | `int` | `100` | ElevenLabs にチャンクを送信する前にバッファリングする最小音声時間（ミリ秒）です。 |
| `flush_timeout_secs`{ style="white-space: nowrap" } | `float` | `3.0` | 入力音声ストリームを閉じた後、最終確定された文字起こしを待機する秒数です。 |
| `api_key`{ style="white-space: nowrap" } | `str \| None`{ style="white-space: nowrap" } | `None` | 明示的な ElevenLabs API キーの上書き設定です。デフォルトは `ELEVENLABS_API_KEY` です。 |

`ElevenLabsSTT` でサポートされている入力 PCM サンプルレートは、`8000`、`16000`、
`22050`、`24000`、`44100`、`48000` Hz です。`mime_type` に `rate`
パラメータが省略されている場合、`ElevenLabsSTT` はデフォルトの `16000` Hz を使用します。

### `ElevenLabsTTS` オプション

すべてのパラメータはキーワード専用（keyword-only）です。

| オプション | 型 | デフォルト | 説明 |
| --- | --- | --- | --- |
| `voice_id`{ style="white-space: nowrap" } | `str` | `"JBFqnCBsd6RMkjVDRZzb"`{ style="white-space: nowrap" } | 合成に使用する ElevenLabs 音声 ID です。デフォルトは「George」音声です。[ElevenLabs Voice Library](https://elevenlabs.io/app/voice-library) で他の音声を参照できます。 |
| `model_id`{ style="white-space: nowrap" } | `str` | `"eleven_flash_v2_5"`{ style="white-space: nowrap" } | ElevenLabs TTS モデル ID です。その他のサポートされている合成モデルについては、[ElevenLabs モデル概要](https://elevenlabs.io/docs/overview/models)を参照してください。 |
| `sample_rate`{ style="white-space: nowrap" } | `int` | `24000` | 出力 PCM サンプルレート（Hz）です。MIME タイプ `audio/pcm;rate=<sample_rate>` で出力されます。サポート値: `8000`、`16000`、`22050`、`24000`、`32000`、`44100`、`48000`。 |
| `max_sentence_chars`{ style="white-space: nowrap" } | `int` | `240` | 最後の単語境界（スペースがない場合は上限位置）で強制分割する前にバッファリングする最大文字数です。長さベースの分割を無効にするには `0` または負の値を設定します。 |
| `api_key`{ style="white-space: nowrap" } | `str \| None`{ style="white-space: nowrap" } | `None` | 明示的な ElevenLabs API キーの上書き設定です。デフォルトは `ELEVENLABS_API_KEY` です。 |

## 制限事項

- **無音ベースのターン検出**: `ElevenLabsSTT` アダプタはサーバー側
  VAD（`CommitStrategy.VAD`）を使用します。文の途中で長い無音があると、1 つの発話が
  2 つのターンに分割される可能性があり、継続的な背景ノイズがあるとターンが確定しない
  場合があります。音声環境に合わせて `vad_silence_threshold_secs`、`vad_threshold`、
  `min_speech_duration_ms`、`min_silence_duration_ms` を調整してください。
- **正規表現ベースの文分割**: `ElevenLabsTTS` アダプタは次の条件でテキストを分割します。
  ラテン文字の句読点（`.`、`!`、`?`、`…`）の後に任意の引用符や括弧および空白が続く場合、
  CJK 終端文字（`。`、`！`、`？`）の後に任意の閉じ引用符や括弧が続き次の文字が到着した場合、
  改行、または `max_sentence_chars` に達した場合です。`Dr. Smith` のような略語は
  早期分割を引き起こし、正規表現でカバーされていない文字体系の句読点は
  `max_sentence_chars` による分割にフォールバックします。
- **セグメントごとの STT 接続**: 音声セグメントを終了すると Scribe WebSocket
  セッションが閉じられ、次の音声フレームで新しい接続が開かれるため、マイクのオン/オフを
  繰り返すと接続セットアップのレイテンシが追加されます。
- **カスケード型ライブに関する考慮事項**: エコーキャンセラ（AEC）や同期ツール呼び出し中の
  発話回避など、一般的なカスケード型ライブの制限事項については、[カスケード型
  アーキテクチャ](/ja/live/architectures/cascade/#considerations-and-limitations)を参照してください。

## 追加リソース

- [カスケード型アーキテクチャガイド](/ja/live/architectures/cascade/)
- [ADK 向け ElevenLabs MCP ツール](/ja/integrations/elevenlabs/)
- [カスケード型ライブサンプル（Python）](https://github.com/google/adk-python/tree/main/contributing/samples/live/cascade)
- [カスケード型 ElevenLabs サンプル README](https://github.com/google/adk-python/blob/main/contributing/samples/live/cascade/README_elevenlabs.md)
- [ElevenLabs モデル概要](https://elevenlabs.io/docs/overview/models)
- [ElevenLabs Scribe Realtime サーバー側ストリーミング](https://elevenlabs.io/docs/eleven-api/guides/how-to/speech-to-text/realtime/server-side-streaming)
- [ElevenLabs ストリーミング音声合成 API](https://elevenlabs.io/docs/api-reference/text-to-speech/stream)
- [PyPI の google-adk](https://pypi.org/project/google-adk/)
