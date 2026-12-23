# flux7-memory

Persistent, searchable, governed memory for AI agents. It ships as a single Go binary with zero dependencies.

## The problem

Agents work for one session, then forget everything. You add memory (a vector store, maybe Mem0 or Zep), and single-agent workflows improve. Then you scale to multiple agents, and new problems appear:

- **Agent A approved something last week. Agent B doesn't know.** Human decisions aren't stored as queryable facts.
- **Three agents write to the same memory. Who wrote what ?** No provenance, no access control at the fact level.
- **Your agent uses a memory from 6 months ago.** No staleness signal, no lifecycle management.
- **A client asks for an audit trail.** You have logs somewhere. They're not queryable.

These are governance problems rather than retrieval problems.

## Quick start

```bash
curl -fsSL https://raw.githubusercontent.com/KTCrisis/flux7-memory/main/install.sh | sh

# Daemon mode (shared across clients), on 127.0.0.1:9070
MEM7_TOKEN=mem7_secret123 mem7 serve

# Or stdio mode (MCP client spawns the binary)
mem7
```

The install script takes `--service` or `--system` to run the daemon under systemd. With Go, `go install github.com/KTCrisis/flux7-memory/cmd/mem7@latest` works too. Windows binaries are on the [releases page](https://github.com/KTCrisis/flux7-memory/releases).

```python
from mem7 import Mem7

m = Mem7("http://localhost:9070", token="mem7_secret123")
m.store("deploy.decision", "approved by ops lead",
        tags=["decision"], agent="supervisor")

for mem in m.context("deployment approval", limit=5):
    print(f"{mem.key}: {mem.value}")
```

## Features

- **8 MCP tools**: `store`, `recall`, `search`, `context`, `get`, `list`, `forget`, `history`
- **Hybrid search**: BM25 + dense cosine + LLM reranking (71% LoCoMo benchmark)
- **Markdown source of truth**: SQLite index is rebuildable via `mem7 rescan`
- **Three transports**: MCP stdio, HTTP JSON-RPC, MCP Streamable HTTP (daemon mode)
- **Auto-proxy**: stdio mode detects a running daemon and proxies transparently
- **Provider-agnostic**: works with Ollama, OpenAI, or any compatible embedding API
- **Python SDK**: `pip install flux7-memory`, structured `Memory` objects rather than raw text

## How it fits

```
┌──────────────┐   ┌──────────────┐   ┌──────────────┐
│   Agent A    │   │   Agent B    │   │  Supervisor   │
│  (research)  │   │  (execution) │   │ (human-in-    │
│              │   │              │   │  the-loop)    │
└──────┬───────┘   └──────┬───────┘   └──────┬────────┘
       │ store/search      │ store/search     │ store policies
       │ tags=["research"] │ tags=["exec"]    │ tags=["decision"]
       └──────────┬────────┴──────────────────┘
                  │
           ┌──────▼──────┐
           │ flux7-memory │  ← one binary, shared memory
           │              │    with agent-scoped tags
           └──────────────┘
```

**Agent memory**: each agent reads and writes observations, scoped by tags.

**Supervisor memory**: a cross-agent view, where policies and human approvals are stored as first-class facts.

**Audit**: every fact carries who wrote it, when and with which tags, and all of it is queryable.

## Comparison

| | Mem0 / Zep / Letta | flux7-memory |
|---|---|---|
| **Scope** | Single agent | Multi-agent, multi-role |
| **Human decisions** | Not modeled | First-class facts |
| **Provenance** | None | The trace of the governed call behind every write, the agent the mesh vouches for, a hash chain over the workspace |
| **Time** | Latest value (Zep: validity windows) | Bi-temporal: what held at a date (`valid_at`), what mem7 believed at a date (`as_of`) |
| **Access** | Per user or none | Per agent, from identities the mesh vouches for |
| **Vendor lock-in** | Tied to specific providers | Go binary + HTTP, works with anything |
| **Storage** | Opaque | Markdown files you can read and edit |
| **Deployment** | SaaS or heavy deps | Single binary, zero CGO |

## Current state (October 2026)

**v0.9.0**: 8 MCP tools, Python SDK, hybrid search + LLM reranking, Streamable HTTP daemon mode with a systemd unit, auto-proxy (stdio detects running daemon), build version in `/healthz`, a Dockerfile for stdio mode. Since 03/10/2026: [provenance, hash chain and agent scopes](provenance-scopes.md) (0.6, 0.7), [bi-temporal memories](time.md) (0.8) and chain key rotation with `mem7 rekey` (0.9, 17/10/2026).

On the LoCoMo benchmark, mem7 scores 71%, which is competitive with VC-backed solutions, without gaming the eval.

Apache 2.0 licensed. [github.com/KTCrisis/flux7-memory](https://github.com/KTCrisis/flux7-memory)
