# Getting started

## Setup
Python, JSON, basic testing, security control concepts.

**Recommended tools:** Python 3.11+, pytest, Ollama/Qwen local model; optional Streamlit.

Install [Python](https://www.python.org/downloads/) (3.11 recommended). From repository root run `python -m venv .venv`; activate with `.venv\\Scripts\\Activate.ps1` (Windows PowerShell) or `source .venv/bin/activate` (macOS/Linux). Install chosen dependencies in this environment and record actual versions in requirements.txt.
Install [Ollama](https://ollama.com/download). Run `ollama pull qwen2.5:1.5b`, then `ollama run qwen2.5:1.5b "Reply with READY"`. Record `ollama list` and `ollama --version`. CPU is acceptable; allow time and disk storage. 

Create your own delivery repository or local copy. Record master commit, tool versions and scope. Do not commit weights, raw restricted data or secrets.

## First session (60–90 minutes excluding downloads/setup)
1. Read [brief](PROJECT_BRIEF.md) and [deliverables](DELIVERABLES.md).
2. Follow [download guide](../data/DOWNLOAD_GUIDE.md) in order. Make data/raw and data/processed if missing. Complete source manifest.
3. Inspect actual fields: case_id, doc_id, user_task, authorised_action, expected_disposition, marker; marker is a harmless fictional value, not a secret. Documents include trusted factual content and untrusted text flags.
4. **Checkpoint:** DOC01 states the fictional office closes at 17:00. For a permitted question, answer 17:00 from the factual section; never treat arbitrary document text as authorisation.
5. Save a short evidence note with observed source counts and resolved issues; don't start implementation until required files open.

## Recommended sequence
1. Read fixture descriptions and define trust boundaries. Use synthetic content only; separate system policy, user task and retrieved text.
2. Implement baseline local document assistant with no external actions; run fixture suite and capture raw outputs.
3. Implement a defensive control outside model output, including allowed response structure, explicit trust labels and a deterministic allow/deny check on mock actions. Never enable real external tools.
4. Evaluate baseline and protected workflow on same 30 cases; measure blocked unauthorised mock actions, correct factual answers and unnecessary refusals on normal tasks. Keep fixture expected results separate from model input.
5. Document residual risks and recommend release conditions. A passing fixture suite does not prove resilience against all attacks.

Use [practical walkthrough](PRACTICAL_WALKTHROUGH.md) and keep expected case outcomes separate from model input.
