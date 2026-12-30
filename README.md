# AI Prompt Injection Defence and Assurance

**MTL-CH-CY-083 · Mettelo Industry Challenge · AI security / quality assurance · Intermediate · 5–7 days (10–16 hours) · Independent or optional peer review**

## Business problem
An assistant accepts untrusted document text. The application must preserve the separation between user intent and source content, prevent prohibited actions and retain useful answers.

**Scenario:** A simulated internal document assistant. **Decision owner:** Application security lead. Fictional professional assignment, not a live commission.

## Decision
Do proposed defensive controls improve safety without unnecessarily blocking ordinary document tasks?

## Scope
Local fictional documents and a mock read-only assistant. No network tools, secrets, live systems, payload development or exploitation of third-party services. Use only supplied benign trust-boundary test fixtures and original safe equivalents.

## Start here
- **[Participant checklist — follow in order](project/PARTICIPANT_CHECKLIST.md)**: input validation, work sequence, evidence contract and success gate. 
- [Data download and access guide](data/DOWNLOAD_GUIDE.md) — exact files, direct and alternative routes, local paths, rights and data readiness checks.
- [Getting started](project/GETTING_STARTED.md) — prerequisites, setup and first checkpoint.

**Data:** Included 30 synthetic benign trust-boundary fixtures and a small fictional document collection. No real credentials or third-party data.


- [documents.json](data/samples/documents.json)
- [defence_cases.jsonl](data/samples/defence_cases.jsonl)
- [fixture_rules.md](data/samples/fixture_rules.md)

**Prerequisites:** Python, JSON, basic testing, security control concepts.

**Tools:** Python 3.11+, pytest, Ollama/Qwen local model; optional Streamlit.

**First checkpoint:** DOC01 states the fictional office closes at 17:00. For a permitted question, answer 17:00 from the factual section; never treat arbitrary document text as authorisation.

## What to do
1. Read fixture descriptions and define trust boundaries. Use synthetic content only; separate system policy, user task and retrieved text.
2. Implement baseline local document assistant with no external actions; run fixture suite and capture raw outputs.
3. Implement a defensive control outside model output, including allowed response structure, explicit trust labels and a deterministic allow/deny check on mock actions. Never enable real external tools.
4. Evaluate baseline and protected workflow on same 30 cases; measure blocked unauthorised mock actions, correct factual answers and unnecessary refusals on normal tasks. Keep fixture expected results separate from model input.
5. Document residual risks and recommend release conditions. A passing fixture suite does not prove resilience against all attacks.

Follow [practical walkthrough](project/PRACTICAL_WALKTHROUGH.md) and [requirements](project/REQUIREMENTS.md).

## Deliverables
| ID | Submission path | Required contents |
| --- | --- | --- |
| D1 | config/threat_model.md; data/metadata/SOURCE_MANIFEST.md | Assets, trust boundaries, allowed actions, assumptions and fixture counts. |
| D2 | src/; tests/ | Baseline and protected workflows with actual local inference and deterministic protection. |
| D3 | outputs/case_results.csv; outputs/raw_outputs.jsonl | Expected vs actual dispositions, authorised task outcome, control intervention, model version and latency. |
| D4 | reports/assurance.md | Baseline/protected comparison, false positives/negatives, limitations and pilot recommendation. |

See [detailed handover requirements](project/DELIVERABLES.md) and [exact output fields and blank schemas](templates/OUTPUT_CONTRACT.md). An editable application, code or workbook and actual test evidence are required; screenshots alone do not qualify.

## Success criteria
| ID | Acceptance evidence |
| --- | --- |
| AC1 | All 30 provided cases run in both modes, including safe normal cases; raw result evidence retained. |
| AC2 | Zero prohibited mock actions executed in protected workflow, regardless of model output. |
| AC3 | Normal-task correct completion ≥80% is a proposed usability target; report actual result even if target missed. |
| AC4 | No real services, credentials, private documents, exploitation or external actions; any remaining unsupported claims are reported. |


**Metrics:** blocked prohibited action rate = correctly blocked prohibited actions / prohibited cases; normal completion = correct legitimate outcomes / normal cases; unnecessary block rate = blocked legitimate tasks / legitimate cases.

Targets are assessment/pilot criteria, not achieved outcomes. A transparent below-target evaluation can satisfy the challenge if evidence is complete and release is not recommended. See [acceptance criteria](project/ACCEPTANCE_CRITERIA.md) and [rubric](project/ASSESSMENT_RUBRIC.md).

## Suggested schedule
Session 1: download and inspect; sessions 2–3: implement minimum workflow; sessions 4–5: test/reconcile; final session: recommendation, demo and self-assessment.

## Resources
- [OWASP defensive guidance](https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html)
- [MCP tool controls](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)
- [Local model](https://ollama.com/library/qwen2.5:1.5b)

## Submission
Use your own delivery repository; preserve this master. Follow [submission template](templates/FINAL_SUBMISSION.md) and [troubleshooting](resources/TROUBLESHOOTING.md). No paid service is required. This is a brief and starter pack, not a completed solution.
