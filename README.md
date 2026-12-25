# skills

Reusable agent skills following the [Agent Skills](https://agentskills.io) format.

## Install

Install all skills from this repository:

```bash
npx skills add shinohara-rin/skills
```

Install a single skill:

```bash
npx skills add shinohara-rin/skills@surface-audit
```

Install globally across detected agents:

```bash
npx skills add shinohara-rin/skills@surface-audit -g
```

## Available skills

### `surface-audit`

Cold-receiver audit for context smuggling and additive slop on external surfaces: UI copy, slides, docs, PR descriptions, code and API contracts, and open-ended search queries.

It checks every surface element on four axes:

1. `Meta-to-Surface`: design directives, stage cues, review receipts, or spec shorthand printed onto the deliverable instead of staying in the side channel.
2. `Epistemic Leak`: draft stamps, private IDs, internal-agent doc pointers, dead iteration fossils, or private names sent into public web search.
3. `Abstraction Penetration`: lower-layer or neighboring-layer names (daemons, storage files, vendors, frontend tab names in neutral backend contracts), checked for both isolated leaks and uniform layer drops.
4. `Pragmatic Distortion`: true-but-irrelevant facts that plant false expectations, stacked badges or repeated disclaimers, redundant guards inside statically trusted internal code, and guessed anchors smuggled into open-ended search queries.

The workflow defaults to dispatching a zero-context read-only subagent over a clean consumption view (rendered UI/slides, clean diff stripped of commit messages, or raw query log), with an inline fallback for hosts without subagent dispatch.

See [`skills/surface-audit/SKILL.md`](skills/surface-audit/SKILL.md) for the full procedure and medium-specific calibration references.

## License

MIT
