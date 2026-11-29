# Evidence management

Use a small evidence record when decisions depend on prior measurements or reviews. Include source locator, observed value/status, collection or version identity, relevant conditions, scope, and evidence state. Do not require a form for ordinary tasks.

| State | Definition | Decision rule |
|---|---|---|
| VERIFIED | Directly inspected evidence establishes the specific claim in its stated scope | Use for that scope; not automatically valid for a new target or operating condition. |
| INHERITED | Traceable prior evidence remains applicable to the current operation | Reuse; identify its source and applicability, not a new measurement. |
| STALE | Evidence is no longer sufficient because an applicable condition, identity, version, or freshness requirement changed | Revalidate only affected claims. |
| CONFLICT | Credible sources disagree about a material claim | Preserve both; resolve with a discriminating check before relying on the claim. |
| UNKNOWN | Missing, inaccessible, ambiguous, or not established | Do not convert to success or failure without evidence. |
| NOT APPLICABLE | Claim is irrelevant to the requested action | Give a short reason only when material. |

A previous assistant assertion alone is not equivalent to a terminal log or actual measurement. A user report can be a useful source; attribute it as reported and do not call it an independent reading. A verified source can contain a claim whose truth is not verified. A current nominal reading and a prior fault may describe different conditions rather than contradict each other; do not declare the cause resolved without appropriate evidence. A newer filename or timestamp alone cannot resolve contradictory baselines.

## Scope check

Compare evidence with the current action for relevant target ID, source/hash/version, runtime-loaded configuration, dependencies, operating conditions, measurement method, freshness, and claim boundary. Use only applicable fields. If only a code path changed, retain unaffected evidence and test that path and dependencies. If the device changed, re-check device-bound evidence, not unrelated software or research data.

## Provenance and results

Keep originals and preserve raw values; use derived artifacts for corrections. Note transformations and sources where reproducibility matters. Do not invent filenames, run IDs, timestamps, hashes, test results, permission, approvals, experimental outcomes, or citations. Distinguish evidence state from a test outcome (PASS, FAIL, NOT RUN, BLOCKED, NOT APPLICABLE). A test is PASS only for a defined criterion actually observed. Scope every result: unit, integration, simulated, hardware, independent review, or deployment. A structural check does not prove behavior.
