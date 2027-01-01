# Module 3 — AI Orchestration with Kestra

Completed as part of the DataTalks.Club LLM Zoomcamp.

## Overview

This module explores AI workflow orchestration using
Kestra, context engineering, retrieval-augmented
generation, autonomous agents, and multi-agent systems.

## Technologies Used

- Kestra
- Docker and Docker Compose
- PostgreSQL
- Google Gemini API
- Gemini Embeddings
- Tavily Search API
- Model Context Protocol (MCP)
- YAML

## Implemented Workflows

| Workflow | Description |
|---|---|
| 1_chat_without_rag | Baseline LLM response without retrieval |
| 2_chat_with_rag | Document ingestion, embeddings and grounded responses |
| 3_rag_with_websearch | RAG using live web search |
| 4_simple_agent | Multilingual summarization and agent chaining |
| 5_web_research_agent | Autonomous web research and Markdown report generation |
| 6_multi_agent_research | Multi-agent research and structured JSON output |

## Key Learnings

- Context engineering and AI-assisted workflow development
- Document ingestion and retrieval pipelines
- Static and web-search-based RAG
- AI agent orchestration and tool calling
- MCP-based filesystem operations
- Multi-agent collaboration
- Token usage monitoring
- Workflow observability and security

## Implementation Adaptations

The original course workflows were adapted to use
Google Gemini instead of paid OpenAI API access.

API credentials are managed through environment
variables and Kestra secrets.

## Progress

- [x] Kestra environment setup
- [x] AI Copilot
- [x] RAG workflows
- [x] AI agents
- [x] Multi-agent systems
- [x] Best practices
- [x] Module 3 homework

## Credits

Based on the AI Orchestration module of the
DataTalks.Club LLM Zoomcamp, taught by Will Russell
from Kestra.

- Course: https://datatalks.club/courses/llm-zoomcamp/03-orchestration
- Original repository: https://github.com/DataTalksClub/llm-zoomcamp
