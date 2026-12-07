# ALomancy report: al_loop_5

Workflow `novelty_selection` · trainer `mace` · generator `ezga` · evaluator `qe` · generated 2026-12-07T06:17:22

**Status:** 💡 2 infos · 0 warning(s) logged

## Headline

| | loop 4 | loop 5 | change |
|---|---:|---:|---:|
| Best model test force MAE (eV/Å) | 0.167 | 0.18 | +7% |
| Best model test energy MAE (meV/atom) | 38.9 | 32.4 | -17% |
| Training structures | 800 | 800 | +0% |
| Test structures | 68 | 68 | +0% |
| New structures this loop | 50 | 0 | -100% |
| Warnings / errors logged | 2 | 0 | -100% |

Best model: fit_0 of 1 (chosen on the `valid` split).

## Issues & suggestions

- 💡 **queue_dominated**: training_plots spent 98% of its time (16.1 h) queued. Raise max_num_of_concurrent_jobs in the HPC profile or use a less busy partition.
- 💡 **overfitting**: The best model's test force MAE (0.18 eV/Å) is 4.4x its training MAE (0.0409 eV/Å). The test set covers configurations training doesn't: keep adding data, or raise general.dataset_kwargs.valid_fraction to select models on held-out data.

## Trends

| loop | test F-MAE (eV/Å) | train | new | DFT returned | GO converged | new redundant | warnings |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 0 | 0.0724 | 447 | 49 | 49/50 | 100% | 0 | 4 |
| 1 | 0.125 | 532 | 48 | 48/50 | 98% | 0 | 5 |
| 2 | 0.172 | 620 | 49 | 49/50 | 98% | 0 | 4 |
| 3 | 0.178 | 710 | 50 | 50/50 | 100% | 0 | 2 |
| 4 | 0.167 | 800 | 50 | 50/50 | 100% | 0 | 2 |
| 5 | 0.18 | 800 | 0 | 0 | n/a | 0 | 0 |

![Best-model MAE per loop](plots/training_al_loop_mae_plot.png)

![Time per phase and loop](plots/timing_combined.png)

## Best model

![Best model parity](plots/best_model_parity.png)

Median relative error: train energy 0.3%, force 12.7%; test energy 0.3%, force 67.3%.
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

- Redundancy removal: 0 structure(s) flagged in total, 0 of this loop's 0 new.
- Quality filters: high_force: 361, formation_energy: 17.

![Training set composition](plots/training_set_composition.png)

## DFT

No DFT this loop.

## MLIP training: mace

- Best fit (fit_0) trained for 299 epochs, stage two from epoch 240; weights kept from epoch 242.

![Best model training curve](plots/best_model_training_curve.png)

## Warnings and events

| event | meaning | count |
|---|---|---:|
| `jobs_started` | remote jobs started | 1 |
