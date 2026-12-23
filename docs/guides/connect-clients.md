# Connect Claude Code and Antigravity

One mesh can serve both: one config file, one set of traces, one approval
queue, and a policy for each client. Three steps: run the mesh, write a policy
per client, register the mesh in each one.

!!! note "Version"
    Antigravity needs a mesh7 later than v0.24.0. Up to that version, tools
    were listed with a dot in their name, and Antigravity drops those.

## 1. Run the mesh once, for everybody

```bash
mesh7 serve --config ~/.config/mesh7/config.yaml
```

Run it [as a service](../mesh7/deployment-modes.md#running-mesh7-as-a-service)
to keep it across sessions. Each client then starts a small `mesh7 --mcp`
process that relays to it. Without a running mesh, the first client starts one
and the second loses it when the first quits.

## 2. One policy per client

```yaml title="config.yaml"
policies:
  - name: claude
    agent: "claude"
    rules:
      - tools: ["filesystem.read_*", "filesystem.list_*"]
        action: allow
      - tools: ["filesystem.write_file", "filesystem.edit_file"]
        action: human_approval

  - name: antigravity
    agent: "antigravity"
    rules:
      - tools: ["filesystem.read_*", "filesystem.list_*"]
        action: allow

  - name: default
    agent: "*"
    rules:
      - tools: ["*"]
        action: deny
```

What no rule names is refused. Start a new client with reads only, then widen
from what its traces show.

## 3. Register the mesh in each client

=== "Claude Code"

    ```bash
    claude mcp add --scope user mesh7 -- \
      mesh7 --mcp --config "$HOME/.config/mesh7/config.yaml" --mcp-agent claude
    ```

    `--scope user` makes it available in every project; the default is the
    current one only. Restart Claude Code, or type `/mcp` to reconnect.

=== "Antigravity CLI"

    ```bash
    agy mcp add mesh7 -- \
      mesh7 --mcp --config "$HOME/.config/mesh7/config.yaml" --mcp-agent antigravity
    ```

    Quit `agy` and start it again: a session keeps the tool list it loaded at
    start. `agy mcp list` shows the entry.

Two details matter:

- **`--mcp-agent` is the client's name in policies and traces.** It defaults to
  `claude`: leave it out for Antigravity and it gets Claude's rights, under
  Claude's name.
- **The config path is absolute, and the same for both.** A client relays only
  to a mesh serving the same file.

Then remove from each client the MCP servers the mesh now serves. A server the
client reaches directly is not governed.

## 4. Check

Ask each client to read a file through mesh7, then look at who called:

```bash
curl -s 'http://localhost:9090/traces?agent=antigravity&limit=5' | jq -r '.[] | "\(.tool)  \(.policy)"'
```

## Tool names: a dot in policies, none in clients

| Where | Name |
|---|---|
| Policies, traces, approvals, grants, HTTP API | `filesystem.read_file` |
| Tool list of an MCP client | `filesystem_read_file` |
| As Claude Code shows it | `mcp__mesh7__filesystem_read_file` |
| As Antigravity shows it | `mcp_mesh7_filesystem_read_file` |

Always write policies with the dot. A call is accepted in either form and
judged by the same rule. If two tools end up with the same name without a dot,
both are listed with it, and a call that could mean either is refused.

## What each client still does outside the mesh

| | MCP tools | Built-in tools (shell, files) |
|---|---|---|
| Claude Code | governed | governed with [`mesh7-hook`](claude-code.md#2-install-the-hook-in-observe-mode) |
| Antigravity CLI | governed | **not governed**: only its own permissions apply |

Both clients also keep their own permission prompts in front of the mesh.
`agy -p` cannot show one, so an MCP call there is refused by `agy` itself
unless its `settings.json` allows the tool under `permissions.allow`.

The name given by `--mcp-agent` is declared, not proven: it separates the
clients of one user, not hostile ones. For a proven identity, use
[JWTs](../mesh7/jwt-auth.md).

## If a client shows no tools

| Symptom | Cause |
|---|---|
| Antigravity connects but has no tools; its log says `violates` | mesh7 v0.24.0 or older, or `agy` not restarted since the upgrade |
| The upgrade seems to have no effect | the service runs another copy of the binary: compare `type -a mesh7` with the service's path |
| Tools are listed but refused | no rule for this agent; `hide_denied_tools: true` stops listing them |
