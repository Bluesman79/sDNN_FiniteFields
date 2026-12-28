# Reading the results

[Notebook](../Notebooks/sDNN_All_Experiments.ipynb) · [Experiment guide](experiments.md) · [Full-precision CSV tables](../reference/tables/)

A **map** is one invertible change of coordinates. A classifier is **exact** if its prediction matches the label at every input. An average near 100% can therefore coexist with many imperfect classifiers.

## Sample size and exact recovery

| Labels per map | XOR test accuracy | Both diagonal directions | Error-free maps |
|---:|---:|---:|---:|
| 64 | 83.15% | 66/128 | 32/128 |
| 128 | 99.41% | 127/128 | 79/128 |
| 256 | 99.87% | 128/128 | 103/128 |
| 512 | 99.98% | 128/128 | 124/128 |
| 1,024 | 100.00% | 128/128 | 128/128 |

![Mean test accuracy and the fractions of maps with correct directions, observed boundary points and exact prediction as sample size grows](figures/learning.png)

*Figure 3 and [Table 7](../reference/tables/table_07.csv).* At 128 labels, only one map missed the two directions. Forty-nine maps still had classification errors. The boundary calculation accounts for sampling a point that fixes the threshold when the decision statistic is fixed.

## Where the map enters training

![Held-out accuracy before and after selection and full-domain accuracy for seven interventions](figures/paired.png)

*Figure 2 and [Table 4](../reference/tables/table_04.csv).* Initialising with the map beat supplying it only during updates in all 64 fresh comparisons. The mean paired gain in full-domain accuracy was **20.22 percentage points** with a 95% bootstrap interval of 18.60 to 21.87 points.

## Information lost by a modular readout

![Test accuracy at two and three inputs, with a second panel comparing the integer sum and modular sum on the eight-input L1 ball](figures/dimensions.png)

*Figure 4 and [Table 15](../reference/tables/table_15.csv).* With eight inputs over the field of five elements and 2,000 labels, the wider network recovered all eight axes. Its full-domain accuracy matched the maximum available to any readout that observes only the sum of magnitudes modulo five.

| Target | Modular full-domain accuracy | Integer-sum full-domain ceiling |
|---|---:|---:|
| L1 ball | 77.07% | 100.00% |
| L2 ball | 72.66% | 95.58% |

These ceilings depend on the statistic the classifier receives. They do not bound an unrestricted network. The study also leaves open how to find useful directions in domains where scoring every opposite pair is impractical.

## Verification

The [status report](../reference/status.json) separates record-level checks from comparisons with rounded manuscript entries. Each [archive group](../reference/archive_comparison.csv) is compared using the columns and integer arrays listed in the notebook. The [entry-level comparison](../reference/manuscript_comparison.csv) records the table, setting, printed value, recomputed value and difference. Runtime is excluded.
