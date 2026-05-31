# P01_CREATE_TOY_DOC_A

Lane: green

## Purpose

Create toy Workflow 2 document A.

## Scope

Allowed:
- create or update docs/toy_workflow2/phase_a.md
- write run artifacts under runs/<run_id>/phases/P01_CREATE_TOY_DOC_A/

Forbidden:
- provider calls
- GitHub API calls
- browser or network access
- auto-merge, deployment, live trading, or paper trading

## Validation

- docs/toy_workflow2/phase_a.md exists
- runs/<run_id>/phases/P01_CREATE_TOY_DOC_A/handoff.md exists
- runs/<run_id>/phases/P01_CREATE_TOY_DOC_A/review.md exists
- runs/<run_id>/phases/P01_CREATE_TOY_DOC_A/verdict.json records PASS
