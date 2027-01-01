# LLM Zoomcamp 2026

My hands-on implementations and learning journey through
the LLM Zoomcamp by DataTalks.Club.

The project focuses on building practical LLM applications,
Retrieval-Augmented Generation (RAG), agentic workflows,
retrieval systems and AI engineering.

## Course Progress

| Module | Status |
|--------|--------|
| Module 1 - Agentic RAG | Completed |
| Module 2 - Vector Search | Completed |

## Module 1 - Agentic RAG

### Topics Covered

- Retrieval-Augmented Generation (RAG)
- Keyword search with Minsearch
- Prompt engineering
- LLM API integration
- Token usage and cost estimation
- Persistent RAG with SQLite
- Function calling
- Agentic loops
- Conversation memory
- Document chunking
- ToyAIKit agent framework

### Technology Stack

- Python
- Jupyter Notebook
- Groq API
- GPT-OSS-120B
- OpenAI Python SDK
- Minsearch
- SQLite
- ToyAIKit
- uv

### Project Files

| File | Description |
|------|-------------|
| notebook.ipynb | RAG fundamentals and experiments |
| agents.ipynb | Function calling and agentic workflows |
| persistent_rag.ipynb | Persistent RAG implementation |
| persistent_rag_ingest.ipynb | Data ingestion for persistent RAG |
| rag_cleaned.ipynb | Simplified RAG implementation |
| rag_helper.py | Reusable RAG helper |
| ingest.py | Data ingestion script |
| pyproject.toml | Project dependencies |
| uv.lock | Dependency lock file |

## Personal Adaptations

The original course examples use OpenAI models.
My implementations use Groq and GPT-OSS-120B where compatible.

Adaptations include:

- OpenAI-compatible Groq API integration
- Model-specific token cost estimation
- Handling reasoning items in API responses
- Robust function-call extraction
- Agentic loop iteration limits

## Getting Started

Install dependencies:

    uv sync

Copy the environment template:

    cp .env.example .env

Add your Groq API key to the .env file.

Open the notebooks using Jupyter or VS Code.

## Acknowledgements

Based on the LLM Zoomcamp curriculum by DataTalks.Club.

Course:
https://datatalks.club/courses/llm-zoomcamp

Official repository:
https://github.com/DataTalksClub/llm-zoomcamp

This repository documents my personal learning journey
and implementations.

## Module 2 - Vector Search

Status: Completed

### Topics Covered

- Keyword search vs semantic search
- Text embeddings
- Sentence Transformers
- all-MiniLM-L6-v2
- Cosine similarity
- Vector search with NumPy
- Vector search with Minsearch
- Vector-based RAG
- Persistent vector search with SQLite
- Approximate Nearest Neighbor (ANN) search
- PostgreSQL and pgvector
- HNSW indexing
- Docker-based database setup
- ONNX Runtime
- Hybrid search
- Reciprocal Rank Fusion (RRF)

### Additional Technologies

- NumPy
- Sentence Transformers
- ONNX Runtime
- PostgreSQL
- pgvector
- Psycopg
- Docker

Course material:
https://datatalks.club/courses/llm-zoomcamp/02-vector-search

## Module 3 — AI Orchestration with Kestra

**Status: Completed**

- AI Copilot and context engineering
- Document-based and web-search-based RAG
- Autonomous AI agents
- MCP tool integration
- Multi-agent research systems
- Token monitoring and workflow observability

**Stack:** Kestra, Docker, PostgreSQL, Gemini, Tavily, MCP

[View Module 3 implementation](./03-orchestration/)
