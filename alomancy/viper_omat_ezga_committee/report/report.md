# ALomancy report: al_loop_5

Workflow `committee_uncertainty` · trainer `mace` · generator `ezga` · evaluator `qe` · generated 2026-12-10T20:39:51

**Status:** 💡 1 info · 3 warning(s) logged

## Headline

| | loop 4 | loop 5 | change |
|---|---:|---:|---:|
| Best model test force MAE (eV/Å) | 0.124 | 0.136 | +9% |
| Best model test energy MAE (meV/atom) | 25.4 | 32.4 | +28% |
| Training structures | 788 | 788 | +0% |
| Test structures | 67 | 67 | +0% |
| New structures this loop | 48 | 0 | -100% |
| Warnings / errors logged | 81 | 3 | -96% |

Best model: fit_2 of 3 (chosen on the `valid` split).

## Issues & suggestions

- 💡 **overfitting**: The best model's test force MAE (0.136 eV/Å) is 3.1x its training MAE (0.0433 eV/Å). The test set covers configurations training doesn't: keep adding data, or raise general.dataset_kwargs.valid_fraction to select models on held-out data.

## Trends

| loop | test F-MAE (eV/Å) | train | new | DFT returned | GO converged | new redundant | warnings |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 0 | 0.0683 | 436 | 47 | 47/50 | 100% | 0 | 5 |
| 1 | 0.0685 | 524 | 49 | 49/50 | 100% | 0 | 3 |
| 2 | 0.0793 | 614 | 50 | 50/50 | 100% | 0 | 2 |
| 3 | 0.0781 | 702 | 49 | 49/50 | 100% | 0 | 3 |
| 4 | 0.124 | 788 | 48 | 48/50 | 100% | 0 | 81 |
| 5 | 0.136 | 788 | 0 | 0 | n/a | 0 | 3 |

![Best-model MAE per loop](plots/training_al_loop_mae_plot.png)

![Time per phase and loop](plots/timing_combined.png)

## Best model

![Best model parity](plots/best_model_parity.png)

Median relative error: train energy 0.3%, force 10.1%; test energy 0.3%, force 30.5%.
Energies with |formation energy| < 0.05 eV/atom and atoms with |F| < 0.1 eV/Å are left out; force error is |ΔF|/|F| per atom.

![Best model percentage error](plots/best_model_percent_error.png)

## Training set

| config_type | Train | Test | Excluded: quality filter | total |
|---|---:|---:|---:|---:|
| IsolatedAtom | 1 | 0 | 0 | 1 |
| high_sd | 429 | 49 | 8 | 486 |
| init_MP | 7 | 1 | 0 | 8 |
| init_amorphous | 26 | 3 | 0 | 29 |
| init_dimer | 79 | 0 | 0 | 79 |
| init_rattle | 41 | 1 | 232 | 274 |
| init_stretch_compress | 126 | 13 | 129 | 268 |
| init_trimer | 79 | 0 | 0 | 79 |
| **all** | **788** | **67** | **369** | **1224** |

- Redundancy removal: 0 structure(s) flagged in total, 0 of this loop's 0 new.
- Quality filters: high_force: 369, formation_energy: 17.

![Training set composition](plots/training_set_composition.png)

## DFT

No DFT this loop.

## MLIP training: mace

- Best fit (fit_2) trained for 299 epochs, stage two from epoch 240; weights kept from epoch 241.

![Best model training curve](plots/best_model_training_curve.png)

## Warnings and events

| event | meaning | count |
|---|---|---:|
| `job_still_queued` | jobs still queued after their time limit (waiting on) | 3 |
| `jobs_started` | remote jobs started | 2 |
| `ssh_auth_lost` | ssh login lost (waited for a new login) | 3 |
