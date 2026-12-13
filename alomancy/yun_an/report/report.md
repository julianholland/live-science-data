# ALomancy report: al_loop_5

Workflow `committee_uncertainty` · trainer `mace` · generator `md` · evaluator `qe` · generated 2026-12-13T03:10:12

**Status:** ✓ no issues · 0 warning(s) logged

## Headline

| | loop 4 | loop 5 | change |
|---|---:|---:|---:|
| Best model test force MAE (eV/Å) | 0.143 | 0.154 | +8% |
| Best model test energy MAE (meV/atom) | 59.4 | 57.1 | -4% |
| Training structures | 731 | 731 | +0% |
| Test structures | 28 | 28 | +0% |
| New structures this loop | 11 | 0 | -100% |
| Warnings / errors logged | 40 | 0 | -100% |

Best model: fit_0 of 5 (chosen on the `valid` split).

## Issues & suggestions

No issues detected.

## Trends

| loop | test F-MAE (eV/Å) | train | new | DFT returned | GO converged | new redundant | warnings |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 0 | 0.0946 | 642 | 50 | 50/50 | 98% | 0 | 1 |
| 1 | 0.113 | 678 | 22 | 22/50 | 100% | 0 | 30 |
| 2 | 0.118 | 683 | 6 | 6/50 | 100% | 0 | 45 |
| 3 | 0.119 | 717 | 21 | 21/50 | 100% | 0 | 31 |
| 4 | 0.143 | 731 | 11 | 12/50 | 100% | 0 | 40 |
| 5 | 0.154 | 731 | 0 | 0 | n/a | 0 | 0 |

![Best-model MAE per loop](plots/training_al_loop_mae_plot.png)

![Time per phase and loop](plots/timing_combined.png)

## Best model

![Best model parity](plots/best_model_parity.png)

Median relative error: train energy 2.0%, force 17.6%; test energy 1.4%, force 51.2%.
Energies with |formation energy| < 0.05 eV/atom and atoms with |F| < 0.1 eV/Å are left out; force error is |ΔF|/|F| per atom.

![Best model percentage error](plots/best_model_percent_error.png)

## Training set

| config_type | Train | Test | Excluded: quality filter | total |
|---|---:|---:|---:|---:|
| IsolatedAtom | 5 | 0 | 0 | 5 |
| high_sd | 142 | 17 | 99 | 258 |
| init_MP | 55 | 7 | 0 | 62 |
| init_amorphous | 68 | 4 | 0 | 72 |
| init_crystal | 7 | 0 | 0 | 7 |
| init_dimer | 145 | 0 | 0 | 145 |
| init_trimer | 309 | 0 | 0 | 309 |
| **all** | **731** | **28** | **99** | **858** |

- Redundancy removal: 0 structure(s) flagged in total, 0 of this loop's 0 new.
- Quality filters: high_force: 99, formation_energy: 9.

![Training set composition](plots/training_set_composition.png)

## DFT

No DFT this loop.

## MLIP training: mace

- Best fit (fit_0) trained for 299 epochs, stage two from epoch 240; weights kept from epoch 287.

![Best model training curve](plots/best_model_training_curve.png)

## Warnings and events

| event | meaning | count |
|---|---|---:|
| `jobs_started` | remote jobs started | 1 |
