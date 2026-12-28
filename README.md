# Learning Coordinate Systems in Finite-Field Neural Networks

**Sample Complexity, Representation and Arithmetic Limitations**

Athanasios Angelakis

[![Reproducibility check on main](https://github.com/Bluesman79/sDNN_FiniteFields/actions/workflows/reproducibility.yml/badge.svg?branch=main)](https://github.com/Bluesman79/sDNN_FiniteFields/actions/workflows/reproducibility.yml)

[Open the notebook](Notebooks/sDNN_All_Experiments.ipynb) · [Experiment guide](docs/experiments.md) · [Results and figures](docs/results.md) · [Citation](CITATION.cff)

Can a compact network discover which combinations of its inputs determine a binary label? On modular XOR, **128 labels per map gave 99.41% mean test accuracy**, yet only **79 of 128 maps** had zero errors across the entire domain. At 1,024 labels, all 128 were exact.

![Four tasks on the same map. XOR and Magnitude are exact. Disc produces a diamond instead of a circle. Product has errors across the grid.](docs/figures/grids.png)

*One map over the field of 127 elements. Each row shows all 16,129 inputs. The learner saw 2,000 labelled examples per task. Orange marks errors. In the Disc row the network recovers both axes, yet its threshold produces a diamond.*

## What you can test

- **Initialisation and optimisation.** Supply the hidden coordinates at initialisation, during updates or at both stages. Compare 64 matched runs across four primes.
- **Learning from labels.** Search for informative directions on XOR, Disc, Magnitude and Product. Check learned directions separately from classification accuracy.
- **Sample size and dimension.** Vary the number of labels and use up to eight inputs. Compare exact recovery with the information retained by a modular sum on two ball tasks.

All examples are synthetic. One notebook contains the data generators, Python experiments, C++17 CPU kernels, numerical checks and figure code. No GPU or external dataset is required.

## Rebuild the paper's tables and figures

1. [Download the reference ZIP (21.81 MiB)](https://github.com/Bluesman79/sDNN_FiniteFields/releases/download/v1.0.0/sDNN_FiniteFields_Reference.zip) from [release v1.0.0](https://github.com/Bluesman79/sDNN_FiniteFields/releases/tag/v1.0.0). Extract it into an empty directory.
2. With the [Python dependencies](requirements.txt) installed, open the notebook inside the extracted `Notebooks/` folder in a fresh kernel.
3. Start at the code cell headed `ANALYSE SAVED RESULTS` and run that cell and every cell below it. This skips training. Look in `Results/rebuilt_.../` for the 16 CSV tables, four figures and verification reports.

The [reference report](reference/status.json) records 93 matching groups of outputs and 861 matching numerical entries in Tables 3–16. The GitHub Actions badge above tracks the smaller training and replay check on `main`.

<details>
<summary>Verify the downloaded ZIP on Linux</summary>

Run this command in the download directory.

```bash
echo "4f1a04b29e26f7655cf9ab2526e3aa1ab147d57ab3eca2df6b5167a4657cedca  sDNN_FiniteFields_Reference.zip" | sha256sum --check -
```

</details>

## Run locally

Use Linux with a recent `g++` and Python 3.10. The reference environment used Python 3.10.22 and GCC 14.2.0. From the repository root with [uv](https://docs.astral.sh/uv/) installed, run

```bash
g++ --version
uv venv --python 3.10 .venv
source .venv/bin/activate
uv pip install -r requirements.txt
uv pip check
jupyter lab Notebooks/sDNN_All_Experiments.ipynb
```

Select the Python kernel from that environment. Keep the notebook in `Notebooks/` under its original filename. Set the first code cell, save and select **Restart Kernel and Run All Cells**.

| Mode | Setting | Expected checks |
|---|---|---|
| Quick check | `QUICK = True` | 1,184 records, 17 reference groups and four figure previews |
| Full paper | `QUICK = False` (default) | 152,832 records, 93 reference groups and 861 numerical entries in Tables 3–16 |

The full count includes 192 repeated trajectories and 19,200 ordinary integer readout diagnostics. The 256 pilot least-squares comparisons are additional diagnostics. The [experiment guide](docs/experiments.md) explains the sampling units and paired comparisons.

## Inspect or resume a run

The notebook creates `Data/` for generated inputs and checkpoints, and `Results/` for outputs. The last cell writes a verified ZIP directly under `Results/`. Start with the run's `REPORT.md` and `verification/status.json`. [Inspect the reference comparisons](reference/manuscript_comparison.csv) to see how individual numbers are checked.

- **Resume** by running all cells again with the same mode, label and environment. Use a new `RUN_LABEL` after editing training code or to start an independent run.
- **Rebuild your own results** by following the steps above with the ZIP from your run.
- **Report a discrepancy** with the run mode, software versions and first mismatching group or table entry. See [Contributing](CONTRIBUTING.md).

## Cite and reuse

For the experiments in the paper, cite Athanasios Angelakis (2026), *sDNN_FiniteFields: Learning Coordinate Systems in Finite-Field Neural Networks*, [version 1.0.0](https://github.com/Bluesman79/sDNN_FiniteFields/releases/tag/v1.0.0). GitHub's **Cite this repository** menu uses [CITATION.cff](CITATION.cff).

The [MIT licence](LICENSE) applies to the notebook's Python and embedded C++ code and to the verification workflow. The manuscript, figures and data are outside this code licence.
