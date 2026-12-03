# Shift Pay Ledger

Hospitality shift pay reconciliation. This repository contains a runnable scaffold, plans and tickets. The app still needs to be built.

## Run locally

Use Python 3.12. Start the server from the repository root and open http://127.0.0.1:8821/ in Chrome.

    python -m shift_pay_ledger serve

In a second terminal run the smoke test.

    python -m unittest discover -s tests

The home page shows the current scaffold status and /health reports that the local server is up. Setup uses the Python standard library. The local browser page works offline.

## Program goal

Build an offline pay calculation lab from original rule parsing and exact time slicing up through corrections, explanation and period export. Build the rule evaluator and arithmetic with the standard library.

**Score.** Count mismatched expected pay lines across the hand-worked release fixtures. The target is zero.

| Phase | Content and finish line | Hours (rough) | Issue |
| --- | --- | ---: | --- |
| 1 | Reconcile one hospitality pay period. The engine matches 40 independently hand-calculated cases, cent for cent and line for line. | 79 | [#1](https://github.com/jortega0033/shift-pay-ledger/issues/1) |
| 2 | Corrections and replacement runs. Fifty signed adjustments reconcile exactly with their linked source runs. | 82 | [#9](https://github.com/jortega0033/shift-pay-ledger/issues/9) |
| 3 | Agreement rule families. Sixty added cases cover caps and premium exclusions with zero line differences. | 88 | [#10](https://github.com/jortega0033/shift-pay-ledger/issues/10) |
| 4 | Time-zone transitions. Twenty fold and gap fixtures resolve to the documented UTC minutes. | 88 | [#11](https://github.com/jortega0033/shift-pay-ledger/issues/11) |
| 5 | Period imports and reconciliation. Three large import files produce the same totals twice and retain row provenance. | 90 | [#12](https://github.com/jortega0033/shift-pay-ledger/issues/12) |
| 6 | Annual audit and migration. Three prior schema revisions reopen and export identical signed ledgers. | 90 | [#13](https://github.com/jortega0033/shift-pay-ledger/issues/13) |

Phase 1 is estimated at 79 engineer hours. The full program is estimated at 517 hours.

Read the [phase 1 plan](docs/PROJECT-PLAN.md), [architecture](docs/architecture.md) and [program issue](https://github.com/jortega0033/shift-pay-ledger/issues/8). In an offline copy, use tickets/README.md to find the exported issues.

## Licence

MIT. See [LICENSE](LICENSE).
