# Research & Search Queries Reference

Medium calibration for auditing open-ended web search, price/rate estimation, literature discovery, and internal database/log exploration. When executing live research, apply these checks before issuing each query.

Audit raw queries directly: valid citations still pass rigged searches, and longer reasoning loops increase anchor leakage.

## Scope split

- **Public web search**: apply all three checks below (including Check 3 for private context).
- **Internal database / log / doc search**: apply Checks 1 and 2; internal service names, table names, and ticket IDs are valid lookup keys inside internal stores.

## Query checks & axis mapping

1. **Smuggled numeric anchors** (`Pragmatic Distortion`)
   - *Flag*: putting unverified guessed prices, percentages, latency numbers, dates, or ranges into open-ended discovery queries.
   - *Target*: query neutral distributions, fee schedules, surveys, or primary datasets.

2. **Smuggled conclusions or leading polarity** (`Pragmatic Distortion`)
   - *Flag*: encoding the suspected answer or sentiment into the query before checking neutral evidence.
   - *Target*: query the neutral mechanism or empirical benchmarks first; when testing a hypothesis, pair confirming and disconfirming queries.

3. **Private context sent to public web search** (`Epistemic Leak`)
   - *Flag*: sending internal daemon codenames, private filenames, internal ticket IDs, or confidential customer names to external search engines.
   - *Target*: generalize to the underlying public technology, API, or verbatim OS/framework error code.

4. **Valid-anchor exceptions (keep)**
   - Keep specific numbers, exact quotes, or verbatim error strings when verifying an explicitly given claim, locating a primary source, or debugging an observed error. Flag an anchor only when it originated as the agent's own unverified scratchpad guess.

## Calibration examples

| Smuggled query | Neutral query | Side channel |
| --- | --- | --- |
| `Seattle therapist "$250" OR "$300" hourly rate` | `Seattle psychotherapy private pay hourly rate distribution` | Keep prior guess in scratchpad only |
| `why SQLite WAL always corrupts under Docker` | `SQLite WAL mode Docker bind mount durability limitations` | Keep failure hypothesis in investigation notes |
| `OrderSyncDaemon launchd restart loop fix` (public web) | `macOS launchd LaunchAgent restart loop ExitTimeOut ThrottleInterval` | Keep internal daemon name in local notes |
