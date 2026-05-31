# P02_CREATE_TOY_DOC_B

Lane: green

## Purpose

Create toy Workflow 2 document B.

## Scope

Allowed:
- create or update docs/toy_workflow2/phase_b.md
- write run artifacts under runs/<run_id>/phases/P02_CREATE_TOY_DOC_B/

Forbidden:
- provider calls
- GitHub API calls
- browser or network access
- auto-merge, deployment, live trading, or paper trading

## Validation

- docs/toy_workflow2/phase_b.md exists
- runs/<run_id>/phases/P02_CREATE_TOY_DOC_B/handoff.md exists
- runs/<run_id>/phases/P02_CREATE_TOY_DOC_B/review.md exists
- runs/<run_id>/phases/P02_CREATE_TOY_DOC_B/verdict.json records PASS
