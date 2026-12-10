# ALomancy report: al_loop_5

Workflow `novelty_selection` · trainer `mace` · generator `md` · evaluator `qe` · generated 2026-12-10T20:39:25

**Status:** 💡 1 info · 2 warning(s) logged

## Headline

| | loop 4 | loop 5 | change |
|---|---:|---:|---:|
| Best model test force MAE (eV/Å) | 0.0635 | 0.0528 | -17% |
| Best model test energy MAE (meV/atom) | 18.8 | 15.9 | -15% |
| Training structures | 785 | 785 | +0% |
| Test structures | 66 | 66 | +0% |
| New structures this loop | 5 | 0 | -100% |
| Warnings / errors logged | 3 | 2 | -33% |

Best model: fit_0 of 1 (chosen on the `valid` split).

## Issues & suggestions

- 💡 **overfitting**: The best model's test force MAE (0.0528 eV/Å) is 2.0x its training MAE (0.0258 eV/Å). The test set covers configurations training doesn't: keep adding data, or raise general.dataset_kwargs.valid_fraction to select models on held-out data.

## Trends

| loop | test F-MAE (eV/Å) | train | new | DFT returned | GO converged | new redundant | warnings |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 0 | 0.0724 | 443 | 48 | 48/50 | 98% | 0 | 7 |
| 1 | 0.111 | 529 | 19 | 48/50 | 100% | 0 | 4 |
| 2 | 0.092 | 611 | 12 | 46/50 | 100% | 0 | 5 |
| 3 | 0.0744 | 697 | 8 | 48/50 | 100% | 0 | 4 |
| 4 | 0.0635 | 785 | 5 | 49/50 | 100% | 0 | 3 |
| 5 | 0.0528 | 785 | 0 | 0 | n/a | 0 | 2 |

![Best-model MAE per loop](plots/training_al_loop_mae_plot.png)

![Time per phase and loop](plots/timing_combined.png)

## Best model

![Best model parity](plots/best_model_parity.png)

Median relative error: train energy 0.1%, force 2.1%; test energy 0.0%, force 2.2%.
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
| novelty_selection | 426 | 48 | 4 | 478 |
| **all** | **785** | **66** | **365** | **1216** |

- Redundancy removal: 0 structure(s) flagged in total, 0 of this loop's 0 new.
- Quality filters: high_force: 365, formation_energy: 17.

![Training set composition](plots/training_set_composition.png)

## DFT

No DFT this loop.

## MLIP training: mace

- Best fit (fit_0) trained for 299 epochs, stage two from epoch 240; weights kept from epoch 241.

![Best model training curve](plots/best_model_training_curve.png)

## Warnings and events

| event | meaning | count |
|---|---|---:|
| `jobs_started` | remote jobs started | 2 |
| `ssh_auth_lost` | ssh login lost (waited for a new login) | 2 |
