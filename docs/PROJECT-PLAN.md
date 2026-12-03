# Shift Pay Ledger

Phase 1 of [the program](https://github.com/jortega0033/shift-pay-ledger/issues/8). This is a specification for the implementation tickets. The local scaffold is available now.

## Product requirements

| User need | First-release behavior | Evidence |
| --- | --- | --- |
| Check a shift that crosses a rule boundary | Preview the split segments and name the rule behind each extra amount | The Monday example shows separate base, overtime and night amounts |
| Keep approved figures stable | Post a run against pinned source revisions | Reopen and reproduce the same ordered pay lines after a time entry edit |
| Hand over an auditable summary | Export the totals with the run and rule IDs | CSV amounts match the posted browser view |

## Technical design

### Runtime and boundaries

Python 3.12 standard library serves local HTML and JavaScript to Chrome on 127.0.0.1. The engine is a pure Python library used by the local HTTP adapter and the verification entry point. SQLite stores versions of agreements, time records and posted runs. Reports reference the exact input versions.

Phase 1 uses one fictional agreement family, fixed UTC offsets, one currency, up to 100 workers and 5,000 clock intervals per pay period. It covers gross time-based pay. Taxes, local law and automatic payroll filing are outside the plan.

### Core method

1. Convert integer-minute stamps to a fixed local offset for the pinned agreement. Validate disjoint shift and break intervals per worker. Split half-open worked intervals at civil midnight, week start, effective-version boundaries, premium window edges and the minute a cumulative weekly threshold is crossed. Carry the worked-minute counter across shifts in chronological order. Breaks consume zero worked minutes.
2. At each segment emit base minutes and separate additive overtime and premium contributions. The fictional agreement gives each premium a stable ID and an explicit priority group. One rule can win per exclusive group, and distinct groups add. Resolve priority ties as validation errors. The weekly threshold selects the overtime tier for the segment's first minute.
3. Calculate rational cents using integer rates and fractions. Group by worker, week, agreement version and rule ID. Round each grouped line half away from zero exactly once and then sum rounded lines. Retain the source interval, rule version, minutes and rational value for each contribution. Freeze a posted run in one transaction so reopening and exporting keep those values.

### Data contracts

- AgreementRevision has id, immutable revision, effective local minute, base cents per hour, week start, offset minutes, ordered overtime cutoffs and named premium windows.
- TimeRecord has worker key, record revision, start and end UTC minutes and a list of unpaid breaks inside the interval. Use short fictional worker keys such as W-A.
- PayRun holds the ordered source revisions, digest and status. PayLine holds an ordered contribution list, a rational cents pair and signed rounded cents. CSV exports use stable worker, week and rule order.

### Local workflow and failure boundaries

Load the example for W-A, confirm the 4,950 cent total, open the night line, post the run, restart the server and export the posted lines. Report validation as a field or operation error with a stable code. Validate an entire proposed write before publishing it. Use one transaction for related rows. Check a revision identifier on edits that replace a saved plan, configuration or run. Bound request size and require same-origin writes. Serve static assets from a fixed list. Export a reproduction input and the result using stable ordering.

## Verification fixtures

These are expected results for the future engine. The tests will keep the expected outputs independent of its implementation.

1. Fixed offset zero. W-A works Monday 21:00 to 23:00 at 1,800 cents per hour. A weekly tier adds half the base after 60 worked minutes. A night rule adds one quarter from 22:00. Base is 3,600 cents, overtime is 900, night is 450, and the total is 4,950.
2. At 1,000 cents per hour, three one-minute contributions in one base line sum to 50 cents. Rounding each minute first would yield 51. A grouped exact half-cent rounds to one cent.
3. A Sunday shift from 23:50 to Monday 00:10 with a break from 23:55 to 00:05 contributes five minutes to each week. The second week's overtime counter starts at zero.

The engine matches 40 independently hand-calculated cases, cent for cent and line for line.

## Phase 1 epic

[Issue #1](https://github.com/jortega0033/shift-pay-ledger/issues/1) lists the finish line. Estimated effort is 79 engineer hours.

1. Match all expected lines and totals in 40 independently hand-calculated cases, including 4,950 cents in the worked example and 50 cents in the grouped rounding case.
2. Reject ambiguous premium priority, overlapping input and broken effective ranges before writes. An interrupted post leaves the previous run and revision history intact.
3. With Chrome offline, load the demo time entries, inspect the contribution behind each line, post, restart and export the same result. The CSV and the stored report agree on every line.
4. Run `python -m unittest discover -s tests` successfully on Linux and Windows with Python 3.12. Record the fixture totals and offline Chrome observations for the same revision.

| Order | Ticket | Depends on | Estimated hours |
| ---: | --- | --- | ---: |
| 1 | #2 PL-01 Pin agreements and record shapes | The current scaffold | 12 |
| 2 | #3 PL-02 Split shifts into exact work segments | #2 PL-01 | 14 |
| 3 | #4 PL-03 Compute and explain exact pay lines | #3 PL-02 | 15 |
| 4 | #5 PL-04 Post and reopen versioned runs | #2 PL-01 | 13 |
| 5 | #6 PL-05 Build time entry and pay review | #4 PL-03, #5 PL-04 | 13 |
| 6 | #7 PL-06 Connect the runtime and release checks | #6 PL-05 | 12 |

PL-01 freezes the agreement and time contracts. PL-02 then runs beside PL-04 on separate modules. PL-03 follows PL-02. PL-05 joins PL-03 and PL-04, and PL-06 checks the assembled workflow.
