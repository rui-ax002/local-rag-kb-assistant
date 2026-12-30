---
name: local-rag-kb-assistant
description: >
  Local Knowledge-Base Q&A System with multi-vendor support for Nvidia NIM, Ollama,
  and OpenAI-compatible endpoints. Ingest documents, perform vector similarity search,
  and generate precise RAG answers directly from AI coding agents (Claude Code, Cursor, Codex).
  Optimized for Agensi.io marketplace publishing with pay-per-call or flexible pricing.
metadata:
  author: rui-ax002
  version: "1.0.0"
  allowed-tools: Bash Read
---

# Local RAG Knowledge-Base Assistant Skill

A powerful local knowledge-base Q&A system that integrates seamlessly with AI coding agents and LLM providers (Nvidia NIM, Ollama, OpenAI-compatible APIs). 

## Features
- **Multi-Vendor LLM & Embedding Support**: Switch effortlessly between Nvidia NIM (lightning-fast inference), Ollama (local private execution), and OpenAI-compatible APIs.
- **Document Ingestion**: Chunk and index local Markdown, PDF, and text documents into vector embeddings.
- **Semantic RAG Search**: Retrieve relevant knowledge chunks with precision before generating answers.
- **Agensi.io Ready**: Packaged as an agent skill for the Agensi.io marketplace, allowing developers to monetize their knowledge base assistant or share it with 40,000+ users.

## When to Use
- When the user asks domain-specific questions about a codebase, project documentation, or local archives.
- When you need to ingest new reference materials or code docs into a searchable vector index.
- When performing grounded RAG Q&A where hallucinations must be minimized using local source documents.

## How to Use

Run the self-contained CLI tool located at `scripts/rag-cli.mjs`:

```bash
# 1. Check RAG backend / model status (Nvidia NIM / Ollama / OpenAI)
node "$RAG_SKILL_DIR/scripts/rag-cli.mjs" status '{"provider": "nim", "model": "nvidia/nemotron-3.5-lightning-30b-a3b"}'

# 2. Ingest documents into the local vector index
node "$RAG_SKILL_DIR/scripts/rag-cli.mjs" ingest '{"path": "./docs", "chunkSize": 500}'

# 3. Perform semantic search / RAG Q&A
node "$RAG_SKILL_DIR/scripts/rag-cli.mjs" ask '{"query": "How do I configure Nvidia NIM endpoints?", "provider": "nim"}'
```