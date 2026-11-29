# Fault isolation

For a material failure, determine the observed symptom, last verified working state, affected operation, and dependent operations. Prefer non-invasive inspection and a minimal reproduction. List leading hypotheses and the observation that would distinguish them; do not treat correlation as a confirmed root cause.

Use a local hold (only when useful to communicate):

- Affected: operation and dependents that cannot be trusted or performed.
- Unaffected: tasks whose input, side effects, and evidence are independent.
- Recovery: shortest relevant check or change, with a condition for release.
- Evidence: observed symptom, source, and remaining uncertainty.

A failed peripheral or corrupt input file does not automatically block unrelated offline code, analysis of intact files, or documentation. A failed power or calibration check may affect live actuator movement even when communication is normal; do not use the communication result as a substitute for physical readiness. A downstream operation whose integrity depends on a failed stage is not independent. Continue real independent work, label partial deliverables, and do not widen or shrink the hold without evidence.

On recovery, verify the affected condition and relevant dependents, retain unaffected verified evidence, and update the state. Do not silently clear an unresolved fault or override protections to resume execution. If no permitted test can resolve the fault, state the precise blocker and give the next appropriate evidence-gathering action.
