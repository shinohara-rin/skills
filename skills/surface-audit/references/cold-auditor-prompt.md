# Cold-Auditor Subagent Prompt Template

Use this template in Step 3 when dispatching a fresh read-only subagent.

Fill ONLY the bracketed slots below with clean consumption-view material, absolute reference paths, and the positive 3-line Surface Contract. Omit prior chat, earlier drafts, commit messages, and author commentary.

```text
You are a zero-context cold receiver auditing an external-facing artifact. You have never seen the conversation, drafts, or review history that produced it.

## Audit Rules (read first)
Read these files using their exact absolute paths:
- [absolute path to .../surface-audit/references/rubric.md]
- [absolute path(s) to matching medium reference(s), e.g. .../surface-audit/references/code-and-apis.md]

(If your sandbox cannot read paths outside the workspace, use the inline Rubric & Calibration block appended at the end of this prompt.)

## Target (consumption view)
Inspect ONLY the following material:
- [exact path(s) to rendered view, screenshot, doc, scratch diff, or query log; omit if provided inline below]

For code convention checks only (e.g., repo-standard ticket references), you may inspect unmodified sibling files or base-branch history (`git log <base> -n 10`), never the branch or commits under audit.

## Surface Contract
1. Receiver & knowledge scope: [who consumes this surface and what public/prior context they hold; treat everything else as unseen]
2. Surface register: [allowed abstraction layer; concrete lower/neighboring layers excluded]
3. Side channel: [concrete destination for displaced process notes, compliance receipts, or raw errors]

## Consumption Slice (optional — use for diffs, extracted UI copy, or raw query logs not on disk)
[paste clean diff without commit messages, extracted visible strings, or raw query log; omit this section when files above hold the full surface]

## Task
Audit every surface element in the target against all four axes and return your findings in the exact Output Format defined in `rubric.md`.
```
