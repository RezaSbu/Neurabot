# Neurabot — RAG Product Assistant

Neurabot is a full-stack Retrieval-Augmented Generation (RAG) assistant. It answers questions about a product catalog stored as JSON by combining a FastAPI backend, Redis Stack vector search, OpenAI chat/embedding models, and a React + Vite chat widget.

> **Scope note:** This repository is configured for a **motorcycle-parts product catalog** (`backend/data/docs/optimized_products_final_updated.json`, 648 products). It is not a general PDF/report ingestion system.

---

## Features

- **Product Q&A with RAG:** retrieves relevant product chunks from Redis Stack using embeddings, then passes them to the OpenAI chat model.
- **Streaming responses:** `POST /chats/{chat_id}` streams Server-Sent Events (SSE) to the frontend.
- **Conversation state:** chat history and messages are stored in Redis with a 7-day TTL; recent messages are sent as context to the model.
- **Product catalog ingestion:** `app.loader` reads JSON product records, builds searchable text chunks, creates embeddings, and stores vectors in Redis.
- **Chat widget UI:** React frontend with RTL/Persian layout, Markdown rendering, streaming responses, and a local clear-chat control.
- **Terminal assistant:** an optional local CLI assistant (`poetry run local`) for testing the same retrieval tool from the console.
- **Chat export:** a CLI export command (`poetry run export`) writes Redis chats to a JSON file.

---

## Architecture

```text
Neurabot/
├── backend/
│   ├── app/
│   │   ├── main.py                 # FastAPI app, CORS, /health
│   │   ├── api.py                  # POST /chats, POST /chats/{chat_id} (SSE)
│   │   ├── config.py               # Environment settings
│   │   ├── db.py                   # Redis JSON + RediSearch vector/chat indexes
│   │   ├── openai.py               # OpenAI chat streaming and embeddings
│   │   ├── loader.py               # JSON -> chunks -> embeddings -> Redis
│   │   ├── export.py               # Export chats to data/chats.json
│   │   ├── assistants/             # RAGAssistant, local CLI, tools, prompts
│   │   └── utils/                  # Text splitter and SSE stream helper
│   ├── data/docs/
│   │   └── optimized_products_final_updated.json
│   ├── Dockerfile
│   ├── docker-compose.yml          # app + Redis Stack service definitions
│   └── pyproject.toml / poetry.lock
└── frontend/
    ├── src/
    │   ├── App.jsx
    │   ├── api.js                  # fetch wrapper for chat endpoints
    │   └── components/             # Chatbot, ChatMessages, ChatInput, Spinner
    ├── index.html
    ├── vite.config.js              # dev server port 3000
    ├── package.json / package-lock.json
    └── .env.example                # VITE_API_URL
```

---

## How RAG works here

1. `backend/app/loader.py` loads every `.json` file in `DOCS_DIR` and converts each product record into text containing fields such as title, price, brand, category, features, variations, description, tags, URL, and image.
2. Text chunks are split to roughly 512 tokens with 150-token overlap and embedded with `EMBEDDING_MODEL` (default `text-embedding-3-large`, dimensions `1024`).
3. Chunks are stored in Redis as JSON documents and indexed with a Redis Stack vector index (`idx:vector`).
4. When a user sends a message, the assistant streams a response with tool calling. The `QueryKnowledgeBaseTool` embeds the query, applies a simple keyword filter, computes cosine similarity, and returns the top matches.
5. The final answer is streamed to the browser over SSE; messages are saved in Redis.

---

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `GET`, `HEAD` | `/health` | Returns `"ok"` when the API process is running. |
| `POST` | `/chats` | Creates a chat ID and stores a chat record in Redis. |
| `POST` | `/chats/{chat_id}` | Accepts `{"message": "..."}` and streams the assistant response via SSE. Returns `404` if the chat does not exist. |

FastAPI's interactive API documentation is available at `/docs` when the server is running.

---

## Tech Stack

- **Backend:** Python 3.11+, FastAPI, Pydantic Settings, OpenAI Python SDK, Redis (`redis-py`), sse-starlette, NLTK, tiktoken, Poetry
- **Retrieval:** Redis Stack (RediSearch + RedisJSON), vector index with cosine similarity
- **Frontend:** React 18, Vite 6, Tailwind CSS, react-markdown, eventsource-parser, immer
- **Containers:** `backend/Dockerfile`, `backend/docker-compose.yml`
- **License:** MIT (see `LICENSE`; copyright notice retained for CodeAwake)

---

## Getting Started

### Prerequisites

- Python 3.11+ and Poetry
- Node.js 18+ and npm
- A Redis Stack instance (Redis with RediSearch and RedisJSON) reachable from the backend
- An OpenAI API key with access to the configured chat and embedding models

### 1. Backend setup (local)

```bash
cd backend

poetry install

cp .env.example .env
# Edit .env and set OPENAI_API_KEY.
# Optional overrides: MODEL, EMBEDDING_MODEL, EMBEDDING_DIMENSIONS,
# REDIS_HOST, REDIS_PORT, DOCS_DIR, EXPORT_DIR, ALLOW_ORIGINS,
# VECTOR_SEARCH_TOP_K.
```

Start a Redis Stack instance before loading data (for example, a local Redis Stack container with port `6379` exposed), or point `REDIS_HOST` / `REDIS_PORT` to an existing instance.

Load the product catalog and build embeddings:

```bash
poetry run load
```

Run the API server:

```bash
poetry run uvicorn app.main:app --host 0.0.0.0 --port 8000
```

Optional backend commands defined in `pyproject.toml`:

```bash
poetry run local    # terminal RAG assistant
poetry run export   # writes chats to EXPORT_DIR/chats.json (default: data/chats.json)
```

> **Docker note:** `backend/Dockerfile` builds a Python 3.12 image that runs the FastAPI app on port 8000. `backend/docker-compose.yml` defines `app` and `redis` services, but it currently has **no host `ports:` mappings** for either service. Treat the Compose file as an incomplete starting point; add port mappings or run the backend locally as shown above.

### 2. Frontend setup

```bash
cd frontend

npm ci
cp .env.example .env
# .env: VITE_API_URL=http://localhost:8000
npm run dev
```

The Vite dev server runs at `http://localhost:3000`.

Other frontend scripts:

```bash
npm run build
npm run preview
npm run lint
```

---

## Configuration

### Backend environment variables (`backend/app/config.py`)

| Variable | Default | Purpose |
|---|---|---|
| `OPENAI_API_KEY` | required | OpenAI API key (server-side only) |
| `MODEL` | `gpt-4o-mini` | Chat model |
| `EMBEDDING_MODEL` | `text-embedding-3-large` | Embedding model |
| `EMBEDDING_DIMENSIONS` | `1024` | Vector dimensions |
| `REDIS_HOST` | `localhost` | Redis host |
| `REDIS_PORT` | `6379` | Redis port |
| `DOCS_DIR` | `data/docs` | Directory containing JSON product data |
| `EXPORT_DIR` | `data` | Directory for exported chats |
| `ALLOW_ORIGINS` | `*` | Allowed CORS origins |
| `VECTOR_SEARCH_TOP_K` | `10` | Vector retrieval setting defined in config |

### Frontend environment variables

| Variable | Example | Purpose |
|---|---|---|
| `VITE_API_URL` | `http://localhost:8000` | Base URL of the FastAPI backend |

---

## Demo / Homepage

The repository's current GitHub Homepage (`https://neurabot-sepia.vercel.app`) returns a Vercel **“Files within /”** directory listing rather than the Neurabot app. It should not be presented as a working live demo until deployment is fixed. No standalone demo URL is claimed in this README.

---

## Known limitations

- **No automated tests or CI:** the repository has no test suite or GitHub Actions workflow. Do not expect `pytest` or `npm test` commands to exist.
- **JSON-only ingestion:** `loader.py` only reads `.json` files with the product-record structure used by the catalog. It does not parse PDF, DOCX, or TXT files.
- **Deployment is incomplete:** no production Compose override is included, and the Compose services do not publish host ports. The demo URL is broken.
- **Retrieval is lightweight:** the knowledge-base tool filters by simple word matching and computes cosine similarity with NumPy rather than using a production reranker or evaluation pipeline.
- **Shared dependencies:** `backend/pyproject.toml` and `LICENSE` retain upstream CodeAwake metadata (`ruizguille <guillermo@codeawake.com>`, copyright CodeAwake); the frontend header also retains an `NQ NeuraQueen` / codeawake.com link. Confirm attribution/branding expectations before promoting this as an original flagship project.
- **UI text:** some frontend metadata in `index.html` is outdated (it still describes institutional reports/tech-trends content rather than the JSON product catalog).
- **Frontend persistence:** browser state stores up to the last 10 messages for 30 minutes in `localStorage`; the backend uses Redis with a 7-day TTL.

---

## License

MIT — see [LICENSE](LICENSE). The existing copyright notice (CodeAwake, 2024) is retained.
