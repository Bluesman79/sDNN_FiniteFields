# Learning Coordinate Systems in Finite-Field Neural Networks

**Sample Complexity, Representation and Arithmetic Limitations**

Athanasios Angelakis

[![Reproducibility check on main](https://github.com/Bluesman79/sDNN_FiniteFields/actions/workflows/reproducibility.yml/badge.svg?branch=main)](https://github.com/Bluesman79/sDNN_FiniteFields/actions/workflows/reproducibility.yml)

[Notebook](Notebooks/sDNN_All_Experiments.ipynb) · [Experiment guide](docs/experiments.md) · [Results and figures](docs/results.md) · [Reproducibility](docs/replication.md) · [Citation](CITATION.cff)

Can a compact network learn which combinations of its inputs determine a binary label? On modular XOR with **128 labels per map**, the learner recovered the two diagonal directions on 127 of 128 maps. Mean test accuracy reached **99.41%**, yet only **79 maps** had zero classification errors over the entire domain. At 1,024 labels, the classifier was exact on all 128 maps.

![Four tasks on the same map. XOR and Magnitude are exact. Disc produces a diamond and Product has errors across the grid.](docs/figures/grids.png)

*Each row shows all 16,129 inputs on one map over the field of 127 elements. The learner saw 2,000 labelled examples per task. Orange marks errors. On Disc, the network recovers the axes but fits a diamond to a circular region.*

## What the experiments test

- **Initialisation and updates.** Supply the coordinate map at initialisation, during updates or at both stages. Test the effect of an independent dense update basis, random search and a real-valued network trained with Adam.
- **Learning from labels.** Search for informative directions on XOR, Disc, Magnitude and Product. Measure direction recovery and classification accuracy separately.
- **Sample size and dimension.** Vary the number of labels and use up to eight inputs. On two ball tasks, measure how much information is lost when the readout reduces a sum modulo the field characteristic.

## Train from scratch

The notebook generates all synthetic inputs, fits the models, checks the mathematics and produces the tables and figures. It contains the Python and C++17 code. Training needs no GPU, external dataset, results archive or access to GitHub. Once the dependencies are installed, the notebook runs offline.

Use Linux, Python 3.10 and GNU `g++` with C++17 support. From the repository root, with [uv](https://docs.astral.sh/uv/) installed, run

```bash
g++ --version
uv venv --python 3.10.22 .venv
source .venv/bin/activate
uv pip install -r requirements.txt
uv pip check
jupyter lab Notebooks/sDNN_All_Experiments.ipynb
```

Keep the notebook in `Notebooks/` with its existing filename. Select the Python kernel in the new environment, choose the mode in the first code cell, save and select **Restart Kernel and Run All Cells**.

| Mode | Setting | Scope |
|---|---|---|
| Full study | `QUICK = False` | All six tasks, controls, mathematical checks, profiling, 20 tables and four figures |
| Quick check | `QUICK = True` | A small training subset, mathematical checks and figure previews |

The notebook stores generated inputs and checkpoints in `Data/`. To resume, run all cells with the same mode, run label and environment. Use a new `RUN_LABEL` to start a separate experiment. The last cell writes a ZIP under `Results/`. The run's `REPORT.md` and `verification/status.json` summarise its outputs.

## Rebuild the paper's tables and figures

The reported results come from the full run on Lilith. [Inspect the 20 CSV tables](reference/tables/) or [download the results ZIP](https://github.com/Bluesman79/sDNN_FiniteFields/releases/download/v1.1.0/sDNN_FiniteFields_Reference_v1.1.0.zip) from [release v1.1.0](https://github.com/Bluesman79/sDNN_FiniteFields/releases/tag/v1.1.0).

1. Extract the results archive into an empty directory.
2. With the [Python dependencies](requirements.txt) installed, open the enclosed notebook in a fresh kernel.
3. Run the code cell headed **ANALYSE SAVED RESULTS** and all subsequent cells to rebuild the 20 tables and four figures without training.

The [reproducibility guide](docs/replication.md) describes the measurements and the [run summary](reference/status.json) records the output counts. The badge at the top tracks the quick training and replay workflow on the main branch.

<details>
<summary>Verify the results ZIP on Linux</summary>

Run this command in the download directory.

```bash
echo 'a959ab8dd02bc7a8c3c671b4fdaef7c6886bb411a388a0bfc5719c5b94ecec6f  sDNN_FiniteFields_Reference_v1.1.0.zip' | sha256sum --check -
```

</details>

## Cite and reuse

Cite Athanasios Angelakis, *sDNN_FiniteFields: Learning Coordinate Systems in Finite-Field Neural Networks*, [version 1.1.0](https://github.com/Bluesman79/sDNN_FiniteFields/releases/tag/v1.1.0), alongside the accompanying manuscript. GitHub's **Cite this repository** menu uses [CITATION.cff](CITATION.cff). See [CONTRIBUTING.md](CONTRIBUTING.md) to report an issue.

The [MIT licence](LICENSE) applies only to the Python and C++ code and the verification workflow. The manuscript, data and figures are outside this code licence.
