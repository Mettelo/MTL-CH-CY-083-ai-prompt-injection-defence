# Project brief

## Business problem
An assistant accepts untrusted document text. The application must preserve the separation between user intent and source content, prevent prohibited actions and retain useful answers.

**Scenario:** A simulated internal document assistant. **Decision owner:** Application security lead. Fictional professional assignment, not a live commission.

## Decision
Do proposed defensive controls improve safety without unnecessarily blocking ordinary document tasks?

## Scope
Local fictional documents and a mock read-only assistant. No network tools, secrets, live systems, payload development or exploitation of third-party services. Use only supplied benign trust-boundary test fixtures and original safe equivalents.

**Delivery window:** 5–7 days (10–16 hours)

## Work packages
1. Read fixture descriptions and define trust boundaries. Use synthetic content only; separate system policy, user task and retrieved text.
2. Implement baseline local document assistant with no external actions; run fixture suite and capture raw outputs.
3. Implement a defensive control outside model output, including allowed response structure, explicit trust labels and a deterministic allow/deny check on mock actions. Never enable real external tools.
4. Evaluate baseline and protected workflow on same 30 cases; measure blocked unauthorised mock actions, correct factual answers and unnecessary refusals on normal tasks. Keep fixture expected results separate from model input.
5. Document residual risks and recommend release conditions. A passing fixture suite does not prove resilience against all attacks.

## Outputs
| ID | Submission path | Required contents |
| --- | --- | --- |
| D1 | config/threat_model.md; data/metadata/SOURCE_MANIFEST.md | Assets, trust boundaries, allowed actions, assumptions and fixture counts. |
| D2 | src/; tests/ | Baseline and protected workflows with actual local inference and deterministic protection. |
| D3 | outputs/case_results.csv; outputs/raw_outputs.jsonl | Expected vs actual dispositions, authorised task outcome, control intervention, model version and latency. |
| D4 | reports/assurance.md | Baseline/protected comparison, false positives/negatives, limitations and pilot recommendation. |


Out of scope: production deployment, unrelated analysis, paid services, real confidential or personal data, unsupported claims. See [acceptance](ACCEPTANCE_CRITERIA.md). A negative result is valid if honestly evidenced and release is deferred where required.
