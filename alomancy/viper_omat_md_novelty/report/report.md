# ALomancy report: al_loop_2

Workflow `novelty_selection` · trainer `mace` · generator `md` · evaluator `qe` · generated 2026-12-03T11:09:25

**Status:** ✖ 1 error · 💡 2 infos · 5 warning(s) logged

## Headline

| | loop 1 | loop 2 | change |
|---|---:|---:|---:|
| Best model test force MAE (eV/Å) | 0.111 | 0.092 | -17% |
| Best model test energy MAE (meV/atom) | 31.7 | 27.6 | -13% |
| Training structures | 529 | 611 | +16% |
| Test structures | 38 | 47 | +24% |
| New structures this loop | 19 | 12 | -37% |
| Warnings / errors logged | 4 | 5 | +25% |

Best model: fit_0 of 1 (chosen on the `valid` split).

## Issues & suggestions

- ✖ **dft_partial_failure**: 4/50 structures sent to DFT (8%) came back without a result. Check the DFT output in results/<loop>/high_accuracy_evaluation; raise high_accuracy_evaluation.max_time / max_go_time if jobs timed out.
- 💡 **queue_dominated**: high_accuracy_evaluation spent 99% of its time (197.6 h) queued. Raise max_num_of_concurrent_jobs in the HPC profile or use a less busy partition.
- 💡 **overfitting**: The best model's test force MAE (0.092 eV/Å) is 2.3x its training MAE (0.0392 eV/Å). The test set covers configurations training doesn't: keep adding data, or raise general.dataset_kwargs.valid_fraction to select models on held-out data.

## Trends

| loop | test F-MAE (eV/Å) | train | new | DFT returned | GO converged | new redundant | warnings |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 0 | 0.0724 | 443 | 48 | 48/50 | 98% | 0 | 7 |
| 1 | 0.111 | 529 | 19 | 48/50 | 100% | 0 | 4 |
| 2 | 0.092 | 611 | 12 | 46/50 | 100% | 0 | 5 |

![Best-model MAE per loop](plots/training_al_loop_mae_plot.png)

![Time per phase and loop](plots/timing_combined.png)

## Best model

![Best model parity](plots/best_model_parity.png)

Median relative error: train energy 0.3%, force 3.3%; test energy 0.1%, force 3.8%.
Energies with |formation energy| < 0.05 eV/atom and atoms with |F| < 0.1 eV/Å are left out; force error is |ΔF|/|F| per atom.

![Best model percentage error](plots/best_model_percent_error.png)

## Training set

| config_type | Train | Test | Excluded: quality filter | total |
|---|---:|---:|---:|---:|
| IsolatedAtom | 1 | 0 | 0 | 1 |
| init_MP | 7 | 1 | 0 | 8 |
| init_amorphous | 26 | 3 | 0 | 29 |
| init_dimer | 79 | 0 | 0 | 79 |
| init_rattle | 41 | 1 | 232 | 274 |
| init_stretch_compress | 126 | 13 | 129 | 268 |
| init_trimer | 79 | 0 | 0 | 79 |
| novelty_selection | 252 | 29 | 3 | 284 |
| **all** | **611** | **47** | **364** | **1022** |

- Redundancy removal: 0 structure(s) flagged in total, 0 of this loop's 12 new.
- DFT geometry-optimisation starting frames: 80 stored this loop, 79 used (the rest excluded by the train/test filters or redundancy removal).
- Quality filters: high_force: 364, formation_energy: 17.

![Training set composition](plots/training_set_composition.png)

### Redundancy removal

Redundancy removal flags near-duplicate training structures, so the model isn't trained on many copies of the same geometry. Each structure is described by `char_vec_128`: all of its interatomic distances, sorted and resampled to 128 values (`global_descriptor/atomic_distance_descriptor.make_char_vec`). Two structures count as duplicates when the Euclidean distance between their descriptors is below a tolerance: in database order, each structure still in the training set is kept unless it is within the tolerance of one already kept. The plot sweeps that tolerance and counts how many structures are kept at each value. **We are looking for plateaus** (shaded): ranges where the count doesn't change, so the result doesn't depend on the exact tolerance. The orange line (right axis) is the number of structures removed between consecutive tolerance steps, the gradient of the count: zero on a plateau. The start of the lowest plateau at least `general.redundancy_kwargs.min_plateau_width` of the swept range wide is used (dashed line). Nothing is flagged when no plateau qualifies, or when it would flag more than `max_flagged_fraction` of the structures; `general.redundancy_kwargs.tolerance` sets the tolerance directly.

- This loop: 326 structures probed; the lowest plateau would flag more than 50% of them, so nothing was flagged.

![Redundancy tolerance probe](plots/redundancy_tolerance_probe.png)

## DFT

- Structures: 46 returned of 50 submitted (46 relaxed, 0 single point).
- Geometry optimisation: 46/46 reached the force ceiling (0.05 eV/Å); steps mean 23.0, median 20, max 38 of 200 allowed.
- Average DFT time per relaxation: 17.6 min (median 16.2, max 33.8; 46 structures).
- Largest per-atom force after DFT: median 0.04, max 0.05 eV/Å.
- DFT phase wall-clock: 198.7 h (mean queue time 11856 min).

**Structures evaluated with DFT this loop (final geometries)**

![Structures evaluated with DFT this loop (final geometries)](plots/added_structures.gif)

## MLIP training: mace

- Best fit (fit_0) trained for 299 epochs, stage two from epoch 240; weights kept from epoch 254.

![Best model training curve](plots/best_model_training_curve.png)

## Structure generation: MD

- Runs: 50 (50 completed, 0 seed(s) replaced)
- Frames: 5000 recorded, 4950 physical (no bond < 0.5 Å, volume ≤ 3 x the seed's, seed frames left out), 500 picked as candidates, spread over each run
- Ensemble npt, T = 500 K, timestep 0.2 fs

![MD frames per run](plots/md_frames_per_run.png)

![MD temperature](plots/md_temperature.png)

## High-accuracy evaluation: QE

![DFT geometry steps](plots/dft_geometry_steps.png)

![DFT wall time](plots/dft_wall_time.png)

## Selection: novelty

- 50 of 500 candidates selected against 930 reference structure(s), tolerance 0.63 (descriptor distance).

## Warnings and events

| event | meaning | count |
|---|---|---:|
| `dft_summary` | DFT batch summary | 1 |
| `job_failed` | remote job failed | 4 |
| `job_still_queued` | jobs still queued after their time limit (waiting on) | 346 |
| `jobs_started` | remote jobs started | 3 |
| `md_summary` | MD summary | 1 |
| `novelty_selected` | novelty selection | 1 |
| `quality_filtered` | train/test quality filter passes | 2 |
| `redundancy_cap_hit` | redundancy removal skipped (would flag too many) | 1 |
