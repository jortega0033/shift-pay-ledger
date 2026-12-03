# Architecture

Chrome calls the local HTTP adapter. The adapter serves a fixed set of browser files and translates requests into typed engine calls. The engine accepts plain values. Database transactions belong to the persistence layer. Tests and the future CLI call the same engine directly.

| Path | Ticket | Responsibility |
| --- | --- | --- |
| `shift_pay_ledger/server.py` | PL-01 | Loopback entry point and static resource allowlist. |
| `shift_pay_ledger/contracts.py` | PL-01 | Pin agreements and record shapes. |
| `shift_pay_ledger/segments.py` | PL-02 | Split shifts into exact work segments. |
| `shift_pay_ledger/rules.py` | PL-03 | Compute and explain exact pay lines. |
| `shift_pay_ledger/ledger.py` | PL-04 | Post and reopen versioned runs. |
| `shift_pay_ledger/browser.py` | PL-05 | Build time entry and pay review. |
| `shift_pay_ledger/verification.py` | PL-06 | Connect the runtime and release checks. |

contracts defines the agreement revision and time entry shapes. segments uses only those contracts. rules consumes the ordered segments and returns exact contribution lines. ledger stores those values and their source revisions. The browser asks the server for a preview or a post. The server pins the same run inputs for both and rejects a stale revision.

The current entry point starts the server and serves the scaffold page. Each planned module names its implementation ticket. See the [phase 1 plan](PROJECT-PLAN.md) for payload fields and hand-worked cases.
