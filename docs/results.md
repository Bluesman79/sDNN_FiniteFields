# Reading the results

[Notebook](../Notebooks/sDNN_All_Experiments.ipynb) · [Experiment guide](experiments.md) · [CSV tables](../reference/tables/)

These results use the [full run on Lilith](replication.md). A **map** is one invertible change of coordinates. A classifier is **exact** if its prediction matches the label at every input. An average near 100% can therefore coexist with many imperfect classifiers.

## Sample size and exact recovery

| Labels per map | XOR test accuracy | Both diagonal directions | Error-free maps |
|---:|---:|---:|---:|
| 64 | 83.15% | 66/128 | 32/128 |
| 128 | 99.41% | 127/128 | 79/128 |
| 256 | 99.87% | 128/128 | 103/128 |
| 512 | 99.98% | 128/128 | 122/128 |
| 768 | 99.99% | 128/128 | 124/128 |
| 1,024 | 100.00% | 128/128 | 128/128 |

![Mean test accuracy and the fractions of maps with correct directions, observed boundary points and exact prediction as sample size grows](figures/learning.png)

*Figure 3 and [Table 7](../reference/tables/table_07.csv).* At 128 labels, the learner recovered the two directions on 127 maps. Forty-nine of the 128 classifiers still made errors somewhere on the grid. A threshold can fit all observed labels yet fail on an unobserved boundary point.

[Table 19](../reference/tables/table_19.csv) gives pointwise 95% resampling intervals. At 128 labels, mean test accuracy was 99.41% (98.97–99.68%). The fraction of exact maps was 61.72% (54.69–68.75%). Budgets on a given map share samples. At 1,024 labels the interval for exactness has zero width because every observed map was exact.

## Where the map enters training

![Held-out accuracy before and after selection and full-domain accuracy for seven interventions](figures/paired.png)

*Figure 2 and [Table 4](../reference/tables/table_04.csv).* Initialising with the map (Start) yielded higher full-domain accuracy than using the map only for updates (Moves) in all 64 fresh blocks. The mean paired gain in full-domain accuracy was **20.22 percentage points** with a 95% bootstrap interval of 18.60 to 21.87 points.

[Table 17](../reference/tables/table_17.csv) reports the fixed and fresh designs separately. Each fixed matrix crosses four fields, four splits and four search seeds. Start won all 64 comparisons on each matrix, with mean gains of 22.01 points on $M_L$ and 20.52 points on $M_S$. The resulting 128 cells share random factors. The 64 fresh blocks use new maps and form a separate comparison.

[Table 18](../reference/tables/table_18.csv) varies the update basis. With an independent dense basis, mean full-domain accuracy was 50.07% from the native start and 70.79% from the aligned start. Random search obtained 50.03%. These comparisons concern the specified field-valued training rules.

The [real-valued Adam comparison](../reference/adam/means.csv) uses the same 64 fresh blocks. Mean **held-out** accuracy was 50.17% with observed inputs and 88.30% with the supplied latent coordinates. The paired gain was 38.13 percentage points. Supplying the latent inputs gives the optimiser information unavailable to a learner that must infer the map.

## Information lost by a modular readout

![Test accuracy at two and three inputs, with a second panel comparing the integer sum and modular sum on the eight-input L1 ball](figures/dimensions.png)

*Figure 4 and [Table 15](../reference/tables/table_15.csv).* With eight inputs over the field of five elements and 2,000 labels, the wider network recovered all eight axes on every one of the 16 maps for each task. Its full-domain accuracy reached the maximum available to any readout that observes only the sum of magnitudes modulo five.

| Target | Modular full-domain accuracy | Integer-sum full-domain ceiling |
|---|---:|---:|
| L1 ball | 77.07% | 100.00% |
| L2 ball | 72.66% | 95.58% |

These ceilings depend on the statistic the classifier receives. They do not bound an unrestricted network. The study also leaves open how to find useful directions in domains where scoring every opposite pair is impractical.

## Search cost

[Table 20](../reference/tables/table_20.csv) summarises the searches on Lilith. With five field elements and eight inputs, the learner considered 195,312 candidates. The median search time across five maps was 1.5124 seconds and the largest peak process memory was 77.98 MiB. The [profiling notes](replication.md#search-cost) describe the timing boundaries and memory measurement.
