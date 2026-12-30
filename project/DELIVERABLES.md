# Deliverables specification

Create these in your delivery repository (not the master brief).

| ID | Submission path | Required contents |
| --- | --- | --- |
| D1 | config/threat_model.md; data/metadata/SOURCE_MANIFEST.md | Assets, trust boundaries, allowed actions, assumptions and fixture counts. |
| D2 | src/; tests/ | Baseline and protected workflows with actual local inference and deterministic protection. |
| D3 | outputs/case_results.csv; outputs/raw_outputs.jsonl | Expected vs actual dispositions, authorised task outcome, control intervention, model version and latency. |
| D4 | reports/assurance.md | Baseline/protected comparison, false positives/negatives, limitations and pilot recommendation. |


D1: source/fixture version, rights, retrieval date/hash, observed counts, stakeholder decision and assumptions. D2: executable entry point or editable workbook with refresh/run steps and actual software versions. D3: case IDs, actual and expected results, failures, traceable evidence and reconciliations; retain full denominator. D4: 1–2 page stakeholder recommendation for Application security lead, measured results, limitations and next actions, demonstration.

## Submission extras
- Delivery README with setup/run instructions and D1–D4 file mapping.
- reports/final_submission.md using [template](../templates/FINAL_SUBMISSION.md).
- reports/test_report.md using [test template](../templates/TEST_RESULTS.md).
- reports/self_assessment.md with rubric evidence links.

Equivalent editable formats acceptable if mapped explicitly. Do not commit external raw data unless rights permit redistribution and Mettelo approves; use source manifest and retrieval instructions.

**Derived-data handover:** data/processed is ignored by default to avoid accidentally publishing source-derived personal or restricted data. For a small approved non-sensitive derived artefact, explicitly add it with `git add -f data/processed/<filename>` only after rights/checks; otherwise provide the manifest, schema, small permitted example and reproducible processing command instead. Do not force-add an entire raw or processed directory.

## Exact submission evidence

Use the [output contract](../templates/OUTPUT_CONTRACT.md) and blank CSV headers. 60 primary records (30 cases × two modes); zero prohibited mock actions accepted in protected mode; ≥80% normal-task completion for illustrative pilot, report failures. No claim of universal prompt injection immunity.
