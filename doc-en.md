---
name: doc-en
description: Generate a standardized Markdown document per the global documentation spec — automatically creates/reuses a docs/ folder in the current project, writes yyyy_MM_dd_HH_<doc-name>.md with a complete structure tailored to the document type. Use when the user asks to generate or consolidate a spec-compliant document (development implementation plan, architecture plan, upstream API spec, test plan, deployment guide, requirements spec, change notes, etc.).
whenToUse: The user asks for a standardized Markdown document, or types /doc-en <document type or title> (e.g. "/doc-en Order System Development Implementation Plan").
metadata:
  source: English counterpart of the doc skill (adapted from the Claude Code /doc command)
  version: 1
---

# /doc-en — Standardized Document Generation

Generate a Markdown document following the global "documentation spec": automatically create or reuse a `docs/` folder in the current project, with the filename format `yyyy_MM_dd_HH_<doc-name>.md`.

## Usage

The text after `/doc-en` in the user's message (e.g. "Order System Development Implementation Plan"), or the document type/title the user states directly, is the document to produce. If no argument is provided, ask the user which type of document they want before continuing.

Examples:
- /doc-en Order System Development Implementation Plan
- /doc-en User Center Project Architecture Plan
- /doc-en Payment Upstream API Specification
- /doc-en Regression Test Plan
- /doc-en Production Deployment Guide

## Procedure

1. **Get the timestamp** (must be real time — never fabricate or estimate):
   - Windows/PowerShell: run `Get-Date -Format 'yyyy_MM_dd_HH'` (e.g. `2026_06_25_17`).
   - POSIX shell: run `date +"%Y_%m_%d_%H"`.
2. **Determine the document name**: start from the user's title; if needed, polish it into one of the standard types — `Development Implementation Plan / Project Architecture Plan / Upstream API Specification / Test Plan / Deployment Guide / Requirements Specification`. Remove spaces and special characters (keep letters, digits, hyphens/underscores as needed).
3. **Determine the path**: `<projectRoot>/docs/<timestamp>_<doc-name>.md`. Create `docs/` if it does not exist.
4. **Generate the content**: write a structurally complete Markdown document with the write tool —
   - A top-level H1 heading (matching the filename or more complete)
   - A single metadata line right below it (date / author placeholder / version)
   - Body sections appropriate to the document type (API specs include field tables, test plans include a case matrix, deployment guides include steps and environment variables, etc.)
5. **Wrap up**: in your reply, give the final file's **absolute path** and briefly list the sections it contains so the user can locate it easily.
6. **Pre-save sanity check (reply only, never written into the document)**: pick the 3-4 relevant items for the document type from the checklist below and list them as one line at the end of your reply, so the user can double-check for blind spots. This is a **reminder, not a required section** — keep the document body clean; do not add or remove structure for it.

## Type-Aware Checklist (reminder only — never written into the document)

Identify which type the current document belongs to, take the corresponding 3-4 items, and briefly present them in the reply as "Before saving, consider: …". If the type is unclear, use the closest match or skip this step.

| Document type | Before saving, consider |
|----------------|-------------------------|
| Development Implementation Plan | ① Are prerequisites/dependencies fully listed? ② Is there a rollback/undo plan? ③ Are acceptance criteria verifiable? ④ Are tasks ordered (sequence)? |
| Change Notes | ① Is the change reversible/rollback-safe? ② Have other places referencing the change been checked? ③ Do tests need to be updated in sync? |
| Requirements Specification | ① Are non-goals/scope boundaries stated? ② Are edge and exception conditions covered? ③ Is terminology consistent? |
| Investigation / Analysis Report | ① Is it conclusion-first? ② Is evidence reproducible (files/lines/data)? ③ Are earlier wrong assumptions corrected? |
| Upstream API Specification | ① Are error codes complete? ② Is the authentication method documented? ③ Are fields (request/response) complete? |
| Test Plan | ① Does the case matrix cover the main flow? ② Are boundary/exception cases included? ③ Are expected results explicit? |
| Architecture Plan | ① Are key technology choices justified? ② Are component boundaries and data flow clear? ③ Are major trade-offs recorded? |

## Stacking with Plans / Discussions

Slash invocation shares the same session context, so it composes with prior work:

- If the session context already contains plans, requirement discussions, architecture analyses, API walkthroughs, etc., **consolidate and complete the metadata, then write it to disk** — do not discard existing content and regenerate from scratch ("consolidate, don't rewrite").
- Filename and path still follow the global spec (`docs/yyyy_MM_dd_HH_<doc-name>.md`); re-fetch the timestamp fresh with a shell command.
- Common combinations:
  - Structured plan → /doc-en XXX Development Implementation Plan
  - Architecture discussion → /doc-en XXX Project Architecture Plan
  - API walkthrough → /doc-en XXX Upstream API Specification
  - Test case discussion → /doc-en XXX Test Plan

## Notes

- **Exception files stay in place** and never go into `docs/`: `README.md`, `CHANGELOG.md`, `LICENSE`, `CONTRIBUTING.md`, inline code comments; if the project already has a framework-provided `docs/` directory, reuse it rather than overwriting its existing content.
- Multiple documents generated within the same hour share the timestamp; the document name distinguishes them.
- Default output is Markdown (`.md`); switch to another format (Word / PDF / Excel) only when the user explicitly asks.
- Re-fetch the timestamp with a shell command every time; never reuse an old value.
