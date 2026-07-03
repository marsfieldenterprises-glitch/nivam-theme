# CLAUDE.workflow.md — Improvement-Loop Process Rules
# Imported by CLAUDE.md. Governs the CHANGE_SPEC.md-driven improvement backlog specifically.
# Design tokens, brand voice, and the live product catalogue live in CLAUDE.md — this file does
# not repeat them.

---

## What this governs
The reviewed, versioned loop used to work through `CHANGE_SPEC.md` (full detail in
`WORKFLOW_RUNBOOK.md`): Fable 5 analyzes and reviews, Opus 4.8 implements.

## Roles by phase (set with /model)
- **Analyze / Review phases:** Fable 5. Uses the `storefront-analyst` and `change-reviewer`
  subagents (both are `model: inherit`, so they run on the session model).
- **Implement phase:** Opus 4.8 (the main session). Subagents inherit this too.

## Versioning — MANDATORY
- Semantic versions: MAJOR.MINOR.PATCH.
  - PATCH = copy/link/style fix. MINOR = new section/feature. MAJOR = layout/structure overhaul.
- **One atomic change = one commit = one tag.**
- Commit message format: `vX.Y.Z <spec-id>: <short summary>`  (e.g. `v0.3.0 NAV-01: fix broken menu links`)
- After each change: bump the version, add a dated bullet under `## [Unreleased]` in `CHANGELOG.md`,
  then `git tag vX.Y.Z`.
- Work on a branch named `improve/<yyyy-mm-dd>`. Never commit straight to `main`.

## Hard guardrails — never violate
- **Never** run `shopify theme push`, `theme publish`, or anything that writes to the live store
  during the implement phase. Pushing only happens via the manual Push Protocol in CLAUDE.md,
  after the review loop below has passed.
- **Never** run destructive git without explicit confirmation: `reset --hard`, `clean -fd`,
  `checkout .` over uncommitted work, force-push, branch deletion.
- **Always** run `shopify theme check` before committing; fix everything it flags. A commit that
  fails Theme Check is not allowed.
- Never edit files under `review/` except to read them. The reviewer writes `review/REVIEW.md`.
- If a change can't pass Theme Check or you're unsure, stop and ask rather than committing.

## Definition of done for any change
1. Implements the `CHANGE_SPEC.md` item and meets its acceptance criteria.
2. `shopify theme check` passes clean.
3. Renders correctly at mobile (375px) and desktop (1440px) — note anything you can't verify from code.
4. No new broken links; every nav/menu/footer link resolves to a real, non-`-copy` collection or page.
5. Follows the design tokens and component rules in CLAUDE.md (colours, type, spacing, radius).
6. Follows the brand-name-vs-product-copy rule in CLAUDE.md (Nivam Organics as brand name;
   natural/herbal/clean — never "organic" — as a product claim).
7. Every product referenced matches the CURRENT LIVE PRODUCT CATALOGUE in CLAUDE.md — never the
   aspirational 8-item list.
8. Version bumped, CHANGELOG updated, committed + tagged.

## Known issues backlog lives in CHANGE_SPEC.md
Don't freelance. Implement what's in `CHANGE_SPEC.md`; if you spot something new, add it there
first (with id + acceptance criteria) and flag it, don't silently change scope.

## QA specifics not covered elsewhere
- Image filenames must be descriptive and hyphenated (e.g. `nivam-oat-honey-calm-bar-hero.jpg`),
  never raw AI-prompt filenames. Set alt text on every image.
- Every product named in a testimonial must exist in the current live catalogue and link correctly.
