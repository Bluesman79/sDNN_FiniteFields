# Experiment guide

The [reproduction notebook](../Notebooks/sDNN_All_Experiments.ipynb) generates synthetic examples. Each fit uses one fixed invertible map $M$ over a prime field. The model sees $x$ and a binary label. The generator computes $z=Mx$ modulo $q$. The supplied-map interventions and reference controls use the true map. The supervised direction searches estimate projections from labelled examples.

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

The first two studies draw 4,000 distinct inputs per split seed or map. The first 2,000 train the model, the next 1,000 select local-search checkpoints and the final 1,000 measure test accuracy.

**Supplied coordinates.** The original four-map XOR grid shares raw inputs across orientations. Subsequent comparisons share latent inputs. Native uses the original initialisation and moves. Start aligns the initial weights, Moves aligns the proposals, and Both aligns both components. The count includes 192 repeated trajectories for verification.

**Learning from labels.** Core compares local-search variants. Pilot initialises opposite neuron pairs and adds 256 least-squares diagnostics outside the network count. Direct ranks projection magnitudes by correlation. Spectral ranks nonzero Fourier frequencies by modulus. The two-stage methods select directions and thresholds on training examples alone.

**Sample size and dimension.** For each of 432 maps, use nested training prefixes of 16 to 2,000 examples, retaining budgets up to 70% of the domain. Reserve the next 4,096 inputs after the largest prefix for testing, or all remaining inputs if fewer. The same test set serves every budget. The count includes 19,200 ordinary integer-sum diagnostics. Comparisons are paired by map. The rows sharing a map are statistically dependent.

## Training and random streams

The baseline local optimiser samples one parameter slot per step for 10,000 steps. It compares the incumbent, negative increment, positive increment and replacement in that order. Correct training counts take priority, with summed clipped margins resolving ties. Validation at step zero and every tenth step retains the earliest optimum.

Direct screening ranks the $(q^d-1)/2$ opposite pairs by absolute Pearson correlation with the labels. It keeps rows that increase rank over the field. The compact classifier combines two magnitudes using the eight nonzero signed coefficient pairs from $\{-1,0,1\}^2$. The wider classifier uses all $d$ selected magnitudes and a modular sum. Each threshold search retains the first training-accuracy maximiser.

The notebook fixes separate random streams. Keep the field, block, split and seed identifiers together when reproducing a fit.

- Supplied maps use PCG64 seeds `[417221, split]` for raw samples and `[62027, q, split]` for latent samples.
- Learning uses `[8122701, q, block]` for maps and `[8122702, q, block]` for samples. The optimiser seed is `3100000 + 100*q + block`.
- Scaling uses `[271220265, k, q, d, block]` with `k=1` for maps and `k=2` for samples. Permutations use `k=3` and append the prefix length.

## Inspect or rebuild results

Extract the ZIP into a new directory. Its `Notebooks/` folder holds the source, `Data/` holds ordered inputs and split information, and `Results/` holds fitted states, CSVs, figures, checks and environment details. To rebuild without training, open the extracted notebook in a fresh kernel and run from **ANALYSE SAVED RESULTS** through the end.

Start with the run's `REPORT.md` and `verification/status.json`. Tables 1–2 document the design.

- In `Coordinate_controls/`, use `initial_grid.csv` for the four orientations, `factorial.csv` for the intervention combinations and `runs.csv` for controls. The `panel`, `mode`, `parameters`, `q`, `split` and `seed` columns identify control conditions.
- In `learning/runs.csv`, `stable_id` identifies each fit. Group by `phase`, `family` and `arm` for comparisons. The columns `test_cm` and `full_cm` store the two confusion matrices.

For Table 7, filter `scaling/runs.csv` by `d=2`, `q` in 127, 251, 257 and 509, `family=Disc`, `arm=Learned` and `n=1500`. Mean test accuracy across the 128 maps is **90.84%**. Each map contributes `100 * (tn + tp) / n_test`. The columns `matched` and `full_exact` distinguish direction recovery from error-free classification across the entire domain. A blank full-grid score means that evaluation was unavailable.
