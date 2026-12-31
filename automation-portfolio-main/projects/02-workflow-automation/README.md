# Project 02 — Workflow Automation Pipeline

## Overview
End-to-end workflow automation project mirroring the documentation, sanitization, testing, and evidence structure of `01-ai-lead-scoring`.

## Repository Layout
- `overview/` — Full workflow diagram and project documentation PDF.
- `scenario/` — Sanitized workflow export (`scenario-export.json`) and redaction notes (`placeholders.md`).
- `tests/` — Test matrix (`TESTS.md`) and execution log (`TEST_RESULTS.md`).
- `docs/` — Per-scenario screenshot indexes (`Screenshots_<Case>.md`) and PDF summaries.
- `evidence/` — Walkthrough links and per-scenario PNG captures.

## Verification Cases
1. `HappyPath` — Standard payload ingestion, transformation, storage, and notification.
2. `Duplicate` — Re-submitted payload detection and idempotent skip/deduplication.
3. `Recovery` — Validation/API failure capture, inspection, and manual replay.
