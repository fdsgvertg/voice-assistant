# Real-Time Voice Assistant

Production-oriented starter for a low-latency conversational voice agent (Alexa/Siri-style) with:

- Streaming STT → LLM (function calling) → TTS pipeline
- Full barge-in / interruption support
- Mid-conversation tool execution (web search, tasks, APIs)
- Multi-turn context + summarization
- Explicit security controls for the four focus areas

## Security Focus Areas Covered

1. **WebSocket Hijacking** – session binding, short-lived tokens, origin checks, idle timeouts
2. **Prompt Injection** – strict system prompt, structured tool calls only, tool firewall, confirmation for high-risk actions
3. **Authentication** – user_id bound server-side only; never accepted from client or LLM
4. **Rate Limit Bypass** – multi-layer limits (sessions, STT/TTS tokens, tool calls, LLM tokens) + spending caps

## Quick Start

```bash
# Backend
cd backend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
export DEEPGRAM_API_KEY=...
export OPENAI_API_KEY=...          # or compatible endpoint
export ELEVENLABS_API_KEY=...
export JWT_SECRET=your-strong-secret
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

See `docs/ARCHITECTURE.md` and `docs/SECURITY.md` for full details.

## Project Layout

```
voice-assistant/
├── README.md
├── docs/
│   ├── ARCHITECTURE.md
│   └── SECURITY.md
├── prompts/
│   └── system_prompt.txt
├── schemas/
│   └── websocket_messages.json
├── backend/
│   ├── main.py                 # FastAPI + WebSocket entrypoint
│   ├── session.py              # Session manager + rate limits
│   ├── auth.py                 # JWT / session token handling
│   ├── stt.py                  # Deepgram streaming wrapper
│   ├── llm.py                  # LLM + tool calling
│   ├── tts.py                  # ElevenLabs streaming
│   ├── tools.py                # Tool definitions + firewall
│   └── requirements.txt
└── client/
    └── index.html              # Minimal browser client (Web Audio + WebSocket)
```

## Disclaimer

This is a reference implementation and security-oriented skeleton.  
It is **not** production-hardened out of the box. Review, penetration-test, and adapt before any real deployment.