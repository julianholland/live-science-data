# ALomancy report: al_loop_2

Workflow `committee_uncertainty` · trainer `mace` · generator `md` · evaluator `qe` · generated 2026-12-15T11:14:25

**Status:** 💡 1 info · 3 warning(s) logged

## Headline

| | loop 1 | loop 2 | change |
|---|---:|---:|---:|
| Best model test force MAE (eV/Å) | 0.195 | 0.185 | -5% |
| Best model test energy MAE (meV/atom) | 25.4 | 29.2 | +15% |
| Training structures | 6.53e+03 | 7.42e+03 | +14% |
| Test structures | 494 | 533 | +8% |
| New structures this loop | 537 | 466 | -13% |
| Warnings / errors logged | 7 | 3 | -57% |

Best model: fit_0 of 3 (chosen on the `valid` split).

## Issues & suggestions

- 💡 **overfitting**: The best model's test force MAE (0.185 eV/Å) is 2.4x its training MAE (0.0777 eV/Å). The test set covers configurations training doesn't: keep adding data, or raise general.dataset_kwargs.valid_fraction to select models on held-out data.

## Trends

| loop | test F-MAE (eV/Å) | train | new | DFT returned | GO converged | new redundant | warnings |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 0 | 0.19 | 5428 | 547 | 75/100 | 100% | 0 | 26 |
| 1 | 0.195 | 6527 | 537 | 95/100 | 100% | 0 | 7 |
| 2 | 0.185 | 7415 | 466 | 20 | 100% | 0 | 3 |

![Best-model MAE per loop](plots/training_al_loop_mae_plot.png)

![Time per phase and loop](plots/timing_combined.png)

## Best model

![Best model parity](plots/best_model_parity.png)

Median relative error: train energy 0.2%, force 8.7%; test energy 0.3%, force 17.1%.
Energies with |formation energy| < 0.05 eV/atom and atoms with |F| < 0.1 eV/Å are left out; force error is |ΔF|/|F| per atom.

![Best model percentage error](plots/best_model_percent_error.png)

## Training set

| config_type | Train | Test | Excluded: quality filter | total |
|---|---:|---:|---:|---:|
| CNa_dataset | 4059 | 392 | 141 | 4592 |
| IsolatedAtom | 1 | 0 | 0 | 1 |
| high_sd | 1342 | 136 | 21 | 1499 |
| init_MP | 7 | 1 | 0 | 8 |
| init_amorphous | 26 | 3 | 0 | 29 |
| init_dimer | 95 | 0 | 0 | 95 |
| init_rattle | 46 | 0 | 228 | 274 |
| init_stretch_compress | 141 | 0 | 127 | 268 |
| init_trimer | 79 | 0 | 0 | 79 |
| moo_omat_pareto | 12 | 1 | 184 | 197 |
| on_hull | 1 | 0 | 0 | 1 |
| on_hull_expansion | 10 | 0 | 10 | 20 |
| viper_ezga_committee | 285 | 0 | 7 | 292 |
| viper_ezga_novelty | 291 | 0 | 0 | 291 |
| viper_ezga_random | 292 | 0 | 0 | 292 |
| viper_md_committee | 261 | 0 | 6 | 267 |
| viper_md_novelty | 219 | 0 | 2 | 221 |
| viper_md_random | 248 | 0 | 0 | 248 |
| **all** | **7415** | **533** | **726** | **8674** |

- Redundancy removal: 0 structure(s) flagged in total, 0 of this loop's 466 new.
- DFT geometry-optimisation starting frames: 465 stored this loop, 461 used (the rest excluded by the train/test filters or redundancy removal).
- Quality filters: high_force: 716, formation_energy: 26.

![Training set composition](plots/training_set_composition.png)

### Redundancy removal

Redundancy removal flags near-duplicate training structures, so the model isn't trained on many copies of the same geometry. Each structure is described by `char_vec_128`: all of its interatomic distances, sorted and resampled to 128 values (`global_descriptor/atomic_distance_descriptor.make_char_vec`). Two structures count as duplicates when the Euclidean distance between their descriptors is below a tolerance: in database order, each structure still in the training set is kept unless it is within the tolerance of one already kept. The plot sweeps that tolerance and counts how many structures are kept at each value. **We are looking for plateaus** (shaded): ranges where the count doesn't change, so the result doesn't depend on the exact tolerance. The orange line (right axis) is the number of structures removed between consecutive tolerance steps, the gradient of the count: zero on a plateau. The start of the lowest plateau at least `general.redundancy_kwargs.min_plateau_width` of the swept range wide is used (dashed line). Nothing is flagged when no plateau qualifies, or when it would flag more than `max_flagged_fraction` of the structures; `general.redundancy_kwargs.tolerance` sets the tolerance directly.

- This loop: 6,547 structures probed; the lowest plateau would flag more than 50% of them, so nothing was flagged.

![Redundancy tolerance probe](plots/redundancy_tolerance_probe.png)

## DFT

- Structures: 20 returned (20 relaxed, 0 single point).
- Geometry optimisation: 20/20 reached the force ceiling (0.05 eV/Å); steps mean 19.9, median 16, max 42 of 200 allowed.
- Average DFT time per relaxation: 39.8 min (median 32.0, max 84.4; 20 structures).
- Largest per-atom force after DFT: median 0.04, max 0.05 eV/Å.

**Structures evaluated with DFT this loop (final geometries)**

![Structures evaluated with DFT this loop (final geometries)](plots/added_structures.gif)

## MLIP training: mace

- Best fit (fit_0) trained for 299 epochs, stage two from epoch 240; weights kept from epoch 273.

![Best model training curve](plots/best_model_training_curve.png)

## Structure generation: MD

- Runs: 50 (50 completed, 0 seed(s) replaced)
- Frames: 10000 recorded, 9940 physical (no bond < 0.5 Å, volume ≤ 3 x the seed's; 10 frame(s) cut after a run expanded past it, seed frames left out), 1000 picked as candidates, spread over each run
- Ensemble npt, T = 500 K, timestep 0.2 fs

![MD frames per run](plots/md_frames_per_run.png)

![MD temperature](plots/md_temperature.png)

## High-accuracy evaluation: QE

![DFT geometry steps](plots/dft_geometry_steps.png)

![DFT wall time](plots/dft_wall_time.png)

## Selection: committee uncertainty

- 1000 candidates scored; 100 selected (10 %; max force std dev ≥ 0.498 eV/Å).

![Committee force std dev](plots/committee_force_std_dev.png)

## Warnings and events

| event | meaning | count |
|---|---|---:|
| `job_failed` | remote job failed | 1 |
| `jobs_started` | remote jobs started | 4 |
| `md_summary` | MD summary | 1 |
| `md_volume_expanded` | MD runs cut after expanding past max_volume_ratio | 1 |
| `quality_filtered` | train/test quality filter passes | 2 |
| `redundancy_cap_hit` | redundancy removal skipped (would flag too many) | 1 |
