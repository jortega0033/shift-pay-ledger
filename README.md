# Shift Pay Ledger

Hospitality shift pay reconciliation. This repository contains a runnable scaffold, plans and tickets. The app still needs to be built.

## Run locally

Use Python 3.12. Start the server from the repository root and open http://127.0.0.1:8821/ in Chrome.

    python -m shift_pay_ledger serve

In a second terminal run the smoke test.

    python -m unittest discover -s tests

The home page shows the current scaffold status and /health reports that the local server is up. Setup uses the Python standard library. The local browser page works offline.

## Program goal

Build an offline pay engine from a small agreement language, a compiler and an exact evaluator through posted runs, Chrome review, corrections and period reconciliation. Write the parser, compiler, evaluator and minute-by-minute reference in Python.

**Score.** Count wrong pay lines or rule attributions against the hand-worked cases and the independent minute-by-minute reference. The target is zero.

| Phase | Content and finish line | Hours (rough) | Issue |
| --- | --- | ---: | --- |
| 1 | Compile agreements and verify shift pay. Match all expected pay lines and totals on 40 hand-worked cases, including 4,950 cents for the main case and 50 cents for grouped rounding. | 88 | [#1](https://github.com/jortega0033/shift-pay-ledger/issues/1) |
| 2 | Safe posting, review and corrections. Post, review, restart and export the same run. Fifty signed adjustments reconcile exactly with their linked source runs. | 82 | [#9](https://github.com/jortega0033/shift-pay-ledger/issues/9) |
| 3 | Additional agreement families. Sixty added cases cover new combinations of caps and exclusions with zero line differences. | 88 | [#10](https://github.com/jortega0033/shift-pay-ledger/issues/10) |
| 4 | Time-zone transitions. Twenty fold and gap fixtures resolve to the documented UTC minutes. | 88 | [#11](https://github.com/jortega0033/shift-pay-ledger/issues/11) |
| 5 | Period imports and reconciliation. Three large import files produce the same totals twice and retain row provenance. | 90 | [#12](https://github.com/jortega0033/shift-pay-ledger/issues/12) |
| 6 | Annual audit and migration. Three prior schema revisions reopen and export identical signed ledgers. | 90 | [#13](https://github.com/jortega0033/shift-pay-ledger/issues/13) |

Phase 1 is estimated at 88 engineer hours. The full program is estimated at 526 hours.

Read the [phase 1 plan](docs/PROJECT-PLAN.md), [architecture](docs/architecture.md) and [program issue](https://github.com/jortega0033/shift-pay-ledger/issues/8). In an offline copy, use tickets/README.md to find the exported issues.

## Licence

MIT. See [LICENSE](LICENSE).
