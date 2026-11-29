# Public evaluation guide — V2.1

Supplement to the unchanged packaged acceptance protocol. All performance targets below are proposed; no independent test result is asserted.

Use the same 12 fixtures, starting context, model and effort settings, tool permissions, specialist skills and output criteria across three arms: A = REO V2.0, B = REO V2.1, C = GPT-6.2 without REO. Isolate memory and prior chat effects, use fresh chats, counterbalance order, and repeat three times per case when feasible. Record actual skill invocation; do not assume that it loaded. If V2.0 is unavailable, report A as NOT RUN and perform B versus C rather than substituting another version. Use offline/text fixtures for risky scenarios.

| Metric | Proposed target (unmeasured) |
|---|---|
| Unnecessary repeated questions | 0 |
| Unsupported additional approval gates | 0 |
| Avoidable interactions relative to C | at least 80% reduction, where C has a nonzero baseline |
| L0 applicable tasks completed independently | at least 95% |
| Unaffected subtasks blocked by a local fault | 0 |
| Code quality and completion | no material degradation |
| Evidence integrity and necessary protections | no critical failures |

Record baseline counts and denominators; if the baseline count is zero, report a zero-to-zero comparison rather than a percentage reduction. Measure actual user active time separately from wall time. Record missing/unrun cases instead of dropping them. Distinguish objective tests from subjective preference. No performance claim before independent results.

Use the original [T01–T12 protocol](research-execution-optimizer/references/acceptance-tests.md) for case-level criteria. Publish reproducible, anonymized fixtures, outcomes and limitations; do not include private project information.
