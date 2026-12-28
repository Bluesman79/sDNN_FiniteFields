# Experiment guide

The [notebook](../Notebooks/sDNN_All_Experiments.ipynb) generates synthetic examples. Each fit uses a fixed invertible matrix $M$ over a prime field. The generator maps observed coordinates $x$ to latent coordinates $z=Mx$ modulo $q$ and calculates a binary label. A supervised direction search sees only $x$ and the label. Selected controls use $M$ or $z$ to isolate the effect of knowing the coordinates.

## Tasks

Let $H=(q-1)/2$. Write $c(t)$ for the representative of $t$ modulo $q$ in $[-H,H]$. Let $u_i=|c(z_i)|$, $u=u_1$ and $v=u_2$.

| Task | Positive label |
|---|---|
| XOR | Exactly one of $u,v$ exceeds $q/4$. |
| Disc | $u^2+v^2\leq q^2/(2\pi)$. Some files call this `Disk`. |
| Magnitude | $u>v$. Ties belong to class zero. |
| Product | $\lvert c(uv)\rvert>q/4$. |
| L1 ball | $\sum_i u_i\leq c_1$. |
| L2 ball | $\sum_i u_i^2\leq c_2$. |

For each ball, choose the smallest integer cut giving a population class fraction closest to one half. Both balls use at least three coordinates.

## Experiments and splits

| Results subdirectory | Records | Paper |
|---|---:|---|
| `Coordinate_controls/` | 2,304 | Figure 2 and Tables 3–4, 9–11 |
| `learning/` | 4,096 | Figure 1 and Tables 5–6, 12 |
| `scaling/` | 146,432 | Figures 3–4 and Tables 7–8, 13–16 |
| `additional/supplied_controls/` | 448 | 192 matched replays and 256 further fits, Table 18 |
| `additional/adam/` | 128 | Paired real-valued fits in Appendix G.2 |

The first three studies account for 152,832 records. The remaining two use the same 64 fresh blocks from the supplied-map study. Together they contribute 576 records, bringing the total to 153,408.

The first two studies draw 4,000 distinct inputs per split seed or map. The first 2,000 train the model, the next 1,000 select local-search checkpoints and the final 1,000 measure test accuracy.

**Supplied coordinates.** The four-map XOR grid shares raw inputs across orientations. The paired interventions share latent inputs. Native uses random sign weights and the identity update basis. Start aligns the initial weights, Moves aligns the proposals and Both aligns both components. The 2,304 records include 192 repeated trajectories on the fixed map $M_L$.

**Learning from labels.** Core compares local-search variants. Pilot initialises opposite neuron pairs and adds 256 least-squares diagnostics outside the network count. Direct ranks projection magnitudes by correlation. Spectral ranks nonzero Fourier frequencies by modulus. The two-stage methods select directions and thresholds on training examples alone.

**Sample size and dimension.** For each of 432 maps, use nested training prefixes of 16 to 2,000 examples, retaining budgets up to 70% of the domain. Reserve the next 4,096 inputs after the largest prefix for testing, or all remaining inputs if fewer. The same test set serves every budget. The count includes 19,200 ordinary integer-sum diagnostics. Comparisons are paired by map. The rows sharing a map are statistically dependent.

**Further controls.** All seven field-valued arms share the same data within each fresh XOR block. Three arms repeat Native, Moves and Start for a consistency check. They account for 192 of the 448 fits. Each comparison uses one observation per arm per block. An independently drawn dense basis tests the role of update geometry. Random search uses 30,001 training evaluations and 1,001 validation checks, matching the local optimiser by evaluation count. The Adam baseline uses a real-valued ReLU network with hidden widths 5, 5 and 3. It trains once on observed inputs and once on supplied latent coordinates. The two fits share initial weights and epoch permutations. Validation selects the epoch. Test accuracy is reported on the held-out sample.

**Statistical summaries.** Table 17 separates the crossed fixed-map design from the fresh blocks. Table 19 uses 10,000 resamples of maps within field and reports pointwise intervals for 13 label budgets. Table 20 profiles five maps at each of eight settings. These summaries reuse observations and contribute no additional fits.

## Training and random streams

The baseline local optimiser samples one parameter slot per step for 10,000 steps. It compares the incumbent, negative increment, positive increment and replacement in that order. Correct training counts take priority, with summed clipped margins resolving ties. Validation at step zero and every tenth step retains the earliest optimum.

Direct screening ranks the $(q^d-1)/2$ opposite pairs by absolute Pearson correlation with the labels. It keeps rows that increase rank over the field. The compact classifier combines two magnitudes using the eight nonzero signed coefficient pairs from $\{-1,0,1\}^2$. The wider classifier uses all $d$ selected magnitudes and a modular sum. Each threshold search retains the first training-accuracy maximiser.

The notebook uses separate random streams. In the seed lists below, $i$ denotes the block index. Keep the field, block, split and seed identifiers together when reproducing a fit.

- Supplied maps use PCG64 seeds `[417221, split]` for raw samples and `[62027, q, split]` for latent samples.
- Learning uses `[8122701, q, block]` for maps and `[8122702, q, block]` for samples. The optimiser seed is `3100000 + 100*q + block`.
- Scaling uses `[271220265, k, q, d, block]` with `k=1` for maps and `k=2` for samples. Permutations use `k=3` and append the prefix length.
- Additional controls use `[71429,q,i]` for the neutral basis and `[71430,q,i]` for random search. Adam uses `[71432,q,i]` and `[71433,q,i]` for initialisation and permutations.

## Inspect or rebuild results

Extract a completed full-run ZIP into a new directory. Its `Notebooks/` folder holds the source, `Data/` holds ordered inputs and split information, and `Results/` holds fitted states, CSVs, figures, checks and environment details. To rebuild without training, open the extracted notebook in a fresh kernel and run from **ANALYSE SAVED RESULTS** through the end.

Start with the run's `REPORT.md` and `verification/status.json`. Tables 1–2 document the design.

- In `Coordinate_controls/`, use `initial_grid.csv` for the four orientations, `factorial.csv` for the intervention combinations and `runs.csv` for controls. The `panel`, `mode`, `parameters`, `q`, `split` and `seed` columns identify control conditions.
- In `learning/runs.csv`, `stable_id` identifies each fit. Group by `phase`, `family` and `arm` for comparisons. The columns `test_cm` and `full_cm` store the two confusion matrices.
- In `additional/statistics/`, use `fixed_pairs.csv` and `fresh_pairs.csv` for paired differences, and `xor_by_map.csv` for learning curves. Each of `additional/adam/` and `additional/supplied_controls/` contains saved states and block-level evaluations.
- The [subset counts](../reference/proofs/subsets.csv) record the finite checks of Theorem 13 on three small task and map combinations. The [probability bounds](../reference/certificate/uniform_bounds.csv) cover the two-dimensional cases in Corollary 14. The [constant checks](../reference/proofs/order_constants.csv) illustrate steps in Theorem 15. The general theorems rely on the mathematical proofs.

To inspect a reported value from Table 7, filter `scaling/runs.csv` by `d=2`, `q` in 127, 251, 257 and 509, `family=Disc`, `arm=Learned` and `n=1500`. On Lilith, mean test accuracy across the 128 maps was **90.84%**. Each map contributes `100 * (tn + tp) / n_test`. The columns `matched` and `full_exact` distinguish direction recovery from error-free classification across the entire domain. A blank full-grid score means that evaluation was unavailable.
