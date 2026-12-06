# ALomancy report: al_loop_4

Workflow `novelty_selection` · trainer `mace` · generator `ezga` · evaluator `qe` · generated 2026-12-06T13:49:15

**Status:** 💡 2 infos · 2 warning(s) logged

## Headline

| | loop 3 | loop 4 | change |
|---|---:|---:|---:|
| Best model test force MAE (eV/Å) | 0.178 | 0.167 | -6% |
| Best model test energy MAE (meV/atom) | 38.8 | 38.9 | +0% |
| Training structures | 710 | 800 | +13% |
| Test structures | 58 | 68 | +17% |
| New structures this loop | 50 | 50 | +0% |
| Warnings / errors logged | 2 | 2 | +0% |

Best model: fit_0 of 1 (chosen on the `valid` split).

## Issues & suggestions

- 💡 **queue_dominated**: training_plots spent 99% of its time (33.3 h) queued. Raise max_num_of_concurrent_jobs in the HPC profile or use a less busy partition.
- 💡 **overfitting**: The best model's test force MAE (0.167 eV/Å) is 2.3x its training MAE (0.072 eV/Å). The test set covers configurations training doesn't: keep adding data, or raise general.dataset_kwargs.valid_fraction to select models on held-out data.

## Trends

| loop | test F-MAE (eV/Å) | train | new | DFT returned | GO converged | new redundant | warnings |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 0 | 0.0724 | 447 | 49 | 49/50 | 100% | 0 | 4 |
| 1 | 0.125 | 532 | 48 | 48/50 | 98% | 0 | 5 |
| 2 | 0.172 | 620 | 49 | 49/50 | 98% | 0 | 4 |
| 3 | 0.178 | 710 | 50 | 50/50 | 100% | 0 | 2 |
| 4 | 0.167 | 800 | 50 | 50/50 | 100% | 0 | 2 |

![Best-model MAE per loop](plots/training_al_loop_mae_plot.png)

![Time per phase and loop](plots/timing_combined.png)

## Best model

![Best model parity](plots/best_model_parity.png)

Median relative error: train energy 0.5%, force 21.1%; test energy 0.4%, force 56.3%.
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
| novelty_selection | 441 | 50 | 0 | 491 |
| **all** | **800** | **68** | **361** | **1229** |

- Redundancy removal: 0 structure(s) flagged in total, 0 of this loop's 50 new.
- DFT geometry-optimisation starting frames: 50 stored this loop, 50 used (the rest excluded by the train/test filters or redundancy removal).
- Quality filters: high_force: 361, formation_energy: 17.

![Training set composition](plots/training_set_composition.png)

### Redundancy removal

Redundancy removal flags near-duplicate training structures, so the model isn't trained on many copies of the same geometry. Each structure is described by `char_vec_128`: all of its interatomic distances, sorted and resampled to 128 values (`global_descriptor/atomic_distance_descriptor.make_char_vec`). Two structures count as duplicates when the Euclidean distance between their descriptors is below a tolerance: in database order, each structure still in the training set is kept unless it is within the tolerance of one already kept. The plot sweeps that tolerance and counts how many structures are kept at each value. **We are looking for plateaus** (shaded): ranges where the count doesn't change, so the result doesn't depend on the exact tolerance. The orange line (right axis) is the number of structures removed between consecutive tolerance steps, the gradient of the count: zero on a plateau. The start of the lowest plateau at least `general.redundancy_kwargs.min_plateau_width` of the swept range wide is used (dashed line). Nothing is flagged when no plateau qualifies, or when it would flag more than `max_flagged_fraction` of the structures; `general.redundancy_kwargs.tolerance` sets the tolerance directly.

- This loop: 515 structures probed; the lowest plateau would flag more than 50% of them, so nothing was flagged.

![Redundancy tolerance probe](plots/redundancy_tolerance_probe.png)

## DFT

- Structures: 50 returned of 50 submitted (50 relaxed, 0 single point).
- Geometry optimisation: 50/50 reached the force ceiling (0.05 eV/Å); steps mean 21.2, median 17, max 94 of 200 allowed.
- Average DFT time per relaxation: 10.4 min (median 7.4, max 37.0; 50 structures).
- Largest per-atom force after DFT: median 0.04, max 0.05 eV/Å.
- DFT phase wall-clock: 10.2 h (mean queue time 413 min).

**Structures evaluated with DFT this loop (final geometries)**

![Structures evaluated with DFT this loop (final geometries)](plots/added_structures.gif)

## MLIP training: mace

- Best fit (fit_0) trained for 299 epochs, stage two from epoch 240; weights kept from epoch 246.

![Best model training curve](plots/best_model_training_curve.png)

## Structure generation: EZGA

- Seeds: 8, generations run: 11 (max_generations 10, population 100)
- Structures generated: 590, taken as candidates: 500 (newest first, back to generation 5)
- Mutations: mutation_rattle, mutation_random_strain, bounded_mutation_add, bounded_mutation_remove

## High-accuracy evaluation: QE

![DFT geometry steps](plots/dft_geometry_steps.png)

![DFT wall time](plots/dft_wall_time.png)

## Selection: novelty

- 50 of 500 candidates selected against 1129 reference structure(s), tolerance 0.692 (descriptor distance).

## Warnings and events

| event | meaning | count |
|---|---|---:|
| `dft_summary` | DFT batch summary | 1 |
| `ezga_summary` | EZGA summary | 1 |
| `job_still_queued` | jobs still queued after their time limit (waiting on) | 1 |
| `jobs_started` | remote jobs started | 3 |
| `novelty_selected` | novelty selection | 1 |
| `quality_filtered` | train/test quality filter passes | 2 |
| `redundancy_cap_hit` | redundancy removal skipped (would flag too many) | 1 |
| `stale_sqlite_sidecars_removed` |  | 1 |
