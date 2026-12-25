# golden-v1 labelling (issue #15, ADR-018)

Work in progress for `golden-v1`. Nothing here is a golden set yet; the frozen file is written only after the trust rules pass.

## Files

| File | What | Who |
|---|---|---|
| `briefs-draft.jsonl` | 45 draft briefs by Claude Code: 15 sparse, 16 moderate, 14 rich; 4 declines; hard cases (ambiguous, culturally sensitive, over-popular). Each has a `note` saying why it is there | Joe edits, adds or removes |
| `blind-cases.json` | The 20 blind drafts (seed 0, spread across detail levels) and the inputs that built their pools | Generated |
| `blind-sheet.csv` | One row per candidate for the 20 blind cases, in random order, with no rank and no retriever name | **Joe labels** |
| `review-pools.json` | Unranked pools for the 21 non-blind retrieve cases, built the same way as the blind pools (`scripts/build_review_pools.py`) | Generated |
| `review-sheet.csv` | One row per pool candidate of the 21 non-blind cases, with Claude's proposal and phi4's verdict (`scripts/build_review_sheet.py`) | **Joe reviews** |
| `proposals-manifest.json` | Hashes and counts of Claude's proposals and phi4's verdicts for all 41 cases. The proposals themselves stay in `runs/labelling-v1/` (gitignored) until pass 2 is done | Generated |

`runs/labelling-v1/pool-sources.jsonl` (gitignored) records which retriever found each candidate. Do not open it before labelling.

## Steps

1. **Edit the briefs** in `briefs-draft.jsonl`. Then rebuild the pools, because they follow the brief text: `uv run python scripts/build_labelling_pools.py` (PowerShell or WSL2; needs `uv sync --extra embed`).
2. **Blind pass.** In `blind-sheet.csv`, for each row fill:
   - `relevant`: `y` or `n`. Relevant means it fits the brief's meaning, including its subjective qualifiers ("staged dramatically"), as far as the brief specifies them. Judge the meaning, not keywords. For reproduction briefs, rights do not matter here: the pools only hold open works.
   - `grade` (only when `y`): `2` fits the whole brief, `1` fits part of it.
   - `note`: optional, especially for close calls.

   Or use the labelling page (issue #138), which shows the brief beside each work's cached image and writes the same three columns as you go: `uv run python -m refdesk.evals.label_app`, then open http://127.0.0.1:8200. Swipe right (or `→`/`y`) for relevant, then pick grade 2 or 1; swipe left (or `←`/`n`) for not relevant; ↶ Back (or `Backspace`) to fix a card; the note box is below the card. It shows no rank or retriever. Works without a cached image show a link to the museum record instead. From another device over Tailscale: run it with `--token`, then `tailscale serve --http=8200 http://127.0.0.1:8200` (no firewall rule needed), and open `http://<this PC's tailnet name>:8200/?t=<token>` with the token it prints. Without the token the page refuses every request.
3. **Second blind pass, a day later.** Copy the sheet to `blind-sheet-pass2.csv`, clear the `relevant`, `grade` and `note` columns without reading them, and label again. This measures your self-agreement. With the page: `uv run python -m refdesk.evals.label_app --pass2` does the copy and clearing for you, and resumes the same file on later runs.
4. **Then Claude Code proposes** references for every case, `phi4` judges each proposal, and you review the 21 non-blind cases. Review in the page: `uv run python -m refdesk.evals.label_app --review` labels `review-sheet.csv` (315 rows). Each card shows Claude's proposal and phi4's verdict, or says Claude did not propose it. Label every work yourself with the step-2 rules; your decision on each proposal (accepted, rejected, regraded) and any work you add are derived from your labels.
5. **Trust rules** (`refdesk.evals.labelling.trust_check`): the gap must be at most 5 points on the paired interval, and your review corrections at most 5 points below your blind disagreement. Only then is `evals/golden/golden-v1.jsonl` written and frozen. Run `uv run python scripts/golden_v1_report.py` at any stage for the report (pending parts show as pending); add `--freeze` to write `golden-v1.jsonl` once everything passes. Freezing is Joe's call.

## The labelling page

The hand-labelled set (`golden-v1`) is built on a small local page (`refdesk.evals.label_app`, port 8200) that shows one work at a time: the brief, the work's cached open image, and its record fields. Swipe right or tap ✓ for relevant and pick a grade (2 fits the whole brief, 1 fits part of it); swipe left or tap ✗ for not relevant. Each label is written to the sheet as soon as it is given.

<p align="center">
  <img src="../../../docs/images/labelling-review.png" width="360" alt="The labelling page in review mode: the brief, the work's image and record fields, Claude's proposed grade and phi4's check, and the relevant / not relevant buttons">
</p>

It runs in three modes, so each label can be compared with the others:

- **Blind pass** (`label_app`): I label 20 cases with nothing about how a work was found: no rank, no retriever, no proposal.
- **Second blind pass** (`label_app --pass2`, a day later): the same cases again in a different order, with my first labels hidden. This measures how far I agree with myself.
- **Review** (`label_app --review`, shown above): the other 21 cases, with Claude's proposed grade and `phi4`'s check of it on each card. I still label every work myself; the proposal is there for reference.

The page never makes a proposal of its own: the blind passes show none, and review shows the one Claude made earlier. It never reads which retriever found a work.

## Known limits

- Pools come from the system's own retrievers plus 2 random records per case. Relevant works none of them found cannot be labelled, so recall on v1 is recall within the pools.
- Met records have no long description text; relevance rests on title, artist, date, medium, subject tags and the image.
