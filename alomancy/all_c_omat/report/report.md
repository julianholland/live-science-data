# ALomancy report: al_loop_5

Workflow `committee_uncertainty` · trainer `mace` · generator `md` · evaluator `qe` · generated 2026-12-25T11:10:37

**Status:** ✖ 2 errors · 14 warning(s) logged

## Headline

| | loop 4 | loop 5 | change |
|---|---:|---:|---:|
| Best model test force MAE (eV/Å) | 0.172 | 0.171 | -0% |
| Best model test energy MAE (meV/atom) | 22 | 21.8 | -1% |
| Training structures | 9.19e+03 | 9.52e+03 | +4% |
| Test structures | 624 | 658 | +5% |
| New structures this loop | 391 | 136 | -65% |
| Warnings / errors logged | 12 | 14 | +17% |

Best model: fit_0 of 3 (chosen on the `valid` split).

## Issues & suggestions

- ✖ **remote_jobs_failed**: 13/156 remote jobs (8%) failed (11) or died (2). Check the job logs (results/alomancy.log has each failure's traceback); jobs killed by the scheduler usually need a longer max_time for that phase, or a partition with more memory.
- ✖ **dft_partial_failure**: 13/100 structures sent to DFT (13%) came back without a result. The DFT section counts them by cause; each structure's error is in results/<loop>/high_accuracy_evaluation/failures.json.

<details><summary>Suggestions file notes</summary>

- suggestions entry `dft_scf_failures` has no trigger (typo?)
- suggestions entry `dft_srun_failures` has no trigger (typo?)
- suggestions entry `dft_walltime_failures` has no trigger (typo?)

</details>

## Trends

| loop | test F-MAE (eV/Å) | train | new | DFT returned | GO converged | new redundant | warnings |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 0 | 0.19 | 5428 | 547 | 75/100 | 100% | 0 | 26 |
| 1 | 0.195 | 6527 | 537 | 95/100 | 100% | 0 | 7 |
| 2 | 0.185 | 7415 | 466 | 20 | 100% | 0 | 3 |
| 3 | 0.171 | 8334 | 404 | 85/100 | 100% | 0 | 16 |
| 4 | 0.172 | 9188 | 391 | 90/100 | 100% | 0 | 12 |
| 5 | 0.171 | 9522 | 136 | 87/100 | 100% | 0 | 14 |

![Best-model MAE per loop](plots/training_al_loop_mae_plot.png)

![Time per phase and loop](plots/timing_combined.png)

## Best model

![Best model parity](plots/best_model_parity.png)

Median relative error: train energy 0.1%, force 14.0%; test energy 0.1%, force 16.4%.
Energies with |formation energy| < 0.05 eV/atom and atoms with |F| < 0.1 eV/Å are left out; force error is |ΔF|/|F| per atom.

![Best model percentage error](plots/best_model_percent_error.png)

## Training set

| config_type | Train | Test | Excluded: quality filter | total |
|---|---:|---:|---:|---:|
| CNa_dataset | 4059 | 392 | 141 | 4592 |
| IsolatedAtom | 1 | 0 | 0 | 1 |
| high_sd | 2525 | 261 | 30 | 2816 |
| init_MP | 7 | 1 | 0 | 8 |
| init_amorphous | 26 | 3 | 0 | 29 |
| init_dimer | 95 | 0 | 0 | 95 |
| init_rattle | 46 | 0 | 228 | 274 |
| init_stretch_compress | 141 | 0 | 127 | 268 |
| init_trimer | 79 | 0 | 0 | 79 |
| moo_omat_pareto | 12 | 1 | 184 | 197 |
| on_hull | 1 | 0 | 0 | 1 |
| on_hull_expansion | 10 | 0 | 10 | 20 |
| viper_ezga_committee | 479 | 0 | 7 | 486 |
| viper_ezga_novelty | 491 | 0 | 0 | 491 |
| viper_ezga_random | 488 | 0 | 0 | 488 |
| viper_md_committee | 346 | 0 | 6 | 352 |
| viper_md_novelty | 329 | 0 | 2 | 331 |
| viper_md_random | 387 | 0 | 0 | 387 |
| **all** | **9522** | **658** | **735** | **10915** |

- Redundancy removal: 0 structure(s) flagged in total, 0 of this loop's 136 new.
- DFT geometry-optimisation starting frames: 236 stored this loop, 232 used (the rest excluded by the train/test filters or redundancy removal).
- Quality filters: high_force: 725, formation_energy: 26.

![Training set composition](plots/training_set_composition.png)

### Redundancy removal

Redundancy removal flags near-duplicate training structures, so the model isn't trained on many copies of the same geometry. Each structure is described by `char_vec_128`: all of its interatomic distances, sorted and resampled to 128 values (`global_descriptor/atomic_distance_descriptor.make_char_vec`). Two structures count as duplicates when the Euclidean distance between their descriptors is below a tolerance: in database order, each structure still in the training set is kept unless it is within the tolerance of one already kept. The plot sweeps that tolerance and counts how many structures are kept at each value. **We are looking for plateaus** (shaded): ranges where the count doesn't change, so the result doesn't depend on the exact tolerance. The orange line (right axis) is the number of structures removed between consecutive tolerance steps, the gradient of the count: zero on a plateau. The start of the lowest plateau at least `general.redundancy_kwargs.min_plateau_width` of the swept range wide is used (dashed line). Nothing is flagged when no plateau qualifies, or when it would flag more than `max_flagged_fraction` of the structures; `general.redundancy_kwargs.tolerance` sets the tolerance directly.

- This loop: 7,017 structures probed; the lowest plateau would flag more than 50% of them, so nothing was flagged.

![Redundancy tolerance probe](plots/redundancy_tolerance_probe.png)

## DFT

- Structures: 87 returned of 100 submitted (87 relaxed, 0 single point).
- Geometry optimisation: 87/87 reached the force ceiling (0.05 eV/Å); steps mean 20.9, median 19, max 45 of 200 allowed.
- Average DFT time per relaxation: 134.8 min (median 65.1, max 844.3; 87 structures).
- Largest per-atom force after DFT: median 0.04, max 0.05 eV/Å.
- DFT phase wall-clock: 15.2 h (mean queue time 32 min).

**Structures evaluated with DFT this loop (final geometries)**

![Structures evaluated with DFT this loop (final geometries)](plots/added_structures.gif)

## MLIP training: mace

- Best fit (fit_0) trained for 170 epochs, stage two from epoch 136; weights kept from epoch 170.

![Best model training curve](plots/best_model_training_curve.png)

## Structure generation: MD

- Runs: 50 (50 completed, 0 seed(s) replaced)
- Frames: 10000 recorded, 9950 physical (no bond < 0.5 Å, volume ≤ 3 x the seed's, seed frames left out), 1000 picked as candidates, spread over each run
- Ensemble npt, T = 500 K, timestep 0.2 fs

![MD frames per run](plots/md_frames_per_run.png)

![MD temperature](plots/md_temperature.png)

## High-accuracy evaluation: QE

![DFT geometry steps](plots/dft_geometry_steps.png)

![DFT wall time](plots/dft_wall_time.png)

## Selection: committee uncertainty

- 1000 candidates scored; 100 selected (10 %; max force std dev ≥ 0.0828 eV/Å).

![Committee force std dev](plots/committee_force_std_dev.png)

## Warnings and events

| event | meaning | count |
|---|---|---:|
| `dft_summary` | DFT batch summary | 1 |
| `job_died` | remote job died (killed / lost) | 2 |
| `job_failed` | remote job failed | 11 |
| `jobs_started` | remote jobs started | 4 |
| `md_summary` | MD summary | 1 |
| `quality_filtered` | train/test quality filter passes | 2 |
| `redundancy_cap_hit` | redundancy removal skipped (would flag too many) | 1 |
