# OpenClaw Hybrid Memory System

**Found on r/openclaw** — A 3-tiered memory system for OpenClaw agents that combines structured SQLite storage with semantic vector search.

## The Problem

OpenClaw agents suffer from "context compression amnesia" — they forget things mid-conversation and lose context across sessions. Current MEMORY.md files don't scale and become expensive with token costs.

## The Solution

A hybrid approach using **SQLite + FTS5** for structured facts and **LanceDB** for semantic search — giving you the best of both worlds.

### Architecture

```
┌─────────────────────────────────────────┐
│           User Message                  │
└──────────────┬──────────────────────────┘
               ▼
┌─────────────────────────────────────────┐
│   SQLite FTS5 (structured facts)      │
│   - Instant text match (BM25)         │
│   - No API calls, no cost             │
│   - 80% of queries handled here       │
└──────────────┬──────────────────────────┘
               ▼
┌─────────────────────────────────────────┐
│   LanceDB (semantic search)             │
│   - For fuzzy/contextual recall         │
│   - ~200ms, one API call                │
│   - "What were we discussing last week?"│
└──────────────┬──────────────────────────┘
               ▼
┌─────────────────────────────────────────┐
│   Results merge → Context injection   │
└─────────────────────────────────────────┘
```

## Key Features

### 1. **Structured Fact Storage (SQLite + FTS5)**
Entity → Key → Value format:
- `Daughter → birthday → June 3rd`
- `User → preference → dark mode`
- `Decision → LanceDB over Pinecone → local-first`

### 2. **Memory Decay Tiers**
Facts auto-classified by lifespan:

| Tier | Examples | TTL |
|------|----------|-----|
| Permanent | Names, birthdays, decisions | Never |
| Stable | Project details, relationships | 90 days |
| Active | Current tasks, sprint goals | 14 days |
| Session | Debugging context | 24 hours |
| Checkpoint | Pre-flight saves | 4 hours |

### 3. **Decision Extraction**
Auto-detects and extracts permanent structured facts:
- `"We decided to use X because Y"` → `entity: decision, key: X, value: Y`
- `"Chose X over Y for Z"` → `entity: decision, key: X over Y, value: Z`
- `"Always/never do X"` → `entity: convention, key: X, value: always`

### 4. **Daily File Scanning**
Scans memory logs to extract facts from conversations that happened before auto-capture was enabled.

### 5. **Pre-Flight Checkpoints**
Save state before risky operations. Checkpoints auto-expire after 4 hours.

## Tech Stack

- **SQLite + FTS5** — Structured facts, full-text search
- **LanceDB** — Vector database for semantic search
- **OpenAI** — text-embedding-3-small for embeddings
- **better-sqlite3** — SQLite driver with FTS5 support
- **@lancedb/lancedb** — Embedded vector database

## Dependencies

```bash
npm install better-sqlite3 @lancedb/lancedb openai @sinclair/typebox
```

## API Keys Required

- `OPENAI_API_KEY` — For embedding generation via text-embedding-3-small
- `SUPERMEMORY_API_KEY` (optional) — For cloud archive tier

## Core Concept

Most memory queries (80%) are structured lookups: "what's X's Y?" — they don't need expensive vector search. SQLite + FTS5 handles these instantly with no API cost. LanceDB is the fallback for the 20% that are semantic/contextual.

**Result:** An assistant that genuinely remembers.

---

*Source: r/openclaw — "Give your OpenClaw permanent memory" by u/adamb0mbNZ*
