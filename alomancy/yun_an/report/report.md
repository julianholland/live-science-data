# ALomancy report: al_loop_1

Workflow `committee_uncertainty` · trainer `mace` · generator `md` · evaluator `qe` · generated 2026-12-01T05:47:25

**Status:** ✖ 2 errors · 💡 1 info · 30 warning(s) logged

## Headline

| | loop 0 | loop 1 | change |
|---|---:|---:|---:|
| Best model test force MAE (eV/Å) | 0.0946 | 0.113 | +19% |
| Best model test energy MAE (meV/atom) | 95.4 | 75.1 | -21% |
| Training structures | 642 | 678 | +6% |
| Test structures | 16 | 20 | +25% |
| New structures this loop | 50 | 22 | -56% |
| Warnings / errors logged | 1 | 30 | +2900% |

Best model: fit_0 of 5 (chosen on the `valid` split).

## Issues & suggestions

- ✖ **remote_jobs_failed**: 28/91 remote jobs (31%) failed (11) or died (17). Check the job logs (results/alomancy.log has each failure's traceback); jobs killed by the scheduler usually need a longer max_time for that phase, or a partition with more memory.
- ✖ **dft_partial_failure**: 28/50 structures sent to DFT (56%) came back without a result. Check the DFT output in results/<loop>/high_accuracy_evaluation; raise high_accuracy_evaluation.max_time / max_go_time if jobs timed out.
- 💡 **queue_dominated**: training_plots spent 93% of its time (7.7 h) queued. Raise max_num_of_concurrent_jobs in the HPC profile or use a less busy partition.

## Trends

| loop | test F-MAE (eV/Å) | train | new | DFT returned | GO converged | new redundant | warnings |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 0 | 0.0946 | 642 | 50 | 50/50 | 98% | 0 | 1 |
| 1 | 0.113 | 678 | 22 | 22/50 | 100% | 0 | 30 |

![Best-model MAE per loop](plots/training_al_loop_mae_plot.png)

![Time per phase and loop](plots/timing_combined.png)

## Best model

![Best model parity](plots/best_model_parity.png)

Median relative error: train energy 4.4%, force 15.9%; test energy 1.5%, force 233.9%.
Energies with |formation energy| < 0.05 eV/atom and atoms with |F| < 0.1 eV/Å are left out; force error is |ΔF|/|F| per atom.

![Best model percentage error](plots/best_model_percent_error.png)

## Training set

| config_type | Train | Test | Excluded: quality filter | total |
|---|---:|---:|---:|---:|
| IsolatedAtom | 5 | 0 | 0 | 5 |
| high_sd | 89 | 9 | 82 | 180 |
| init_MP | 55 | 7 | 0 | 62 |
| init_amorphous | 68 | 4 | 0 | 72 |
| init_crystal | 7 | 0 | 0 | 7 |
| init_dimer | 145 | 0 | 0 | 145 |
| init_trimer | 309 | 0 | 0 | 309 |
| **all** | **678** | **20** | **82** | **780** |

- Redundancy removal: 0 structure(s) flagged in total, 0 of this loop's 22 new.
- DFT geometry-optimisation starting frames: 22 stored this loop, 18 used (the rest excluded by the train/test filters or redundancy removal).
- Quality filters: high_force: 82, formation_energy: 6.

![Training set composition](plots/training_set_composition.png)

### Redundancy removal

Redundancy removal flags near-duplicate training structures, so the model isn't trained on many copies of the same geometry. Each structure is described by `char_vec_128`: all of its interatomic distances, sorted and resampled to 128 values (`global_descriptor/atomic_distance_descriptor.make_char_vec`). Two structures count as duplicates when the Euclidean distance between their descriptors is below a tolerance: in database order, each structure still in the training set is kept unless it is within the tolerance of one already kept. The plot sweeps that tolerance and counts how many structures are kept at each value. **We are looking for plateaus** (shaded): ranges where the count doesn't change, so the result doesn't depend on the exact tolerance. The orange line (right axis) is the number of structures removed between consecutive tolerance steps, the gradient of the count: zero on a plateau. The start of the lowest plateau at least `general.redundancy_kwargs.min_plateau_width` of the swept range wide is used (dashed line). Nothing is flagged when no plateau qualifies, or when it would flag more than `max_flagged_fraction` of the structures; `general.redundancy_kwargs.tolerance` sets the tolerance directly.

- This loop: 212 structures probed; the lowest plateau would flag more than 50% of them, so nothing was flagged.

![Redundancy tolerance probe](plots/redundancy_tolerance_probe.png)

## DFT

- Structures: 22 returned of 50 submitted (22 relaxed, 0 single point).
- Geometry optimisation: 22/22 reached the force ceiling (0.05 eV/Å); steps mean 95.5, median 96, max 144 of 200 allowed.
- Average DFT time per relaxation: 423.9 min (median 429.7, max 582.4; 22 structures).
- Largest per-atom force after DFT: median 0.05, max 0.05 eV/Å.
- DFT phase wall-clock: 13.5 h (mean queue time 208 min).

**Structures evaluated with DFT this loop (final geometries)**

![Structures evaluated with DFT this loop (final geometries)](plots/added_structures.gif)

## MLIP training: mace

- Best fit (fit_0) trained for 299 epochs, stage two from epoch 240; weights kept from epoch 254.

![Best model training curve](plots/best_model_training_curve.png)

## Structure generation: MD

- Runs: 30 (30 completed, 0 seed(s) replaced)
- Frames: 9990 recorded, 8306 physical (no bond < 0.5 Å, volume ≤ 3 x the seed's; 1654 frame(s) cut after a run expanded past it, seed frames left out), 1000 picked as candidates, spread over each run
- Ensemble npt, T = 300 K, timestep 0.1 fs

![MD frames per run](plots/md_frames_per_run.png)

![MD temperature](plots/md_temperature.png)

## High-accuracy evaluation: QE

![DFT geometry steps](plots/dft_geometry_steps.png)

![DFT wall time](plots/dft_wall_time.png)

## Selection: committee uncertainty

- 1000 candidates scored; 50 selected (5 %; max force std dev ≥ 0.392 eV/Å).

![Committee force std dev](plots/committee_force_std_dev.png)

## Warnings and events

| event | meaning | count |
|---|---|---:|
| `dft_summary` | DFT batch summary | 1 |
| `job_died` | remote job died (killed / lost) | 17 |
| `job_failed` | remote job failed | 11 |
| `jobs_started` | remote jobs started | 5 |
| `md_summary` | MD summary | 1 |
| `md_volume_expanded` | MD runs cut after expanding past max_volume_ratio | 1 |
| `quality_filtered` | train/test quality filter passes | 2 |
| `redundancy_cap_hit` | redundancy removal skipped (would flag too many) | 1 |
