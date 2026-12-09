# ALomancy report: al_loop_2

Workflow `committee_uncertainty` · trainer `mace` · generator `md` · evaluator `qe` · generated 2026-12-09T10:55:00

**Status:** ✖ 2 errors · 45 warning(s) logged

## Headline

| | loop 1 | loop 2 | change |
|---|---:|---:|---:|
| Best model test force MAE (eV/Å) | 0.113 | 0.118 | +5% |
| Best model test energy MAE (meV/atom) | 75.1 | 55.6 | -26% |
| Training structures | 678 | 683 | +1% |
| Test structures | 20 | 21 | +5% |
| New structures this loop | 22 | 6 | -73% |
| Warnings / errors logged | 30 | 45 | +50% |

Best model: fit_4 of 5 (chosen on the `valid` split).

## Issues & suggestions

- ✖ **remote_jobs_failed**: 44/61 remote jobs (72%) failed (4) or died (40). Check the job logs (results/alomancy.log has each failure's traceback); jobs killed by the scheduler usually need a longer max_time for that phase, or a partition with more memory.
- ✖ **dft_partial_failure**: 44/50 structures sent to DFT (88%) came back without a result. Check the DFT output in results/<loop>/high_accuracy_evaluation; raise high_accuracy_evaluation.max_time / max_go_time if jobs timed out.

## Trends

| loop | test F-MAE (eV/Å) | train | new | DFT returned | GO converged | new redundant | warnings |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 0 | 0.0946 | 642 | 50 | 50/50 | 98% | 0 | 1 |
| 1 | 0.113 | 678 | 22 | 22/50 | 100% | 0 | 30 |
| 2 | 0.118 | 683 | 6 | 6/50 | 100% | 0 | 45 |

![Best-model MAE per loop](plots/training_al_loop_mae_plot.png)

![Time per phase and loop](plots/timing_combined.png)

## Best model

![Best model parity](plots/best_model_parity.png)

Median relative error: train energy 2.1%, force 13.5%; test energy 1.3%, force 47.8%.
Energies with |formation energy| < 0.05 eV/atom and atoms with |F| < 0.1 eV/Å are left out; force error is |ΔF|/|F| per atom.

![Best model percentage error](plots/best_model_percent_error.png)

## Training set

| config_type | Train | Test | Excluded: quality filter | total |
|---|---:|---:|---:|---:|
| IsolatedAtom | 5 | 0 | 0 | 5 |
| high_sd | 94 | 10 | 88 | 192 |
| init_MP | 55 | 7 | 0 | 62 |
| init_amorphous | 68 | 4 | 0 | 72 |
| init_crystal | 7 | 0 | 0 | 7 |
| init_dimer | 145 | 0 | 0 | 145 |
| init_trimer | 309 | 0 | 0 | 309 |
| **all** | **683** | **21** | **88** | **792** |

- Redundancy removal: 0 structure(s) flagged in total, 0 of this loop's 6 new.
- DFT geometry-optimisation starting frames: 6 stored this loop, 0 used (the rest excluded by the train/test filters or redundancy removal).
- Quality filters: high_force: 88, formation_energy: 9.

![Training set composition](plots/training_set_composition.png)

### Redundancy removal

Redundancy removal flags near-duplicate training structures, so the model isn't trained on many copies of the same geometry. Each structure is described by `char_vec_128`: all of its interatomic distances, sorted and resampled to 128 values (`global_descriptor/atomic_distance_descriptor.make_char_vec`). Two structures count as duplicates when the Euclidean distance between their descriptors is below a tolerance: in database order, each structure still in the training set is kept unless it is within the tolerance of one already kept. The plot sweeps that tolerance and counts how many structures are kept at each value. **We are looking for plateaus** (shaded): ranges where the count doesn't change, so the result doesn't depend on the exact tolerance. The orange line (right axis) is the number of structures removed between consecutive tolerance steps, the gradient of the count: zero on a plateau. The start of the lowest plateau at least `general.redundancy_kwargs.min_plateau_width` of the swept range wide is used (dashed line). Nothing is flagged when no plateau qualifies, or when it would flag more than `max_flagged_fraction` of the structures; `general.redundancy_kwargs.tolerance` sets the tolerance directly.

- This loop: 217 structures probed; the lowest plateau would flag more than 50% of them, so nothing was flagged.

![Redundancy tolerance probe](plots/redundancy_tolerance_probe.png)

## DFT

- Structures: 6 returned of 50 submitted (6 relaxed, 0 single point).
- Geometry optimisation: 6/6 reached the force ceiling (0.05 eV/Å); steps mean 121.2, median 124, max 147 of 200 allowed.
- Average DFT time per relaxation: 508.7 min (median 534.8, max 582.6; 6 structures).
- Largest per-atom force after DFT: median 0.04, max 0.05 eV/Å.
- DFT phase wall-clock: 18.0 h (mean queue time 444 min).

**Structures evaluated with DFT this loop (final geometries)**

![Structures evaluated with DFT this loop (final geometries)](plots/added_structures.gif)

## MLIP training: mace

- Best fit (fit_4) trained for 299 epochs, stage two from epoch 240; weights kept from epoch 273.

![Best model training curve](plots/best_model_training_curve.png)

## High-accuracy evaluation: QE

![DFT geometry steps](plots/dft_geometry_steps.png)

![DFT wall time](plots/dft_wall_time.png)

## Selection: committee uncertainty

- 1000 candidates scored; 50 selected (5 %; max force std dev ≥ 1.13 eV/Å).

![Committee force std dev](plots/committee_force_std_dev.png)

## Warnings and events

| event | meaning | count |
|---|---|---:|
| `dft_summary` | DFT batch summary | 1 |
| `job_died` | remote job died (killed / lost) | 40 |
| `job_failed` | remote job failed | 4 |
| `jobs_started` | remote jobs started | 4 |
| `quality_filtered` | train/test quality filter passes | 2 |
| `redundancy_cap_hit` | redundancy removal skipped (would flag too many) | 1 |
