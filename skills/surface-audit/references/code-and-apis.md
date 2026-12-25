# Code, Diffs, PRs & APIs Reference

Medium calibration for source files, diffs, PR descriptions, public schemas/protos, error strings, and comments. Audit even when tests and CI are green.

## Cold receivers

Code faces three cold receivers beyond the compiler:
- **Future maintainer**: opens the file months later with only the repo and `git log`.
- **External caller**: reads only public types, schemas, doc comments, and returned errors.
- **Next cold coding agent**: enters fresh with strong **Chesterton's Fence** deference (treats every existing guard, comment, or wrapper as a load-bearing production invariant).

## Axis calibration & guardrails

### 1. Meta-to-Surface
- **Flag**: process/review comments narrating changes or prompts, orphaned removal tombstones sitting above unrelated functions, and spec shorthand welded verbatim into public API or schema comments.
- **Keep**: cold-reader invariant comments (locking preconditions, lifecycle ordering) and non-obvious external bug workarounds with durable context.

### 2. Epistemic Leak
- **Flag**: internal agent-instruction pointers (`AGENTS.md`, `CLAUDE.md`), local hostnames, brainstorm option IDs, private ticket IDs where repo convention omits them, **iteration fossils** (dead helpers, superseded builders, unused flags/test hooks, migration-leftover type branches), and PR descriptions recounting chat detours or pasting raw CI output instead of end-state change and rationale.
- **Keep**: repo-standard ticket references verified against unmodified sibling files or base-branch history (`git log <base> -n 10`), and active compatibility shims citing a live external constraint.

### 3. Abstraction Penetration
- **Flag**: public RPC/HTTP errors exposing storage mechanics, filenames, or observability vendors; neutral backend contracts accepting frontend UI layout or tab names instead of domain predicates; storage-agnostic domain interfaces leaking concrete persistence mechanics.
- **Dual check**: catch isolated error/field leaks by local consistency and uniform schema-mirroring leaks against the declared Surface Register.

### 4. Pragmatic Distortion
- **Flag**: redundant null, type, or bounds guards inside trusted internal boundaries where static types or upstream entry validation guarantee the invariant (especially when added after a review remark or draft bug); single-use wrapper interfaces or pass-through adapters; catch-and-fallback blocks swallowing impossible internal states.
- **Keep (trust-boundary guardrail)**: validation at untrusted boundaries (user input, HTTP/RPC entry points, webhooks, file/env parsing, deserialization, external responses), runtime guards at dynamically typed module boundaries (JS/Python), and intentional fault-isolation fallbacks tied to SLOs.

## Calibration examples

| Smuggled original | Stripped deliverable | Side channel |
| --- | --- | --- |
| `// Removed background poller per review` above `shutdown()` | Delete (or state invariant: `// Drain in-flight handlers before closing storage`) | PR review reply / commit message |
| Public RPC error `failed to open cache.sqlite: WAL locked` | Domain error `service temporarily busy; retry` | Structured internal server log |
| `function firstParam(v: string \| null) { return Array.isArray(v) ? v[0] : v; }` on `URLSearchParams.get()` | Call `params.get(key)` directly | None (dead migration fossil) |
| Public JSDoc `(see AGENTS.md, Option B2)` | State the contract rule inline | Internal repo agent instructions |
| Backend endpoint `GET /items?tab=needs_review` | `GET /items?status=action_required` | Frontend maps tab UI to domain filter |
| Internal helper re-checking `if (!user?.id)` on non-nullable `ValidatedUser` | Trust `ValidatedUser.id` directly | Validate once at request boundary |
| PR body recapping three rejected agent attempts and full CI logs | End-state summary, why, and verification verdict | Investigation scratchpad / CI link |
