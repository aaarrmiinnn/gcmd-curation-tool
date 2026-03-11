# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Development Commands

```bash
# Backend setup
cd backend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000

# Frontend setup
cd frontend
npm install
npm run dev    # Next.js dev server on port 3000

# Download GCMD taxonomy (one-time)
curl -o backend/data/gcmd_keywords.csv "https://gcmd.earthdata.nasa.gov/kms/concepts/concept_scheme/sciencekeywords/?format=csv"

# Tests
cd backend && pytest
cd frontend && npm test
```

## Key Constraints

- **Always use a Python virtual environment** — never system Python
- **Never add `Co-Authored-By` trailers to git commits**
- **No LLM generation in MVP** — all responses are structured/template-based. Architecture supports adding Anthropic API or AWS Bedrock later
- **Local ML models only** — no external API dependencies for inference

## Project Overview

Interactive chat-based tool for NASA data curators to assign GCMD (Global Change Master Directory) Science Keywords to dataset collections (UMM-C format). Uses local ML models for keyword classification and semantic search over the GCMD taxonomy.

## Architecture

```
Next.js + assistant-ui (frontend :3000)  ←→  FastAPI (backend :8000)
                                               ├── science-keyword-classification (local GKR replacement)
                                               ├── indus-sde-st-v0.2 (domain embeddings)
                                               ├── ChromaDB (vector search over taxonomy)
                                               └── [future: Anthropic / AWS Bedrock LLM]
```

**Frontend** (`frontend/`): Next.js + assistant-ui with shadcn/ui theming. Uses `LocalRuntime` + `ChatModelAdapter` to communicate with FastAPI backend. Handles file uploads via assistant-ui's `AttachmentAdapter`.

**Backend** (`backend/`): FastAPI serving keyword classification and semantic search.
- `app/main.py` — FastAPI entry point, CORS, lifespan events
- `app/routers/` — API route modules (chat, upload, export)
- `app/services/classifier.py` — Loads `nasa-impact/science-keyword-classification` model locally (~200M params). Replaces GKR API entirely — no VPN needed
- `app/services/embeddings.py` — Loads `nasa-impact/indus-sde-st-v0.2` for domain-specific embeddings (768-dim, 1024-token context)
- `app/services/taxonomy.py` — GCMD taxonomy loader, embeds all ~3,000 keyword paths into ChromaDB at startup
- `app/services/search.py` — Semantic search over taxonomy via ChromaDB
- `app/services/file_processor.py` — PDF text extraction (PyMuPDF) + UMM-C JSON parsing
- `app/services/session.py` — Per-user curation state (selected/rejected keywords, uploaded collection)
- `app/services/exporter.py` — UMM-C JSON export generator

**Data flow**: User uploads UMM-C JSON or PDF → text extraction → local classifier + semantic search → keyword recommendations with accept/reject → export curated UMM-C JSON

## ML Models

| Model | HuggingFace ID | Purpose | Size | Notes |
|-------|---------------|---------|------|-------|
| Keyword classifier | `nasa-impact/science-keyword-classification` | Predict GCMD keywords from text (replaces GKR API) | ~200M params | Multi-label over 3,240 keywords. Uses `model.config.id2label` for mapping |
| Embeddings | `nasa-impact/indus-sde-st-v0.2` | Semantic search over GCMD taxonomy | ~109M params, 768-dim | RoBERTa-based, trained on NASA scientific text. 1024-token context |

## Domain Knowledge

### GCMD Science Keywords Hierarchy

6 levels (not all always populated): Category → Topic → Term → VariableLevel1 → VariableLevel2 → DetailedVariable

Note: The KMS CSV has a 7th column (Variable_Level_3) between VariableLevel2 and Detailed_Variable. CSV columns: Category, Topic, Term, Variable_Level_1, Variable_Level_2, Variable_Level_3, Detailed_Variable, UUID

### UMM-C Format

Input/output is UMM-C JSON. The `ScienceKeywords` array uses PascalCase keys (`Category`, `Topic`, `Term`, `VariableLevel1`, `VariableLevel2`) — note this differs from the KMS CSV's snake_case column names. On export, preserve all original fields from the uploaded collection and only update `ScienceKeywords`.

Reference UMM-C files: `/Users/ventryaa-ai/Projects/gkr-quality-assessment/PROD_20260302/*.json`

## Tech Stack

- **Frontend**: Next.js, TypeScript, assistant-ui, shadcn/ui, Tailwind CSS
- **Backend**: Python 3.11+, FastAPI, uvicorn
- **ML**: transformers, sentence-transformers, torch
- **Vector store**: ChromaDB
- **PDF extraction**: PyMuPDF
- **Future LLM**: Anthropic API (`@anthropic-ai/sdk` / `anthropic`) or AWS Bedrock (`@ai-sdk/amazon-bedrock`)
