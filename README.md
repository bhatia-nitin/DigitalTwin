# AI Digital Twin

A full-stack chatbot that answers questions as a personal "digital twin" of its owner. Visitors chat with an LLM that is grounded in a persona file, and every conversation is remembered across messages.

Built to practice shipping an LLM-backed application end to end: a typed React front end, a small Python API, prompt grounding, and persistent conversation state.

## Architecture

```mermaid
flowchart LR
    U([Visitor<br/>Browser]) -->|HTTPS| FE

    subgraph Frontend["Frontend: Next.js 16 / React 19 / Tailwind 4"]
        FE[Chat UI<br/>components/twin.tsx]
    end

    FE -->|"POST /chat<br/>{message, session_id}"| API

    subgraph Backend["Backend: FastAPI + Uvicorn"]
        API[API routes<br/>/chat, /sessions, /health]
        ME[(me.txt<br/>persona prompt)]
        MEM[(memory/*.json<br/>per-session history)]
        API -->|load system prompt| ME
        API <-->|read / write history| MEM
    end

    API -->|"chat.completions<br/>system + history + new message"| LLM[[OpenAI API<br/>gpt-4o-mini]]
    LLM -->|reply| API
    API -->|"{response, session_id}"| FE
```

**Request flow**

1. The user types a message; the UI sends it with the current `session_id` (empty on the first message).
2. The API creates a session ID if needed and loads that session's history from `memory/<session_id>.json`.
3. It builds the prompt: persona (`me.txt`) as the system message, then prior turns, then the new message.
4. The prompt goes to OpenAI `gpt-4o-mini`; the reply is appended to the history, saved, and returned with the session ID.

## Tech stack

| Layer    | Technology                                                 |
| -------- | ---------------------------------------------------------- |
| Frontend | Next.js 16 (Turbopack), React 19, TypeScript, Tailwind CSS 4, lucide-react |
| Backend  | Python 3.12+, FastAPI, Uvicorn, Pydantic, python-dotenv    |
| AI       | OpenAI Chat Completions (`gpt-4o-mini`)                    |
| State    | JSON files, one per session                                |

## Project structure

```
twin/
├── backend/
│   ├── server.py          # FastAPI app: chat, memory, sessions, health
│   ├── me.txt             # Persona / system prompt
│   ├── requirements.txt
│   ├── pyproject.toml
│   └── .env.example       # Template for required environment variables
├── frontend/
│   ├── app/               # Next.js app router (layout, page, global CSS)
│   └── components/twin.tsx  # Chat component
└── memory/                # Runtime chat transcripts (git-ignored)
```

## API

| Method | Path        | Description                                              |
| ------ | ----------- | -------------------------------------------------------- |
| GET    | `/`         | Service banner                                           |
| GET    | `/health`   | Health check                                             |
| POST   | `/chat`     | Body `{message, session_id?}` → `{response, session_id}` |
| GET    | `/sessions` | List saved sessions with message counts                  |

## Running locally

Prerequisites: Node.js 20+, Python 3.12+ (or [uv](https://docs.astral.sh/uv/)), and an OpenAI API key.

**1. Backend**

```bash
cd backend
cp .env.example .env          # then edit .env and add your OPENAI_API_KEY
pip install -r requirements.txt
python server.py              # serves http://localhost:8000
```

**2. Frontend** (in a second terminal)

```bash
cd frontend
npm install
npm run dev                   # serves http://localhost:3000
```

Open http://localhost:3000 and start chatting. Customize the persona by editing `backend/me.txt`.

## Configuration

| Variable         | Where         | Purpose                                         |
| ---------------- | ------------- | ----------------------------------------------- |
| `OPENAI_API_KEY` | `backend/.env` | Authenticates calls to OpenAI                   |
| `CORS_ORIGINS`   | `backend/.env` | Comma-separated origins allowed to call the API |

Secrets live only in `backend/.env`, which is git-ignored. Never commit it.

## Known limitations and next steps

- The frontend calls `http://localhost:8000` directly; make the API URL configurable (`NEXT_PUBLIC_API_URL`) before deploying.
- Session memory is stored in local JSON files, which suits a single instance; a database or object store (for example DynamoDB or S3) would be needed for a multi-instance cloud deployment.
- The full history is sent on every request, so very long conversations should be truncated or summarized.
- No authentication or rate limiting on the API yet.
- Planned: containerize both services and deploy to AWS.
