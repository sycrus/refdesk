<div align="center">

# refdesk

**Art references you can actually use, with the reasons and the paperwork attached.**

[![ci](https://github.com/sycrus/refdesk/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/sycrus/refdesk/actions/workflows/ci.yml)
[![container](https://github.com/sycrus/refdesk/actions/workflows/container.yml/badge.svg?branch=main)](https://github.com/sycrus/refdesk/actions/workflows/container.yml)

[Live demo](https://refdesk-demo.onrender.com) · [Features](#features) · [Quick start](#quick-start) · [How it works](#how-it-works) · [Status](#status) · [Project story](docs/project-story.md) · [Documentation](#documentation)

[![The demo's example boards: briefs with thumbnail previews, works counts and flagged-item counts](docs/images/demo-boards.png)](https://refdesk-demo.onrender.com)

</div>

Designers and art directors often want museum paintings for a pitch, a campaign or a brand, but finding ones they can use means searching site by site, guessing at rights and copying credit lines by hand. refdesk takes a creative brief ("quiet interiors, soft north light, muted greens") and returns a board of public-domain paintings, each with a reason it fits and a rights trail. Anything it could not verify is flagged for a person.

The [live demo](https://refdesk-demo.onrender.com) shows recorded example boards and is read-only. The free host can take up to two minutes to wake.

## Features

- **Reasons you can check.** Each work has a short explanation in the brief's own terms, and every factual claim names the museum record field it came from.
- **A rights trail.** Each work shows its source, the rights flag the museum gives it and when that was checked.
- **Doubts are flagged.** A claim that fails a check marks the work *Needs human check* and names the claim.
- **Approval before export.** Nothing leaves as a provenance pack (CSV) until a named person approves it. The server enforces this, not the UI.
- **Local by default.** Cloud models need a key, a budget and explicit approval, and every board records where its brief was sent.
- **Read-only MCP server.** An AI assistant can search and read records, but cannot approve or export.

![A recorded board: images first, with the run's gates, models and approval state in the side panel](docs/images/demo-board.png)

<details>
<summary>More screenshots</summary>

Writing a brief:

![The landing: a short brief, with usage mode and machine options](docs/images/demo-landing.png)

The evidence behind one work:

![A work open in the lightbox: the fit sentence, the claims with their record fields, and the rights record](docs/images/item-evidence.png)

A board made on the mock server, tagged as such:

![The board after a run on the mock server: images first, and the mode line and Mock tag saying how it was made](docs/images/board-shortlist.png)

</details>

## Quick start

You need [uv](https://docs.astral.sh/uv/) and Node.js with npm. This path uses 50 records and a mock model server, so it needs no GPU or keys. Commands are for PowerShell.

```powershell
git clone https://github.com/sycrus/refdesk.git
cd refdesk
uv sync
cd ui; npm install; npm run build; cd ..
uv run python -m refdesk ingest met --limit 50
uv run python -m refdesk.llm.mock_server --port 8100
```

The ingest takes about a minute. Leave the mock server running and start the API in a second terminal, in the same folder:

```powershell
$env:REFDESK_RETRIEVER = "jaccard"   # WSL2: export REFDESK_RETRIEVER=jaccard
uv run uvicorn refdesk.api.app:app --port 8000
```

Open http://localhost:8000 and write a brief, such as "portrait of a woman in oil". You should get a board tagged **Mock**: the paintings and rights records are real, but the explanations are test answers.

For the full collection, settings and each step of using a board, see the [setup guide](docs/setup.md). For real models and image search, see [optional features](docs/optional-features.md).

## How it works

```mermaid
flowchart LR
  subgraph S1 [1. Build the library, once]
    direction TB
    M[Museum open-access API] --> ST[(Records with rights flags)]
    ST --> IX[Images + similarity index,<br/>open works only]
  end
  subgraph S2 [2. Answer a brief]
    direction TB
    BR[Brief] --> R[Retrieve candidates]
    R --> G[Write claims + fit sentence]
  end
  subgraph S3 [3. Check every claim]
    direction TB
    V1[Code checks each claim<br/>against the record] --> V2[Judge from another<br/>model family]
    V2 --> F[Verified, or<br/>Needs human check]
  end
  subgraph S4 [4. Sign off]
    direction TB
    RV[Review flagged items] --> AP[Approve] --> EX[Export provenance pack]
  end
  S1 --> S2 --> S3 --> S4
```

Three ideas carry the design:

- **Facts come from records, not from the model.** The model writes claims that each point at a field in the museum's record (artist, date, medium). Code checks every claim against that field. A model never makes up an attribution, date or rights status: if it can't be read from the source, it is marked *Unverified*.
- **Nothing marks its own homework.** The judge that checks claims always comes from a different model family than the one that wrote them.
- **The gates live in the API.** Review, approval and export are enforced on the server. The UI only shows their state, so it can't skip a step.

| Part | Built with |
|---|---|
| API | Python 3.12, FastAPI, SQLite |
| UI | React and TypeScript (Vite), served by the API |
| Search | Metadata matching (Jaccard), image similarity (OpenCLIP and FAISS), or both combined |
| Models | `qwen3.5:9b` writes and `phi4` judges, both local through Ollama; a mock server is the default |

More in [architecture](docs/architecture.md).

## Status

Everything above is built, over 2,588 records from the Met's European Paintings, 2,308 of them open. **There are no product claims yet**: every evaluation so far uses a synthetic golden set, made only to test the harness.

The hand-labelled set failed its first anchoring check, which tests whether seeing a proposed label biased the review. It is now in a second round ([#15](https://github.com/sycrus/refdesk/issues/15)). Next come a quality bar for rationales ([#102](https://github.com/sycrus/refdesk/issues/102)) and public results ([#178](https://github.com/sycrus/refdesk/issues/178)). Known gaps are in the [project story](docs/project-story.md).

## Documentation

| Guide | What it holds |
|---|---|
| [Project story](docs/project-story.md) | The problem, what broke, key decisions, and how it was built with a coding agent |
| [Setup](docs/setup.md) | Full install, using a board, settings, checks before committing |
| [Optional features](docs/optional-features.md) | Image similarity, real models, paid calls, MCP |
| [Architecture](docs/architecture.md) | What is built and how it connects, module by module |
| [Evaluations](evals/README.md) | Golden sets, metrics, commands and reports; [how golden-v1 is labelled](evals/labelling/v1/README.md) |
| [Eval gate policy](docs/eval-gate-policy.md) | Metric definitions, noise and gates |
| [Data sources](docs/data-sources.md) | Licences, rights flags, rate limits, drift |
| [PRD](docs/prd.md) and [problem statement](docs/problem-statement.md) | The working spec, and the decision refdesk improves |
| [Decision records](docs/adr/README.md) | The ADRs |
| [AI-assist log](docs/ai-assist-log.md) | Defects introduced by AI assistance, and how they were caught |
| [Usability](docs/usability/README.md) and [design](design/design-system.md) | Test protocol and templates; tokens and component specs |

## Rights and credits

refdesk records what each museum states. It is not legal advice. Only collections whose terms and machine-readable flags confirm open use are ingested; permission-required collections (including Singapore national collections) are not scraped. Images are fetched only for works the source marks as open, and only from the source's own image host.

Records and images come from [The Met Collection API](https://metmuseum.github.io/). The Met does not endorse this project.

## License

refdesk is source-available under the [PolyForm Noncommercial License 1.0.0](LICENSE): you may use, change and share it for noncommercial purposes. Commercial use needs a separate licence from the copyright holder.

Third-party material keeps its own terms: the Met's records and images, the fonts in `ui/public/fonts/` (SIL Open Font License), and the `grilling` and `grill-me` skills in `.claude/skills/` (MIT, Matt Pocock). Notices for the software and fonts in the built UI are in [`THIRD_PARTY_NOTICES.txt`](ui/public/THIRD_PARTY_NOTICES.txt).
