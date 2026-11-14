# Control Plane Authentication

mesh7 serves two distinct kinds of endpoints. They have different audiences and
different trust requirements, so they are authorized differently.

## Data plane vs control plane

| Plane | Endpoints | Who calls them | Auth |
|-------|-----------|----------------|------|
| **Data** | `POST /tool/{name}`, `POST /decide`, `POST`/`DELETE /mcp`, `GET /tools`, `GET /mcp-servers`, `GET /health`, `GET /version` | Agents | Per-agent identity (see [JWT Authentication](jwt-auth.md)) |
| **Control** | `GET /traces`, `GET /traces/{id}/why`, `GET /traces/verify`, `GET /otel-traces`, `GET/POST /grants`, `DELETE /grants/{id}`, `GET /approvals`, `GET /approvals/{id}`, `POST /approvals/{id}/approve`, `POST /approvals/{id}/deny`, `GET /sessions`, `GET /sessions/{id}`, `GET /policies`, `GET /metrics` | Operators, dashboards, supervisors | Admin token (this page) |

The control plane is the governance plane: reading the full trace history,
resolving approvals, and minting temporal grants. A caller with control-plane
access can override the policy decisions the data plane enforces. Therefore it must be
authenticated independently of agent identity.

!!! warning "Why this matters"
    A temporal grant bypasses `human_approval`. If `POST /grants` were
    unauthenticated, any process that can reach the port could mint itself a
    grant and neutralise the approval gate. The control-plane guard closes that
    path; see also [Approval Flow](approval-flow.md) and
    [grant semantics](approval-flow.md#temporal-grants).

## Configuration

```yaml
auth:
  admin_token_file: /etc/mesh7/admin.token   # or admin_token, or MESH_ADMIN_TOKEN
  admin_scope: writes                        # all (default) | writes
```

| Field | Required | Default | Description |
|-------|----------|---------|-------------|
| `admin_token` | No | — | Secret required (as `Authorization: Bearer <token>`) on control-plane endpoints. Compared in constant time. |
| `admin_token_file` | No | — | Read the secret from a file (first line, trimmed) instead of the YAML. A missing or empty file stops mesh7 at start, rather than leaving the control plane open. |
| `admin_scope` | No | `all` | What the token guards. `all`: every control-plane endpoint. `writes`: only the requests that change something; reads stay open to loopback callers. |

Precedence: `MESH_ADMIN_TOKEN` in the environment, then `admin_token`, then
`admin_token_file`.

!!! tip "Check before a restart"
    `mesh7 validate --config <file>` reads the token as the daemon would and
    prints the control-plane mode it will run in. A client that gates its tools
    on mesh7 being up (a Claude Code health hook, for instance) loses all of
    them if the daemon refuses to start, so validate first.

### Behaviour

- **`admin_token` set**: every control-plane request must send
  `Authorization: Bearer <token>`. Anything else returns `401`, from any
  interface (local or remote).
- **`admin_token` set, `admin_scope: writes`**: every request that changes
  something (`POST`, `PUT`, `DELETE`: approve, deny, policies, grants, halts,
  pins, upstreams) needs the token; reads (`GET`, `HEAD`) stay open to loopback
  callers only, so a local watcher can follow decisions without holding it.
  One write is an exception: engaging the emergency stop (`POST /halts`) stays
  open to loopback, because a stop typed in a hurry must not meet a `401`.
  Resuming (`POST /halts/{id}/resume`) needs the token, so a stopped agent
  cannot restart itself.
- **`admin_token` unset**: the control plane accepts **loopback callers only**
  (`127.0.0.1`, `::1`). Remote requests return `401`. This makes the
  localhost-only posture explicit rather than silently exposing the governance
  plane on every interface.

The **data plane is never gated by `admin_token`**: agents keep calling tools
with their own identity regardless of this setting.

```
admin_token unset:
  127.0.0.1  → GET /traces    200
  10.0.0.5   → GET /traces    401
  10.0.0.5   → POST /tool/... 200   (data plane, unaffected)

admin_token: s3cret
  any IP + Bearer s3cret → control plane 200
  any IP, wrong/no token → control plane 401
```

## Agents on the same host

With no token, "loopback only" does not keep out a local agent: an agent with a
shell on the mesh7 host can `POST /approvals/{id}/approve` for its own held
call, and the approval message itself names that route. `approved_by` does not
help either: mesh7 records the `resolved_by` the caller sends, and falls back to
`http:<address>` only when it is empty. It is a declaration, not an identity.

`admin_scope: writes` is the answer for that case: the agent can still read its
traces, but it can no longer settle an approval, mint a grant or edit a policy
without the token. Give the token to the supervisor (sup7 `mesh.token_file`), to
the operator CLI and to the dashboard, never to the agents.

!!! warning "A barrier, not isolation"
    When agents run as the same Unix user as mesh7, they can read whatever that
    user can read, the token file included. Keep the token out of the agents'
    environment and out of any shell profile they inherit, and refuse commands
    that name it in your agent hooks. For a deployment where agents must not be
    able to rewrite their own governance, put the config, the policies, the
    token and the mesh7 binary under a user the agents cannot write as (root,
    files readable by the service), or run the agents under another user or in
    a container.

!!! note "A relay that holds the token"
    Any service that forwards control-plane requests with the token attached (a
    dashboard proxy, for instance) re-opens the path unless it authenticates
    its own callers. Do not give the token to a relay that anyone on the host or
    network can call.

## Operating with a token

The operator CLI sends the token on every control-plane command (`pending`,
`show`, `approve`, `deny`, `watch`, grants, `halt`, `resume`, `upstream`,
`pin`). It reads it from `MESH_ADMIN_TOKEN`, or from the file
`MESH_ADMIN_TOKEN_FILE` names. It never looks a file up on its own: a CLI that
found the token by itself would settle an agent's approval for it.

```bash
MESH_ADMIN_TOKEN_FILE=/etc/mesh7/admin.token mesh7 approve abc123
```

```bash
# Read traces from a remote operator host
curl -H "Authorization: Bearer $MESH_ADMIN_TOKEN" \
  https://mesh.internal:9090/traces?agent=audit7

# Approve a pending request
curl -X POST -H "Authorization: Bearer $MESH_ADMIN_TOKEN" \
  https://mesh.internal:9090/approvals/abc123/approve
```

## Transport security (TLS)

mesh7 serves plaintext by default and logs a warning at startup to make that
explicit. There are two ways to add TLS, in order of preference:

**1. Terminate at the ingress (recommended).** Put mesh7 behind a reverse proxy
or service mesh (nginx, Caddy, Traefik, a cloud load balancer, or Istio/Linkerd
mTLS) and keep mesh7 on loopback or an internal network. The certificate lives
at the ingress, and mesh7 stays simple. This is the idiomatic sidecar posture.

**2. In-binary TLS (standalone).** For a single-host deployment with no ingress,
point mesh7 at a certificate and key directly:

```yaml
tls:
  cert_file: /etc/mesh7/tls/cert.pem
  key_file: /etc/mesh7/tls/key.pem
```

When both are set, mesh7 serves HTTPS. The certificate can come from your
internal CA, Let's Encrypt (if the host has a public domain), or be self-signed
for trusted internal use (clients must then trust it).

!!! note "Loopback needs no TLS"
    With the default loopback-only posture, traffic never leaves the host and
    TLS adds little. TLS matters once mesh7 is reachable across the network,
    which is also when you should set an `admin_token`.

## Recommendations

- **Local development**: leave `admin_token` unset, since loopback-only is enough.
- **A host where agents run**: set a token with `admin_scope: writes`, so
  agents cannot settle their own approvals, and follow the warning above.
- **Shared or containerised deployments**: set `admin_token` (or
  `MESH_ADMIN_TOKEN`) so the control plane is reachable only with the secret.
  Combine with TLS at the ingress so the token is not sent in clear.
- Treat the admin token like any operator credential: rotate it, scope who
  holds it, and keep it out of agent-visible configuration.

## See also

- [JWT Authentication](jwt-auth.md): data-plane agent identity
- [Approval Flow](approval-flow.md): what the control plane operates on
