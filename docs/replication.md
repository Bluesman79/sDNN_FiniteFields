# Reproducibility

[Notebook](../Notebooks/sDNN_All_Experiments.ipynb) · [Tables](../reference/tables/) · [Results](results.md) · [Archive checksum](../reference/RELEASE_SHA256SUMS)

## Source of the reported results

The paper's tables and figures use the full run on Lilith. The release archive packages its generated inputs, fitted states, evaluation records and search measurements with the analysis notebook. The [run summary](../reference/status.json) lists the output counts.

| Component | Setting on Lilith |
|---|---|
| Operating system | Linux x86-64 |
| Processor | AMD Ryzen 9 3950X, 16 cores |
| Python | 3.10.22 |
| C++ compiler | GNU g++ 13.3.0 |
| Training concurrency | Up to six workers |
| Search profiling | One CPU worker per measurement |

The [package versions](../requirements.txt) and [profiling environment](../reference/profile/machine.json) document the software and hardware. A new run generates all its own data and measurements. Follow the [training instructions](../README.md#train-from-scratch) to start one.

## Rebuild the analysis from the archive

Download `sDNN_FiniteFields_Reference_v1.1.0.zip` from [GitHub Releases](https://github.com/Bluesman79/sDNN_FiniteFields/releases) and save the raw [RELEASE_SHA256SUMS](../reference/RELEASE_SHA256SUMS) file beside it. Use the named results asset. GitHub's automatic source archives omit the fitted models and run data.

In a directory containing those two files, verify the download and extract it to a new directory.

```bash
sha256sum -c RELEASE_SHA256SUMS &&
mkdir sdnn-replay &&
python3 -m zipfile -e sDNN_FiniteFields_Reference_v1.1.0.zip sdnn-replay &&
cd sdnn-replay &&
sha256sum -c SHA256SUMS
```

The first checksum covers the ZIP. The second covers the files inside it. Check them before opening the notebook because Jupyter may save changes to its metadata.

1. Keep the extracted `Data/`, `Notebooks/` and `Results/` directories together.
2. Open `Notebooks/sDNN_All_Experiments.ipynb` in the Python environment described in the archive's README.
3. Start a fresh kernel and run the code cell beginning **ANALYSE SAVED RESULTS** and every cell below it.
4. Inspect the new `Results/rebuilt_.../` directory. The analysis uses the saved observations and profiles, leaving the input archive unchanged.

The same procedure works with the ZIP produced by your own full run. Use the notebook enclosed in that ZIP.

## What the records count

The full run contains 153,408 records. The three main studies contribute 152,832, including 192 repeated trajectories and 19,200 ordinary integer readout diagnostics. The field-valued controls contribute 448 records, including 192 repeated fits on the same blocks. The real-valued Adam study contributes 128 fits. The repeated fits test consistency within the experiment. They contribute no new independent observations. The [experiment guide](experiments.md) describes the splits and paired analyses.

## Search cost

[Table 20](../reference/tables/table_20.csv) summarises five maps for each of eight field and dimension settings. For $q=5$ and $d=8$, the search scored 195,312 candidates. The median wall time on Lilith was 1.5124 seconds and the maximum peak process memory was 77.98 MiB. Timing covers direction selection after loading the inputs and compiling the search code. Peak memory includes the interpreter, libraries and inputs. Rebuilding the table uses the recorded measurements. Repeating the search measures the local machine and its current load.

## Mathematical checks

The [small-grid enumeration](../reference/proofs/subsets.csv) accounts for 67,109,373 task and nonempty sample combinations using exact multiplicities. It covers XOR over fields of size 3 and 5, and Magnitude over the field of size 5. The [constant checks](../reference/proofs/order_constants.csv) illustrate steps in the proof of Theorem 15 for 84 combinations of prime and dimension.

For Corollary 14, the [certified lower bound](../reference/certificate/uniform_bounds.csv) on joint direction recovery and exact classification is 0.95770048 at 960 labels and 0.97135904 at 1,024 labels. Each bound concerns one fixed map and one task at a time, either XOR or Magnitude. The result assumes noiseless labels, uniform sampling without replacement, two dimensions and a field of size 127, 251, 257 or 509.
