# Local setup, Grok, MCP, and safety controls

This note is for a source checkout of [blower1000/ARTEX](https://github.com/blower1000/ARTEX).
The supported production path remains Docker Compose in [INSTALL.md](../INSTALL.md).
Do not commit `.env`, `config.json`, JWTs, or API keys.

## Version

This tree is upstream `main` after release **v0.7.3** (176 commits past tag `v0.7.3` at
the time of writing). CVE-2026-151924 is fixed in **0.7.1** and later. Stay on 0.7.2+
(this checkout is newer than 0.7.3).

## Source build (no Docker)

Needs Go (see `go.mod`), Node 22, and PostgreSQL 16.

```bash
# PostgreSQL: create a local role and database, then point ARTEX at it.
# Use your own password; do not reuse the CI fixture password in a shared host.
export ARTEX_PG_DSN='postgres://artex:YOUR_DB_PASSWORD@127.0.0.1:5432/artex?sslmode=disable'

# Frontend + embedded UI binary
( cd web && npm ci && npm run build:static )
rm -rf server/webui/dist && mkdir -p server/webui && cp -r web/out server/webui/dist
CGO_ENABLED=0 go build -tags embedui -o artex ./cmd/artex

# Tests (PostgreSQL-backed packages skip without ARTEX_PG_DSN)
export PATH="/path/to/node22/bin:$PATH"   # Node 22; a newer node on PATH can break the web toolchain
ARTEX_PG_DSN="$ARTEX_PG_DSN" bash scripts/verify.sh --keep-going
```

On a developer machine without Docker, agent isolation cannot start workers.
`ARTEX_SANDBOX=required` (the default) then refuses to start tasks. A non-root
source run also fails the isolation self-test unless you pass
`ARTEX_ALLOW_UNISOLATED=1` (development only). For a console-only smoke check,
`ARTEX_SANDBOX=off` is the documented degraded mode. Leave sandbox **required**
and isolation enforced for any real task.

The first visit to `http://127.0.0.1:8787/setup` asks for the one-time setup token
printed on stderr at startup. Do not paste that token into tickets or commits.

## Grok (OpenAI-compatible)

ARTEX already speaks OpenAI-compatible `/v1/chat/completions`. Point it at xAI:

| Variable | Value |
| --- | --- |
| `ARTEX_LLM_PROVIDER` | `openai` |
| `ARTEX_LLM_BASE_URL` | `https://api.x.ai/v1` |
| `ARTEX_LLM_MODEL` | a model id from the xAI catalog |
| `OPENAI_API_KEY` | the xAI API key |

`XAI_API_KEY` is not read by ARTEX. Map it in the shell:

```bash
export XAI_API_KEY='...'                 # never write this into a committed file
export OPENAI_API_KEY="$XAI_API_KEY"
export ARTEX_LLM_PROVIDER=openai
export ARTEX_LLM_BASE_URL=https://api.x.ai/v1
export ARTEX_LLM_MODEL='<model-id>'
```

You can also leave the environment empty and create an **OpenAI** profile in
**System → LLM** with base URL `https://api.x.ai/v1`. The model list and connection
test only reach public addresses, which `api.x.ai` is.

Exploration needs a working LLM. The console starts without one.

## MCP for an external client

This tree does **not** expose a Streamable HTTP MCP endpoint at `/mcp` on the panel.
The built-in operator MCP server is **stdio**: `cmd/artex-mcp-server`.

```bash
go build -trimpath -o artex-mcp-server ./cmd/artex-mcp-server
export ARTEX_URL=http://127.0.0.1:8787
export ARTEX_TOKEN='<operator JWT>'   # from POST /api/auth/login; never commit
./artex-mcp-server
```

Configure the MCP client to launch that binary on stdio and pass `ARTEX_URL` and
`ARTEX_TOKEN`. The process sends `Authorization: Bearer <token>` to the panel API
and refuses redirects so the token cannot leak to another origin.

Read-only tools include `artex_health`, `artex_list_tasks`, `artex_get_task`,
`artex_get_task_coverage`, `artex_get_task_frontier`, `artex_get_task_egress`.
`artex_create_task` defaults to `turbo: false`. Full tool list and argument rules:
[MCP_SERVER.md](MCP_SERVER.md).

`spawn_task`, `list_tasks`, `get_task_graph`, and `pause_task` are **in-process
agent tools** used by the chat/orchestrator roles. They are not the external MCP
surface.

`cmd/artex-mcp-bridge` is the sandbox helper that talks to a task-scoped stdio MCP
container over a Unix socket. It is not an operator control plane. See
[MCP-CONTAINERS.md](MCP-CONTAINERS.md).

## Safety controls (leave these on)

Configure these **before** the first task. Do not start a task against a target
you do not own or lack written authorization to test.

### Worker sandbox isolation

- Default: `ARTEX_SANDBOX=required` (Compose also starts `artex-runner`).
- Workers run in disposable containers; the panel does not execute agent commands
  on the host when the runner is available.
- `ARTEX_SANDBOX=off` is degraded local development only.
- Details: [SANDBOX.md](SANDBOX.md), README section **Container Sandbox**.

### Scope and deny rules

- Task scope rows are the coverage denominator. Assets outside declared scope are
  not explored.
- Target gate: on by default when a task is linked to a company or asset rules.
  Turn it on at task creation. Linking `company_ids` through the API enables it.
- Block/deny rules always apply and can only narrow egress.
- README: **Scope and target gate**.

### Intercept approval gates

- Tool calls can require human approval (`string`, `regex`, or argv-prefix rules)
  under the intercept UI / `GET|POST /api/intercept/rules`.
- Leave **Turbo off** for the first tasks (`"turbo": false`) so approvals wait for
  an operator. The stdio MCP server already defaults `artex_create_task` to Turbo
  off. The web UI currently defaults Turbo on; turn it off in the create-task form.
- Deny-rule matches still wait for an operator even with Turbo on.

### Egress proxy

- With sandbox required, worker sockets go through the per-task egress proxy.
  Scope, never-allowed ranges (loopback, link-local, metadata, management), and
  deny rules are enforced there.
- Optional operator upstream proxy: `ARTEX_EGRESS_UPSTREAM_PROXY` (HTTP CONNECT,
  HTTPS, or SOCKS5). A value that cannot be used ends the proxy process rather
  than connecting directly. See `.env.example` and [SANDBOX.md](SANDBOX.md).
- Optional pacing: `ARTEX_NOISE_PROFILE=quiet|balanced|aggressive`.

### Custom worker tools (`TOOL_<NAME>`)

Custom script tools receive the params JSON on stdin. Scalar parameters are also
mirrored into the process environment as `TOOL_<NAME>` (uppercased). Example: a
parameter `target` is available as `TOOL_TARGET`. Keep tools inside the worker
sandbox; do not disable the target gate or egress policy to make a tool reach a
host.

## What this setup does not do

- It does not vendor or install third-party exploit kits.
- It does not ship API keys, setup tokens, or runner tokens.
- It does not start a task. After login, create a company, declare scope, keep
  Turbo off, confirm sandbox required, then start a task only against an
  authorized target.
