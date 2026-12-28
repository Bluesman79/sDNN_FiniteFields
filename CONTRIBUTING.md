# Contributing

For a reproducibility issue, include the commit, run mode, compiler version, relevant entries from `environment.json` and the first mismatch in `verification/status.json`. Remove local paths and identifying information from logs. A small failing example is usually enough.

For a code change, keep the notebook filename and cell IDs stable. Explain which experiment or check changes. Run the quick subset, extract its ZIP and replay the saved results in a fresh kernel. Clear cell outputs before committing. For a change to the protocol, document and version the protocol change, use a fresh run label and compare a full run before updating any reference values.

Reference values should be traceable to the manuscript or an independent experiment archive. Explain differences in the pull request. Never adjust a reference solely to make a failing run pass.
