# ALomancy report: al_loop_5

Workflow `random_selection` · trainer `mace` · generator `md` · evaluator `qe` · generated 2026-12-10T20:39:12

**Status:** 💡 1 info · 2 warning(s) logged

## Headline

| | loop 4 | loop 5 | change |
|---|---:|---:|---:|
| Best model test force MAE (eV/Å) | 0.0875 | 0.0823 | -6% |
| Best model test energy MAE (meV/atom) | 39 | 40.8 | +5% |
| Training structures | 809 | 809 | +0% |
| Test structures | 67 | 67 | +0% |
| New structures this loop | 22 | 0 | -100% |
| Warnings / errors logged | 2 | 2 | +0% |

Best model: fit_0 of 1 (chosen on the `valid` split).

## Issues & suggestions

- 💡 **overfitting**: The best model's test force MAE (0.0823 eV/Å) is 3.0x its training MAE (0.0274 eV/Å). The test set covers configurations training doesn't: keep adding data, or raise general.dataset_kwargs.valid_fraction to select models on held-out data.

## Trends

| loop | test F-MAE (eV/Å) | train | new | DFT returned | GO converged | new redundant | warnings |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 0 | 0.0724 | 449 | 50 | 50/50 | 100% | 0 | 2 |
| 1 | 0.125 | 539 | 35 | 50/50 | 100% | 0 | 2 |
| 2 | 0.104 | 629 | 23 | 50/50 | 100% | 0 | 1 |
| 3 | 0.094 | 719 | 17 | 50/50 | 100% | 0 | 2 |
| 4 | 0.0875 | 809 | 22 | 50/50 | 100% | 0 | 2 |
| 5 | 0.0823 | 809 | 0 | 0 | n/a | 0 | 2 |

![Best-model MAE per loop](plots/training_al_loop_mae_plot.png)

![Time per phase and loop](plots/timing_combined.png)

## Best model

![Best model parity](plots/best_model_parity.png)

Median relative error: train energy 0.5%, force 2.7%; test energy 0.6%, force 4.0%.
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
| random_selection | 450 | 49 | 1 | 500 |
| **all** | **809** | **67** | **362** | **1238** |

- Redundancy removal: 0 structure(s) flagged in total, 0 of this loop's 0 new.
- Quality filters: high_force: 362, formation_energy: 17.

![Training set composition](plots/training_set_composition.png)

## DFT

No DFT this loop.

## MLIP training: mace

- Best fit (fit_0) trained for 299 epochs, stage two from epoch 240; weights kept from epoch 272.

![Best model training curve](plots/best_model_training_curve.png)

## Warnings and events

| event | meaning | count |
|---|---|---:|
| `jobs_started` | remote jobs started | 2 |
| `ssh_auth_lost` | ssh login lost (waited for a new login) | 2 |
