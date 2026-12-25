# Optional features

All of these are off by default. Do the [setup](setup.md) first. Commands work in PowerShell or WSL2.

| Feature | Needs | Sends anything out? |
|---|---|---|
| [Image similarity](#image-similarity) | An NVIDIA GPU and about 3 GB of packages | No briefs |
| [Real local models](#real-local-models) | Ollama and a GPU | No |
| [Paid cloud models](#paid-cloud-models) | A key, a budget and `--approve` | Yes: the brief goes to the provider |
| [MCP server](#mcp-server) | The `mcp` extra | To the assistant you connect |

## Image similarity

Install the `embed` extra. It adds PyTorch and OpenCLIP, about 3 GB, and needs the GPU. Then build the CLIP index from the cached images (`images met` in [setup](setup.md#2-get-the-data)):

```
uv sync --extra embed
uv run python -m refdesk embed met
```

Skip it if you only use the metadata retriever (`jaccard`). With the index built, unset `REFDESK_RETRIEVER` to go back to the default, `combined`.

## Real local models

Pull `qwen3.5:9b` and `phi4` in Ollama. Copy `.env.example` to `.env` and set both `REFDESK_GENERATOR_TIER=local-small` and `REFDESK_JUDGE_TIER=auto` (set both, or the judge stays the mock). Then start the API with the env file. You no longer need the mock server.

```
uv run --env-file .env uvicorn refdesk.api.app:app --port 8000
```

`.env` is loaded per command; see the warning about `UV_ENV_FILE` in [Settings](setup.md#settings).

## Where a brief is sent

```mermaid
flowchart LR
  B[Brief] --> C{keep local?}
  C -->|yes| L[Local models only<br/>Ollama on your GPU]
  C -->|no| P{key, budget and<br/>--approve all present?}
  P -->|yes| CL[Cloud model,<br/>under the spend cap]
  P -->|no| ERR[Hard error:<br/>never a silent fallback]
```

By default everything runs locally, or against a mock model server for tests. Every board records where its brief was sent, and says so: a line under the wordmark and on each board gives the mode — mock, local, cloud or search-only — and any board the mock server answered also carries a **Mock** tag on its strip and its Boards card, so test answers are never mistaken for real ones.

## Paid cloud models

One LLM client for every provider. Before any request it checks keep-local, key, budget, approval and the worst-case cost against what is left of the budget; every failure is a hard error with no fallback. Paid calls need a key in `.env`, a budget in `config/budgets.yaml`, and a run with `--approve` after a dry-run estimate. A GPU `ModelManager` keeps one model loaded at a time, using measured VRAM needs from `config/models.yaml`.

`keep_local` blocks every cloud provider for that brief.

## MCP server

A separate process that calls the API over HTTP and never duplicates its logic (ADR-015). Seven read tools: `list_runs`, `get_run`, `get_record`, `get_rights_record`, `search_references`, `get_image` and `get_provenance`. Nothing through MCP can approve, export, file a report or start a board, and results are marked as untrusted museum data. Point it at another API with `REFDESK_API_URL` (default `http://127.0.0.1:8000`).

Install the extra, start the API, then run the server:

```
uv sync --extra mcp
uv run python -m refdesk.mcp_server                              # stdio
uv run python -m refdesk.mcp_server --transport http --port 8765 # http://127.0.0.1:8765/mcp
```

The HTTP transport binds to `127.0.0.1` only until auth and scopes land (#201). `uv sync --extra mcp` removes the `embed` extra; to keep both, run `uv sync --extra embed --extra mcp`.

Claude Code:

```
claude mcp add refdesk -- uv run --extra mcp --directory C:\path\to\refdesk-kit python -m refdesk.mcp_server
```

Claude Desktop (`claude_desktop_config.json`):

```json
{"mcpServers": {"refdesk": {"command": "uv", "args": ["run", "--extra", "mcp", "--directory", "C:\\path\\to\\refdesk-kit", "python", "-m", "refdesk.mcp_server"], "env": {"REFDESK_API_URL": "http://127.0.0.1:8000"}}}}
```
