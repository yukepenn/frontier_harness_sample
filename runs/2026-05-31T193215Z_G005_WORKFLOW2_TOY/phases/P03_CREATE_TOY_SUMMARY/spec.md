# P03_CREATE_TOY_SUMMARY

Lane: green

## Purpose

Create toy Workflow 2 summary.

## Scope

Allowed:
- create or update docs/toy_workflow2/summary.md
- write run artifacts under runs/<run_id>/phases/P03_CREATE_TOY_SUMMARY/

Forbidden:
- provider calls
- GitHub API calls
- browser or network access
- auto-merge, deployment, live trading, or paper trading

## Validation

- docs/toy_workflow2/summary.md exists
- runs/<run_id>/phases/P03_CREATE_TOY_SUMMARY/handoff.md exists
- runs/<run_id>/phases/P03_CREATE_TOY_SUMMARY/review.md exists
- runs/<run_id>/phases/P03_CREATE_TOY_SUMMARY/verdict.json records PASS
