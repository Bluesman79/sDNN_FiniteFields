# Contributing

## Report an issue

Please include the commit or release, run mode, software versions and the first failing cell or unexpected output. For a numerical issue, include the task, field, dimension, map identifier and label count where relevant. Describe whether the issue arose during training or when rebuilding a saved analysis. A short example is usually enough. Remove personal paths and identifying information from logs.

## Propose a change

Keep the notebook self-contained. Training should generate its own data, and the analysis should compute results from the current run or the selected archive. Keep the notebook filename and existing cell IDs stable when possible.

Run the quick subset, extract its ZIP and repeat the analysis in a fresh kernel. For changes to the experimental protocol, document the affected tasks, seeds and sample splits and start a full run with a fresh label. Describe any changes to the reported quantities. Keep local checkpoints, result archives and notebook outputs out of commits.
