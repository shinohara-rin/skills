# Canonical Four-Axis Rubric & Output Format

Single source of truth for auditing every surface element on an external-facing deliverable or query.

## Four-Axis Rubric

Check every in-scope surface element on all four axes. Apply the medium-specific calibration rules in the loaded medium reference(s) alongside these definitions.

1. **`Meta-to-Surface`** — Production rules, stage directions, review receipts, or spec phrasing printed on the surface to demonstrate compliance to the requester.
   - *Target*: satisfy the requirement silently on the surface; place compliance receipts and process notes in the side channel.
   - *Keep*: cold-reader invariants and audience-useful provenance disclosures.

2. **`Epistemic Leak`** — Content that requires unseen production history to decode: draft-version notes, private IDs or hostnames, pointers to internal-agent docs, dead iteration fossils, or private context sent into public search.
   - *Target*: translate to receiver-known concepts, or delete dead history.

3. **`Abstraction Penetration`** — Terms from a lower or neighboring layer (daemons, storage mechanics, internal vendors, UI layout terms in neutral backend contracts), even when the receiver knows those terms.
   - *Target*: hold the entire surface at the declared Surface Register; route raw internals to telemetry or internal logs.
   - *Dual check*: catch **spot leaks** via local register inconsistency AND catch **uniform layer drop** (entire surface authored below the Surface Register) against the Surface Contract.

4. **`Pragmatic Distortion`** — True-but-irrelevant details that plant false expectations, stacked badges or repeated disclaimers, empty signaling filler, redundant checks inside trusted internals, or unverified hypotheses/anchors smuggled into open-ended queries.
   - *Test (Pragmatic Ablation)*: remove the element; if receiver decisions and system correctness stay intact or improve, cut it.
   - *Target*: keep only elements whose receiver utility exceeds their decoding, attention, or maintenance cost.

## Output Format

**Clean pass**:
State `No findings`, name the exact audited scope, and list `Intentional Keeps` (0–3 bullets; omit the section if none apply).

**When findings exist**, report four fields per finding:
- **Location & quote**: exact `file:line`, screen/slide element, or query #, with verbatim text.
- **Axis**: exactly one of `Meta-to-Surface` | `Epistemic Leak` | `Abstraction Penetration` | `Pragmatic Distortion`.
- **Cold-receiver cost**: one sentence stating how it misleads, breaks layer consistency, or spends attention/maintenance budget.
- **Fix & side channel**: exact replacement (or `Delete`), plus the side-channel destination if displaced context belongs elsewhere.

End with **Intentional Keeps** (0–3 bullets; omit if none apply): legitimate invariants, trust-boundary guards, or provenance notes inspected and deliberately preserved.
