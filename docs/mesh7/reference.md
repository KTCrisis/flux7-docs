# Reference

Commands, flags, HTTP API and repository layout.

## Commands & flags

## `mesh7` (main binary)

```bash
mesh7 [flags]                           # run proxy (HTTP or MCP mode)
mesh7 serve [flags]                     # run as persistent daemon
mesh7 discover [flags]                  # discover tools + generate policy
mesh7 trace verify [--json] <file>...   # check the trace hash chain (oldest file first)
mesh7 validate [--config <path>]        # load config and policies as the daemon would; exit 1 with the reason
mesh7 help                              # the whole binary on one page
mesh7 --version                         # print version
```

| Flag | Default | Description |
|------|---------|-------------|
| `--config` | `config.yaml` | Path to YAML config |
| `--openapi` | | OpenAPI spec URL (ephemeral, for quick tests) |
| `--backend` | | Backend base URL override |
| `--port` | from config or `9090` | Port override |
| `--mcp` | `false` | MCP mode (stdio JSON-RPC); relays to a daemon on the config's port if it serves the same config file, refuses one serving another |
| `--mcp-agent` | `claude` | Agent ID for MCP-mode policy evaluation |
| `--mcp-session-id` | auto-generated | Session ID for MCP traces |

`serve` flags: `--config <path>`, `--port <port>`. Runs as a persistent HTTP daemon. MCP clients auto-proxy to it via `--mcp`.

`discover` flags: `--openapi <url>`, `--config <path>`, `--generate-policy`, `--backend <url>`. The draft allows named reads and asks for everything else. Each tool carries a comment with its classification (see [Tool Classification](tool-classification.md)).

`trace verify` flags: `--json` (machine-readable report), `--key-env <VAR>` (default `MESH_TRACE_KEY`). Exit 0 when the chain holds, 1 at the first break, 2 on usage or I/O error. See [Trace Integrity](trace-integrity.md).

### Environment

| Variable | Effect |
|----------|--------|
| `MESH_ADMIN_TOKEN` | Bearer token for the control plane (overrides `auth.admin_token`); also sent by the operator commands |
| `MESH_ADMIN_TOKEN_FILE` | Operator commands: file to read the token from. Never looked up by default, so the CLI cannot fetch the token for an agent that runs it |
| `MESH7_SESSION_LABEL` | `--mcp` shuttle: the conversation label sent as `X-Session-Id` and recorded in traces as `client_session` (default: `CLAUDE_CODE_SESSION_ID`) |
| `MESH7_BRIDGE_PARALLEL` | `--mcp` shuttle: requests kept in flight to the daemon once the session exists (default 8) |
| `MESH_TRACE_KEY` | HMAC key for the trace hash chain; without it the chain is plain SHA-256 |
| `MESH_AGENT_TOKEN` | In `--mcp` auto-proxy mode, a pre-issued JWT sent as `Authorization: Bearer <token>` to the daemon instead of the legacy `agent:<id>` form. Required when the daemon enforces JWT without `allow_legacy` |

## Operator commands

They talk to a running mesh (`MESH_URL`) and are subcommands of `mesh7`. The separate `mesh` binary serves the same commands under its old name (`mesh approve <id>`), for scripts that call it.

```bash
mesh7 pending                    # list pending approvals
mesh7 show <id>                  # full details
mesh7 approve <id>               # approve
mesh7 approve <id> --grant 1h    # approve and open a temporal grant on the same tool
mesh7 approve <id> --grant 30m --tools "filesystem.*"   # widen the grant explicitly
mesh7 deny <id>                  # deny
mesh7 watch                      # interactive poll + prompt: [a]pprove / [g]rant / [d]eny / [s]kip
mesh7 halt --agent scout7 --reason "loops"   # emergency stop: --all, --agent <id> or --session <id>
mesh7 halts                      # the stops in force
mesh7 resume <id>                # lift a stop, restore the grants it revoked
mesh7 upstream list              # upstream MCP servers: status, number of tools
mesh7 upstream reload            # read mcp_servers again: removals applied, new or changed declarations held
mesh7 upstream held              # the held declarations and what each would run
mesh7 upstream accept <name>     # start a held declaration
mesh7 upstream restart <name>    # close one upstream and connect it again as declared
mesh7 pin list                   # upstream tools held back by pin_tools
mesh7 pin accept <tool>...       # accept them by name, or --server <name> for all of one server
```

`--grant <duration>` opens a grant that records the approval as its origin, so later calls it authorises trace back to this decision (`GET /traces/{id}/why`). Without `--tools` the grant covers the exact tool approved, never a glob. In `watch`, `[g]` approves and grants for `MESH_GRANT_DURATION`.

| Variable | Default | Effect |
|----------|---------|--------|
| `MESH_URL` | `http://localhost:9090` | Mesh to talk to |
| `MESH_GRANT_DURATION` | `1h` | Grant length used by `[g]` in `watch` |
| `MESH_ADMIN_TOKEN` | | Sent by `halt`, `halts`, `resume`, `upstream` and `pin` as `Authorization: Bearer` |

The approval commands (`pending`, `show`, `approve`, `deny`, `watch`) send no `Authorization` header, so they reach the control plane only on loopback with no `admin_token` set. However, `halt`, `halts`, `resume`, `upstream` and `pin` send `MESH_ADMIN_TOKEN` when it is set. Against a token-protected mesh, use the HTTP API with `Authorization: Bearer $MESH_ADMIN_TOKEN`.

---


## API

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/decide` | Evaluate policy without executing (returns allow/deny/human_approval) |
| `POST` | `/tool/{name}` | Proxy a tool call through policy |
| `POST` | `/mcp` | MCP Streamable HTTP transport (JSON-RPC) |
| `DELETE` | `/mcp` | Terminate MCP HTTP session |
| `GET` | `/tools` | List all registered tools, each with its `classification` (family, access, reasons) |
| `GET` | `/mcp-servers` | List upstream MCP servers with their status |
| `POST` | `/mcp-servers/reload` | Read `mcp_servers` again from the config file: removals applied, new or changed declarations held; see [Changing Upstreams](upstreams.md) |
| `GET` | `/mcp-servers/held` | Declarations awaiting acceptance, with what each would run (no env or header values) |
| `POST` | `/mcp-servers/{name}/accept` | Start a held declaration, replacing the server of that name if one runs |
| `POST` | `/mcp-servers/{name}/restart` | Close one upstream and connect it again as declared |
| `GET` | `/traces` | Recent calls, most recent first (`?agent=...&tool=...&limit=100`, at most 1000); `?trace=<id>` returns every entry of one trace among the last 10,000 calls |
| `GET` | `/traces/{id}/why` | Chain of authority of a call, oldest first (`?depth=10`, max 50) |
| `GET` | `/traces/verify` | Verify the trace file's hash chain with the store's key; a break is still a `200` |
| `GET` | `/sessions` | List sessions (id, agent, event count, timespan) |
| `GET` | `/sessions/{id}` | Session detail |
| `GET` | `/otel-traces` | OTLP JSON spans (`?agent=...&tool=...&limit=...`) |
| `GET` | `/approvals` | List approvals (`?status=pending&tool=filesystem.*`) |
| `GET` | `/approvals/{id}` | Approval detail with context |
| `POST` | `/approvals/{id}/approve` | Approve (optional: reasoning, confidence) |
| `POST` | `/approvals/{id}/deny` | Deny (optional: reasoning, confidence) |
| `GET` | `/approvals/settings` | Approval settings in force (timeout, wait, auto-approval from precedents) |
| `PUT` | `/approvals/settings` | Change them at runtime: validated, written to the config file, applied at once, traced as `mesh.approval_settings_edit` |
| `GET` | `/approvals/precedents` | mem7 precedents per tool and agent, and whether the next call would pass on them |
| `POST` | `/approvals/precedents/forget` | Drop one tool + agent's decisions from mem7 (`{"tool", "agent"}`) |
| `GET` | `/policies` | List all policies (sorted by specificity) |
| `GET` | `/policies/files` | The files of `policy_dir`, each with the fingerprint of its content |
| `GET` | `/policies/files/{name}` | One policy file as text, its fingerprint in `ETag` |
| `PUT` | `/policies/files/{name}` | Replace an existing policy file: `If-Match` with the fingerprint read, previous version kept in `.bak`, whole set validated, restored on refusal, applied at once, traced as `mesh.policy_file_edit` |
| `PUT` | `/policies/{agent}/tools/{tool}` | Set one tool's action for one agent in its policy file (`allow`, `deny`, `human_approval`, `inherit`); see [Tool Classification](tool-classification.md#changing-one-tools-action) |
| `GET` | `/tools/decisions` | What the policy decides for every tool, for `?agent=<id>`, before any call |
| `GET` | `/tools/pins` | Upstream tools held back by `pin_tools` (new or changed), with both descriptions |
| `POST` | `/tools/pins/accept` | Pin the current version of `{"tools": [...]}` or of every pending tool of `{"server": "..."}` |
| `GET` | `/grants` | List active grants |
| `POST` | `/grants` | Create a grant |
| `DELETE` | `/grants/{id}` | Revoke a grant |
| `GET` | `/halts` | Emergency stops in force |
| `POST` | `/halts` | Stop `{"scope": "all" \| "agent" \| "session", "target", "reason", "by"}`; see [Emergency stop](emergency-stop.md) |
| `POST` | `/halts/{id}/resume` | Lift a stop and restore the grants it revoked |
| `GET` | `/metrics` | Prometheus counters (mem7 decision writes) |
| `GET` | `/health` | Health check and stats; `catalog` counts the changes of the tool catalogue caused by upstreams |
| `GET` | `/version` | Version info |

Data plane (never gated by `admin_token`): `/decide`, `/tool/{name}`, `/mcp`, `/tools`, `/mcp-servers`, `/health`, `/version`. Every other route is control plane: it requires `Authorization: Bearer <admin_token>`, or a loopback caller when no token is set. See [Control-plane auth](control-plane-auth.md).

---


## Project structure

```
flux7-mesh/
├── cmd/
│   ├── mesh7/             # Main binary (entry point, wiring, auto-proxy, trace verify)
│   └── mesh/              # Approval CLI (pending/approve/deny/watch)
├── auth/                  # Agent identity: JWT validation, JWKS cache, legacy agent: form
├── config/                # YAML config parsing + validation
├── registry/              # Tool registry (OpenAPI + MCP + CLI imports)
├── policy/                # Rule evaluation (globs, conditions, fail-closed)
├── proxy/                 # HTTP handler (auth → rate limit → policy → forward → trace)
├── mcp/                   # MCP client/server/transport (stdio + SSE + streamable HTTP)
├── approval/              # Channel-based approval store with timeout
├── grant/                 # Temporal grants (TTL-based sudo)
├── halt/                  # Emergency stop (shared through SQLite, reloaded every second)
├── storage/               # SQLite durable state (approvals, grants, halts survive restarts)
├── ratelimit/             # Sliding window + loop detection
├── supervisor/            # Content isolation + injection detection
├── exec/                  # Secure CLI execution (no shell, arg validation)
├── trace/                 # In-memory + JSONL (hash chain) + OTEL export
├── internal/              # Shared helpers: glob matching, SSRF guard
├── policies/              # Per-agent policy files (used with policy_dir)
├── sdk/python/            # Python SDK (pip install flux7-mesh)
├── plugin/                # Claude Code plugin skills (approve, catalog, setup, status, traces)
├── contrib/systemd/       # mesh7.service unit for daemon mode
├── examples/              # Example configs (filesystem, petstore, travel, langchain)
└── docs/                  # CLI tools guide, OTEL guide, supervisor protocol
```


## Tests

```bash
go test ./...              # all tests
go test ./... -race        # with race detector
```

412 Go test functions across 17 packages + 77 Python SDK tests, covering config parsing, policy evaluation (string operators, dispatcher floor), JWT auth validation, HTTP/MCP proxy flows, MCP session binding, approval lifecycle, grant lineage, mem7 auto-approve, supervisor agent whitelist, CLI execution security, SSRF guard, rate limiting, tracing and the hash chain, OTEL export, supervisor content isolation, injection detection, durable state persistence, auto-proxy daemon detection, and the `mesh7-hook` PreToolUse hook.
