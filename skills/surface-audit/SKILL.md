---
name: surface-audit
description: >-
  Cold-receiver audit for context smuggling and additive slop on external surfaces.
  Use when reviewing UI copy, slides, docs/PRs, code/API contracts, or open-ended search queries.
license: MIT
metadata:
  version: "1.0.0"
---

Audit any artifact crossing from a **production context** (chats, drafts, review feedback, local tools, internal guesses) to an **external surface** consumed by a **cold receiver** (user, audience, future maintainer, API caller, next coding agent, or search tool).

Governing test: **cold receiver + attention budget**. Every **surface element** (copy, slide text, comment, public error, defensive branch, or tool query) must earn its decoding, attention, or maintenance cost on its own.

Keep the Surface Contract, audit findings, and process notes strictly in the **side channel** (this reply, speaker notes, PR comment, or internal log); only receiver-facing content enters the artifact.

## Process

### 1. Pin target and consumption view

Capture every in-scope surface in its **consumption medium**:

- UI or slides: rendered screenshot, live preview, or extracted user-visible copy.
- Docs or posts: full rendered text as the target reader sees it.
- Code, diffs, PR descriptions, APIs, or schemas: public signatures, error strings, comments, PR body, and clean diff (e.g., `git diff <base>...HEAD`, stripped of commit messages).
- Research or tool runs: raw queries sent across the tool boundary paired with the original question.

Select every matching reference for the medium(s) in scope (mixed artifacts such as a frontend PR select both, or run one cold subagent per surface):
- UI, slides, or docs: [`references/ui-slides-docs.md`](references/ui-slides-docs.md)
- Code, diffs, PR descriptions, APIs, or schemas: [`references/code-and-apis.md`](references/code-and-apis.md)
- Open-ended web/database search queries: [`references/research-queries.md`](references/research-queries.md)

*Done when*: every in-scope surface is captured in its consumption medium and its matching reference(s) are selected.

### 2. Draft the 3-line Surface Contract (side channel only)

State three positive lines before auditing:

1. **Receiver & knowledge scope**: who consumes this surface and what public or prior context they hold (treat everything else as unseen; list only what they know, never hints about what was omitted or discussed).
2. **Surface register**: the abstraction layer allowed on this surface and the concrete lower or neighboring layers excluded from it.
3. **Side channel**: the concrete venue for compliance receipts, revision history, methodology notes, or raw debug errors.

*Done when*: Line 1 names the audience and their held context, Line 2 draws an explicit allowed vs. excluded layer boundary, and Line 3 names the concrete side-channel destination.

### 3. Branch on isolation mode

- **Cold-subagent path (default for work produced in the current session, or any high-stakes external surface such as public decks, customer docs, core UI copy, or public APIs)**:
  1. Read [`references/cold-auditor-prompt.md`](references/cold-auditor-prompt.md).
  2. Prepare a clean consumption slice (file paths, screenshots, or a clean scratch file / inline diff with commit messages removed).
  3. Dispatch a fresh read-only subagent using the template, passing **absolute paths** to [`references/rubric.md`](references/rubric.md), the selected medium reference(s), and the clean consumption slice. (If your agent host cannot spawn a fresh subagent, either give the filled prompt to the user for a clean session, or fall back to the In-context path and state the isolation caveat in the report.)
  4. **Skip Step 4** and go straight to Step 5 once the subagent returns.

- **In-context path (only when already starting cold on an untouched existing repo/file, or when the user explicitly requests a quick inline pass)**:
  1. Load [`references/rubric.md`](references/rubric.md) and the selected medium reference(s).
  2. Proceed to Step 4.

*Done when*: isolation mode is chosen, and on the cold-subagent path the subagent has returned its formatted report from a clean consumption slice.

### 4. Execute in-context audit (in-context path only)

Inspect every surface element across every in-scope file, view, or query against all four axes in [`references/rubric.md`](references/rubric.md) and the calibration guardrails in the loaded medium reference(s).

*Done when*: every in-scope surface element has been audited on all four axes with zero uninspected sections.

### 5. Report findings (or apply fixes if requested)

Default to a read-only audit report formatted per [`references/rubric.md`](references/rubric.md).

- **Relaying cold-subagent results**: keep cold findings intact. If multiple subagents ran across mediums, merge by file or screen and deduplicate. If a cold finding rests on a verifiable factual error or documented repo convention, keep the finding visible and add a 1-line `[Author note]` directly beneath it rather than silently dropping it.
- **Fix mode (only when the user explicitly requests edits)**: apply the clean replacements directly to the artifact (no audit-receipt comments such as `// cleaned per audit`), and place any displaced context worth keeping into the declared side channel.

*Done when*: every finding contains a verbatim quote + location, one canonical axis, a 1-sentence cold-receiver cost, and an exact replacement or `Delete` (or a clean pass reports `No findings` + exact audited scope).
