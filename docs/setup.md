# Setup

The full install, using a board, and the settings. The [quick start](../README.md#quick-start) is the short version. For GPU search, real models and MCP, see [optional features](optional-features.md).

Commands work in PowerShell or WSL2. Run the steps in order; each builds on the one before. `uv run python -m refdesk --help` lists every command.

**You need:** [uv](https://docs.astral.sh/uv/), Node.js with npm (for the UI), and optionally [Ollama](https://ollama.com/) and an NVIDIA GPU for [real models and image similarity](optional-features.md).

## 1. Install and test

Installs the Python dependencies and runs the test suite. The tests run offline and need no data or keys.

```
uv sync
uv run pytest -q
```

## 2. Get the data

**Ingest records.** Fetches the Met's European Paintings records into a local SQLite store under `data/`. This takes about 45 minutes at one request per second. It is resumable, so you can stop and re-run it. Use `--limit N` for a quick partial run.

```
uv run python -m refdesk ingest met
uv run python -m refdesk stats
```

If you ran the quick start, this carries on from the 50 records you have.

**Cache images (optional).** Downloads images from the Met's own image host, for open works only.

```
uv run python -m refdesk images met
```

The UI loads open images from the Met's host itself. The cache is needed for [image similarity](optional-features.md#image-similarity), the labelling page and the image endpoint that MCP uses.

**You now have:** about 2,600 records with rights records, and cached images for the open ones if you ran the last step.

## 3. Run the app

**Start the mock model server.** It gives deterministic answers, so you can try the whole flow without a GPU or keys. Leave it running.

```
uv run python -m refdesk.llm.mock_server --port 8100
```

**Build the UI and start the API.** The API serves both the UI and the endpoints. Run this in a second terminal. Without the [similarity index](optional-features.md#image-similarity), set `REFDESK_RETRIEVER=jaccard` first (see [Settings](#settings)).

```
cd ui; npm install; npm run build; cd ..
uv run uvicorn refdesk.api.app:app --port 8000
```

**You now have:** refdesk at http://localhost:8000. If you start the API before the first UI build, restart it.

## Using a board

```mermaid
flowchart LR
  A[Write a brief] --> B[Review the board]
  B --> C[Check flagged items]
  C --> D[Approve the selection]
  D --> E[Export a provenance pack]
```

1. **Write a brief.** Describe the mood, subject or style you want. You can add conditions (a period, material or motif) and choose whether the brief may leave your machine.
2. **Review the board.** The board opens on the images: a grid of the works found, name and rights badge a click away. Captions and full cards are one click away, and every board states how it was made (see [Where a brief is sent](optional-features.md#where-a-brief-is-sent)).
3. **Check flagged items.** Anything refdesk could not verify is marked *Needs human check*, with the exact claim that failed. Keep it with a note, or drop it.
4. **Approve.** An approver signs off on the selection. refdesk does not let anything be exported before that.
5. **Export.** Download a provenance pack (CSV): every work with its source, rights basis, credit line and the date it was checked.

If a result looks wrong, use **This is wrong** on the item to report it. The report is queued for review; the board itself is not changed.

Opening any work shows the evidence behind its card: why it fits, every claim with the record field it came from, and the rights record as the museum states it.

## Settings

Set these as environment variables before starting the API: `$env:NAME = "value"` in PowerShell, `export NAME=value` in WSL2.

| Variable | Default | What it does |
|---|---|---|
| `REFDESK_RETRIEVER` | `combined` | `jaccard` (metadata only), `clip` or `combined`. The last two need the similarity index |
| `REFDESK_GENERATOR_TIER` | `mock` | Which model writes the claims; `none` gives retrieval-only boards |
| `REFDESK_JUDGE_TIER` | `mock-judge` | Which model checks them; `auto` picks one from another family |
| `REFDESK_PROFILE` | `full` | `demo` makes the API read-only |
| `REFDESK_AUTO_RESUME` | `1` | `0` stops the API resuming unfinished runs at startup |
| `REFDESK_DB` | `data/refdesk.sqlite` | The record and run store |
| `REFDESK_IMAGES_DIR` | `data/images` | Cached images |
| `REFDESK_INDEX_DIR` | `data/index/met-clip` | The similarity index the API reads |
| `REFDESK_UI_DIST` | `ui/dist` | The built UI |
| `REFDESK_API_URL` | `http://127.0.0.1:8000` | The API the MCP server calls |

The retriever and tier defaults come from `config/retrieval.yaml`. Providers, budgets and measured model VRAM are in `config/`. API keys go in `.env`; see [`.env.example`](../.env.example).

refdesk never reads `.env` itself; it is loaded per command with `uv run --env-file .env`. Don't set `UV_ENV_FILE` globally, or `pytest` will use the real models.

## Before committing

`uv run python scripts/verify.py` checks frozen golden files, `.env` and secrets. Add `--run-tests` to run CI's lint, test and UI build steps too. Evaluation commands are in [`evals/README.md`](../evals/README.md#running).
