# ALomancy report: al_loop_4

Workflow `committee_uncertainty` · trainer `mace` · generator `md` · evaluator `qe` · generated 2026-12-13T02:25:46

**Status:** ✖ 2 errors · 40 warning(s) logged

## Headline

| | loop 3 | loop 4 | change |
|---|---:|---:|---:|
| Best model test force MAE (eV/Å) | 0.119 | 0.143 | +19% |
| Best model test energy MAE (meV/atom) | 68.1 | 59.4 | -13% |
| Training structures | 717 | 731 | +2% |
| Test structures | 25 | 28 | +12% |
| New structures this loop | 21 | 11 | -48% |
| Warnings / errors logged | 31 | 40 | +29% |

Best model: fit_2 of 5 (chosen on the `valid` split).

## Issues & suggestions

- ✖ **remote_jobs_failed**: 38/91 remote jobs (42%) failed (17) or died (21). Check the job logs (results/alomancy.log has each failure's traceback); jobs killed by the scheduler usually need a longer max_time for that phase, or a partition with more memory.
- ✖ **dft_partial_failure**: 38/50 structures sent to DFT (76%) came back without a result. Check the DFT output in results/<loop>/high_accuracy_evaluation; raise high_accuracy_evaluation.max_time / max_go_time if jobs timed out.

## Trends

| loop | test F-MAE (eV/Å) | train | new | DFT returned | GO converged | new redundant | warnings |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 0 | 0.0946 | 642 | 50 | 50/50 | 98% | 0 | 1 |
| 1 | 0.113 | 678 | 22 | 22/50 | 100% | 0 | 30 |
| 2 | 0.118 | 683 | 6 | 6/50 | 100% | 0 | 45 |
| 3 | 0.119 | 717 | 21 | 21/50 | 100% | 0 | 31 |
| 4 | 0.143 | 731 | 11 | 12/50 | 100% | 0 | 40 |

![Best-model MAE per loop](plots/training_al_loop_mae_plot.png)

![Time per phase and loop](plots/timing_combined.png)

## Best model

![Best model parity](plots/best_model_parity.png)

Median relative error: train energy 2.1%, force 21.1%; test energy 1.0%, force 42.0%.
Energies with |formation energy| < 0.05 eV/atom and atoms with |F| < 0.1 eV/Å are left out; force error is |ΔF|/|F| per atom.

![Best model percentage error](plots/best_model_percent_error.png)

## Training set

| config_type | Train | Test | Excluded: quality filter | total |
|---|---:|---:|---:|---:|
| IsolatedAtom | 5 | 0 | 0 | 5 |
| high_sd | 142 | 17 | 99 | 258 |
| init_MP | 55 | 7 | 0 | 62 |
| init_amorphous | 68 | 4 | 0 | 72 |
| init_crystal | 7 | 0 | 0 | 7 |
| init_dimer | 145 | 0 | 0 | 145 |
| init_trimer | 309 | 0 | 0 | 309 |
| **all** | **731** | **28** | **99** | **858** |

- Redundancy removal: 0 structure(s) flagged in total, 0 of this loop's 11 new.
- DFT geometry-optimisation starting frames: 13 stored this loop, 6 used (the rest excluded by the train/test filters or redundancy removal).
- Quality filters: high_force: 99, formation_energy: 9.

![Training set composition](plots/training_set_composition.png)

### Redundancy removal

Redundancy removal flags near-duplicate training structures, so the model isn't trained on many copies of the same geometry. Each structure is described by `char_vec_128`: all of its interatomic distances, sorted and resampled to 128 values (`global_descriptor/atomic_distance_descriptor.make_char_vec`). Two structures count as duplicates when the Euclidean distance between their descriptors is below a tolerance: in database order, each structure still in the training set is kept unless it is within the tolerance of one already kept. The plot sweeps that tolerance and counts how many structures are kept at each value. **We are looking for plateaus** (shaded): ranges where the count doesn't change, so the result doesn't depend on the exact tolerance. The orange line (right axis) is the number of structures removed between consecutive tolerance steps, the gradient of the count: zero on a plateau. The start of the lowest plateau at least `general.redundancy_kwargs.min_plateau_width` of the swept range wide is used (dashed line). Nothing is flagged when no plateau qualifies, or when it would flag more than `max_flagged_fraction` of the structures; `general.redundancy_kwargs.tolerance` sets the tolerance directly.

- This loop: 265 structures probed; the lowest plateau would flag more than 50% of them, so nothing was flagged.

![Redundancy tolerance probe](plots/redundancy_tolerance_probe.png)

## DFT

- Structures: 12 returned of 50 submitted (12 relaxed, 0 single point).
- Geometry optimisation: 12/12 reached the force ceiling (0.05 eV/Å); steps mean 104.1, median 113, max 133 of 200 allowed.
- Average DFT time per relaxation: 459.1 min (median 493.9, max 556.2; 12 structures).
- Largest per-atom force after DFT: median 0.05, max 0.05 eV/Å.
- DFT phase wall-clock: 16.9 h (mean queue time 395 min).

**Structures evaluated with DFT this loop (final geometries)**

![Structures evaluated with DFT this loop (final geometries)](plots/added_structures.gif)

## MLIP training: mace

- Best fit (fit_2) trained for 299 epochs, stage two from epoch 240; weights kept from epoch 285.

![Best model training curve](plots/best_model_training_curve.png)

## Structure generation: MD

- Runs: 30 (30 completed, 0 seed(s) replaced)
- Frames: 9990 recorded, 8638 physical (no bond < 0.5 Å, volume ≤ 3 x the seed's; 1322 frame(s) cut after a run expanded past it, seed frames left out), 1000 picked as candidates, spread over each run
- Ensemble npt, T = 300 K, timestep 0.1 fs

![MD frames per run](plots/md_frames_per_run.png)

![MD temperature](plots/md_temperature.png)

## High-accuracy evaluation: QE

![DFT geometry steps](plots/dft_geometry_steps.png)

![DFT wall time](plots/dft_wall_time.png)

## Selection: committee uncertainty

- 1000 candidates scored; 50 selected (5 %; max force std dev ≥ 0.452 eV/Å).

![Committee force std dev](plots/committee_force_std_dev.png)

## Warnings and events

| event | meaning | count |
|---|---|---:|
| `dft_summary` | DFT batch summary | 1 |
| `job_died` | remote job died (killed / lost) | 21 |
| `job_failed` | remote job failed | 17 |
| `jobs_started` | remote jobs started | 5 |
| `md_summary` | MD summary | 1 |
| `md_volume_expanded` | MD runs cut after expanding past max_volume_ratio | 1 |
| `quality_filtered` | train/test quality filter passes | 2 |
| `redundancy_cap_hit` | redundancy removal skipped (would flag too many) | 1 |
