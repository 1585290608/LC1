# Week 8 review evidence

24 November 2026 · EN3400 · Figures for the hypothetical 120-person camp

## Demand and the 20% margin

| 2025 scheduled demand | Annual electricity (MWh) | Maximum hourly average load (kW) |
| --- | ---: | ---: |
| Low | 682.54 | 172.14 |
| Central | 763.90 | 195.09 |
| High | 871.66 | 225.00 |

The totals were recalculated from three fixed-LST series of 8,760 one-hour values. They include scheduled EV charging and calendar-based electric heating. The profiles use engineering assumptions and literature comparators. Annual and per-tier site measurements remain unavailable. [Low series](../week7/outputs/low_load_8760.csv) · [Central series](../week7/outputs/central_load_8760.csv) · [High series](../week7/outputs/high_load_8760.csv) · [Load evidence audit](../research_evidence/load_evidence_sprint/LOAD_EVIDENCE_AUDIT.md)

Applying 1.20 to Central whole-camp demand gives an illustrative annual supply target of **916.68 MWh/year** or an hourly peak-power target of **234.11 kW**. The intended metric, demand boundary and test duration await supervisor confirmation.

The 25 November follow-up screens six options against gross annual wind and solar resource potential and Critical service at 120% of normal Critical demand in sampled outages. It also reports daily EV mileage and charging demand. Delivered annual energy and whole-camp peak capability remain open. [Follow-up evidence](../research_evidence/week8_review_20261125/README.md)

## January outage results and diesel reconciliation

| Duration (h) | Critical demand (kWh) | Critical ENS (kWh) | Dynamic-EV diesel (L) | Static-EV diesel (L) |
| ---: | ---: | ---: | ---: | ---: |
| 24 | 912 | 0 | 363.94 | 363.18 |
| 72 | 2,736 | 0 | 1,414.78 | 1,362.74 |
| 168 | 6,384 | 259.58 | 2,000.00 | 2,000.00 |

These saved Python cases start on 1 January 2025 at 00:00 fixed source local solar time. Both use the Central calendar-based load and the same opening fuel inventory. The dynamic EV model updates charging requests from prior service and vehicle state. The static case follows a fixed schedule. These case definitions account for the two diesel figures at 24 and 72 h. The cases exhaust the common initial fuel inventory over 168 h. The Critical ENS values are identical across the two cases for this start. The January results represent one set of nested outage windows. [Dynamic series, `original_*` columns](../research_evidence/hdh_heating_sensitivity/RESILIENCE_COMPARISON.csv) · [Static seasonal cases, January 50 kW PV / 50 kW wind / 300 kWh BESS](../week7/nextstage/outputs/seasonal_nine_candidates_24_72_168h.csv)

## Native MDT load-priority diagnostic

A synthetic comparison in MDT 1.4.2513.0 reused the saved no-breaker case A and executed one variant B. B added a normally closed switch in series with the lowest-priority branch. Both used the Standard controller. The target hour requested 200 kWh. Both cases served 190 kWh. The original-demand energy not supplied (ENS) was distributed as follows.

| Target-hour load | A served (kWh) | A ENS (kWh) | B served (kWh) | B ENS (kWh) |
| --- | ---: | ---: | ---: | ---: |
| Critical | 95 | 5 | 100 | 0 |
| Auxiliary | 85.5 | 4.5 | 90 | 0 |
| Deferrable | 9.5 | 0.5 | 0 | 10 |
| Total | 190 | 10 | 190 | 10 |

**Aggregate energy balance passed for both cases.** A failed the preregistered priority criterion and B passed. The target-hour values come from cumulative native grid and load-section counters after subtracting the identified preceding-hour service of 80, 10 and 10 kWh. The full-event total of 290 kWh attained the sum of the 100 kWh conditioning-demand limit and the 190 kWh target-hour supply limit, which fixes the preceding-hour service at full demand. The inspected results provide no timestamped switch command or contact position. Actual opening time and switching order are **INCONCLUSIVE**.

The saved-result admission function declined both cases because its demand calculation currently requires complete daily cycles. The result is scoped to this diagnostic. Strict integrated D1 remains **NO-GO / NOT RUN**, and end-to-end cross-software validation remains open. [Strict D1 decision](../week8/t17_dg_bess_native_v1/D1_GATE_STATUS.json) · [Archive policy](../docs/publication-provenance.md)

| Private archive evidence identifier | SHA-256 |
| --- | --- |
| A original MOF | `2def9a7d74737a26f3cbd04bcb22e7a609fc61c4c2223afb5a801f840b8ca541` |
| B original MOF | `c2741f6a71dd1b9c1afe48dce711136732f72b0dca3855373b608511b52d0c2d` |
| A retained evidence manifest, 33 entries | `d91353e90bb710c2a1697bb417fbe062fa54ce5b4d19b84e89c66e6b5c3d5a55` |
| B retained evidence manifest, 42 entries | `cf79efdad82898ce16168e1c017929bd858c2a5a05a6865d4350599435a55ebc` |

Both MOF hashes and all 75 retained manifest entries were checked against the local archive for this update. The fingerprints identify the research artefacts held in the private archive.
