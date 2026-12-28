# Learning Coordinate Systems in Finite-Field Neural Networks

**Sample Complexity, Representation and Arithmetic Limitations**

Athanasios Angelakis

[Open the notebook](Notebooks/sDNN_All_Experiments.ipynb) · [Experiment guide](docs/experiments.md) · [Results and figures](docs/results.md) · [Citation](CITATION.cff)

Can a compact network discover which combinations of its inputs determine a binary label? On modular XOR, **128 labels per map gave 99.41% mean test accuracy**, yet only **79 of 128 maps** had zero errors across the entire domain. At 1,024 labels, all 128 were exact.

![Four tasks on the same map. XOR and Magnitude are exact. Disc produces a diamond instead of a circle. Product has errors across the grid.](docs/figures/grids.png)

*One map over the field of 127 elements. Each row shows all 16,129 inputs. The learner saw 2,000 labelled examples per task. Orange marks errors. In the Disc row the network recovers both axes, yet its threshold produces a diamond.*

## What you can test

- **Initialisation and optimisation.** Supply the hidden coordinates at initialisation, during updates or at both stages. Compare 64 matched runs across four primes.
- **Learning from labels.** Search for informative directions on XOR, Disc, Magnitude and Product. Check learned directions separately from classification accuracy.
- **Sample size and dimension.** Vary the number of labels and use up to eight inputs. Compare exact recovery with the information retained by a modular sum on two ball tasks.

All examples are synthetic. One notebook contains the data generators, Python experiments, C++17 CPU kernels, numerical checks and figure code. No GPU or external dataset is required.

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
- **Rebuild without training** by extracting a completed ZIP into an empty folder. Open its notebook with a fresh kernel. Run the code cell headed `ANALYSE SAVED RESULTS` and every cell below it. The rebuilt tables and figures go into a separate `Results/rebuilt_.../` folder.
- **Report a discrepancy** with the run mode, software versions and first mismatching group or table entry. See [Contributing](CONTRIBUTING.md).

## Cite and reuse

When citing these experiments, identify the software version or commit and the manuscript *Learning Coordinate Systems in Finite-Field Neural Networks: Sample Complexity, Representation and Arithmetic Limitations*. [CITATION.cff](CITATION.cff) contains the software citation.

The [MIT licence](LICENSE) applies to the notebook's Python and embedded C++ code and to the verification workflow. The manuscript, figures and data are outside this code licence.
