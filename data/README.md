# Data acquisition

**Start with [Download and access guide](DOWNLOAD_GUIDE.md)** for file-specific steps, alternative routes and checks.

Included 30 synthetic benign trust-boundary fixtures and a small fictional document collection. No real credentials or third-party data.



- [documents.json](samples/documents.json)
- [defence_cases.jsonl](samples/defence_cases.jsonl)
- [fixture_rules.md](samples/fixture_rules.md)

**Required fields:** case_id, doc_id, user_task, authorised_action, expected_disposition, marker; marker is a harmless fictional value, not a secret. Documents include trusted factual content and untrusted text flags.

Keep originals under raw/ and working results under processed/. See [dictionary](DATA_DICTIONARY.md), [source register](SOURCE_REGISTER.md) and [manifest](metadata/SOURCE_MANIFEST.md). Use supplied fixture labels only for evaluation. No real client information. External files not bundled unless listed.
