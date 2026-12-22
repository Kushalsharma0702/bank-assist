# Bank Assist: Multilingual Banking & Collections Voice Agent

![Status](https://img.shields.io/badge/status-working%20prototype-orange)
![Python](https://img.shields.io/badge/python-3.11-blue)
![FastAPI](https://img.shields.io/badge/FastAPI-0.104-009688)
![React](https://img.shields.io/badge/React-18-61dafb)
![AWS Bedrock](https://img.shields.io/badge/LLM-Claude%20on%20AWS%20Bedrock-ff9900)

A voice agent for banking and loan-collections conversations. A customer speaks in their own language; the system transcribes the speech, works out what they want, runs the matching workflow, writes a short reply with Claude, and speaks it back in the same language. It also supports full-duplex calls where the customer can interrupt the bot mid-sentence (barge-in).

> **Status: working prototype.** The speech, translation, intent and LLM stages run end to end against live cloud services. It is not connected to any real core-banking or CRM system (see [Known limitations](#known-limitations)).

## What it does

- **Speech in, speech out** in 38 configured locales, including Hindi, Bengali, Gujarati, Kannada, Malayalam, Marathi, Odia, Punjabi, Tamil, Telugu, English and Khmer.
- **Region-aware speech engines.** `region=India` uses Sarvam (`saaras:v3` for STT, `bulbul:v3` for TTS). Any other region uses Azure Speech.
- **Fast intent detection.** A sentence-transformers model (`all-MiniLM-L6-v2`) matches the English translation against example phrases for 17 banking and collections intents using cosine similarity. If confidence is below `0.60`, it falls back to Claude on Bedrock, with a 4 second timeout and a fall back to the cosine result.
- **Workflow engine.** Each intent maps to an action, an `escalate` flag and a `send_paylink` flag, which the response generator and downstream systems can use.
- **Short, spoken-style replies** from Claude on AWS Bedrock, with a collections-aware system prompt (empathy, partial-payment offers, commitment to pay).
- **Full-duplex barge-in** over WebSocket: the microphone stays open while the bot speaks, a voice-activity detector watches for the customer talking over it, and the bot stops and listens.
- **React web client** (`VoiceAssistant` and `ConversationBot` components) that talks to the REST and WebSocket endpoints below.

## Architecture

```mermaid
flowchart TD
    U[Customer audio] --> STT{Region}
    STT -->|India| S1[Sarvam STT]
    STT -->|Other| S2[Azure Speech STT]
    S1 --> T1[Azure Translator<br/>to English]
    S2 --> T1
    T1 --> IR[Semantic intent router<br/>MiniLM cosine, 17 intents]
    IR -->|confidence below 0.60| LLM1[Claude fallback<br/>Bedrock]
    IR --> WF[Workflow engine]
    LLM1 --> WF
    WF --> R[Claude response<br/>Bedrock]
    R --> T2[Azure Translator<br/>to customer language]
    T2 --> TTS{Region}
    TTS -->|India| S3[Sarvam TTS]
    TTS -->|Other| S4[Azure Neural TTS]
    S3 --> O[Spoken reply]
    S4 --> O
```

Request path, as implemented in `backend/core/pipeline_orchestrator.py`:
`Audio → STT → Translate → Intent router → Workflow → Claude response → Translate to native language → TTS → PipelineResult`. Every stage reports its own status and latency in `pipeline_stages`.

### Intents

`GREETING`, `BALANCE`, `STATEMENT`, `CARD_BLOCK`, `TX_DISPUTE`, `KYC_STATUS`, `EMI_DUE`, `FORECLOSURE`, `ADDRESS_CHANGE`, `COLLECTIONS_PTP`, `COLLECTIONS_PAYLINK`, `PAYMENT_DIFFICULTY`, `PARTIAL_PAYMENT`, `FULL_PAYMENT`, `CALLBACK`, `REQUEST_AGENT`, `THANKS`. Defined in `backend/models/intent_models.py`.

### Full-duplex session (`/ws/duplex`)

- The browser streams 16 kHz, 16-bit mono PCM continuously, including while the bot is speaking.
- An **echo gate** stops microphone audio reaching STT while the bot is talking, so the bot does not transcribe itself.
- A **VAD loop** with an adaptive noise floor, a grace period and a sustained-speech requirement decides when the customer really is interrupting. A rolling PCM buffer replays the first words after a barge-in so nothing is lost.
- Claude's reply is streamed and split into phrases so audio starts before the full answer exists. TTS is synthesised in memory and sent as WAV frames, with light SSML humanisation.
- Hang-up phrases ("bye", "end call") and terminal intents (`THANKS`, `REQUEST_AGENT`) end the call.

## API

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/health` | Liveness check |
| `GET` | `/languages` | Configured locales with names and TTS voices |
| `POST` | `/voice-input` | Upload a recorded clip (`file`, plus `language` and `region` query params); returns the full pipeline result |
| `POST` | `/text-input` | Same pipeline without STT (`text`, `language`, `region` in JSON) |
| `GET` | `/audio/{filename}` | Fetch a generated TTS WAV |
| `WS` | `/ws/duplex?language=&output_language=&region=` | Full-duplex voice call with barge-in |
| `WS` | `/ws/conversation` | Turn-based voice call using silence detection |

Interactive docs are served by FastAPI at `/docs` when the backend is running.

`/ws/duplex` messages. Client to server: binary PCM frames, `{"type":"start"}`, `{"type":"playback_done"}`, `{"type":"hangup"}`. Server to client: JSON events (`state`, `partial`, `final`, `intent`, `token`, `sentence`, `tts_stop`, `turn_end`, `ended`, `error`) and binary WAV frames.

## Tech stack

| Layer | Technology |
|---|---|
| API | Python 3.11, FastAPI, Uvicorn, WebSockets, Pydantic |
| Speech | Azure Speech SDK, Sarvam AI (`sarvamai`) |
| Translation | Azure Translator |
| Intent | sentence-transformers (`all-MiniLM-L6-v2`), cosine similarity |
| LLM | Claude on AWS Bedrock (`boto3`), model set by `CLAUDE_MODEL_ID` |
| Audio | pydub + ffmpeg, librosa |
| Web client | React 18, Vite 5, axios |
| Packaging | Docker (backend and frontend), Nginx config for the frontend |

## Getting started

### Prerequisites

- Python 3.11 and `ffmpeg` on your PATH
- Node.js 18+ (for the web client)
- Credentials for Azure Speech, Azure Translator, AWS Bedrock (Claude model access enabled in your region) and, for India mode, Sarvam

### Run the backend

```bash
cd backend
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env        # then fill in your keys
uvicorn main:app --host 0.0.0.0 --port 8080 --reload
```

Check it:

```bash
curl http://localhost:8080/health

curl -X POST http://localhost:8080/text-input \
  -H "Content-Type: application/json" \
  -d '{"text": "I want to pay my EMI this week", "language": "en-US", "region": "Others"}'
```

The first start loads the sentence-transformers model and pre-encodes the example phrases, so it takes a little longer than later requests.

### Run the web client

```bash
cd frontend
npm install
VITE_API_URL=http://localhost:8080 npm run dev
```

Open http://localhost:5173.

### Docker

`backend/Dockerfile` builds a `python:3.11-slim` image with ffmpeg and CPU-only PyTorch, bakes in the intent model, runs as a non-root user, exposes port `8080` and defines a `/health` health check.

```bash
cd backend
docker build -t bank-assist-backend .
docker run --rm -p 8080:8080 --env-file .env bank-assist-backend
```

`deploy/deploy_ec2.py` builds both images, pushes them to ECR and restarts the services on an EC2 host through SSM. See `deploy/README.md` for the details; parts of that file still describe an earlier App Runner flow.

## Configuration

Copy `backend/.env.example` to `backend/.env`.

| Variable | Purpose | Default in `.env.example` |
|---|---|---|
| `AZURE_SPEECH_KEY`, `AZURE_SPEECH_REGION` | Azure STT and TTS | region `southeastasia` |
| `SARVAM_API_KEY` | Sarvam STT and TTS (India mode) | none |
| `SARVAM_STT_MODEL`, `SARVAM_TTS_MODEL`, `SARVAM_TTS_SPEAKER` | Sarvam models and voice | `saaras:v3`, `bulbul:v3`, `shubh` |
| `AZURE_TRANSLATOR_KEY`, `AZURE_TRANSLATOR_REGION`, `AZURE_TRANSLATOR_ENDPOINT` | Translation | region `southeastasia` |
| `AWS_REGION` | Bedrock region | `ap-southeast-1` |
| `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` | Optional. Leave empty to use an IAM role | none |
| `CLAUDE_MODEL_ID` | Bedrock model for responses and intent fallback | `anthropic.claude-3-5-sonnet-20240620-v1:0` |

Never commit a real `.env` file.

## Project structure

```
backend/
├── main.py                    # FastAPI app, CORS, router wiring, intent-model warm-up
├── config.py                  # Environment config and Bedrock client
├── core/
│   └── pipeline_orchestrator.py   # STT → translate → intent → workflow → LLM → TTS
├── models/
│   └── intent_models.py       # Locales, intent examples, workflow config, Pydantic models
├── routers/
│   ├── voice_router.py        # /voice-input, /text-input, /health, /languages, /audio
│   ├── duplex_router.py       # /ws/duplex: full-duplex barge-in
│   ├── conversation_router.py # /ws/conversation: turn-based call
│   └── interruption_ws.py     # Interruption / voice-activity WebSocket
├── services/                  # stt, tts, sarvam_*, translation, intent_router,
│                              # response, workflow_engine, audio_preprocessing, session manager
├── tests/test_engines_e2e.py
└── Dockerfile
frontend/                      # React + Vite client (ConversationBot, VoiceAssistant)
deploy/                        # ECR / EC2 / S3 deployment scripts
```

## Known limitations

This is a prototype, and I would rather say so than oversell it.

- **No real banking integration.** The workflow engine returns an action label and flags; it does not call a core-banking, loan or CRM system. Balances, EMI amounts and similar figures in replies are illustrative values from the system prompt, not customer data.
- **No authentication.** The HTTP and WebSocket endpoints are open and CORS allows all origins. Add auth and tighten CORS before exposing it anywhere.
- **Depends on four cloud services** (Azure Speech, Azure Translator, AWS Bedrock, Sarvam for India mode). There is no offline mode.
- **Latency is not benchmarked in this repo.** The pipeline chains several network calls, so end-to-end time depends on region and load. The duplex path was optimised for first-audio time (parallel translate and intent, phrase-level flushing, cached Bedrock client), but there are no published measurements.
- **Tests are minimal.** There is one end-to-end engine test script and no CI configuration.
- **Stale documents.** `ARCHITECTURE.md`, `SETUP.md` and some other markdown files in the repo root were written for earlier iterations and may not match the current code. This README and the source are the reference.

## Roadmap

- Replace the illustrative figures with a real data adapter behind the workflow engine.
- Authentication, rate limiting and per-call audit logging.
- Automated tests for the intent router and pipeline with mocked cloud services.
- Latency benchmarks per stage and per region.
- Clean up the repository (build artefacts and scratch scripts).
