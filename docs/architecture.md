# Architecture

The compiler produces immutable cut tables and rule operations. The splitter consumes their interval boundaries, and the evaluator consumes the ordered segments and rules. The minute reference lives in test code and uses independent declarations. The local CLI invokes production compilation and evaluation. Chrome and SQLite connect after the engine is verified.

| Path | Ticket | Phase | Responsibility |
| --- | --- | ---: | --- |
| `shift_pay_ledger/contracts.py` | #2 PL-01 | 1 | Define the agreement grammar and compiler. |
| `shift_pay_ledger/compiler.py` | #2 PL-01 | 1 | Define the agreement grammar and compiler. |
| `shift_pay_ledger/segments.py` | #3 PL-02 | 1 | Split shifts and track weekly minutes. |
| `shift_pay_ledger/rules.py` | #4 PL-03 | 1 | Evaluate premiums and exact pay lines. |
| `shift_pay_ledger/oracle.py` | #5 PL-04 | 1 | Write an independent oracle and seeded checks. |
| `shift_pay_ledger/ledger.py` | #6 PL-05 | 2 | Post and reopen versioned runs. |
| `shift_pay_ledger/browser.py` | #7 PL-06 | 2 | Build Chrome review, replay and restart. |
| `shift_pay_ledger/verification.py` | #7 PL-06 | 2 | Build Chrome review, replay and restart. |

The scaffold entry point starts a loopback server and serves its static page. The planned modules name their implementation tickets. See the [phase 1 plan](PROJECT-PLAN.md) for the engine contracts and fixture values.
