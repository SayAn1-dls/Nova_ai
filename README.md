# Nova AI

An intelligent conversational assistant powered by modern LLM architectures with retrieval-augmented generation (RAG) capabilities.

## Features

- Multi-turn conversation with context retention
- Document-grounded question answering via RAG pipeline
- Streaming token generation for real-time responses
- Modular architecture for easy model swapping

## Architecture

```
Nova_ai/
├── core/            # Core inference and orchestration
├── retrieval/       # Vector store and document indexing
├── api/             # FastAPI server endpoints
├── frontend/        # Lightweight chat UI
└── tests/           # Unit and integration tests
```

## Quick Start

```bash
pip install -r requirements.txt
uvicorn api.main:app --reload --port 8000
```

## Tech Stack

- Python 3.11+
- FastAPI
- LangChain / LlamaIndex
- ChromaDB for vector storage
- React (frontend)

## License

MIT
