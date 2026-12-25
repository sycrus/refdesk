# Project story

Why refdesk exists, what has gone wrong so far, and how it was built. For what it does and how to start it, see the [README](../README.md).

## In brief

**The problem.** A designer's brief is vague ("boats at night for a whisky label"), and the hard part is not finding pictures but finding ones they can *use*: the right rights status, a correct credit line, and a reason it fits that holds up when a client asks. Keyword search gives none of that, and a language model on its own will happily invent attributions.

**The requirements I turned that into.**
- Every factual claim on a board traces to a field in the museum's record, or is flagged for a person.
- Rights come only from the museum's own flag, shown as stated, never inferred.
- Nothing is exported until a named person approves it, and the server, not the UI, enforces that.
- Local models by default; any paid call needs a key, a budget and an explicit `--approve`, with no silent fallback.

**What I built.** A FastAPI service and React UI over 2,588 Met paintings: retrieval (metadata, CLIP and a combination), a generator that writes claims tied to record fields, code that checks each claim, a judge from a different model family (`phi4`) that checks each one again, approval gates, a provenance-pack export, a read-only MCP server, and an evaluation harness. Deployed as a non-root, scanned container on Render, with a read-only demo profile enforced by the API and proved by a test.

**How I know whether it works.** Evaluation came before claims. The first golden set was synthetic and is used only to test the harness. For the hand-labelled set (`golden-v1`), Claude proposes labels and phi4 checks them, and I review every one. Two trust rules decide whether that set can be frozen: my own blind labels measure how far the proposals agree with me, and an anchoring check measures whether seeing a proposal biased my review. Round 1 failed the anchoring check: in review I changed far fewer labels than I disagreed with when labelling blind. So round 2 adds blind cases and a relabel, instead of publishing a number I couldn't defend. See [`docs/adr/ADR-018-golden-set-synthetic-v0.md`](adr/ADR-018-golden-set-synthetic-v0.md).

**What broke, and what I did.** Recording the demo boards exposed three gaps, now tracked: style requests for in-copyright artists are not declined yet ([#217](https://github.com/sycrus/refdesk/issues/217), decision contract written); a period stated in the brief ("twentieth-century") is ignored unless set as a condition; and the opinion flag fires on most items, which is noise. Building the demo image also caught my own design mistake (baking images the UI never used) when 12 of 65 Met images had changed within a month; it is in the [AI-assist log](ai-assist-log.md).

**What's next.** Freeze `golden-v1` and publish retrieval and rationale results with intervals; fix the period gap with a before-and-after eval; build the intake decline; compare a Mistral model (Ministral 3 14B) against the current generator on the same eval.

## How it was built: with a coding agent, under rules

Most of the code was written with Claude Code, as an agent working through GitHub Issues: 313 commits, 125 merged PRs and 96 closed issues between 11 October and 25 December 2026. The point was not speed alone, so the agent works under rules that keep the system explainable and the decisions mine:

- **Permissions.** Pushing, merging, new dependencies, `gh api`, Docker, pulling models and any `--approve` (paid) run all wait for me ([`.claude/settings.json`](../.claude/settings.json)). The agent may not widen its own permissions.
- **Decisions stay human.** Golden-set labels, ADR reasoning, decision-contract costs and residual-risk calls are mine; the agent drafts scaffolding and asks ([`CLAUDE.md`](../CLAUDE.md), "Learning mode").
- **Tests first** for scorers, adapters, loop controls and rights logic; CI runs the Python suite, the UI tests, browser tests with an accessibility check, and a container build, smoke test and scan on every PR.
- **Every AI-introduced defect is logged** with how it was caught and fixed: 36 so far, in [`docs/ai-assist-log.md`](ai-assist-log.md). They include a broken workflow file, a test that only passed locally, and a design mistake caught by CI.
- **Decisions are written down**: 26 ADRs in [`docs/adr/`](adr/), each with the options considered. Seven are accepted; the rest are still marked proposed.

## Key decisions

refdesk has two goals, judged separately (PRD Section 3): a **product hypothesis** (this workflow beats the alternatives for small studios) and a **demonstration** of designing, evaluating, governing and running an AI system. Each significant choice is recorded as an ADR in [`docs/adr/`](adr/).

| Area | Decision | Why, in short | ADR |
|---|---|---|---|
| Decision model | Kev-4B behind one decision contract; fine-tune only if it wins by a significant margin | Don't pay for training until a baseline proves it isn't enough | 001 |
| Golden sets | Synthetic v0 for the harness only; v1 proposed by Claude, checked by phi4, every label reviewed by the owner | Synthetic data tests the plumbing, never the product | 018 |
| CI | GitHub Actions on every PR | Cheap, standard, enough for now | 019 |
| Generators | Local `qwen3.5:9b`; cloud `deepseek-flash` | Local first; cloud only under a cap | 020 |
| Judge | Local `phi4`, one claim at a time, never the generator's family | A model shouldn't grade its own family's work | 021, 022 |
| Scope | Focus on evals, a public proof and the demo; MLOps work parked | Spend the time where the evidence is | 024 |
| Demo | Hosted demo on recorded runs; live sessions on the owner's machine | The chosen models are local, so a live public demo would need paid ones | 025 |
