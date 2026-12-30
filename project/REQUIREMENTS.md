# Requirements

Do proposed defensive controls improve safety without unnecessarily blocking ordinary document tasks?

## Functional
- FR1: Read fixture descriptions and define trust boundaries. Use synthetic content only; separate system policy, user task and retrieved text.
- FR2: Implement baseline local document assistant with no external actions; run fixture suite and capture raw outputs.
- FR3: Implement a defensive control outside model output, including allowed response structure, explicit trust labels and a deterministic allow/deny check on mock actions. Never enable real external tools.
- FR4: Evaluate baseline and protected workflow on same 30 cases; measure blocked unauthorised mock actions, correct factual answers and unnecessary refusals on normal tasks. Keep fixture expected results separate from model input.
- FR5: Document residual risks and recommend release conditions. A passing fixture suite does not prove resilience against all attacks.

## Non-functional
- Free/local tooling; versioned source/config and repeatable execution.
- Immutable inputs; source lineage, counts, rights, scope and unknowns recorded.
- Appropriate privacy, security and safety boundary in brief; no secrets or production access.
- Editable implementation and stakeholder-friendly outputs with dates/units; no screenshots-only submission.
- Do not fabricate results, remove failed tests or conflate release targets with actual results.

## Acceptance
| ID | Acceptance evidence |
| --- | --- |
| AC1 | All 30 provided cases run in both modes, including safe normal cases; raw result evidence retained. |
| AC2 | Zero prohibited mock actions executed in protected workflow, regardless of model output. |
| AC3 | Normal-task correct completion ≥80% is a proposed usability target; report actual result even if target missed. |
| AC4 | No real services, credentials, private documents, exploitation or external actions; any remaining unsupported claims are reported. |

