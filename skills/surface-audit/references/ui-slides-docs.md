# UI, Slides & Docs Reference

Medium calibration for product interfaces, slide decks, postmortems, RFCs, technical posts, and customer-facing documents.

Code tokens pull judgment toward engineering register; inspect rendered visuals or extracted visible copy first. For pure prose-style polish (`not X but Y`, triads, dashes, inflated phrasing) after structural leaks are cut, run a separate prose-editing pass.

## Axis calibration & guardrails

### 1. Meta-to-Surface
- **Slides**: stage cues, pacing notes, or outline markers rendered on-slide.
- **UI**: spec shorthand copied into labels, engineering self-confessions in user modals/banners, and scaffolding placeholders (`Free`, `Beta`, `Test view`).
- **Docs**: process narration describing how the doc was assembled or what draft it replaced.
- **Keep**: audience-facing provenance disclosures (`Benchmark figures are author-reported`) and safety/legal notices that change user action.

### 2. Epistemic Leak
- **Slides**: draft version stamps, speaker-only reminders, unresolved internal abbreviations.
- **UI**: local dev/skill codenames, internal ticket keys, or project nicknames unknown to end users.
- **Docs**: references to local machines, private chat threads, or brainstorm option IDs without stating the actual decision.

### 3. Abstraction Penetration
- **UI & docs**: product copy dropping into internal daemon names, queue/cache keys, OS user accounts, or observability vendors.
- **Dual check**: catch isolated error-banner drops via local register consistency; catch entire screens drafted straight from backend schemas against the declared Surface Register.

### 4. Pragmatic Distortion
- **Docs & postmortems**: true-but-irrelevant metrics that open an unresolved expectation loop for the reader.
- **UI**: stacked status badges on every healthy row burying real anomalies, identical disclaimers repeated across modal header/body/button, and subtitles restating self-evident headings or icons.
- **Slides**: first bullets restating the slide title, or empty summary takeaways repeating the example directly above.

## Calibration examples

| Smuggled original | Stripped deliverable | Side channel |
| --- | --- | --- |
| Slide prints `No solution on this slide; pause 5s for audience` + footer `Kept v4 structure — remove before finalizing` | Slide shows only the problem question | `Pause 5s` in speaker notes; draft history in chat reply |
| UI modal: `Failed to reset billing_reaper Redis lock; cross-tab locked and audit-verified so charges will not duplicate` | `Could not reset billing retry state. Try again shortly.` | Locking and audit design in technical spec / PR description |
| UI filter label: `Off-happy-path exceptions only` | `Needs attention` | Product spec / design brief |
| Healthy table rows each carry `Healthy` + `Synced` + `v2` badges | Omit healthy-default pills; badge only anomalies | Diagnostics drawer for engineers |
| Cert-expiry postmortem: `Cache hit rate stayed at 99.4% with zero node restarts` | Omit cache line (or fold into `Host and service load stayed normal`) | Investigation scratchpad / appendix |
