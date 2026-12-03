# Shift Pay Ledger

Phase 1 of [the program](https://github.com/jortega0033/shift-pay-ledger/issues/8). The engine is planned. The runnable scaffold is available now.

## Product requirements

| User need | First-release behavior | Evidence |
| --- | --- | --- |
| Write an agreement that can be run | Parse a versioned agreement with exact rates and premium rules and compile a stable plan | Invalid declarations show a source line and column. The same source compiles to the same plan. |
| Tell why two similar shifts pay differently | Split intervals at change points and trace what each premium contributed | The demo totals 4,950 cents and names the agreement version, rule and source interval for each line. |
| Trust the amount before posting | Compare compiled results with a separate minute-by-minute calculation | All 40 worked cases and 10,000 seeded shifts agree. Seeded rule faults fail the comparison. |

## Technical design

### Runtime and boundaries

Use Python 3.12 and the standard library. The local browser scaffold runs on 127.0.0.1. Phase 1 reads agreement and shift files and emits deterministic results. SQLite storage for posted runs starts in phase 2.

Phase 1 uses one fictional agreement family, a fixed UTC offset per agreement, one currency and minute-aligned clocks. The engine is exercised through Python tests and a local CLI. The existing Chrome page is the scaffold. Saving posted runs and Chrome pay review belong to phase 2.

### Core method

1. Use a line-based agreement language. One file declares an agreement key, one version key, an effective date range, a fixed UTC offset, a week anchor and a base rate in cents per hour. Rule declarations specify an ID, a group, an exact multiplier, a priority, and a condition using local time windows, weekdays or a cumulative weekly worked-minute threshold. Group declarations say whether to add all eligible rules or keep one. An additive group may declare a rational cap. A rule can explicitly exclude another rule. Reject overlapping versions, duplicate IDs, references to unknown rules, rank ties within a conflicting group or pair, and invalid ranges with line and column.
2. Compile validated declarations into a stable intermediate form. Store version cuts, sorted calendar cut types, a table of weekly cutoffs, and a priority-ordered list of rule operations. Convert shift bounds to fixed-offset civil minutes. Generate half-open paid segments at midnight, the week start, agreement changes, unpaid break edges, premium windows and the minute a weekly threshold is reached. Carry worked minutes across shifts in chronological order and skip unpaid minutes. Version lookup selects one effective version for each paid segment.
3. Evaluate eligible premiums in declared priority order. An exclusive group keeps the first eligible active rule. Explicit exclusion between two eligible rules keeps the higher-priority one. In an additive group allocate any remaining cap in that same order, recording partial amounts and suppression. Keep rational cents as fractions of the base rate divided by 60, times the segment minutes and rule factor. Group by worker, week, version and rule. Round half away from zero once per line, then sum the rounded lines. Output each contribution with its source interval, rule, version and reason.
4. Build a test-only minute-by-minute oracle from reference declarations. Each paid minute independently selects the active version, checks the rules and updates the week count. Its data and implementation bypass the compiler, splitter and evaluator. Compare canonical line keys, exact amounts before rounding, rounded cents and version and rule attribution. Seed and log generated inputs. Run test-only variants for a threshold off by one, ignored breaks, skipped caps or exclusions, and rounding each minute too early. The test corpus must expose each variant.

### Data contracts

- AgreementSource is UTF-8 text with versioned declarations. A compile error names a stable error code and a source line and column.
- CompiledAgreement has a schema version, agreement and revision keys, effective range, sorted cut tables and ordered rule operations. Rate and multiplier values use canonical rational pairs.
- ShiftInput holds a short worker key, UTC minute bounds and unpaid intervals contained in the shift. PayLine holds exact cents, rounded cents, rule and agreement version, and ordered contributions. The CLI writes the same ordered result the tests check.

### Agreement example

The first grammar ticket works from these declarations. An agreement file represents one version. A compiled program may combine several adjacent versions.

    agreement demo version R1 effective 2026-01-05 until 2026-02-02
    offset +00:00
    week monday 00:00
    base 1800
    group overtime add
    group night add
    premium overtime group overtime factor 1/2 priority 10 if weekly >= 60
    premium night group night factor 1/4 priority 20 if time [22:00, 24:00)

Lower priority numbers are handled first. Optional cap and exclusion declarations name their group or rules explicitly. Check lines and columns at the source token, and keep source spans through validation. The fixture numbers below use the same rule values.

### Local workflow and failure boundaries

The planned CLI compiles fixture agreement files and evaluates shift input as ordered JSON. Test the compiler and evaluator on the same fixtures through both modules and CLI. Phase 2 stores exact posted results, shows their explanations in Chrome, and adds replay, restart checks and corrections. Tickets #6 and #7 are tracked under phase 2.

## Verification fixtures

These are expected results for the future engine. Keep the fixture expectations independent of production code.

1. At zero offset, W-A works Monday 21:00 to 23:00 at 1,800 cents per hour. Overtime adds one half after 60 paid minutes. Night adds one quarter starting at 22:00. Base is 3,600 cents, overtime is 900, night is 450, and the total is 4,950 cents.
2. At 1,000 cents per hour, three one-minute contributions in one base line sum to 50 cents. The exact half-cent case rounds to one cent. Rounding each minute in the three-minute example would give 51 cents.
3. Sunday 23:50 to Monday 00:10 with an unpaid break from 23:55 to 00:05 contributes five minutes to each week. The second week's worked-minute count restarts at zero.
4. For one paid hour at 1,800 cents, premium factors of one half and one quarter ordered in that order under a cap of five eighths produce 900 and 225 cents. Under exclusion the higher-priority rule alone contributes 900 cents.

## Phase 1 epic

[Issue #1](https://github.com/jortega0033/shift-pay-ledger/issues/1) lists the finish line. Estimated effort is 88 engineer hours.

1. Match all expected pay lines and totals on 40 hand-worked cases, including 4,950 cents for the main case and 50 cents for grouped rounding.
2. On 10,000 seeded random shifts, match the independent minute-by-minute oracle on line keys, exact amounts, rounded cents and rule and version attribution. Catch each seeded agreement bug.
3. Run the local compiler and evaluator on the worked case and emit a deterministic result that traces each amount to its source interval, rule and version.
4. Run the Python suite on Linux and Windows and record the 40 hand cases, 10,000 oracle comparisons and seeded fault checks.

| Ticket | Work | Prerequisites | Estimated hours |
| --- | --- | --- | ---: |
| #2 PL-01 | Define the agreement grammar and compiler | Current scaffold | 22 |
| #3 PL-02 | Split shifts and track weekly minutes | #2 | 20 |
| #4 PL-03 | Evaluate premiums and exact pay lines | #3 | 23 |
| #5 PL-04 | Write an independent oracle and seeded checks | #2, #4 | 23 |

PL-01 freezes the language and intermediate form before PL-02 and PL-03. The independent reference in PL-04 can start from the frozen source contract while the production engine is built. PL-04 joins the engine and reference for the 10,000-shift comparison.
