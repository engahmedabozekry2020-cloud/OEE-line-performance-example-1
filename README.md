# OEE Line Performance - Worked Example

**All data in this project is simulated.** It was built as a portfolio demonstration of the method. None of the
figures come from any company, and nothing here is a record of results achieved anywhere. The workbook is a small
production line model that I generated so the arithmetic could be checked end to end.

![OEE dashboard](preview.png)

A four-week OEE breakdown for one assembly line, built from two logs. It answers three questions: what did the line
lose, where did it lose it, and which loss is worth attacking first.

## The question

Over 20 working days and 40 shifts the line was planned for **17,640 minutes**. At the design rate that is
**9,800 good units**. It produced **6,611**.

Where did the other third go, and what should the production manager do about it on Monday morning?

## How the workbook works

- **One source of truth.** Downtime minutes are entered once, as 100 individual stoppages with a reason code. The
  shift log, the daily rollup and the Pareto all read from that single table.
- **Four ratios, all formula-driven.** Availability = run time / planned production time. Performance = (total count
  x ideal cycle time) / run time. Quality = good count / total count. OEE = availability x performance x quality.
- **Correct aggregation.** Every rollup is built from summed minutes and summed counts, never from an average of
  percentages. The workbook shows both side by side (Daily Summary, columns L to N): on a day where both shifts are
  the same length the two methods agree exactly, and on the three short shifts they do not. That is why the totals
  are ratios of sums.
- **A loss bridge.** The 100 points of planned time are split into availability, performance and quality loss, with a
  check row that has to total 100.0.
- **A Pareto that ends in units, not minutes.** Each reason carries its share, its cumulative share, the OEE points
  it costs and the good units it costs, estimated at the line's own performance and quality.
- **A scenario cell.** Change the changeover assumption on the Inputs sheet and the scenario block recalculates the
  availability, OEE and units that would come back.

## The result

| Metric | Value |
| --- | --- |
| OEE | 67.5% |
| Availability | 85.9% |
| Performance | 80.4% |
| Quality | 97.7% |
| Good units | 6,611 of 6,769 produced |
| Recorded downtime | 2,485 minutes over 100 stoppages |
| Good units lost against 100% OEE | 3,189 |

Against the 85% target set for this example, the line is 17.5 points short.

Loss bridge, in OEE points: availability **-14.1**, performance **-16.8**, quality **-1.6**, leaving **67.5**.

Recorded downtime by reason:

| Reason | Minutes | Share | OEE points | Good units lost |
| --- | ---: | ---: | ---: | ---: |
| Changeover / setup | 735 | 29.6% | 4.2 | 321 |
| Material shortage | 434 | 17.5% | 2.5 | 189 |
| Mechanical failure | 371 | 14.9% | 2.1 | 162 |
| Label / packaging jam | 349 | 14.0% | 2.0 | 152 |
| Operator relief | 315 | 12.7% | 1.8 | 137 |
| Air pressure drop | 150 | 6.0% | 0.9 | 65 |
| Quality hold / rework | 131 | 5.3% | 0.7 | 57 |

## What the numbers say

1. **Performance is the largest single loss, and the least measured.** It costs 16.8 points, more than availability.
   That gap is speed loss and minor stops, and a shift log does not record them one by one. So the first action is
   measurement, not a project: a stop-reason counter at the two bottleneck stations for two weeks.
2. **The downtime that is recorded is concentrated.** Changeover alone is 29.6% of it; changeover, material shortage
   and mechanical failure together are 62%. Four reasons cover 76%.
3. **Changeover is the cheapest win in this model.** Cutting it by 40% would return **+1.3 OEE points** and about
   **128 good units** over the four weeks, holding performance and quality where they are and assuming no capital
   spend. It is a modelled estimate under those fixed assumptions, not a guaranteed outcome: a real SMED project
   carries its own ramp-up, training time and risk.
4. **Quality is not the problem here.** 97.7% costs 1.6 points. Worth holding with the existing controls, not worth a
   project this quarter.

The order matters more than the size: performance is the bigger bucket, but changeover is the one with a named owner,
a known method and a number attached.

## Files

| File | What it is |
| --- | --- |
| `OEE_Line_Performance_Demo.xlsx` | The workbook. Seven sheets, all formulas live. |
| `preview.png` | The dashboard, as rendered from the workbook. |

## Sheet guide

| Sheet | Contents |
| --- | --- |
| README | How to read the workbook, the formula definitions, and what it is not. |
| Dashboard | The one page to look at: KPI tiles, loss bridge, both charts, findings, scenario. |
| Daily Summary | Shifts rolled up per day, the correct OEE and the averaged one, plus reconciliation checks. |
| Production Log | One row per shift: planned time, downtime, counts, rejects, and the four ratios. |
| Downtime Log | One row per stoppage. The only place downtime minutes are entered. |
| Downtime Pareto | Downtime ranked by reason, with points and units lost. |
| Inputs | Shift length, planned stops, ideal cycle time, target, scenario input, reason codes. |

## How to use it

Open the workbook in Excel. It recalculates on open, so every figure on the dashboard is live. To test it, change
`Inputs!C12` (the changeover reduction assumption) or the ideal cycle time, and watch the scenario block and the
bridge move. The SUMIFS ranges cover rows up to 303 on both logs, so you can add a month of shifts without touching
a formula.

## Assumptions and limits

- One product family at one ideal cycle time (108 s per unit, a 33.3 units/hour design rate). A mixed-model line
  needs a cycle time per model, and changeover loss becomes a function of the model sequence.
- Only availability losses are logged event by event. Performance and quality losses are inferred from counts. That
  is the normal state of a shift log, and it is exactly why performance cannot be broken down here.
- Planned stops are taken out of planned production time rather than counted as availability loss: three Friday
  shifts run 5.5 h because of a scheduled TPM block. That boundary is a choice and it is stated in the workbook.
- The changeover scenario is arithmetic, not a forecast. It holds performance and quality constant, assumes the
  recovered minutes run at the normal rate, and ignores ramp-up after a shorter setup. The 85% figure is the target
  chosen for this example, not a universal benchmark.
- Reason codes are a fixed list. A real plant wants a stop-log app or an MES feed, not a spreadsheet.
- Simulated data, as above. The method is the point, not the numbers.

## What I would do next with real data

- Log minor stops at the bottleneck stations for two weeks and split performance loss into speed loss and minor
  stops. That turns the biggest bucket into a list of actions.
- Put a cost per lost unit next to the minutes, so the Pareto can rank by money instead of time.
- Run the same structure across lines for a plant-level OEE, with the same definitions and the same checks.

---

Ahmed Abozekry - production manager and industrial engineer
