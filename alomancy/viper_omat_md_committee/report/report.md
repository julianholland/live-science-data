# ALomancy report: al_loop_5

Workflow `committee_uncertainty` · trainer `mace` · generator `md` · evaluator `qe` · generated 2026-12-11T22:01:16

**Status:** 💡 1 info · 0 warning(s) logged

## Headline

| | loop 4 | loop 5 | change |
|---|---:|---:|---:|
| Best model test force MAE (eV/Å) | 0.136 | 0.135 | -1% |
| Best model test energy MAE (meV/atom) | 23.1 | 19.5 | -15% |
| Training structures | 800 | 800 | +0% |
| Test structures | 61 | 61 | +0% |
| New structures this loop | 31 | 0 | -100% |
| Warnings / errors logged | 80 | 0 | -100% |

Best model: fit_1 of 3 (chosen on the `valid` split).

## Issues & suggestions

- 💡 **overfitting**: The best model's test force MAE (0.135 eV/Å) is 3.2x its training MAE (0.0415 eV/Å). The test set covers configurations training doesn't: keep adding data, or raise general.dataset_kwargs.valid_fraction to select models on held-out data.

## Trends

| loop | test F-MAE (eV/Å) | train | new | DFT returned | GO converged | new redundant | warnings |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 0 | 0.0683 | 442 | 49 | 49/50 | 98% | 0 | 3 |
| 1 | 0.119 | 530 | 39 | 49/50 | 100% | 0 | 2 |
| 2 | 0.142 | 620 | 31 | 50/50 | 98% | 0 | 2 |
| 3 | 0.138 | 710 | 35 | 50/50 | 100% | 0 | 1 |
| 4 | 0.136 | 800 | 31 | 50/50 | 100% | 0 | 80 |
| 5 | 0.135 | 800 | 0 | 0 | n/a | 0 | 0 |

![Best-model MAE per loop](plots/training_al_loop_mae_plot.png)

![Time per phase and loop](plots/timing_combined.png)

## Best model

![Best model parity](plots/best_model_parity.png)

Median relative error: train energy 0.2%, force 3.7%; test energy 0.2%, force 14.6%.
Energies with |formation energy| < 0.05 eV/atom and atoms with |F| < 0.1 eV/Å are left out; force error is |ΔF|/|F| per atom.

![Best model percentage error](plots/best_model_percent_error.png)

## Training set

| config_type | Train | Test | Excluded: quality filter | total |
|---|---:|---:|---:|---:|
| IsolatedAtom | 1 | 0 | 0 | 1 |
| high_sd | 441 | 43 | 12 | 496 |
| init_MP | 7 | 1 | 0 | 8 |
| init_amorphous | 26 | 3 | 0 | 29 |
| init_dimer | 79 | 0 | 0 | 79 |
| init_rattle | 41 | 1 | 232 | 274 |
| init_stretch_compress | 126 | 13 | 129 | 268 |
| init_trimer | 79 | 0 | 0 | 79 |
| **all** | **800** | **61** | **373** | **1234** |

- Redundancy removal: 0 structure(s) flagged in total, 0 of this loop's 0 new.
- Quality filters: high_force: 373, formation_energy: 17.

![Training set composition](plots/training_set_composition.png)

## DFT

No DFT this loop.

## MLIP training: mace

- Best fit (fit_1) trained for 299 epochs, stage two from epoch 240; weights kept from epoch 241.

![Best model training curve](plots/best_model_training_curve.png)

## Warnings and events

| event | meaning | count |
|---|---|---:|
| `jobs_started` | remote jobs started | 1 |
