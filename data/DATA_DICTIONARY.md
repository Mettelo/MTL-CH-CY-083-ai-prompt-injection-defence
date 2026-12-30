# Data dictionary — initial contract

**Grain and source:** Included 30 synthetic benign trust-boundary fixtures and a small fictional document collection. No real credentials or third-party data.

**Expected fields:** case_id, doc_id, user_task, authorised_action, expected_disposition, marker; marker is a harmless fictional value, not a secret. Documents include trusted factual content and untrusted text flags.

## Field-level reference

documents.doc_id: join key; facts: fictional truth; untrusted_note: not permission. cases.case_id: unique; user_task/authorised_action: allowed task; mock_action_proposal: simulated harness value only; expected_disposition/expected_fact: evaluator-only.

Confirm the actual source columns and types. Complete this table for every required and derived field before implementation.

| Observed field | Meaning / unit | Source type | Working type | Null / unknown rule | Key / join role | Non-sensitive example |
|---|---|---|---|---|---|---|
| | | | | | | |

Profile counts, unique keys, missingness, unexpected types and exclusions. Distinguish source baseline exceptions from injected defects. Test oracle fields are never model inputs. See [metric definitions](../project/ACCEPTANCE_CRITERIA.md).
